[Kembali ke indeks master tests/](../kode-tests.md)

# Bedah kode tests/ klaster 04: Feature tests panel admin

Dokumen ini membedah tuntas 22 file feature test di root `tests/Feature/` yang berawalan `Admin`. Semua file tersebut menguji jalur panel admin pada proyek `asri-boarding-house`, mulai dari kalender kontrol visual, perhitungan statistik dashboard, CRUD fasilitas, galeri, kamar, penyewa, dan pengeluaran, sampai laporan keuangan, broadcast notifikasi, audit keamanan portal, profil admin, paginasi, alur reservasi, dan penagihan.

---

## `tests/Feature/AdminCalendarControllerTest.php` (180 baris)

**Konteks File**
File ini menguji `AdminCalendarController` lewat route `admin.calendar.index` dan endpoint JSON `admin.calendar.events`. PHPUnit mensimulasikan request dari akun admin dan akun penyewa biasa untuk memastikan halaman kalender terkunci ke role admin, lalu memverifikasi bahwa data reservasi check-in, rencana survei, dan tagihan terlambat dua bulan dipetakan ke format event JSON lengkap dengan status, warna, dan tautan detail.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, impor dependensi, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\Tagihan;
use App\Models\Penyewa;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;
use Illuminate\Support\Carbon;

class AdminCalendarControllerTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Menaruh kelas test di namespace `Tests\Feature`, mengimpor lima model Eloquent plus `RefreshDatabase`, `TestCase`, dan helper tanggal `Carbon`, lalu mengaktifkan reset database otomatis untuk setiap method test.
- Fungsi: Composer dan PHPUnit memuat kelas ini sebagai feature test Laravel; `RefreshDatabase` memastikan tabel bersih di awal tiap method sebelum data dummy dimasukkan.
- Kegunaan: Menyiapkan perlengkapan dasar untuk membangun skenario kalender yang melibatkan kamar, akun user, data penyewa, reservasi, dan tagihan.
- Manfaat & Dampak: Pemakaian `Illuminate\Support\Carbon` menjaga manipulasi tanggal relatif tetap selaras dengan framework. Kalau `RefreshDatabase` dilepas, email unik seperti `admin-cal@example.com` yang dipakai ulang di beberapa method akan langsung memicu error duplicate entry.

#### Baris 18-38: Test akses halaman kalender oleh admin
```php
    /**
     * Test admin can access the calendar index page.
     */
    public function test_admin_bisa_mengakses_halaman_kalender(): void
    {
        $admin = User::create([
            'nama' => 'Admin Utama',
            'email' => 'admin-cal@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '6281234567891',
            'role' => 'admin',
            'is_active' => 1,
            'require_password_change' => false,
        ]);

        $response = $this->actingAs($admin)
            ->get(route('admin.calendar.index'));

        $response->assertStatus(200);
        $response->assertSee('Kalender Kontrol Visual');
    }
```
- Arti: Membuat satu akun admin aktif yang tidak dipaksa ganti password, login sebagai akun itu, lalu membuka halaman `admin.calendar.index` dan mengecek judulnya tampil.
- Fungsi: Menjalankan `User::create()` ke tabel `users`, mengikat sesi autentikasi lewat `actingAs($admin)`, menembak request GET, lalu memverifikasi kode status HTTP 200 dan keberadaan teks `Kalender Kontrol Visual` di HTML.
- Kegunaan: Memastikan admin bisa membuka halaman kalender kontrol visual tanpa mentok middleware atau error rendering Blade.
- Manfaat & Dampak: Nilai `'require_password_change' => false` sengaja diset supaya middleware paksa ganti password tidak mengalihkan request ke halaman ubah sandi. Jika flag ini diubah jadi `true`, test langsung gagal dengan status 302.

#### Baris 40-59: Test penolakan akses kalender untuk penyewa
```php
    /**
     * Test tenant cannot access the admin calendar.
     */
    public function test_penyewa_tidak_bisa_mengakses_halaman_kalender_admin(): void
    {
        $penyewa = User::create([
            'nama' => 'Penyewa Biasa',
            'email' => 'penyewa-cal@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'penyewa',
            'is_active' => 1,
            'require_password_change' => false,
        ]);

        $response = $this->actingAs($penyewa)
            ->get(route('admin.calendar.index'));

        $response->assertStatus(403);
    }
```
- Arti: Membuat user dengan role `penyewa`, login memakai akun tersebut, lalu mencoba membuka halaman kalender admin dan memastikan server menolak dengan 403.
- Fungsi: Request GET dilewatkan ke middleware role admin; karena `role` bukan `admin`, aplikasi mengembalikan response HTTP 403 Forbidden.
- Kegunaan: Menjaga data operasional kost pada kalender (jadwal check-in, survei, dan tunggakan) tidak bocor ke penghuni biasa.
- Manfaat & Dampak: Kalau middleware otorisasi di route group admin tidak sengaja terlepas saat refactor, test ini langsung merah dan menangkap celah privasi sebelum kode naik ke produksi.

#### Baris 61-86: Setup admin, kamar, dan anchor tanggal untuk test API kalender
```php
    /**
     * Test calendar event API returns correct event mappings.
     */
    public function test_api_kalender_mengembalikan_data_yang_sesuai(): void
    {
        $admin = User::create([
            'nama' => 'Admin Utama',
            'email' => 'admin-cal@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '6281234567891',
            'role' => 'admin',
            'is_active' => 1,
            'require_password_change' => false,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '201',
            'lantai' => 2,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1200000,
            'status' => 'tersedia'
        ]);

        $today = Carbon::today();
```
- Arti: Memulai test pemetaan API kalender dengan membuat user admin, kamar nomor 201 lantai 2 bertipe standar, dan menyimpan objek tanggal hari ini (pukul 00:00).
- Fungsi: Menyisipkan baris referensi ke tabel `users` dan `kamar` serta menginisialisasi `$today` sebagai patokan relatif bagi seluruh tanggal dummy di bawahnya.
- Kegunaan: Membuat data reservasi dan tagihan selalu masuk dalam rentang query `start_date` sampai `end_date` kapan pun test dijalankan.
- Manfaat & Dampak: Memakai `Carbon::today()` jauh lebih aman daripada menaruh tanggal statis yang bisa kedaluwarsa. Tanpa pemakaian `$today->copy()` nanti, mutasi tanggal di satu baris akan menggeser nilai `$today` untuk baris berikutnya.

#### Baris 87-112: Pembuatan dummy reservasi check-in dan survei
```php
        // 1. Create a confirmed check-in/out reservasi
        $reservasi = Reservasi::create([
            'user_id' => $admin->id, // dummy association
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => $today->copy()->toDateString(),
            'tanggal_selesai' => $today->copy()->addMonths(1)->toDateString(),
            'durasi' => 1,
            'total_harga' => 1200000,
            'status' => 'dikonfirmasi',
            'order_id' => 'RSV-CONF-CAL'
        ]);

        // 2. Create a pending survey reservasi
        $survey = Reservasi::create([
            'user_id' => $admin->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => $today->copy()->addDays(5)->toDateString(),
            'tanggal_selesai' => $today->copy()->addDays(6)->toDateString(),
            'durasi' => 1,
            'total_harga' => 1200000,
            'status' => 'pending',
            'catatan_user' => 'Saya mau survei lokasi dulu hari sabtu',
            'order_id' => 'RSV-PEND-CAL'
        ]);
```
- Arti: Menyimpan dua reservasi berbeda: pertama berstatus `dikonfirmasi` mulai hari ini sampai satu bulan ke depan, kedua berstatus `pending` lima hari lagi dengan kata `survei` di `catatan_user`.
- Fungsi: Memasukkan dua record ke tabel `reservasi` yang menempel pada kamar 201 (meminjam `$admin->id` sekadar memenuhi foreign key `user_id`).
- Kegunaan: Menguji cabang klasifikasi event di controller kalender: reservasi terkonfirmasi menjadi event `check-in`, sedangkan reservasi pending bermuatan catatan survei menjadi event `survey`.
- Manfaat & Dampak: Kata `survei` pada `catatan_user` jadi pemicu label event `Pending / Rencana Survei`. Kalau controller mengubah kata kunci deteksi survei, test ini akan langsung mendeteksi pergeseran kontraknya.

#### Baris 114-150: Pembuatan dummy penyewa aktif dan tagihan telat 2 bulan
```php
        // 3. Create active Penyewa & late Tagihan (M2: late 2 months)
        $tenantUser = User::create([
            'nama' => 'Penyewa Kalender',
            'email' => 'penyewa-kal@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567899',
            'role' => 'penyewa',
            'is_active' => 1,
            'require_password_change' => false,
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $tenantUser->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123457',
            'tanggal_masuk' => $today->copy()->subMonths(2)->toDateString(),
            'status' => 'aktif',
            'tipe_sewa' => 'bulanan',
            'durasi' => 3,
            'deposit' => 200000,
            'no_wali' => '081234567888',
            'nama_wali' => 'Bapak Wali',
        ]);

        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-LATE-M2',
            'periode_bulan' => $today->month,
            'periode_tahun' => $today->year,
            'tanggal_tagihan' => $today->copy()->subDays(20)->toDateString(),
            'tanggal_jatuh_tempo' => $today->copy()->toDateString(),
            'nominal_pokok' => 1200000,
            'nominal_denda' => 0,
            'nominal_total' => 1200000,
            'bulan_keterlambatan' => 2,
            'status' => 'pending',
        ]);
```
- Arti: Membuat user penyewa baru, record `Penyewa` aktif lengkap dengan data wali, dan satu `Tagihan` pending yang jatuh tempo hari ini dengan `bulan_keterlambatan` bernilai 2.
- Fungsi: Mengisi tabel `users`, `penyewa`, dan `tagihan` secara berurutan agar relasi `tagihan->penyewa->user` lengkap saat controller membentuk judul dan warna badge event.
- Kegunaan: Memverifikasi aturan eskalasi keterlambatan M2 (terlambat dua bulan) yang memicu status notifikasi wali via Fonnte di tampilan kalender.
- Manfaat & Dampak: Data `no_wali` dan `nama_wali` diisi walau `tanggal_jatuh_tempo` dipasang hari ini supaya pasti masuk jendela filter kalender. Jika `bulan_keterlambatan` diubah atau tidak tersimpan, badge kuning dan teks eskalasi wali tidak akan muncul.

#### Baris 152-180: Pemanggilan endpoint JSON dan verifikasi fragmen event
```php
        $response = $this->actingAs($admin)
            ->getJson(route('admin.calendar.events', [
                'start_date' => $today->copy()->subDays(10)->toDateString(),
                'end_date' => $today->copy()->addDays(40)->toDateString()
            ]));

        $response->assertStatus(200);

        // Verify JSON returns exact structures and values for events and top-level deep links
        $response->assertJsonFragment([
            'type' => 'check-in',
            'status' => 'Dikonfirmasi',
            'url' => route('admin.reservasi.show', $reservasi->id),
        ]);

        $response->assertJsonFragment([
            'type' => 'survey',
            'status' => 'Pending / Rencana Survei',
            'url' => route('admin.reservasi.show', $survey->id),
        ]);

        $response->assertJsonFragment([
            'type' => 'tagihan',
            'status' => 'Terlambat 2 Bulan - Notifikasi Wali via Fonnte',
            'color' => 'bg-yellow-300 text-yellow-900 border-yellow-500',
            'url' => route('admin.tagihan.show', $tagihan->id),
        ]);
    }
}
```
- Arti: Meminta daftar event JSON dari H-10 sampai H+40 sebagai admin, lalu memastikan ketiga fragmen event (`check-in`, `survey`, dan `tagihan`) ada dalam payload dengan `status`, `color`, dan `url` yang tepat.
- Fungsi: `getJson()` mengirim request GET dengan header `Accept: application/json`; `assertJsonFragment()` mencari kecocokan pasangan key-value di dalam struktur array JSON yang dikembalikan.
- Kegunaan: Mengunci kontrak API antara `AdminCalendarController::events()` dan script frontend kalender, termasuk deep link ke halaman detail reservasi dan tagihan.
- Manfaat & Dampak: Karena kelas warna Tailwind dicek secara literal (`bg-yellow-300 text-yellow-900 border-yellow-500`), perubahan tampilan badge di controller juga harus disinkronkan di sini. Di sisi lain, memakai `assertJsonFragment` memberi ruang fleksibel untuk field tambahan seperti `title` atau `date` tanpa bikin test gampang rapuh.

**Catatan Baris Kritis**
- Baris 55-58: Menjamin endpoint halaman kalender admin menolak user role `penyewa` dengan status 403; catatan tambahannya, endpoint JSON `admin.calendar.events` sendiri belum dites akses ditolak untuk penyewa di file ini (hanya halaman HTML index).
- Baris 89: `Reservasi` memakai `user_id` milik `$admin->id` sebagai dummy; jika suatu saat controller memfilter reservasi milik admin atau mewajibkan relasi user ber-role `penyewa`, baris ini perlu diganti ke `$tenantUser->id`.
- Baris 173-178: Memeriksa eskalasi keterlambatan 2 bulan (`bulan_keterlambatan => 2`) termasuk label Fonnte dan kelas warna persis; ini mengunci indikator penagihan visual admin.

---

## `tests/Feature/AdminDashboardDeepTest.php` (289 baris)

**Konteks File**
File ini melakukan pengujian mendalam terhadap agregasi angka di halaman `admin.dashboard`. Dalam satu skenario besar, test merakit campuran status kamar, pembayaran tagihan lunas, tiga variasi reservasi (DP, DP dikonfirmasi, dan lunas penuh), pengeluaran operasional, serta lima tagihan pending dengan variasi jatuh tempo dan `bulan_keterlambatan`, lalu mencocokkan total hunian, pemasukan, pengeluaran, laba bersih, dan ringkasan reservasi di output HTML.

### Bedah Per Baris / Blok Kode

#### Baris 1-47: Namespace, impor, properti, dan `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Models\Pembayaran;
use App\Models\Tagihan;
use App\Models\Pengeluaran;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;
use Carbon\Carbon;

class AdminDashboardDeepTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $tenantUser;

    protected function setUp(): void
    {
        parent::setUp();

        // 1. Create Admin
        $this->admin = User::create([
            'nama' => 'Admin Asep',
            'email' => 'asri-asep@gmail.com',
            'password' => bcrypt('asriasep48'),
            'no_hp' => '6281234567890',
            'role' => 'admin',
            'require_password_change' => false,
            'is_active' => 1,
        ]);

        // 2. Create Tenant User
        $this->tenantUser = User::create([
            'nama' => 'Tenant Budi',
            'email' => 'tenant-budi@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '6281234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Mengimpor tujuh model transaksi dan master data, mengaktifkan `RefreshDatabase`, dan membuat dua akun dasar (`$this->admin` dan `$this->tenantUser`) di `setUp()`.
- Fungsi: PHPUnit menjalankan `setUp()` sebelum method test dimulai untuk menyegarkan database dan menanam akun admin serta penyewa pertama.
- Kegunaan: Menyiapkan aktor utama bagi seluruh transaksi dummy (penyewaan, pembayaran, dan reservasi) pada skenario perhitungan statistik dashboard.
- Manfaat & Dampak: Menyimpan kedua user ke properti typed `$admin` dan `$tenantUser` membuat kode utama di method test sedikit lebih pendek. Jika `parent::setUp()` terlewat, facade dan koneksi DB testing belum aktif.

#### Baris 49-84: Pembuatan tiga kamar awal dengan status berbeda
```php
    /**
     * Test admin dashboard statistics calculations.
     */
    public function test_admin_dashboard_statistics_calculation(): void
    {
        $now = Carbon::now();
        $currentDateStr = $now->toDateString();

        // 1. Create Room mix (terisi, tersedia, maintenance)
        Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'terisi'
        ]);

        Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        Kamar::create([
            'nomor_kamar' => '103',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'maintenance'
        ]);
```
- Arti: Menangkap waktu sekarang dalam `$now` dan string tanggalnya, lalu membuat kamar 101 (`terisi`), 102 (`tersedia`), dan 103 (`maintenance`).
- Fungsi: Menyisipkan tiga baris ke tabel `kamar` yang masing-masing mewakili satu status okupansi yang didukung sistem.
- Kegunaan: Menjadi basis hitung kartu total kamar, kamar tersedia, kamar maintenance, dan persentase hunian (yang nanti masih ditambah 5 kamar `terisi` dari helper closure).
- Manfaat & Dampak: Ketiga kamar ini memastikan query `COUNT` per status tidak salah mengelompokkan atau melompati status `maintenance`.

#### Baris 85-118: Pembuatan penyewa aktif, tagihan lunas, dan pembayaran settlement
```php
        // 2. Create Active Tenant (needed for Tagihan)
        $penyewa = Penyewa::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => Kamar::where('nomor_kamar', '101')->first()->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => $currentDateStr,
            'status' => 'aktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Budi',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        // 3. Create normal Pembayaran (counted in $pembayaranPokok)
        $tagihanPay = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-PAY-TEST',
            'periode_bulan' => $now->month,
            'periode_tahun' => $now->year,
            'tanggal_tagihan' => $now->copy()->startOfMonth()->toDateString(),
            'tanggal_jatuh_tempo' => $now->copy()->startOfMonth()->addDays(9)->toDateString(),
            'nominal_pokok' => 700000,
            'nominal_total' => 700000,
            'status' => 'lunas',
        ]);

        Pembayaran::create([
            'tagihan_id' => $tagihanPay->id,
            'transaction_id' => 'TRX-PAY-TEST',
            'nominal' => 700000,
            'status_midtrans' => 'settlement',
            'tanggal_bayar' => $now,
        ]);
```
- Arti: Menghubungkan `$this->tenantUser` ke kamar 101 sebagai penyewa aktif, lalu membuat tagihan lunas Rp700.000 beserta record `Pembayaran` berstatus Midtrans `settlement` pada hari ini.
- Fungsi: Memasukkan tiga record berelasi (`penyewa` -> `tagihan` -> `pembayaran`) untuk menyumbang angka Rp700.000 ke komponen `$pembayaranPokok`.
- Kegunaan: Menguji apakah dashboard menarik pemasukan dari tabel `pembayaran` yang berstatus `settlement` di bulan berjalan tanpa menghitung ganda dari `tagihan`.
- Manfaat & Dampak: Nominal 700.000 (bukan 1.000.000 seperti harga kamar) dipilih agar angka pemasukan gampang dibedakan sumbernya saat debugging total akhir Rp2.300.000.

#### Baris 119-175: Tiga skenario reservasi dan satu data pengeluaran
```php
        // 4. Create DP Reservation (is_dp=true, status=dp) -> expected nominal_dp = 300000
        Reservasi::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => Kamar::where('nomor_kamar', '102')->first()->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => $currentDateStr,
            'tanggal_selesai' => $now->copy()->addMonth()->toDateString(),
            'durasi' => 1,
            'total_harga' => 1000000,
            'status' => 'dp',
            'is_dp' => true,
            'nominal_dp' => 300000,
            'nominal_sisa' => 700000,
            'tanggal_konfirmasi' => $now,
        ]);

        // 5. Create DP Reservation (is_dp=true, status=dikonfirmasi) -> expected nominal_dp = 300000
        Reservasi::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => Kamar::where('nomor_kamar', '102')->first()->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => $currentDateStr,
            'tanggal_selesai' => $now->copy()->addMonth()->toDateString(),
            'durasi' => 1,
            'total_harga' => 1000000,
            'status' => 'dikonfirmasi',
            'is_dp' => true,
            'nominal_dp' => 300000,
            'nominal_sisa' => 700000,
            'tanggal_konfirmasi' => $now,
        ]);

        // 6. Create Full Reservation (is_dp=false, status=lunas) -> expected total_harga = 1000000
        Reservasi::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => Kamar::where('nomor_kamar', '102')->first()->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => $currentDateStr,
            'tanggal_selesai' => $now->copy()->addMonth()->toDateString(),
            'durasi' => 1,
            'total_harga' => 1000000,
            'status' => 'lunas',
            'is_dp' => false,
            'nominal_dp' => 0,
            'nominal_sisa' => 0,
            'tanggal_konfirmasi' => $now,
        ]);

        // 7. Create Pengeluaran -> expected nominal = 200000
        Pengeluaran::create([
            'nama_pengeluaran' => 'Beli Alat Kebersihan',
            'kategori' => 'operasional',
            'nominal' => 200000,
            'keterangan' => 'Beli sapu dan pel',
            'tanggal_pengeluaran' => $currentDateStr,
        ]);
```
- Arti: Membuat dua reservasi DP (masing-masing `nominal_dp` Rp300.000 dengan status `dp` dan `dikonfirmasi`), satu reservasi bayar penuh (`status` `lunas`, `total_harga` Rp1.000.000), dan satu pengeluaran operasional Rp200.000.
- Fungsi: Menyisipkan baris ke tabel `reservasi` dan `pengeluaran` dengan `tanggal_konfirmasi` dan `tanggal_pengeluaran` di bulan berjalan.
- Kegunaan: Memverifikasi aturan bisnis pemasukan reservasi: untuk DP yang masuk kas adalah `nominal_dp` (bukan `total_harga`), sedangkan untuk reservasi lunas non-DP yang masuk kas adalah `total_harga`, lalu totalnya dikurangi pengeluaran untuk mendapatkan keuntungan bersih.
- Manfaat & Dampak: Sekaligus menguji status pending konfirmasi admin (dua reservasi `dp` dan `lunas` dihitung pending konfirmasi, satu reservasi `dikonfirmasi` dihitung sudah dikonfirmasi).

#### Baris 176-236: Closure helper dan pembuatan 5 tagihan breakdown keterlambatan
```php
        // Helper to create unique tenants for late bill breakdown
        $createTenantWithTagihan = function($index, $dueDaysOffset, $lateMonths) use ($now, $currentDateStr) {
            $user = User::create([
                'nama' => "Tenant Budi $index",
                'email' => "tenant-budi-$index@gmail.com",
                'password' => bcrypt('password123'),
                'no_hp' => '628123456780' . $index,
                'role' => 'penyewa',
                'is_active' => 1,
            ]);

            $kamar = Kamar::create([
                'nomor_kamar' => 'KMR-' . $index,
                'lantai' => 1,
                'tipe' => 'standar',
                'luas_m2' => 12.0,
                'harga_bulan' => 1000000,
                'status' => 'terisi'
            ]);

            $penyewa = Penyewa::create([
                'user_id' => $user->id,
                'kamar_id' => $kamar->id,
                'nik' => '123456789012345' . $index,
                'tanggal_masuk' => $currentDateStr,
                'status' => 'aktif',
                'no_wali' => '08123456780' . $index,
                'nama_wali' => 'Wali Budi',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
            ]);

            return Tagihan::create([
                'penyewa_id' => $penyewa->id,
                'order_id' => 'TGH-BREAK-' . $index,
                'periode_bulan' => $now->month,
                'periode_tahun' => $now->year,
                'tanggal_tagihan' => $currentDateStr,
                'tanggal_jatuh_tempo' => Carbon::now()->addDays($dueDaysOffset)->toDateString(),
                'nominal_pokok' => 1000000,
                'nominal_total' => 1000000,
                'status' => 'pending',
                'bulan_keterlambatan' => $lateMonths,
            ]);
        };

        // 8. Create Tagihan mix for breakdown
        // a. Pending & Future due date (falls in 'pending')
        $createTenantWithTagihan(1, 1, 0);

        // b. Pending & Past due date with 0 bulan_keterlambatan (falls in 'pending')
        $createTenantWithTagihan(2, -1, 0);

        // c. Pending & Past due date with 1 bulan_keterlambatan (falls in '1_bulan')
        $createTenantWithTagihan(3, -1, 1);

        // d. Pending & Past due date with 2 bulan_keterlambatan (falls in '2_bulan')
        $createTenantWithTagihan(4, -1, 2);

        // e. Pending & Past due date with 3 bulan_keterlambatan (falls in '3_bulan_plus')
        $createTenantWithTagihan(5, -1, 3);
```
- Arti: Mendefinisikan closure `$createTenantWithTagihan` yang membuat satu paket unik (`User`, `Kamar` berstatus `terisi`, `Penyewa`, `Tagihan` pending), lalu memanggilnya lima kali untuk skenario jatuh tempo besok, kemarin dengan telat 0 bulan, telat 1 bulan, telat 2 bulan, dan telat 3 bulan.
- Fungsi: Menghindari duplikasi kode berulang sekaligus menjaga setiap pasangan `(penyewa_id, periode_bulan, periode_tahun)`, email, nomor kamar, NIK, dan `order_id` tetap unik dengan sufiks `$index`.
- Kegunaan: Menguji logika pengelompokan tagihan belum lunas (`pending`, `L1`, `L2`, `L3+`) sekaligus menambah 5 kamar `terisi` ke total populasi kamar.
- Manfaat & Dampak: Kasus `index = 2` (jatuh tempo kemarin tapi `bulan_keterlambatan = 0`) menarik karena menandakan sistem mengelompokkan tingkat keterlambatan dari kolom `bulan_keterlambatan`, bukan semata selisih tanggal jatuh tempo.

#### Baris 238-289: Request dashboard dan verifikasi semua angka statistik
```php
        // Access Dashboard
        $response = $this->actingAs($this->admin)
            ->get(route('admin.dashboard'));

        $response->assertStatus(200);

        // Asserting Stats:
        // Room mix: Kamar 101, 102, 103 (total = 3).
        // Plus 5 chambers from helper: KMR-1, KMR-2, KMR-3, KMR-4, KMR-5 (each has status 'terisi').
        // Total Rooms = 3 + 5 = 8 Rooms.
        // Terisi Rooms = 1 (KMR 101) + 5 (KMR-1 to KMR-5) = 6 Terisi.
        // Occupancy Rate: 6 / 8 = 75.0%
        $response->assertSee('8 Unit');
        $response->assertSee('6 Terisi');
        $response->assertSee('75% Hunian');
        $response->assertSee('1 Unit'); // Kamar 102 (tersedia)
        $response->assertSee('1 Maintenance'); // Kamar 103 (maintenance)

        // Total Pemasukan:
        // $pembayaranPokok = 700,000
        // $reservasiDp = 300,000 (status dp) + 300,000 (status dikonfirmasi) = 600,000
        // $reservasiFull = 1,000,000 (status lunas)
        // Total = 700,000 + 600,000 + 1,000,000 = 2,300,000
        $response->assertSee('Rp 2.300.000');

        // Total Pengeluaran: 200,000
        $response->assertSee('Rp 200.000');

        // Keuntungan Bersih: 2,300,000 - 200,000 = 2,100,000
        $response->assertSee('Rp 2.100.000');

        // Tagihan Belum Lunas:
        // 5 bills created (TGH-BREAK-1 to TGH-BREAK-5)
        $response->assertSee('5 Tagihan');

        // Breakdown check:
        // Pending: 2
        // L1: 1
        // L2: 1
        // L3+: 1
        $response->assertSee('Pending:');
        $response->assertSee('L1 (1B):');
        $response->assertSee('L2 (2B):');
        $response->assertSee('L3+ (3B+):');

        // Reservasi Pending Konfirmasi:
        // status dp = 1, status lunas = 1 -> Total = 2 Pending
        $response->assertSee('2 Pending');
        // status dikonfirmasi = 1 -> 1 Dikonfirmasi
        $response->assertSee('1 Dikonfirmasi');
    }
}
```
- Arti: Membuka halaman `admin.dashboard` sebagai admin lalu mengecek serangkaian teks hasil hitung: 8 unit, 6 terisi, 75% hunian, 1 tersedia, 1 maintenance, pemasukan Rp2.300.000, pengeluaran Rp200.000, laba bersih Rp2.100.000, 5 tagihan, label breakdown, serta 2 pending dan 1 dikonfirmasi pada reservasi.
- Fungsi: Mengeksekusi `AdminDashboardController` penuh termasuk seluruh query agregasi dan rendering Blade, lalu memverifikasi string format tampilan menggunakan `assertSee()`.
- Kegunaan: Menjadi jaring pengaman regresi agar perubahan rumus keuangan di dashboard tidak menyebabkan double-counting atau salah hitung laba bersih.
- Manfaat & Dampak: Semua rumus keuangan inti terverifikasi dalam satu tarikan. Namun perhatikan baris 278-281: `assertSee()` hanya mengecek label (`Pending:`, `L1 (1B):`, `L2 (2B):`, `L3+ (3B+):`), tidak mengecek angka `2`, `1`, `1`, `1` di samping label tersebut.

**Catatan Baris Kritis**
- Baris 31: Password dummy `asriasep48` dan email `asri-asep@gmail.com` ter-hardcode di kode test; kalau itu kredensial asli admin dev/produksi, sebaiknya diganti ke nilai dummy generik seperti `password`.
- Baris 256-267: Ini adalah assertion finansial utama dashboard (pemasukan Rp2.300.000, pengeluaran Rp200.000, laba bersih Rp2.100.000). Perubahan kecil di filter status `Reservasi` atau `Pembayaran` langsung memengaruhi angka ini.
- Baris 278-281: Karena hanya mengecek teks label tanpa mengecek jumlah masing-masing kategori (`Pending: 2`, dst.) atau `assertViewHas`, bug salah klasifikasi antar kategori terlambat masih bisa lolos selama label tetap ter-render.

---

## `tests/Feature/AdminDashboardTest.php` (100 baris)

**Konteks File**
File ini adalah smoke test ringan untuk halaman `admin.dashboard`, berpasangan dengan `AdminDashboardDeepTest` yang lebih kompleks. Fokusnya cuma dua: memastikan admin bisa memuat dashboard dengan satu kamar terisi (100% hunian) dan indikator bulan/tahun aktif, serta memastikan penyewa biasa ditolak dengan status 403.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, impor, dan deklarasi properti
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminDashboardTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;
    private Kamar $kamar;
    private Penyewa $penyewa;
```
- Arti: Mendefinisikan kelas `AdminDashboardTest` dengan trait `RefreshDatabase` dan empat properti privat (`$admin`, `$user`, `$kamar`, `$penyewa`).
- Fungsi: Menyiapkan dependensi model minimum yang dibutuhkan untuk merender dashboard admin dalam kondisi terisi data sederhana.
- Kegunaan: Memisahkan data fixture dasar ke properti kelas supaya kedua method test di bawahnya bisa langsung memakainya.
- Manfaat & Dampak: Struktur ringkas ini membuat smoke test sangat cepat dibaca dan dipelihara.

#### Baris 21-78: Fixture minimal di method `setUp`
```php
    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.dashboard@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->user = User::create([
            'nama' => 'Penyewa Dummy',
            'email' => 'penyewa.dashboard@dummy.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $this->kamar = Kamar::create([
            'nomor_kamar' => '103',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'terisi'
        ]);

        $this->penyewa = Penyewa::create([
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'aktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Dummy',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        // Create tagihan
        Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-DASHBOARD',
            'periode_bulan' => (int)date('m'),
            'periode_tahun' => (int)date('Y'),
            'tanggal_tagihan' => date('Y-m-01'),
            'tanggal_jatuh_tempo' => date('Y-m-10'),
            'nominal_pokok' => 1000000,
            'nominal_denda' => 0,
            'nominal_total' => 1000000,
            'status' => 'lunas',
            'metode_pembayaran' => 'cash',
        ]);
    }
```
- Arti: Membuat satu admin, satu penyewa, satu kamar nomor 103 berstatus `terisi`, satu record `Penyewa` aktif, dan satu `Tagihan` lunas tunai untuk bulan berjalan.
- Fungsi: Mengisi tabel database dengan satu unit lengkap sebelum setiap method test dieksekusi, memakai fungsi tanggal PHP bawaan (`date()`).
- Kegunaan: Memberi kondisi awal valid dengan rasio hunian 1/1 (100%) agar dashboard punya data nyata untuk ditampilkan.
- Manfaat & Dampak: Pemakaian `(int)date('m')` dan `(int)date('Y')` menjaga periode tagihan tetap mengikuti tanggal saat test jalan.

#### Baris 80-100: Test akses admin dan penolakan non-admin
```php
    public function test_admin_bisa_mengakses_halaman_dashboard(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.dashboard'));

        $response->assertStatus(200);
        $response->assertSee('Dashboard Admin');
        $response->assertSee('Total Kamar');
        $response->assertSee('1 Unit');
        $response->assertSee('100% Hunian');
        $response->assertSee(sprintf('%02d/%d', date('m'), date('Y')));
    }

    public function test_non_admin_tidak_bisa_mengakses_halaman_dashboard(): void
    {
        $response = $this->actingAs($this->user)
            ->get(route('admin.dashboard'));

        $response->assertStatus(403);
    }
}
```
- Arti: Method pertama mengecek admin mendapat HTTP 200 dengan teks judul, kartu `Total Kamar`, `1 Unit`, `100% Hunian`, dan label periode `MM/YYYY`. Method kedua mengecek user penyewa ditolak dengan 403.
- Fungsi: Menembak `GET admin.dashboard` dengan dua sesi berbeda lalu memverifikasi status dan potongan teks HTML.
- Kegunaan: Menjamin akses dasar dashboard berfungsi dan pembatasan role aktif di sisi server.
- Manfaat & Dampak: `sprintf('%02d/%d', date('m'), date('Y'))` memastikan format dua digit bulan (misalnya `06/2026`) tetap konsisten. Test `non_admin` melengkapi `AdminDashboardDeepTest` yang tidak mengecek 403.

**Catatan Baris Kritis**
- Baris 93-99: Memastikan halaman utama panel admin menolak role `penyewa` dengan HTTP 403. Jika middleware role rusak, data ringkasan keuangan dan penghuni bakal terbuka ke penyewa.

---

## `tests/Feature/AdminFasilitasCrudTest.php` (187 baris)

**Konteks File**
File ini menguji alur manajemen master fasilitas kost di route `admin.fasilitas.*`. Berbeda dari CRUD tradisional yang memakai redirect, operasi tambah, ubah, dan hapus di sini berbasis JSON AJAX (`postJson`, `putJson`, `deleteJson`). Test mencakup proteksi guest dan penyewa, tampilan daftar HTML, pembuatan, pembaruan, penghapusan fasilitas menganggur, dan penolakan 422 saat fasilitas masih terpasang di kamar.

### Bedah Per Baris / Blok Kode

#### Baris 1-41: Namespace, impor, dan `setUp` akun admin serta penyewa
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\Fasilitas;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminFasilitasCrudTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $penyewaUser;

    protected function setUp(): void
    {
        parent::setUp();

        // Create Admin
        $this->admin = User::create([
            'nama' => 'Admin Test',
            'email' => 'admin.test@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '62895330031122',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        // Create Tenant User
        $this->penyewaUser = User::create([
            'nama' => 'Penyewa Test',
            'email' => 'penyewa.test@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '628123456789',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Mendeklarasikan kelas test CRUD fasilitas dengan `RefreshDatabase` serta membuat akun `$this->admin` dan `$this->penyewaUser` sebelum tiap method test.
- Fungsi: Menginisialisasi dua aktor dengan role berbeda di database bersih.
- Kegunaan: Mempermudah pengujian otorisasi dan seluruh aksi CRUD fasilitas.
- Manfaat & Dampak: Isolasi per method menjamin fasilitas yang dibuat di satu test tidak mengganggu hasil `assertSee` atau `assertDatabaseMissing` di test lain.

#### Baris 43-52: Proteksi akses guest dan penyewa
```php
    public function test_guest_is_redirected_from_facilities_management(): void
    {
        $this->get(route('admin.fasilitas.index'))->assertRedirect(route('admin.login'));
    }

    public function test_tenant_cannot_access_facilities_management(): void
    {
        $this->actingAs($this->penyewaUser);
        $this->get(route('admin.fasilitas.index'))->assertStatus(403);
    }
```
- Arti: Memastikan pengunjung tanpa sesi dialihkan ke `admin.login`, sedangkan penyewa yang sudah login langsung ditolak dengan status 403.
- Fungsi: Menguji dua lapisan middleware Laravel: `auth` (redirect ke halaman login admin) dan middleware pengecekan role (abort 403).
- Kegunaan: Menjaga master data fasilitas hanya bisa dibuka dan diubah oleh admin.
- Manfaat & Dampak: Redirect spesifik ke `admin.login` (bukan `login` portal penyewa) memastikan alur login multi-portal tetap rapi.

#### Baris 54-68: Test halaman daftar fasilitas
```php
    public function test_admin_can_access_facilities_list(): void
    {
        $fasilitas = Fasilitas::create([
            'nama' => 'Internet Fiber',
            'ikon' => 'wifi',
            'deskripsi' => 'Super fast 100 Mbps internet',
            'is_active' => true
        ]);

        $response = $this->actingAs($this->admin)->get(route('admin.fasilitas.index'));
        
        $response->assertStatus(200);
        $response->assertSee('Internet Fiber');
        $response->assertSee('Super fast 100 Mbps internet');
    }
```
- Arti: Membuat satu fasilitas aktif `Internet Fiber`, lalu membuka halaman indeks fasilitas sebagai admin dan memastikan nama serta deskripsinya tampil.
- Fungsi: Menyisipkan baris ke tabel `fasilitas`, mengeksekusi GET HTML, dan mengecek status 200 plus dua potongan teks.
- Kegunaan: Menguji rendering halaman manajemen fasilitas untuk fitur baca daftar.
- Manfaat & Dampak: Kalau query index salah filter atau view Blade gagal me-looping `$fasilitas`, test ini langsung menangkapnya.

#### Baris 70-94: Test tambah fasilitas via AJAX
```php
    public function test_admin_can_store_facility_via_ajax(): void
    {
        $payload = [
            'nama' => 'TV Kabel Premium',
            'ikon' => 'desktop',
            'deskripsi' => 'TV Kabel dengan 100+ channels',
            'is_active' => 1,
        ];

        $response = $this->actingAs($this->admin)
            ->postJson(route('admin.fasilitas.store'), $payload);

        $response->assertStatus(200);
        $response->assertJson([
            'success' => true,
            'message' => 'Fasilitas berhasil ditambahkan!'
        ]);

        $this->assertDatabaseHas('fasilitas', [
            'nama' => 'TV Kabel Premium',
            'ikon' => 'desktop',
            'deskripsi' => 'TV Kabel dengan 100+ channels',
            'is_active' => true
        ]);
    }
```
- Arti: Mengirim payload fasilitas baru dengan `postJson` ke `admin.fasilitas.store`, lalu memastikan response JSON 200 berisi pesan sukses dan baris benar-benar masuk database.
- Fungsi: `postJson()` mengirim request POST ber-body JSON; controller memvalidasi dan menyimpan record; `assertDatabaseHas()` memverifikasi kolom tersimpan termasuk casting boolean `is_active => true`.
- Kegunaan: Menguji fitur modal tambah fasilitas yang memakai AJAX di panel admin.
- Manfaat & Dampak: Kontrak JSON `{success, message}` ikut terkunci; jika frontend Alpine/fetch mengandalkan key `success`, perubahan nama key di controller akan langsung ketahuan.

#### Baris 96-129: Test ubah fasilitas via AJAX
```php
    public function test_admin_can_update_facility_via_ajax(): void
    {
        $fasilitas = Fasilitas::create([
            'nama' => 'TV Kabel Biasa',
            'ikon' => 'desktop',
            'deskripsi' => 'TV Kabel lokal',
            'is_active' => true
        ]);

        $payload = [
            'nama' => 'TV Kabel Premium',
            'ikon' => 'desktop',
            'deskripsi' => 'TV Kabel dengan 100+ channels premium',
            'is_active' => 0,
        ];

        // Resource route pluralizes parameter to 'fasilita' or 'fasilitas'
        // Let's resolve route dynamically via route helper
        $response = $this->actingAs($this->admin)
            ->putJson(route('admin.fasilitas.update', $fasilitas->id), $payload);

        $response->assertStatus(200);
        $response->assertJson([
            'success' => true,
            'message' => 'Fasilitas berhasil diperbarui!'
        ]);

        $this->assertDatabaseHas('fasilitas', [
            'id' => $fasilitas->id,
            'nama' => 'TV Kabel Premium',
            'deskripsi' => 'TV Kabel dengan 100+ channels premium',
            'is_active' => false
        ]);
    }
```
- Arti: Membuat fasilitas awal, mengirim `putJson` untuk mengubah nama, deskripsi, dan mematikan `is_active` ke `0`, lalu memverifikasi response JSON dan perubahan di tabel `fasilitas`.
- Fungsi: Mengirim ID secara posisional ke `route('admin.fasilitas.update', $fasilitas->id)` agar terhindar dari masalah singularisasi kata bahasa Indonesia (`fasilitas` -> `fasilita`) oleh resource route Laravel.
- Kegunaan: Menguji modal edit fasilitas sekaligus perubahan status aktif/nonaktif lewat AJAX.
- Manfaat & Dampak: Parameter posisional menghindarkan `UrlGenerationException` kalau nama parameter route berubah.

#### Baris 131-152: Test hapus fasilitas yang belum terpakai
```php
    public function test_admin_can_delete_unused_facility_via_ajax(): void
    {
        $fasilitas = Fasilitas::create([
            'nama' => 'Fasilitas Sampah',
            'ikon' => 'bolt',
            'deskripsi' => 'Tidak dipakai',
            'is_active' => true
        ]);

        $response = $this->actingAs($this->admin)
            ->deleteJson(route('admin.fasilitas.destroy', $fasilitas->id));

        $response->assertStatus(200);
        $response->assertJson([
            'success' => true,
            'message' => 'Fasilitas berhasil dihapus!'
        ]);

        $this->assertDatabaseMissing('fasilitas', [
            'id' => $fasilitas->id
        ]);
    }
```
- Arti: Membuat fasilitas tanpa relasi ke kamar mana pun, mengirim `deleteJson`, lalu mengecek status 200, pesan sukses, dan hilangnya record dari database.
- Fungsi: Menguji hard delete pada model `Fasilitas` saat tidak ada keterikatan di tabel pivot.
- Kegunaan: Memastikan admin bisa membersihkan fasilitas yang memang tidak lagi dipakai.
- Manfaat & Dampak: `assertDatabaseMissing` memastikan baris di tabel `fasilitas` benar-benar hilang, jadi pesan sukses palsu dari controller langsung ketahuan.

#### Baris 154-187: Test penolakan hapus fasilitas yang masih terpasang di kamar
```php
    public function test_admin_cannot_delete_used_facility(): void
    {
        $fasilitas = Fasilitas::create([
            'nama' => 'AC Hemat Energi',
            'ikon' => 'snowflake',
            'deskripsi' => 'AC hemat listrik',
            'is_active' => true
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '101Test',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'tersedia',
        ]);

        $kamar->fasilitas()->attach($fasilitas->id);

        $response = $this->actingAs($this->admin)
            ->deleteJson(route('admin.fasilitas.destroy', $fasilitas->id));

        $response->assertStatus(422);
        $response->assertJson([
            'success' => false,
            'message' => 'Fasilitas tidak dapat dihapus karena sedang terpasang pada satu atau lebih kamar.'
        ]);

        $this->assertDatabaseHas('fasilitas', [
            'id' => $fasilitas->id
        ]);
    }
}
```
- Arti: Membuat fasilitas `AC Hemat Energi` dan kamar `101Test`, menautkan keduanya lewat `attach()`, lalu mencoba menghapus fasilitas dan memastikan server menolak dengan 422.
- Fungsi: Controller memeriksa relasi many-to-many `kamar`; karena jumlahnya lebih dari nol, penghapusan dibatalkan dan JSON error 422 dikembalikan.
- Kegunaan: Menjaga integritas data kamar agar fasilitas yang masih dipakai di listing kamar tidak hilang mendadak.
- Manfaat & Dampak: Mencegah error foreign key 500 atau hilangnya daftar fasilitas di halaman publik kamar. `assertDatabaseHas` di akhir memastikan tidak ada penghapusan parsial.

**Catatan Baris Kritis**
- Baris 172-185: Penjagaan integritas relasi pivot `kamar_fasilitas`. Kalau pengecekan di method `destroy()` controller dihapus, admin bisa menghapus fasilitas yang sedang menempel di kamar aktif.
- Baris 43-52: Proteksi otorisasi baru dicek pada endpoint `index`; endpoint mutasi AJAX (`store`, `update`, `destroy`) belum diuji langsung terhadap role penyewa di file ini.

---

## `tests/Feature/AdminGalleryTest.php` (237 baris)

**Konteks File**
File ini menguji fitur galeri foto kost dari dua sisi sekaligus: halaman publik `landing.index` yang hanya boleh menampilkan item `is_active = true`, dan CRUD panel admin `admin.gallery.*`. Skenario utamanya mengetes transisi penyimpanan foto yang cukup rumit, yaitu upload file lokal, ganti ke URL eksternal, edit teks tanpa mengubah URL, ganti balik ke file baru, edit teks tanpa mengubah file lokal, serta validasi penolakan ketika URL foto dikosongkan tanpa pengganti.

### Bedah Per Baris / Blok Kode

#### Baris 1-42: Namespace, impor, dan `setUp` akun admin serta penyewa
```php
<?php

namespace Tests\Feature;

use App\Models\Gallery;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class AdminGalleryTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $penyewa;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
            'require_password_change' => 0, // Bypass force password change middleware
        ]);

        $this->penyewa = User::create([
            'nama' => 'Penyewa Kost',
            'email' => 'penyewa@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
            'require_password_change' => 0,
        ]);
    }
```
- Arti: Mengimpor model `Gallery` dan `User`, ditambah `UploadedFile` dan facade `Storage` untuk simulasi upload, lalu membuat akun admin dan penyewa dengan `require_password_change => 0`.
- Fungsi: Menyiapkan database segar serta dua user yang sama-sama lolos dari middleware wajib ganti password.
- Kegunaan: Memberi pondasi untuk test tampilan landing publik, CRUD galeri admin, dan pengujian penolakan akses penyewa.
- Manfaat & Dampak: Komentar eksplisit pada `require_password_change` menjelaskan alasan kolom itu diisi 0, supaya developer berikutnya tidak bingung saat melihat redirect 302 bila kolom tersebut dihilangkan.

#### Baris 44-67: Test tampilan galeri aktif di halaman landing publik
```php
    public function test_gallery_public_section_displays_active_galleries(): void
    {
        Gallery::create([
            'judul' => 'Kamar VIP Baru',
            'deskripsi' => 'Deskripsi Kamar VIP Baru',
            'foto' => 'https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=800&q=80',
            'urutan' => 1,
            'is_active' => true,
        ]);

        Gallery::create([
            'judul' => 'Kamar Standar Rahasia',
            'deskripsi' => 'Deskripsi Kamar Standar Rahasia',
            'foto' => 'https://images.unsplash.com/photo-1598928506311-c55ded91a20c?auto=format&fit=crop&w=800&q=80',
            'urutan' => 2,
            'is_active' => false,
        ]);

        $response = $this->get(route('landing.index'));

        $response->assertStatus(200);
        $response->assertSee('Kamar VIP Baru');
        $response->assertDontSee('Kamar Standar Rahasia');
    }
```
- Arti: Membuat dua item galeri (satu aktif, satu nonaktif), lalu membuka `landing.index` tanpa login dan memastikan hanya item aktif yang muncul di HTML.
- Fungsi: Menguji filter `where('is_active', true)` pada query galeri milik controller landing page.
- Kegunaan: Memastikan foto draf atau foto yang disembunyikan admin tidak ikut tampil ke calon penghuni di beranda.
- Manfaat & Dampak: URL eksternal dipakai di sini karena tidak butuh upload file; test tetap berjalan offline karena server hanya me-render atribut `src`, tidak mengunduh gambar.

#### Baris 69-108: CRUD galeri tahap 1-4 (index, create, store upload, edit)
```php
    public function test_admin_can_manage_gallery_crud(): void
    {
        Storage::fake('public');

        // 1. View Index
        $response = $this->actingAs($this->admin)
            ->get(route('admin.gallery.index'));
        $response->assertStatus(200);

        // 2. View Create Form
        $response = $this->actingAs($this->admin)
            ->get(route('admin.gallery.create'));
        $response->assertStatus(200);

        // 3. Store new gallery item (with file upload)
        $file = UploadedFile::fake()->create('room1.jpg', 100, 'image/jpeg');
        $response = $this->actingAs($this->admin)
            ->post(route('admin.gallery.store'), [
                'judul' => 'Foto Kamar Keren',
                'deskripsi' => 'Kamar dengan pencahayaan yang sangat bagus.',
                'foto' => $file,
                'urutan' => 1,
                'is_active' => 1,
            ]);

        $response->assertRedirect(route('admin.gallery.index'));
        $response->assertSessionHas('success', 'Galeri berhasil ditambahkan!');

        $gallery = Gallery::first();
        $this->assertNotNull($gallery);
        $this->assertEquals('Foto Kamar Keren', $gallery->judul);
        $this->assertStringContainsString('galleries/', $gallery->foto);

        Storage::disk('public')->assertExists($gallery->foto);

        // 4. View Edit Form
        $response = $this->actingAs($this->admin)
            ->get(route('admin.gallery.edit', $gallery->id));
        $response->assertStatus(200);
```
- Arti: Menyalakan disk virtual `public`, mengecek halaman index dan form create, mengunggah file JPEG palsu 100 KB, memverifikasi redirect plus keberadaan file di folder `galleries/`, lalu membuka form edit.
- Fungsi: `Storage::fake('public')` mengalihkan penulisan disk ke direktori temporer framework agar folder `storage/app/public` asli tidak kotor; `UploadedFile::fake()->create()` dipakai sebagai pengganti `image()` supaya test tidak bergantung pada ekstensi PHP GD.
- Kegunaan: Menguji jalur pembuatan galeri baru dengan upload file gambar lokal.
- Manfaat & Dampak: Tanpa `Storage::fake('public')`, setiap kali `php artisan test` jalan bakal menumpuk file sampah di disk lokal atau CI.

#### Baris 109-143: Update galeri tahap 5 dan 5.5 (ganti ke URL dan pertahankan URL)
```php
        // 5. Update gallery item (with external URL)
        $response = $this->actingAs($this->admin)
            ->put(route('admin.gallery.update', $gallery->id), [
                'judul' => 'Foto Kamar Keren Diperbarui',
                'deskripsi' => 'Kamar dengan sirkulasi udara luar biasa.',
                'foto_url' => 'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=800&q=80',
                'urutan' => 3,
                'is_active' => 1,
            ]);

        $response->assertRedirect(route('admin.gallery.index'));
        $response->assertSessionHas('success', 'Galeri berhasil diperbarui!');

        $gallery->refresh();
        $this->assertEquals('Foto Kamar Keren Diperbarui', $gallery->judul);
        $this->assertEquals('https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=800&q=80', $gallery->foto);

        // 5.5. Update title/description only while keeping URL (submitting the existing URL)
        $response = $this->actingAs($this->admin)
            ->put(route('admin.gallery.update', $gallery->id), [
                'judul' => 'Foto Kamar Keren Diperbarui Sekali Lagi',
                'deskripsi' => 'Kamar dengan sirkulasi udara luar biasa dan bersih.',
                'foto' => null,
                'foto_url' => 'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=800&q=80',
                'urutan' => 3,
                'is_active' => 1,
            ]);

        $response->assertRedirect(route('admin.gallery.index'));
        $response->assertSessionHas('success', 'Galeri berhasil diperbarui!');

        $gallery->refresh();
        $this->assertEquals('Foto Kamar Keren Diperbarui Sekali Lagi', $gallery->judul);
        $this->assertEquals('https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=800&q=80', $gallery->foto);
```
- Arti: Pertama mengganti foto lokal menjadi `foto_url` eksternal (Unsplash) sambil menaikkan `urutan` ke 3; kedua mengubah judul dan deskripsi lagi dengan mengirim `foto => null` dan URL lama yang sama.
- Fungsi: Melakukan dua kali `PUT` dan `refresh()` model untuk memastikan kolom `foto` berpindah ke URL eksternal dan tetap bertahan saat hanya teks yang disunting.
- Kegunaan: Menguji pola form edit galeri yang memiliki input file sekaligus input URL.
- Manfaat & Dampak: Skenario 5.5 menjaga agar field `foto => null` tidak menimpa kolom `foto` di database menjadi kosong.

#### Baris 144-181: Update tahap 5.6-5.7 (balik ke file, simpan teks) dan tahap 6 (delete)
```php
        // 5.6. Change photo back to a file
        $file2 = UploadedFile::fake()->create('room2.jpg', 100, 'image/jpeg');
        $response = $this->actingAs($this->admin)
            ->put(route('admin.gallery.update', $gallery->id), [
                'judul' => 'Foto Kamar Keren File Baru',
                'foto' => $file2,
                'foto_url' => '',
                'urutan' => 3,
                'is_active' => 1,
            ]);
        $response->assertRedirect(route('admin.gallery.index'));
        $gallery->refresh();
        $this->assertStringContainsString('galleries/', $gallery->foto);

        // 5.7. Update text-only while keeping the local file (both foto and foto_url are empty)
        $response = $this->actingAs($this->admin)
            ->put(route('admin.gallery.update', $gallery->id), [
                'judul' => 'Foto Kamar Keren File Baru Diperbarui',
                'foto' => null,
                'foto_url' => '',
                'urutan' => 3,
                'is_active' => 1,
            ]);
        $response->assertRedirect(route('admin.gallery.index'));
        $gallery->refresh();
        $this->assertStringContainsString('galleries/', $gallery->foto);

        // 6. Delete gallery item
        $response = $this->actingAs($this->admin)
            ->delete(route('admin.gallery.destroy', $gallery->id));

        $response->assertRedirect(route('admin.gallery.index'));
        $response->assertSessionHas('success', 'Galeri berhasil dihapus!');

        $this->assertDatabaseMissing('galleries', [
            'id' => $gallery->id,
        ]);
    }
```
- Arti: Mengembalikan sumber foto ke file lokal baru `room2.jpg`, lalu mengirim edit teks dengan `foto => null` dan `foto_url => ''` untuk memastikan path lokal tetap tersimpan, dan terakhir menghapus item galeri lewat `DELETE`.
- Fungsi: Mengecek cabang `if/else` di `AdminGalleryController::update()` dan `destroy()`.
- Kegunaan: Menjamin admin bebas berganti mode antara upload file dan link gambar, lalu menghapus galeri saat tidak dipakai lagi.
- Manfaat & Dampak: Perbedaan penting terlihat di 5.7: ketika foto eksisting berupa file lokal, mengirim `foto_url => ''` diperbolehkan dan file lama dipertahankan. Namun file test ini belum mengecek apakah file fisik `room1.jpg` dan `room2.jpg` ikut terhapus dari storage saat diganti/dihapus.

#### Baris 183-207: Validasi larangan menghapus URL foto tanpa pengganti
```php
    public function test_admin_cannot_clear_photo_url_without_replacement(): void
    {
        $gallery = Gallery::create([
            'judul' => 'Kamar URL Awal',
            'foto' => 'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=800&q=80',
            'urutan' => 1,
            'is_active' => true,
        ]);

        $response = $this->actingAs($this->admin)
            ->from(route('admin.gallery.edit', $gallery->id))
            ->put(route('admin.gallery.update', $gallery->id), [
                'judul' => 'Kamar URL Awal Diperbarui',
                'foto' => null,
                'foto_url' => '', // Clear the URL
                'urutan' => 1,
                'is_active' => 1,
            ]);

        $response->assertRedirect(route('admin.gallery.edit', $gallery->id));
        $response->assertSessionHasErrors('foto_url');

        $gallery->refresh();
        $this->assertEquals('https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=800&q=80', $gallery->foto);
    }
```
- Arti: Membuat galeri yang fotonya berupa URL eksternal, lalu mencoba submit edit dengan `foto => null` dan `foto_url => ''` dari halaman edit, dan memastikan server menolak dengan error validasi di field `foto_url`.
- Fungsi: `from(...)` menyetel header `Referer` supaya Laravel redirect back ke form edit; controller menolak penyimpanan dan nilai URL lama tetap utuh di DB.
- Kegunaan: Mencegah item galeri berakhir tanpa gambar sama sekali ketika admin tak sengaja menghapus isi kolom URL.
- Manfaat & Dampak: Memastikan tampilan landing page tidak menampilkan kartu gambar rusak (`src=""`).

#### Baris 209-237: Proteksi akses guest dan penyewa pada CRUD galeri
```php
    public function test_guest_and_tenant_cannot_access_gallery_admin_crud(): void
    {
        // Create a test gallery item
        $gallery = Gallery::create([
            'judul' => 'Kamar Uji',
            'foto' => 'https://example.com/test.jpg',
            'urutan' => 1,
            'is_active' => true,
        ]);

        // Guest index redirect
        $response = $this->get(route('admin.gallery.index'));
        $response->assertRedirect(route('admin.login'));

        // Tenant index forbidden (403)
        $response = $this->actingAs($this->penyewa)
            ->get(route('admin.gallery.index'));
        $response->assertStatus(403);

        // Tenant store forbidden (403)
        $response = $this->actingAs($this->penyewa)
            ->post(route('admin.gallery.store'), [
                'judul' => 'Kamar Coba',
                'foto_url' => 'https://example.com/test2.jpg',
                'urutan' => 2,
            ]);
        $response->assertStatus(403);
    }
}
```
- Arti: Memastikan guest dilempar ke `admin.login`, sementara penyewa mendapat 403 baik saat membuka `admin.gallery.index` maupun saat mengirim `POST admin.gallery.store`.
- Fungsi: Menguji middleware `auth` dan pengecekan role pada route GET dan POST galeri.
- Kegunaan: Mencegah penghuni biasa menyuntikkan gambar ke beranda publik kost.
- Manfaat & Dampak: Variabel `$gallery` pada baris 212 dibuat tapi belum dipakai untuk mengetes `update`/`destroy` oleh penyewa; meski begitu, route `index` dan `store` sudah terkunci.

**Catatan Baris Kritis**
- Baris 183-207: Mengunci edge case antara mode URL dan mode file lokal agar galeri tidak pernah tersimpan dengan `foto` kosong.
- Baris 102-180: Test ini hanya memverifikasi `assertExists` saat store awal, belum memverifikasi penghapusan file lama dari `Storage::disk('public')` setelah diganti URL, diganti file baru, atau di-delete.

---

## `tests/Feature/AdminKamarCrudTest.php` (386 baris)

**Konteks File**
File ini menguji siklus penuh pengelolaan data kamar di route `admin.kamar.*` termasuk otorisasi, statistik ringkasan status kamar, filter, upload dan penggantian foto kamar, validasi input, update status cepat via `PATCH`, soft delete kamar kosong beserta pembersihan fotonya, dan penolakan hapus jika kamar sudah memiliki riwayat reservasi atau penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-50: Namespace, impor, seeding fasilitas, dan `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\Fasilitas;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\Penyewa;
use Database\Seeders\FasilitasSeeder;
use Database\Seeders\KamarSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class AdminKamarCrudTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $penyewaUser;

    protected function setUp(): void
    {
        parent::setUp();

        // Seed data master
        $this->seed(FasilitasSeeder::class);

        // Create Admin
        $this->admin = User::create([
            'nama' => 'Admin Test',
            'email' => 'admin.test@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '62895330031122',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        // Create Tenant User
        $this->penyewaUser = User::create([
            'nama' => 'Penyewa Test',
            'email' => 'penyewa.test@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '628123456789',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Mengimpor lima model, dua seeder (`FasilitasSeeder` dan `KamarSeeder`, meski hanya `FasilitasSeeder` yang dipanggil), `RefreshDatabase`, `UploadedFile`, dan `Storage`, lalu men-seed master fasilitas dan membuat akun admin serta penyewa di `setUp()`.
- Fungsi: Setiap method test mulai dengan tabel `fasilitas` yang sudah terisi data master dan tabel `kamar` yang kosong.
- Kegunaan: Memastikan test penambahan kamar bisa langsung mengambil ID fasilitas nyata tanpa membuat dummy fasilitas manual.
- Manfaat & Dampak: Tidak men-seed `KamarSeeder` menjaga hitungan statistik kamar di `test_admin_can_view_room_status_statistics_and_filtering` tetap deterministik.

#### Baris 52-85: Proteksi guest/penyewa dan daftar kamar
```php
    /**
     * Test guest cannot access room management routes.
     */
    public function test_guest_is_redirected_from_room_management(): void
    {
        $this->get(route('admin.kamar.index'))->assertRedirect(route('admin.login'));
        $this->get(route('admin.kamar.create'))->assertRedirect(route('admin.login'));
    }

    public function test_tenant_cannot_access_room_management(): void
    {
        $this->actingAs($this->penyewaUser);
        $this->get(route('admin.kamar.index'))->assertStatus(403); // aborted because role is not admin
    }

    /**
     * Test admin can access index page.
     */
    public function test_admin_can_access_room_list(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'A101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 900000,
            'status' => 'tersedia',
        ]);

        $response = $this->actingAs($this->admin)->get(route('admin.kamar.index'));
        $response->assertStatus(200);
        $response->assertSee('A101');
        $response->assertSee('Lantai 1');
    }
```
- Arti: Memverifikasi guest diarahkan ke `admin.login` dari route index dan create, penyewa mendapat 403 di index, dan admin bisa melihat kamar `A101` beserta label `Lantai 1`.
- Fungsi: Menjalankan tiga request GET terpisah untuk mengecek autentikasi, otorisasi, dan tampilan daftar dasar.
- Kegunaan: Melindungi halaman manajemen kamar sekaligus mengecek smoke test daftar unit.
- Manfaat & Dampak: Pemisahan menjadi tiga method kecil membuat sumber kegagalan langsung terlihat (middleware vs query/view).

#### Baris 87-136: Statistik status kamar dan filter `status`
```php
    /**
     * Test admin can view room status condition summary statistics and filter by status.
     */
    public function test_admin_can_view_room_status_statistics_and_filtering(): void
    {
        Kamar::create([
            'nomor_kamar' => 'STAT-101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        Kamar::create([
            'nomor_kamar' => 'STAT-102',
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 16,
            'harga_bulan' => 1500000,
            'status' => 'terisi',
        ]);

        Kamar::create([
            'nomor_kamar' => 'STAT-103',
            'lantai' => 2,
            'tipe' => 'vip',
            'luas_m2' => 20,
            'harga_bulan' => 2000000,
            'status' => 'maintenance',
        ]);

        $response = $this->actingAs($this->admin)->get(route('admin.kamar.index'));
        $response->assertStatus(200);
        $response->assertViewHas('stats', function ($stats) {
            return $stats['total'] === 3 &&
                   $stats['tersedia'] === 1 &&
                   $stats['terisi'] === 1 &&
                   $stats['maintenance'] === 1;
        });
        $response->assertSee('Siap Disewakan');
        $response->assertSee('Aktif Dihuni');
        $response->assertSee('Perbaikan/Renovasi');

        // Test filtering status tersedia
        $responseFiltered = $this->actingAs($this->admin)->get(route('admin.kamar.index', ['status' => 'tersedia']));
        $responseFiltered->assertStatus(200);
        $responseFiltered->assertSee('STAT-101');
        $responseFiltered->assertDontSee('STAT-103');
    }
```
- Arti: Membuat tiga kamar dengan status `tersedia`, `terisi`, dan `maintenance`, mengecek variabel view `stats` bernilai `{total: 3, tersedia: 1, terisi: 1, maintenance: 1}` plus tiga label kartu, lalu mengetes query filter `?status=tersedia`.
- Fungsi: `assertViewHas('stats', closure)` memeriksa langsung array data yang dikirim controller ke Blade sebelum dirender, jauh lebih akurat daripada sekadar mencocokkan angka di HTML.
- Kegunaan: Memastikan kartu ringkasan kondisi kamar dan dropdown filter status bekerja tepat.
- Manfaat & Dampak: Pemakaian operator identik (`===`) juga ikut memastikan nilai hitungan bertipe integer.

#### Baris 138-185: Form tambah kamar dan store kamar beserta fasilitas & foto
```php
    /**
     * Test admin can access create page.
     */
    public function test_admin_can_access_create_form(): void
    {
        $response = $this->actingAs($this->admin)->get(route('admin.kamar.create'));
        $response->assertStatus(200);
        $response->assertSee('Form Tambah Kamar');
    }

    /**
     * Test admin can store a new room.
     */
    public function test_admin_can_store_room_with_facilities_and_image(): void
    {
        Storage::fake('public');
        $file = UploadedFile::fake()->create('room1.jpg', 100, 'image/jpeg');
        $fasilitasIds = Fasilitas::limit(2)->pluck('id')->toArray();

        $payload = [
            'nomor_kamar' => 'B201',
            'lantai' => 2,
            'tipe' => 'vip',
            'luas_m2' => 24.5,
            'harga_bulan' => 2500000,
            'deskripsi' => 'VIP room description.',
            'foto' => $file,
            'status' => 'tersedia',
            'fasilitas' => $fasilitasIds,
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.kamar.store'), $payload);

        $response->assertRedirect(route('admin.kamar.index'));
        $response->assertSessionHas('success', 'Kamar berhasil ditambahkan.');

        $kamar = Kamar::where('nomor_kamar', 'B201')->first();
        $this->assertNotNull($kamar);
        $this->assertEquals(2, $kamar->lantai);
        $this->assertEquals('vip', $kamar->tipe);
        $this->assertEquals(24.5, $kamar->luas_m2);
        $this->assertEquals(2500000, $kamar->harga_bulan);
        $this->assertNotNull($kamar->foto);
        $this->assertCount(2, $kamar->fasilitas);

        Storage::disk('public')->assertExists($kamar->foto);
    }
```
- Arti: Mengecek form tambah kamar bisa diakses, lalu mengirim payload kamar VIP `B201` lengkap dengan dua ID fasilitas dan file gambar palsu, dan memverifikasi redirect, nilai kolom, relasi pivot (2 fasilitas), serta file tersimpan di storage virtual.
- Fungsi: `Fasilitas::limit(2)->pluck('id')->toArray()` mengambil dua fasilitas hasil seeding `setUp()`; controller menyimpan kamar, menyinkronkan tabel pivot, dan menulis file ke disk `public`.
- Kegunaan: Menguji fitur tambah unit kamar lengkap di panel admin.
- Manfaat & Dampak: Sekaligus menguji nilai desimal `luas_m2 => 24.5` agar tidak terpotong jadi integer.

#### Baris 187-225: Validasi store gagal dan halaman detail kamar
```php
    /**
     * Test store validation rules.
     */
    public function test_store_validation_errors(): void
    {
        $payload = [
            'nomor_kamar' => '', // required
            'lantai' => 0, // min 1
            'tipe' => 'invalid_tipe', // in:standar,deluxe,vip
            'luas_m2' => -5, // min 0
            'harga_bulan' => -100, // min 0
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.kamar.store'), $payload);

        $response->assertSessionHasErrors(['nomor_kamar', 'lantai', 'tipe', 'luas_m2', 'harga_bulan']);
    }

    /**
     * Test admin can access room details.
     */
    public function test_admin_can_view_room_details(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'C301',
            'lantai' => 3,
            'tipe' => 'deluxe',
            'luas_m2' => 18,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
        ]);

        $response = $this->actingAs($this->admin)->get(route('admin.kamar.show', $kamar->id));
        $response->assertStatus(200);
        $response->assertSee('C301');
        $response->assertSee('Lantai 3');
        $response->assertSee('deluxe');
    }
```
- Arti: Method pertama mengirim lima nilai invalid sekaligus (kosong, lantai 0, tipe asal, luas negatif, harga negatif) dan memastikan semua lima field muncul di session error; method kedua membuka halaman detail kamar `C301`.
- Fungsi: Menguji FormRequest/validasi controller untuk `store` dan tampilan view `show`.
- Kegunaan: Mencegah data kamar korup seperti harga negatif masuk ke database, serta memastikan detail kamar bisa dibaca admin.
- Manfaat & Dampak: Kalau aturan `min:0` pada `harga_bulan` terhapus, test ini langsung menangkap sebelum tagihan bernilai minus sempat tercipta.

#### Baris 227-295: Update detail + ganti foto dan update status cepat
```php
    /**
     * Test admin can edit and update room.
     */
    public function test_admin_can_update_room_details_and_image(): void
    {
        Storage::fake('public');
        $oldFile = UploadedFile::fake()->create('old.jpg', 100, 'image/jpeg');
        $oldPath = $oldFile->store('kamar', 'public');

        $kamar = Kamar::create([
            'nomor_kamar' => 'D401',
            'lantai' => 4,
            'tipe' => 'vip',
            'luas_m2' => 30,
            'harga_bulan' => 3000000,
            'foto' => $oldPath,
            'status' => 'tersedia',
        ]);

        $newFile = UploadedFile::fake()->create('new.jpg', 100, 'image/jpeg');
        $payload = [
            'nomor_kamar' => 'D401-edit',
            'lantai' => 4,
            'tipe' => 'vip',
            'luas_m2' => 32,
            'harga_bulan' => 3100000,
            'foto' => $newFile,
            'status' => 'maintenance',
        ];

        $response = $this->actingAs($this->admin)
            ->put(route('admin.kamar.update', $kamar->id), $payload);

        $response->assertRedirect(route('admin.kamar.index'));
        $response->assertSessionHas('success', 'Kamar berhasil diperbarui.');

        $kamar->refresh();
        $this->assertEquals('D401-edit', $kamar->nomor_kamar);
        $this->assertEquals(32, $kamar->luas_m2);
        $this->assertEquals(3100000, $kamar->harga_bulan);
        $this->assertEquals('maintenance', $kamar->status);

        Storage::disk('public')->assertMissing($oldPath);
        Storage::disk('public')->assertExists($kamar->foto);
    }

    /**
     * Test fast status update.
     */
    public function test_admin_can_update_room_status_only(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'E101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 800000,
            'status' => 'tersedia',
        ]);

        $response = $this->actingAs($this->admin)
            ->patch(route('admin.kamar.updateStatus', $kamar->id), [
                'status' => 'maintenance',
            ]);

        $response->assertRedirect(route('admin.kamar.index'));
        $response->assertSessionHas('success', 'Status kamar berhasil diperbarui.');
        $this->assertEquals('maintenance', $kamar->fresh()->status);
    }
```
- Arti: Pertama memperbarui kamar `D401` termasuk mengganti `old.jpg` dengan `new.jpg` dan mengecek foto lama terhapus (`assertMissing`) sedangkan foto baru ada (`assertExists`). Kedua mengirim `PATCH` ke `admin.kamar.updateStatus` untuk mengubah status `E101` menjadi `maintenance`.
- Fungsi: Menguji pembersihan file lama pada `update()` dan jalur quick-action ubah status tanpa harus mengirim seluruh field form.
- Kegunaan: Memastikan admin bisa mengedit kamar sekaligus menjaga storage tidak dipenuhi file yatim, serta mengganti status kamar dengan cepat.
- Manfaat & Dampak: Pengecekan `assertMissing($oldPath)` memastikan controller benar-benar memanggil `Storage::disk('public')->delete(...)`.

#### Baris 297-321: Soft delete kamar kosong dan hapus fotonya
```php
    public function test_admin_can_delete_empty_room(): void
    {
        Storage::fake('public');
        $file = UploadedFile::fake()->create('delete.jpg', 100, 'image/jpeg');
        $path = $file->store('kamar', 'public');

        $kamar = Kamar::create([
            'nomor_kamar' => 'F101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 800000,
            'foto' => $path,
            'status' => 'tersedia',
        ]);

        $response = $this->actingAs($this->admin)
            ->delete(route('admin.kamar.destroy', $kamar->id));

        $response->assertRedirect(route('admin.kamar.index'));
        $response->assertSessionHas('success', 'Kamar berhasil dihapus.');

        $this->assertSoftDeleted('kamar', ['id' => $kamar->id]);
        Storage::disk('public')->assertMissing($path);
    }
```
- Arti: Membuat kamar `F101` dengan foto di disk virtual, menghapusnya via `DELETE`, lalu memastikan baris masuk status soft delete (`deleted_at` terisi) dan file fotonya ikut terhapus dari storage.
- Fungsi: `assertSoftDeleted()` memverifikasi kolom `deleted_at` tidak null, sedangkan `assertMissing()` memverifikasi file gambar dihapus.
- Kegunaan: Menguji penghapusan kamar yang tidak punya riwayat transaksi.
- Manfaat & Dampak: Baris kamar tetap aman di DB sebagai jejak audit, namun perhatikan bahwa file fotonya sudah dihapus permanen (kalau kamar suatu saat di-restore, fotonya akan hilang).

#### Baris 323-386: Penolakan hapus kamar yang punya riwayat reservasi atau penyewa
```php
    /**
     * Test admin cannot delete room with reservation or tenant records.
     */
    public function test_admin_cannot_delete_room_with_history(): void
    {
        $kamar1 = Kamar::create([
            'nomor_kamar' => 'G101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 800000,
            'status' => 'tersedia',
        ]);

        $kamar2 = Kamar::create([
            'nomor_kamar' => 'G102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 800000,
            'status' => 'tersedia',
        ]);

        // Case A: Room has reservation
        Reservasi::create([
            'user_id' => $this->penyewaUser->id,
            'kamar_id' => $kamar1->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 800000,
            'status' => 'pending',
            'order_id' => 'RSV-TEST-DEL-1',
        ]);

        // Case B: Room has tenant record
        Penyewa::create([
            'user_id' => $this->penyewaUser->id,
            'kamar_id' => $kamar2->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => date('Y-m-d'),
            'nama_wali' => 'Wali',
            'no_wali' => '081234567890',
            'deposit' => 200000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
        ]);

        // Try deleting G101
        $response1 = $this->actingAs($this->admin)
            ->delete(route('admin.kamar.destroy', $kamar1->id));
        $response1->assertRedirect();
        $response1->assertSessionHas('error', 'Kamar tidak dapat dihapus karena memiliki riwayat reservasi atau data penyewa.');
        $this->assertDatabaseHas('kamar', ['id' => $kamar1->id]);

        // Try deleting G102
        $response2 = $this->actingAs($this->admin)
            ->delete(route('admin.kamar.destroy', $kamar2->id));
        $response2->assertRedirect();
        $response2->assertSessionHas('error', 'Kamar tidak dapat dihapus karena memiliki riwayat reservasi atau data penyewa.');
        $this->assertDatabaseHas('kamar', ['id' => $kamar2->id]);
    }
}
```
- Arti: Membuat dua kamar: `G101` diberi satu `Reservasi` pending, `G102` diberi satu `Penyewa` aktif. Saat keduanya dicoba dihapus, controller harus redirect balik dengan pesan error di session dan membiarkan kedua record tetap ada di tabel `kamar`.
- Fungsi: Menguji guard kondisi relasi di `AdminKamarController::destroy()` terhadap kedua tabel turunan (`reservasi` dan `penyewa`).
- Kegunaan: Melindungi integritas riwayat hunian dan reservasi agar referensi kamar tidak terputus.
- Manfaat & Dampak: Catatan kecil, karena `Kamar` memakai `SoftDeletes`, `assertNotSoftDeleted` sebenarnya lebih ketat daripada `assertDatabaseHas` (sebab `assertDatabaseHas` masih mengembalikan true meski `deleted_at` sudah terisi).

**Catatan Baris Kritis**
- Baris 319-320: Menghapus kamar kosong melakukan soft delete di DB sekaligus hard delete file foto di storage; jika nanti ada fitur restore kamar, foto akan broken kecuali perilaku ini disesuaikan.
- Baris 377 & 384: Memakai `assertDatabaseHas` pada model yang memakai `SoftDeletes`; baris `kamar` tetap lolos meski `deleted_at` terisi, jadi sebaiknya diwaspadai bila guard controller pernah terhapus namun pesan error masih dikirim.

---

## `tests/Feature/AdminLaporanTest.php` (352 baris)

**Konteks File**
File ini menguji fitur laporan keuangan dan penagihan di `admin.laporan.*`. Skenario meliputi akses halaman laporan, proteksi role 403, filter status (`lunas`, `pending`, `terlambat`, `kadaluarsa`) dan filter bulan, ekspor PDF, ekspor CSV termasuk pengecekan BOM UTF-8 agar rapi saat dibuka di Excel, serta perhitungan `totalMasuk` untuk reservasi DP, reservasi lunas penuh, dan reservasi full payment yang sudah dikonfirmasi agar tidak terjadi penghitungan ganda.

### Bedah Per Baris / Blok Kode

#### Baris 1-63: Namespace, impor, dan `setUp` aktor + kamar + penyewa
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminLaporanTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;
    private Kamar $kamar;
    private Penyewa $penyewa;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.laporan@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->user = User::create([
            'nama' => 'Penyewa Dummy',
            'email' => 'penyewa.laporan@dummy.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $this->kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        $this->penyewa = Penyewa::create([
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'aktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Dummy',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);
```
- Arti: Menyiapkan kelas test laporan dengan `RefreshDatabase` dan membuat satu admin, satu user penyewa, kamar 102, dan satu record penyewa aktif.
- Fungsi: Membangun relasi dasar yang diperlukan sebelum tiga tagihan fixture dimasukkan di bagian bawah `setUp()`.
- Kegunaan: Memberi subjek yang sama untuk seluruh test filter, ekspor, dan perhitungan kas masuk.
- Manfaat & Dampak: Semua method test langsung punya satu penyewa aktif tanpa boilerplate berulang.

#### Baris 64-107: Tiga tagihan fixture di `setUp` (`lunas`, `pending`, `terlambat`)
```php
        // Create a lunas tagihan
        Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-LUNAS',
            'periode_bulan' => 5,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-05-01',
            'tanggal_jatuh_tempo' => '2026-05-10',
            'nominal_pokok' => 1000000,
            'nominal_denda' => 0,
            'nominal_total' => 1000000,
            'status' => 'lunas',
            'metode_pembayaran' => 'cash',
        ]);

        // Create a pending tagihan (not late, since we set its due date to tomorrow)
        Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-PENDING',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => date('Y-m-d'),
            'tanggal_jatuh_tempo' => date('Y-m-d', strtotime('+5 days')),
            'nominal_pokok' => 1000000,
            'nominal_denda' => 0,
            'nominal_total' => 1000000,
            'status' => 'pending',
        ]);

        // Create a late (terlambat) tagihan
        Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-LATE',
            'periode_bulan' => 4,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-04-01',
            'tanggal_jatuh_tempo' => '2026-04-10',
            'nominal_pokok' => 1000000,
            'nominal_denda' => 50000,
            'nominal_total' => 1050000,
            'status' => 'pending',
            'bulan_keterlambatan' => 1,
        ]);
    }
```
- Arti: Memasukkan `TGH-LUNAS` (Mei 2026, status `lunas`), `TGH-PENDING` (Juni 2026, status `pending`, jatuh tempo H+5), dan `TGH-LATE` (April 2026, status `pending`, denda Rp50.000, `bulan_keterlambatan => 1`).
- Fungsi: Mengisi tiga status penagihan utama pada tiga bulan berbeda (4, 5, 6) untuk menghindari bentrok constraint unik periode.
- Kegunaan: Menjadi dataset baku bagi test indeks, filter status, filter bulan, dan ekspor PDF/CSV.
- Manfaat & Dampak: `TGH-PENDING` memakai jatuh tempo `+5 days` (meski komentarnya menyebut "tomorrow") supaya tidak pernah terhitung terlambat saat test dijalankan di tanggal mana pun.

#### Baris 109-127: Akses laporan admin dan penolakan non-admin
```php
    public function test_admin_bisa_mengakses_halaman_laporan(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index'));

        $response->assertStatus(200);
        $response->assertSee('Laporan Penagihan Bulanan');
        $response->assertSee('TGH-LUNAS');
        $response->assertSee('TGH-PENDING');
        $response->assertSee('TGH-LATE');
    }

    public function test_non_admin_tidak_bisa_mengakses_halaman_laporan(): void
    {
        $response = $this->actingAs($this->user)
            ->get(route('admin.laporan.index'));

        $response->assertStatus(403);
    }
```
- Arti: Mengecek admin mendapat halaman 200 yang menampilkan judul dan ketiga tagihan fixture, sedangkan penyewa ditolak 403.
- Fungsi: Menguji tampilan default tanpa filter dan middleware role admin.
- Kegunaan: Menjamin seluruh data penagihan tampil pada laporan dan tetap rahasia dari penyewa.
- Manfaat & Dampak: Kalau suatu saat controller laporan memasang filter default bulan berjalan, `test_admin_bisa_mengakses_halaman_laporan` bakal langsung gagal karena April/Mei/Juni tidak lagi tampil bersama.

#### Baris 129-166: Test filter status (`lunas`, `pending`, `terlambat`) dan filter bulan
```php
    public function test_filter_laporan_berfungsi(): void
    {
        // Filter status lunas
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index', ['status' => 'lunas']));

        $response->assertStatus(200);
        $response->assertSee('TGH-LUNAS');
        $response->assertDontSee('TGH-PENDING');
        $response->assertDontSee('TGH-LATE');

        // Filter status pending (should only show non-late pending)
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index', ['status' => 'pending']));

        $response->assertStatus(200);
        $response->assertDontSee('TGH-LUNAS');
        $response->assertSee('TGH-PENDING');
        $response->assertDontSee('TGH-LATE');

        // Filter status terlambat (should only show late pending)
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index', ['status' => 'terlambat']));

        $response->assertStatus(200);
        $response->assertDontSee('TGH-LUNAS');
        $response->assertDontSee('TGH-PENDING');
        $response->assertSee('TGH-LATE');

        // Filter bulan 5
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index', ['bulan' => 5]));

        $response->assertStatus(200);
        $response->assertSee('TGH-LUNAS');
        $response->assertDontSee('TGH-PENDING');
        $response->assertDontSee('TGH-LATE');
    }
```
- Arti: Menembak empat request filter berurutan (`status=lunas`, `status=pending`, `status=terlambat`, `bulan=5`) dan memastikan hanya satu tagihan yang cocok tampil pada masing-masing hasil.
- Fungsi: Memverifikasi query builder memisahkan `pending` (belum telat) dari `terlambat` (meskipun di DB kolom `status` keduanya sama-sama `'pending'`).
- Kegunaan: Menguji dropdown filter di halaman laporan penagihan bulanan.
- Manfaat & Dampak: Pemisahan ini sering jadi sumber bug saat orang menulis `where('status', $request->status)` secara polos; test ini langsung mengunci perilaku pembedaan tersebut.

#### Baris 168-195: Test ekspor PDF dan CSV
```php
    public function test_ekspor_pdf_berfungsi(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.exportPdf', ['status' => 'lunas']));

        $response->assertStatus(200);
        
        // Assert Content-Type is application/pdf
        $response->assertHeader('Content-Type', 'application/pdf');
        
        // Assert filename in Content-Disposition header
        $response->assertHeader('Content-Disposition', 'attachment; filename=laporan-keuangan.pdf');
    }

    public function test_ekspor_csv_berfungsi(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.exportExcel', ['status' => 'pending']));

        $response->assertStatus(200);
        $response->assertHeader('Content-Type', 'text/csv; charset=utf-8');
        $response->assertHeader('Content-Disposition', 'attachment; filename=laporan-keuangan.csv');
        
        $content = $response->streamedContent();
        $this->assertStringContainsString('TGH-PENDING', $content);
        $this->assertStringNotContainsString('TGH-LUNAS', $content);
        $this->assertStringNotContainsString('TGH-LATE', $content);
    }
```
- Arti: Mengecek route `exportPdf` mengembalikan `application/pdf` dengan nama file `laporan-keuangan.pdf`, sedangkan route `exportExcel` mengembalikan `text/csv; charset=utf-8` dengan isi hanya `TGH-PENDING` saat difilter `status=pending`.
- Fungsi: Memakai `streamedContent()` untuk membaca output dari `StreamedResponse` Laravel pada ekspor CSV.
- Kegunaan: Menguji fitur unduh laporan keuangan bagi admin dan pemilik kost.
- Manfaat & Dampak: Perhatikan bahwa nama route-nya `exportExcel`, tetapi format aslinya CSV. Jika ada yang mengubahnya ke `BinaryFileResponse` `.xlsx`, `streamedContent()` dan header MIME di sini bakal langsung merah.

#### Baris 197-249: Perhitungan `totalMasuk` untuk reservasi DP dan full payment
```php
    public function test_laporan_keuangan_menghitung_dp_dan_reservasi(): void
    {
        // Setup Reservasi dengan DP yang diselesaikan di bulan Juni 2026
        \App\Models\Reservasi::create([
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => '2026-06-01',
            'tanggal_selesai' => '2026-07-01',
            'durasi' => 1,
            'total_harga' => 1000000,
            'status' => 'dp',
            'metode_pembayaran' => 'midtrans',
            'is_dp' => true,
            'nominal_dp' => 300000,
            'nominal_sisa' => 700000,
            'order_id' => 'RSV-DP-TEST',
            'transaction_id' => 'TRX-DP-TEST',
            'tanggal_konfirmasi' => '2026-06-02 10:00:00',
        ]);

        // Setup Reservasi Full Payment yang berstatus lunas di bulan Juni 2026
        \App\Models\Reservasi::create([
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => '2026-06-05',
            'tanggal_selesai' => '2026-07-05',
            'durasi' => 1,
            'total_harga' => 1000000,
            'status' => 'lunas',
            'metode_pembayaran' => 'midtrans',
            'is_dp' => false,
            'nominal_dp' => 0,
            'nominal_sisa' => 0,
            'order_id' => 'RSV-FULL-TEST',
            'transaction_id' => 'TRX-FULL-TEST',
            'tanggal_konfirmasi' => '2026-06-05 11:00:00',
        ]);

        // Panggil laporan bulan Juni 2026
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index', ['bulan' => 6, 'tahun' => 2026]));

        $response->assertStatus(200);

        // Kas masuk terhitung dari:
        // - Tagihan lunas periode Juni 2026: 0
        // - Reservasi DP Juni 2026: 300.000
        // - Reservasi Full Juni 2026: 1.000.000
        // Total = 1.300.000
        $response->assertViewHas('totalMasuk', 1300000);
    }
```
- Arti: Menambahkan satu reservasi DP (`nominal_dp` Rp300.000) dan satu reservasi full lunas (`total_harga` Rp1.000.000) di Juni 2026, lalu meminta laporan Juni 2026 dan memastikan `totalMasuk` tepat `1300000`.
- Fungsi: `assertViewHas('totalMasuk', 1300000)` memeriksa nilai numerik mentah di view.
- Kegunaan: Memastikan kas masuk bulanan ikut mencatat uang masuk dari portal reservasi sebelum dikonversi ke tagihan penyewa.
- Manfaat & Dampak: Sekaligus membuktikan bahwa `TGH-PENDING` Juni 2026 dari `setUp()` tidak ikut dijumlahkan ke kas masuk.

#### Baris 251-274: Filter laporan status `kadaluarsa`
```php
    public function test_filter_laporan_status_kadaluarsa(): void
    {
        // Buat tagihan kadaluarsa
        Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-EXPIRED',
            'periode_bulan' => 3,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-03-01',
            'tanggal_jatuh_tempo' => '2026-03-10',
            'nominal_pokok' => 1000000,
            'nominal_denda' => 0,
            'nominal_total' => 1000000,
            'status' => 'kadaluarsa',
        ]);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index', ['status' => 'kadaluarsa']));

        $response->assertStatus(200);
        $response->assertSee('TGH-EXPIRED');
        $response->assertDontSee('TGH-LUNAS');
        $response->assertDontSee('TGH-PENDING');
    }
```
- Arti: Membuat tagihan Maret 2026 berstatus `kadaluarsa`, lalu memfilter laporan dengan `status=kadaluarsa` dan memastikan hanya `TGH-EXPIRED` yang muncul.
- Fungsi: Menguji cabang query status `kadaluarsa` yang sebelumnya belum tercakup di `test_filter_laporan_berfungsi`.
- Kegunaan: Membantu admin menelusuri invoice Midtrans yang hangus atau dibatalkan.
- Manfaat & Dampak: Menjaga agar tagihan kedaluwarsa tidak tercampur ke kategori `pending` atau `lunas`.

#### Baris 276-339: Pencegahan double-counting reservasi full payment yang dikonfirmasi
```php
    public function test_laporan_keuangan_menghitung_reservasi_full_payment_dikonfirmasi(): void
    {
        $newUser = User::create([
            'nama' => 'Penyewa Baru Laporan',
            'email' => 'penyewa.baru.laporan@dummy.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567899',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $newPenyewa = Penyewa::create([
            'user_id' => $newUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123459',
            'tanggal_masuk' => '2026-06-01',
            'status' => 'aktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Dummy',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        // Setup Reservasi Full Payment yang berstatus dikonfirmasi di bulan Juni 2026
        \App\Models\Reservasi::create([
            'user_id' => $newUser->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => '2026-06-05',
            'tanggal_selesai' => '2026-07-05',
            'durasi' => 1,
            'total_harga' => 1250000,
            'status' => 'dikonfirmasi',
            'metode_pembayaran' => 'midtrans',
            'is_dp' => false,
            'nominal_dp' => 0,
            'nominal_sisa' => 0,
            'order_id' => 'RSV-CONFIRMED-FULL',
            'transaction_id' => 'TRX-CONFIRMED-FULL',
            'tanggal_konfirmasi' => '2026-06-05 11:00:00',
        ]);

        // Since the reservation is confirmed, it should have a corresponding lunas tagihan (as created by the transition service)
        Tagihan::create([
            'penyewa_id' => $newPenyewa->id,
            'order_id' => 'TGH-RSV-CONFIRMED-FULL',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1250000,
            'nominal_total' => 1250000,
            'status' => 'lunas',
            'metode_pembayaran' => 'midtrans',
        ]);

        // Panggil laporan bulan Juni 2026
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index', ['bulan' => 6, 'tahun' => 2026]));

        $response->assertStatus(200);
        // Harus terhitung 1.250.000 karena sudah berstatus dikonfirmasi (melalui tagihan lunasnya)
        $response->assertViewHas('totalMasuk', 1250000);
    }
```
- Arti: Membuat pasangan `Reservasi` non-DP berstatus `dikonfirmasi` (Rp1.250.000) beserta `Tagihan` lunas padanannya (Rp1.250.000) di Juni 2026, lalu memastikan `totalMasuk` hanya `1250000`, bukan `2500000`.
- Fungsi: Memverifikasi aturan bisnis bahwa setelah reservasi penuh dikonfirmasi dan berubah jadi tagihan lunas, laporan menghitungnya dari tabel `tagihan`, tidak dari keduanya sekaligus.
- Kegunaan: Mencegah laporan keuangan membengkak dua kali lipat setiap kali admin mengonfirmasi reservasi bayar penuh.
- Manfaat & Dampak: Ini salah satu test finansial paling berharga di suite admin; tanpanya, bug double-counting mudah sekali lolos.

#### Baris 341-352: Pengecekan UTF-8 BOM pada file ekspor CSV
```php
    public function test_ekspor_csv_memiliki_bom_utf8(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.exportExcel'));

        $response->assertStatus(200);
        $content = $response->streamedContent();
        
        // Assert content starts with UTF-8 BOM
        $this->assertEquals(0, strpos($content, "\xEF\xBB\xBF"));
    }
}
```
- Arti: Mengunduh CSV laporan dan mengecek tiga byte pertama stream tepat berupa UTF-8 BOM (`\xEF\xBB\xBF`).
- Fungsi: `strpos($content, "\xEF\xBB\xBF") === 0` memastikan BOM berada tepat di offset nol.
- Kegunaan: Agar Microsoft Excel otomatis mengenali encoding UTF-8 saat membuka file CSV hasil ekspor.
- Manfaat & Dampak: Mencegah simbol mata uang atau karakter non-ASCII tampil berantakan di laptop admin. (Sedikit lebih aman memakai `assertSame` agar `false` tidak dianggap sama dengan `0` oleh `assertEquals` longgar, walau PHP 8+ sudah tidak menyamakan `false == 0` saat pakai strict.)

**Catatan Baris Kritis**
- Baris 248 & 338: Menjaga akurasi `totalMasuk` termasuk pencegahan double-counting antara reservasi `dikonfirmasi` dan `tagihan` lunas.
- Baris 350: `assertEquals(0, strpos(...))` di PHPUnit masih melakukan loose comparison; di PHP, `0 == false` bernilai `true` pada versi 7 dan `true` juga untuk `assertEquals(0, false)`! Memakai `assertSame(0, ...)` atau `str_starts_with` akan jauh lebih aman supaya jika BOM hilang (`strpos` return `false`), test tidak lolos semu.

---

## `tests/Feature/AdminNotificationGlobalTest.php` (308 baris)

**Konteks File**
File ini menguji fitur pusat notifikasi dan pengumuman global (`admin.notifikasi.*`) sekaligus efeknya di portal penyewa (`penyewa.dashboard` dan `penyewa.notifikasi.index`). Cakupannya meliputi akses dan 403, kirim broadcast ke web (`Pengumuman`), kirim broadcast via WhatsApp dan email (`LogNotifikasi`), hapus pengumuman, retry log notifikasi gagal (termasuk generate ulang pesan dinamis untuk `pembayaran_sukses`), dan tampilan aman untuk log lama dengan `pesan = null` maupun karakter kutip/newline.

### Bedah Per Baris / Blok Kode

#### Baris 1-68: Namespace, impor, dan `setUp` admin, penyewa, kamar
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Pengumuman;
use App\Models\LogNotifikasi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminNotificationGlobalTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $tenantUser;
    private Kamar $kamar;
    private Penyewa $penyewa;

    protected function setUp(): void
    {
        parent::setUp();

        // Create Admin User
        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.notif@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        // Create Tenant User
        $this->tenantUser = User::create([
            'nama' => 'Penyewa Aktif',
            'email' => 'penyewa.notif@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        // Create Kamar
        $this->kamar = Kamar::create([
            'nomor_kamar' => '104',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1200000,
            'status' => 'terisi'
        ]);

        // Create Penyewa record
        $this->penyewa = Penyewa::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'aktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Test',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);
    }
```
- Arti: Membuat satu admin, satu user penyewa, kamar 104 (`terisi`), dan record `Penyewa` aktif di `setUp()`.
- Fungsi: Menyiapkan target penerima broadcast dan pemilik log notifikasi yang konsisten di seluruh 10 method test.
- Kegunaan: Dipakai baik untuk request ke route admin maupun route portal penyewa.
- Manfaat & Dampak: Semua test lintas-portal (admin kirim -> penyewa baca) berjalan dengan relasi lengkap.

#### Baris 70-87: Akses halaman notifikasi admin dan penolakan 403
```php
    public function test_admin_bisa_mengakses_halaman_notifikasi(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi.index'));

        $response->assertStatus(200);
        $response->assertSee('Manajemen Notifikasi &amp; Pengumuman Global', false);
        $response->assertSee('Kirim Broadcast / Pengumuman');
        $response->assertSee('Log Riwayat Notifikasi');
    }

    public function test_non_admin_tidak_bisa_mengakses_halaman_notifikasi(): void
    {
        $response = $this->actingAs($this->tenantUser)
            ->get(route('admin.notifikasi.index'));

        $response->assertStatus(403);
    }
```
- Arti: Mengecek admin mendapat halaman 200 beserta tiga heading utama, sedangkan penyewa ditolak 403.
- Fungsi: Parameter kedua `false` pada `assertSee(..., false)` menonaktifkan HTML-escaping dari Laravel karena string target sudah mengandung entity `&amp;`.
- Kegunaan: Memastikan panel broadcast hanya dapat dibuka admin dan tidak error render.
- Manfaat & Dampak: Kalau `false` dihilangkan, Laravel akan meng-escape `&amp;` menjadi `&amp;amp;` dan assertion jadi gagal padahal HTML benar.

#### Baris 89-138: Broadcast pengumuman web dan broadcast WA + email
```php
    public function test_admin_bisa_mengirim_broadcast_posting_web(): void
    {
        $response = $this->actingAs($this->admin)
            ->post(route('admin.notifikasi.broadcast'), [
                'target' => 'all',
                'pesan' => 'Ini adalah pengumuman penting untuk semua penyewa kost.',
                'judul' => 'Pengumuman Kerja Bakti',
                'post_to_web' => '1',
            ]);

        $response->assertRedirect(route('admin.notifikasi.index'));
        $response->assertSessionHas('success');

        $this->assertDatabaseHas('pengumuman', [
            'judul' => 'Pengumuman Kerja Bakti',
            'isi' => 'Ini adalah pengumuman penting untuk semua penyewa kost.',
            'is_active' => true,
        ]);
    }

    public function test_admin_bisa_mengirim_broadcast_wa_dan_email(): void
    {
        $response = $this->actingAs($this->admin)
            ->post(route('admin.notifikasi.broadcast'), [
                'target' => (string) $this->penyewa->id,
                'pesan' => 'Ini adalah pesan kustom via WhatsApp dan Email.',
                'send_wa' => '1',
                'send_email' => '1',
            ]);

        $response->assertRedirect(route('admin.notifikasi.index'));
        $response->assertSessionHas('success');

        // Check if logs are successfully created
        $this->assertDatabaseHas('log_notifikasi', [
            'penyewa_id' => $this->penyewa->id,
            'channel' => 'whatsapp',
            'event' => 'broadcast_admin',
            'status' => 'sukses',
            'pesan' => 'Ini adalah pesan kustom via WhatsApp dan Email.',
        ]);

        $this->assertDatabaseHas('log_notifikasi', [
            'penyewa_id' => $this->penyewa->id,
            'channel' => 'email',
            'event' => 'broadcast_admin',
            'status' => 'sukses',
            'pesan' => 'Ini adalah pesan kustom via WhatsApp dan Email.',
        ]);
    }
```
- Arti: Method pertama mengirim broadcast dengan `post_to_web => '1'` dan memastikan baris baru masuk ke tabel `pengumuman`. Method kedua mengirim ke satu penyewa spesifik dengan `send_wa => '1'` dan `send_email => '1'`, lalu mengecek dua log sukses (`whatsapp` dan `email`) tercatat di `log_notifikasi`.
- Fungsi: Menguji dua mode pengiriman berbeda dari satu endpoint `admin.notifikasi.broadcast`. Nilai `(string) $this->penyewa->id` dikirim sebagai string agar sesuai perilaku form HTML dan validasi `target` (`all` atau ID numerik).
- Kegunaan: Fitur kirim pengumuman massal maupun pesan pribadi ke penghuni.
- Manfaat & Dampak: Perhatikan tidak ada `Http::fake()` atau `Mail::fake()`; artinya service notifikasi di lingkungan testing sudah mengembalikan sukses secara simulasi/log atau memakai konfigurasi `phpunit.xml` (`MAIL_MAILER=array`/`log`).

#### Baris 140-184: Hapus pengumuman dan tampilan di portal penyewa
```php
    public function test_admin_bisa_menghapus_pengumuman(): void
    {
        $pengumuman = Pengumuman::create([
            'judul' => 'Pengumuman Untuk Dihapus',
            'isi' => 'Konten pengumuman',
            'is_active' => true,
        ]);

        $response = $this->actingAs($this->admin)
            ->delete(route('admin.notifikasi.destroyPengumuman', $pengumuman->id));

        $response->assertRedirect(route('admin.notifikasi.index'));
        $response->assertSessionHas('success');

        $this->assertDatabaseMissing('pengumuman', [
            'id' => $pengumuman->id,
        ]);
    }

    public function test_penyewa_bisa_melihat_pengumuman_di_dashboard(): void
    {
        // Create an announcement
        Pengumuman::create([
            'judul' => 'Pengumuman Kerja Bakti',
            'isi' => 'Pengumuman kerja bakti hari Minggu jam 8 pagi.',
            'is_active' => true,
        ]);

        $response = $this->actingAs($this->tenantUser)
            ->get(route('penyewa.dashboard'));

        $response->assertStatus(200);
        $response->assertSee('Pengumuman Kerja Bakti');
        $response->assertSee('Pengumuman kerja bakti hari Minggu jam 8 pagi.');
    }

    public function test_penyewa_bisa_mengakses_halaman_notifikasi_saya(): void
    {
        $response = $this->actingAs($this->tenantUser)
            ->get(route('penyewa.notifikasi.index'));

        $response->assertStatus(200);
        $response->assertSee('Notifikasi Saya');
        $response->assertSee('Riwayat Notifikasi Saya');
    }
```
- Arti: Pertama admin menghapus `Pengumuman` dan record hilang dari tabel. Kedua penyewa membuka `penyewa.dashboard` dan melihat pengumuman aktif. Ketiga penyewa membuka `penyewa.notifikasi.index` dan mendapat halaman 200.
- Fungsi: Menutup loop pengujian dari pembuatan/penghapusan pengumuman di admin hingga pembacaan di sisi penyewa.
- Kegunaan: Memastikan pengumuman yang dibuat admin benar-benar muncul di dashboard penghuni dan bisa ditarik kembali.
- Manfaat & Dampak: Sekaligus menguji route `penyewa.notifikasi.index` dalam kondisi kosong agar tidak error saat tidak ada log.

#### Baris 186-256: Retry notifikasi gagal (broadcast dan pembayaran sukses dinamis)
```php
    public function test_admin_bisa_mengirim_ulang_notifikasi_yang_gagal(): void
    {
        $log = LogNotifikasi::create([
            'penyewa_id' => $this->penyewa->id,
            'tagihan_id' => null,
            'channel' => 'whatsapp',
            'event' => 'broadcast_admin',
            'status' => 'gagal',
            'pesan' => 'Pesan gagal dikirim sebelumnya.',
            'error_msg' => 'Fonnte error',
        ]);

        $response = $this->actingAs($this->admin)
            ->post(route('admin.notifikasi.retry', $log->id));

        $response->assertRedirect(route('admin.notifikasi.index'));
        $response->assertSessionHas('success');

        $log->refresh();
        $this->assertEquals('sukses', $log->status);
        $this->assertNull($log->error_msg);
    }

    public function test_admin_bisa_mengirim_ulang_pembayaran_sukses(): void
    {
        // 1. Create a Tagihan
        $tagihan = \App\Models\Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-TEST-RETRY',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => date('Y-m-d'),
            'tanggal_jatuh_tempo' => date('Y-m-d'),
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'lunas',
        ]);

        // 2. Create a Pembayaran
        $pembayaran = \App\Models\Pembayaran::create([
            'tagihan_id' => $tagihan->id,
            'transaction_id' => 'TX-TEST-RETRY',
            'nominal' => 1000000,
            'payment_type' => 'cash',
            'tanggal_bayar' => now(),
            'status_midtrans' => 'settlement',
        ]);

        // 3. Create a failed log
        $log = LogNotifikasi::create([
            'penyewa_id' => $this->penyewa->id,
            'tagihan_id' => $tagihan->id,
            'channel' => 'whatsapp',
            'event' => 'pembayaran_sukses',
            'status' => 'gagal',
            'pesan' => null, // empty, will be generated dynamically
            'error_msg' => 'Fonnte error',
        ]);

        $response = $this->actingAs($this->admin)
            ->post(route('admin.notifikasi.retry', $log->id));

        $response->assertRedirect(route('admin.notifikasi.index'));
        $response->assertSessionHas('success');

        $log->refresh();
        $this->assertEquals('sukses', $log->status);
        $this->assertNull($log->error_msg);
        $this->assertNotNull($log->pesan);
        $this->assertStringContainsString('pembayaran sewa Anda untuk periode *6/2026* telah diterima', $log->pesan);
    }
```
- Arti: Test pertama me-retry log WA `broadcast_admin` yang gagal dan memastikan status berubah ke `sukses` dengan `error_msg` null. Test kedua me-retry log `pembayaran_sukses` yang `pesan`-nya `null`, lalu memastikan selain berubah sukses, teks pesan juga dibuat ulang secara dinamis berisi periode `*6/2026*`.
- Fungsi: Menguji endpoint `POST admin.notifikasi.retry` untuk dua jenis event berbeda (pesan tersimpan vs pesan dibangun dari relasi `Tagihan` dan `Pembayaran`).
- Kegunaan: Memberi tombol kirim ulang saat gateway WhatsApp Fonnte sempat gangguan.
- Manfaat & Dampak: Membersihkan `error_msg` jadi `null` saat retry sukses penting supaya admin tidak terus melihat pesan error lama di tabel log.

#### Baris 258-308: Fallback pesan `null` dan keamanan karakter khusus di halaman penyewa
```php
    public function test_penyewa_bisa_melihat_pesan_notifikasi_otomatis_dan_dinamis_aman_dari_error(): void
    {
        // 1. Create a Tagihan
        $tagihan = \App\Models\Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-TEST-DYNAMIC',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => date('Y-m-d'),
            'tanggal_jatuh_tempo' => date('Y-m-d'),
            'nominal_pokok' => 1200000,
            'nominal_total' => 1200000,
            'status' => 'pending',
        ]);

        // 2. Log with null pesan (legacy/existing log)
        LogNotifikasi::create([
            'penyewa_id' => $this->penyewa->id,
            'tagihan_id' => $tagihan->id,
            'channel' => 'whatsapp',
            'event' => 'tagihan_baru',
            'status' => 'sukses',
            'pesan' => null, // null, will trigger fallback on index
        ]);

        // 3. Log with special quotes and newlines
        LogNotifikasi::create([
            'penyewa_id' => $this->penyewa->id,
            'tagihan_id' => null,
            'channel' => 'email',
            'event' => 'broadcast_admin',
            'status' => 'sukses',
            'pesan' => "Halo \"Penyewa\"!\nAda pengumuman 'penting' dari pengelola.",
        ]);

        $response = $this->actingAs($this->tenantUser)
            ->get(route('penyewa.notifikasi.index'));

        $response->assertStatus(200);
        
        // Fallback checks
        $response->assertSee('Tagihan sewa Anda untuk periode bulan *6/2026* telah diterbitkan');
        
        // Special character rendering checks
        $response->assertSee('Halo');
        $response->assertSee('Penyewa');
        $response->assertSee('penting');
    }
}
```
- Arti: Membuat dua log: satu log lama `tagihan_baru` dengan `pesan => null` dan satu log `broadcast_admin` berisi tanda kutip ganda, kutip tunggal, dan newline. Lalu membuka `penyewa.notifikasi.index` dan memastikan teks fallback muncul serta halaman tidak crash (200).
- Fungsi: Menguji kompatibilitas mundur (backward compatibility) terhadap data log lama sebelum kolom `pesan` selalu diisi, sekaligus mengecek rendering string bermuatan tanda kutip di dalam Blade/JS (misalnya saat disisipkan ke `onclick` atau atribut Alpine).
- Kegunaan: Mencegah halaman riwayat notifikasi penyewa error 500 atau rusak sintaks JavaScript akibat tanda kutip.
- Manfaat & Dampak: Catatan kecil, assertion baris 302-304 hanya mengecek kata `Halo`, `Penyewa`, dan `penting` terpisah (tidak mengecek apakah kutipnya di-escape dengan aman); namun untuk error 500 PHP sudah tertangkap oleh `assertStatus(200)`.

**Catatan Baris Kritis**
- Baris 109-138 & 186-256: Tidak ada pemanggilan `Http::fake()` atau `Mail::fake()`. Pastikan `FonnteService` di kode aplikasi benar-benar menahan request keluar saat `APP_ENV=testing` agar test tidak pernah mengirim WhatsApp asli ke nomor `081234567892`.

---

## `tests/Feature/AdminNotificationKhususTest.php` (236 baris)

**Konteks File**
File ini menguji halaman audit/monitor aktivitas sistem di `admin.notifikasi-khusus.*` sekaligus accessor dan helper payload pada model `NotifikasiKhusus`. Pengujian mencakup akses admin, penolakan penyewa 403, tiga jenis filter (sumber, kata kunci pencarian, dan rentang tanggal), penghapusan satu log, pembersihan seluruh log, serta format output model untuk pemicu user vs sistem/webhook.

### Bedah Per Baris / Blok Kode

#### Baris 1-40: Namespace, impor, dan `setUp` admin serta penyewa
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\NotifikasiKhusus;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminNotificationKhususTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $tenantUser;

    protected function setUp(): void
    {
        parent::setUp();

        // Create Admin User
        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.notif@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        // Create Tenant User
        $this->tenantUser = User::create([
            'nama' => 'Penyewa Aktif',
            'email' => 'penyewa.notif@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan membuat dua user (`$this->admin` dan `$this->tenantUser`) sebelum setiap skenario.
- Fungsi: Memberi aktor pembuat log aktivitas dan aktor uji akses halaman.
- Kegunaan: Dipakai sebagai `user_id` pada record `NotifikasiKhusus` serta untuk `actingAs()`.
- Manfaat & Dampak: Fixture cukup ringan karena tabel `notifikasi_khusus` tidak mensyaratkan relasi kamar atau penyewa.

#### Baris 42-62: Akses halaman monitor aktivitas dan penolakan non-admin
```php
    public function test_admin_bisa_mengakses_halaman_notifikasi_khusus(): void
    {
        // Seed a dummy notification
        NotifikasiKhusus::log('reservasi', 'reservasi_baru', 'Reservasi baru dibuat oleh Test User', ['id' => 1], $this->tenantUser->id);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi-khusus.index'));

        $response->assertStatus(200);
        $response->assertSee('Pusat Pemantauan &amp; Notifikasi Khusus', false);
        $response->assertSee('🚨 MONITOR AKTIVITAS SISTEM');
        $response->assertSee('Reservasi baru dibuat oleh Test User');
    }

    public function test_non_admin_tidak_bisa_mengakses_halaman_notifikasi_khusus(): void
    {
        $response = $this->actingAs($this->tenantUser)
            ->get(route('admin.notifikasi-khusus.index'));

        $response->assertStatus(403);
    }
```
- Arti: Membuat satu log memakai helper statis `NotifikasiKhusus::log(...)`, mengecek halaman index merender judul, badge `🚨 MONITOR AKTIVITAS SISTEM`, dan deskripsi log; lalu memastikan penyewa ditolak 403.
- Fungsi: Sekaligus menguji method statis pencatatan log dan middleware otorisasi admin.
- Kegunaan: Menjaga log audit sistem hanya bisa dilihat admin.
- Manfaat & Dampak: Sama seperti `AdminNotificationGlobalTest`, parameter `false` dipakai karena `&amp;` sudah berbentuk HTML entity.

#### Baris 64-121: Filter berdasarkan `sumber` dan kata kunci `search`
```php
    public function test_admin_bisa_memfilter_notifikasi_khusus_berdasarkan_sumber(): void
    {
        // Seed logs with different sources
        NotifikasiKhusus::create([
            'sumber' => 'reservasi',
            'tipe_aktivitas' => 'reservasi_baru',
            'deskripsi' => 'Reservasi Baru A',
            'user_id' => $this->tenantUser->id
        ]);

        NotifikasiKhusus::create([
            'sumber' => 'tagihan',
            'tipe_aktivitas' => 'tagihan_lunas',
            'deskripsi' => 'Tagihan Lunas B',
            'user_id' => $this->tenantUser->id
        ]);

        // Filter by source: reservasi
        $response = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi-khusus.index', ['sumber' => 'reservasi']));

        $response->assertStatus(200);
        $response->assertSee('Reservasi Baru A');
        $response->assertDontSee('Tagihan Lunas B');

        // Filter by source: tagihan
        $response = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi-khusus.index', ['sumber' => 'tagihan']));

        $response->assertStatus(200);
        $response->assertDontSee('Reservasi Baru A');
        $response->assertSee('Tagihan Lunas B');
    }

    public function test_admin_bisa_memfilter_notifikasi_khusus_berdasarkan_kata_kunci(): void
    {
        NotifikasiKhusus::create([
            'sumber' => 'admin',
            'tipe_aktivitas' => 'kamar_dibuat',
            'deskripsi' => 'Kamar 101 telah ditambahkan',
            'user_id' => $this->admin->id
        ]);

        NotifikasiKhusus::create([
            'sumber' => 'admin',
            'tipe_aktivitas' => 'kamar_dihapus',
            'deskripsi' => 'Kamar 999 telah dihapus',
            'user_id' => $this->admin->id
        ]);

        // Filter by keyword: ditambahkan
        $response = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi-khusus.index', ['search' => 'ditambahkan']));

        $response->assertStatus(200);
        $response->assertSee('Kamar 101 telah ditambahkan');
        $response->assertDontSee('Kamar 999 telah dihapus');
    }
```
- Arti: Test pertama memfilter log antara sumber `reservasi` dan `tagihan`; test kedua memfilter dengan `search=ditambahkan` dan memastikan hanya log kamar 101 yang muncul.
- Fungsi: Menguji klausa `where('sumber', ...)` dan `where('deskripsi', 'like', ...)` di controller notifikasi khusus.
- Kegunaan: Memudahkan admin melacak kejadian spesifik di antara banyak catatan aktivitas.
- Manfaat & Dampak: Pasangan `assertSee` dan `assertDontSee` memastikan filter benar-benar menyaring, bukan mengembalikan seluruh baris.

#### Baris 123-156: Filter rentang tanggal (`tanggal_mulai` dan `tanggal_selesai`)
```php
    public function test_admin_bisa_memfilter_notifikasi_khusus_berdasarkan_tanggal(): void
    {
        // Create logs on specific dates
        $log1 = new NotifikasiKhusus([
            'sumber' => 'admin',
            'tipe_aktivitas' => 'kamar_dibuat',
            'deskripsi' => 'Kamar 101 ditambahkan tanggal 10',
            'user_id' => $this->admin->id,
        ]);
        $log1->timestamps = false;
        $log1->created_at = '2026-06-10 10:00:00';
        $log1->save();

        $log2 = new NotifikasiKhusus([
            'sumber' => 'admin',
            'tipe_aktivitas' => 'kamar_dibuat',
            'deskripsi' => 'Kamar 102 ditambahkan tanggal 15',
            'user_id' => $this->admin->id,
        ]);
        $log2->timestamps = false;
        $log2->created_at = '2026-06-15 10:00:00';
        $log2->save();

        // Filter: 2026-06-12 to 2026-06-18
        $response = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi-khusus.index', [
                'tanggal_mulai' => '2026-06-12',
                'tanggal_selesai' => '2026-06-18'
            ]));

        $response->assertStatus(200);
        $response->assertDontSee('Kamar 101 ditambahkan tanggal 10');
        $response->assertSee('Kamar 102 ditambahkan tanggal 15');
    }
```
- Arti: Membuat dua log dengan `timestamps = false` agar `created_at` bisa di-set manual ke 10 Juni dan 15 Juni 2026, lalu memfilter rentang 12 sampai 18 Juni 2026.
- Fungsi: Mematikan auto-timestamp Eloquent mencegah Laravel menimpa `created_at` dengan waktu sekarang saat `save()`.
- Kegunaan: Menguji filter rentang tanggal di halaman monitor aktivitas.
- Manfaat & Dampak: Hasil test tidak dipengaruhi kapan perintah test dijalankan.

#### Baris 158-203: Hapus satu log dan bersihkan semua log
```php
    public function test_admin_bisa_menghapus_satu_log_notifikasi_khusus(): void
    {
        $log = NotifikasiKhusus::create([
            'sumber' => 'admin',
            'tipe_aktivitas' => 'kamar_dibuat',
            'deskripsi' => 'Kamar 101 ditambahkan',
            'user_id' => $this->admin->id
        ]);

        $response = $this->actingAs($this->admin)
            ->delete(route('admin.notifikasi-khusus.destroy', $log->id));

        $response->assertRedirect(route('admin.notifikasi-khusus.index'));
        $response->assertSessionHas('success');

        $this->assertDatabaseMissing('notifikasi_khusus', [
            'id' => $log->id
        ]);
    }

    public function test_admin_bisa_membersihkan_semua_log_notifikasi_khusus(): void
    {
        NotifikasiKhusus::create([
            'sumber' => 'admin',
            'tipe_aktivitas' => 'kamar_dibuat',
            'deskripsi' => 'Kamar 101 ditambahkan',
            'user_id' => $this->admin->id
        ]);

        NotifikasiKhusus::create([
            'sumber' => 'admin',
            'tipe_aktivitas' => 'kamar_dihapus',
            'deskripsi' => 'Kamar 102 dihapus',
            'user_id' => $this->admin->id
        ]);

        $this->assertDatabaseCount('notifikasi_khusus', 2);

        $response = $this->actingAs($this->admin)
            ->delete(route('admin.notifikasi-khusus.clear'));

        $response->assertRedirect(route('admin.notifikasi-khusus.index'));
        $response->assertSessionHas('success');

        $this->assertDatabaseCount('notifikasi_khusus', 0);
    }
```
- Arti: Pertama menghapus satu record log via `destroy` dan mengecek barisnya hilang; kedua membuat dua log, mengecek jumlahnya 2, memanggil `DELETE admin.notifikasi-khusus.clear`, lalu memastikan jumlahnya kembali 0.
- Fungsi: Menguji hard delete satuan dan pembersihan massal (`truncate`/`delete`) pada tabel `notifikasi_khusus`.
- Kegunaan: Memungkinkan admin merapikan atau mengosongkan log aktivitas lama.
- Manfaat & Dampak: `assertDatabaseCount` di awal dan akhir memastikan aksi `clear` benar-benar mengosongkan seluruh tabel.

#### Baris 205-236: Pengujian accessor dan `toDetailPayload` model `NotifikasiKhusus`
```php
    public function test_notifikasi_khusus_model_accessors_dan_detail_payload(): void
    {
        $logWithUser = NotifikasiKhusus::create([
            'sumber' => 'reservasi',
            'tipe_aktivitas' => 'pembayaran_diterima',
            'deskripsi' => 'Pembayaran DP telah berhasil',
            'data_detail' => ['amount' => 500000],
            'user_id' => $this->tenantUser->id
        ]);

        $this->assertEquals('PEMBAYARAN DITERIMA', $logWithUser->formatted_tipe_aktivitas);
        $this->assertEquals('Penyewa Aktif (Penyewa)', $logWithUser->pemicu_text);
        $this->assertStringContainsString('bg-emerald-100', $logWithUser->sumber_badge_class);

        $payload = $logWithUser->toDetailPayload();
        $this->assertArrayHasKey('id', $payload);
        $this->assertEquals('RESERVASI', $payload['sumber']);
        $this->assertEquals('PEMBAYARAN DITERIMA', $payload['tipe']);
        $this->assertEquals('Penyewa Aktif (Penyewa)', $payload['user']);
        $this->assertEquals(['amount' => 500000], $payload['detail']);

        $logSystem = NotifikasiKhusus::create([
            'sumber' => 'admin',
            'tipe_aktivitas' => 'system_cron',
            'deskripsi' => 'Cron job auto reminder',
            'user_id' => null
        ]);

        $this->assertEquals('System / Webhook Callback', $logSystem->pemicu_text);
    }
}
```
- Arti: Mengecek tiga accessor (`formatted_tipe_aktivitas`, `pemicu_text`, `sumber_badge_class`) dan struktur array hasil `toDetailPayload()` untuk log yang dipicu user, lalu mengecek fallback `pemicu_text` saat `user_id` bernilai `null`.
- Fungsi: Unit-style assertion langsung di atas model Eloquent `NotifikasiKhusus`, termasuk memverifikasi casting JSON kolom `data_detail`.
- Kegunaan: Menjaga modal detail aktivitas di Blade menerima key (`id`, `sumber`, `tipe`, `user`, `detail`) yang konsisten dan tidak crash saat aktivitas berasal dari cron atau webhook.
- Manfaat & Dampak: Perubahan format label pemicu atau warna badge emerald akan langsung terdeteksi.

**Catatan Baris Kritis**
- Baris 196-202: Endpoint `admin.notifikasi-khusus.clear` menghapus seluruh jejak audit di tabel `notifikasi_khusus`. File ini belum mengetes bahwa penyewa atau guest mendapat 403/redirect saat menembak `clear` atau `destroy` langsung (hanya `index` yang dicek di baris 56).

---

## `tests/Feature/AdminPaginationTest.php` (522 baris)

**Konteks File**
File ini memverifikasi paginasi, filter/pencarian server-side, dan persistensi query string (`withQueryString()`) pada delapan halaman panel admin: dashboard tagihan terbaru (limit 10), kamar (limit 12), fasilitas (limit 10 HTML, bypass JSON), penyewa (limit 10), log notifikasi global (limit 10), notifikasi khusus (limit 10), peraturan (limit 10), dan galeri (limit 10). Empat test terakhir juga menyertakan pengecekan redirect guest dan 403 non-admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-45: Namespace, impor, dan `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Fasilitas;
use App\Models\Penyewa;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;
use Carbon\Carbon;

class AdminPaginationTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $tenantUser;

    protected function setUp(): void
    {
        parent::setUp();

        // 1. Create Admin
        $this->admin = User::create([
            'nama' => 'Admin Asep',
            'email' => 'asri-asep@gmail.com',
            'password' => bcrypt('asriasep48'),
            'no_hp' => '6281234567890',
            'role' => 'admin',
            'require_password_change' => false,
            'is_active' => 1,
        ]);

        // 2. Create Tenant User
        $this->tenantUser = User::create([
            'nama' => 'Tenant Budi',
            'email' => 'tenant-budi@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '6281234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Membuat akun `$this->admin` dan `$this->tenantUser` dengan `RefreshDatabase` sebelum tiap method test. (Model lain seperti `LogNotifikasi`, `NotifikasiKhusus`, `Peraturan`, dan `Gallery` dipanggil dengan FQCN di masing-masing method.)
- Fungsi: Menyiapkan aktor yang dipakai di seluruh delapan skenario paginasi.
- Kegunaan: Menghindari pengulangan `User::create()` di setiap method.
- Manfaat & Dampak: Pola setup-nya identik dengan `AdminDashboardDeepTest`, termasuk string password `asriasep48` yang muncul lagi di sini.

#### Baris 47-101: Paginasi tabel tagihan terbaru di dashboard (limit 10)
```php
    public function test_admin_dashboard_tagihan_pagination(): void
    {
        // Create a room and tenant to associate with tagihan
        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'terisi'
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'aktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Budi',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        // Create 15 tagihan records with unique monthly periods to respect database unique composite constraint
        for ($i = 1; $i <= 15; $i++) {
            Tagihan::create([
                'penyewa_id' => $penyewa->id,
                'order_id' => 'TGH-PAG-' . $i,
                'periode_bulan' => ($i % 12) + 1,
                'periode_tahun' => 2020 + (int)($i / 12),
                'tanggal_tagihan' => '2026-06-01',
                'tanggal_jatuh_tempo' => '2026-06-10',
                'nominal_pokok' => 1000000,
                'nominal_total' => 1000000,
                'status' => 'pending',
            ]);
        }

        $response = $this->actingAs($this->admin)
            ->get(route('admin.dashboard'));

        $response->assertStatus(200);
        // Page 1 should show showing 1 to 10
        $response->assertSee('Showing');
        $response->assertSee('1');
        $response->assertSee('10');
        $response->assertSee('of');
        $response->assertSee('15');
        // Check for page 2 link
        $response->assertSee('?page=2');
    }
```
- Arti: Membuat 15 tagihan dengan pasangan `(periode_bulan, periode_tahun)` unik, lalu membuka dashboard admin dan mengecek teks paginasi `Showing 1 to 10 of 15` serta tautan `?page=2`.
- Fungsi: Rumus `($i % 12) + 1` dan `2020 + (int)($i / 12)` menghasilkan 15 kombinasi bulan-tahun berbeda agar tidak melanggar unique composite index.
- Kegunaan: Memastikan tabel tagihan di dashboard memakai `paginate(10)`.
- Manfaat & Dampak: Mencegah dashboard menjadi berat saat ribuan tagihan menumpuk.

#### Baris 103-144: Paginasi dan filter halaman kamar (limit 12)
```php
    public function test_admin_kamar_pagination_and_filters(): void
    {
        // Create 15 standard chambers (some floor 1, some floor 2)
        for ($i = 1; $i <= 15; $i++) {
            Kamar::create([
                'nomor_kamar' => '10' . $i,
                'lantai' => ($i % 2 === 0) ? 2 : 1,
                'tipe' => ($i <= 5) ? 'vip' : 'standar',
                'luas_m2' => 12.0,
                'harga_bulan' => 1000000,
                'status' => ($i <= 8) ? 'tersedia' : 'terisi'
            ]);
        }

        // Test basic pagination (limit 12)
        $response = $this->actingAs($this->admin)
            ->get(route('admin.kamar.index'));

        $response->assertStatus(200);
        $response->assertSee('Showing');
        $response->assertSee('1');
        $response->assertSee('12');
        $response->assertSee('15');
        $response->assertSee('?page=2');

        // Test filtering by tipe (should show 5 vip rooms, no pagination links on first page since total is 5 <= 12)
        $responseFiltered = $this->actingAs($this->admin)
            ->get(route('admin.kamar.index', ['tipe' => 'vip']));

        $responseFiltered->assertStatus(200);
        $responseFiltered->assertSee('vip');
        $responseFiltered->assertDontSee('?page=2');

        // Test filtering by status and floor
        $responseMultiFiltered = $this->actingAs($this->admin)
            ->get(route('admin.kamar.index', ['status' => 'tersedia', 'lantai' => 1]));

        $responseMultiFiltered->assertStatus(200);
    }
```
- Arti: Membuat 15 kamar (5 VIP, 10 standar; 8 tersedia, 7 terisi; lantai ganjil/genap), mengecek limit 12 per halaman, memfilter `tipe=vip` agar `?page=2` hilang, dan mengecek kombinasi filter `status=tersedia&lantai=1` mengembalikan 200.
- Fungsi: Menguji grid kamar yang memakai kelipatan 12 (cocok untuk grid 3 atau 4 kolom) dan query filter bertumpuk.
- Kegunaan: Fitur katalog kamar admin.
- Manfaat & Dampak: Pada request multi-filter baris 140-143, test hanya mengecek status 200 tanpa memeriksa nomor kamar yang cocok atau yang tersembunyi.

#### Baris 146-178: Paginasi HTML fasilitas dan bypass JSON
```php
    public function test_admin_fasilitas_pagination_and_json(): void
    {
        // Create 15 facilities
        for ($i = 1; $i <= 15; $i++) {
            Fasilitas::create([
                'nama' => 'Fasilitas ' . $i,
                'ikon' => 'wifi',
                'deskripsi' => 'Deskripsi fasilitas ' . $i,
                'is_active' => true,
            ]);
        }

        // Test HTML response (limit 10)
        $response = $this->actingAs($this->admin)
            ->get(route('admin.fasilitas.index'));

        $response->assertStatus(200);
        $response->assertSee('Showing');
        $response->assertSee('1');
        $response->assertSee('10');
        $response->assertSee('15');
        $response->assertSee('?page=2');

        // Test JSON response (should bypass pagination and return all 15)
        $responseJson = $this->actingAs($this->admin)
            ->json('GET', route('admin.fasilitas.index'));

        $responseJson->assertStatus(200);
        $this->assertCount(15, $responseJson->json());
    }
```
- Arti: Membuat 15 fasilitas; memastikan request HTML biasa terpaginasi 10 per halaman (`?page=2`), sedangkan request JSON (`$this->json('GET', ...)`) mengembalikan seluruh 15 item tanpa paginasi.
- Fungsi: Menguji content negotiation (`$request->expectsJson()`/`wantsJson()`) di `AdminFasilitasController::index()`.
- Kegunaan: Dropdown/modal yang mengambil daftar fasilitas via AJAX tetap menerima semua item, sementara tabel HTML tetap rapi per 10 baris.
- Manfaat & Dampak: Mencegah fasilitas ke-11 dan seterusnya "hilang" saat admin memilih fasilitas di form kamar via AJAX.

#### Baris 180-244: Paginasi, pencarian, dan filter status penyewa
```php
    public function test_admin_penyewa_pagination_and_search(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'terisi'
        ]);

        // Create 15 tenant users and tenant records with unique phone numbers and emails to avoid conflict with seed data
        for ($i = 1; $i <= 15; $i++) {
            $user = User::create([
                'nama' => ($i === 5) ? 'Tenant Khusus' : 'Penyewa Ke-' . $i,
                'email' => 'penyewa.page.' . $i . '@example.com',
                'password' => bcrypt('password123'),
                'no_hp' => '628999999' . sprintf('%03d', $i),
                'role' => 'penyewa',
                'is_active' => 1,
            ]);

            Penyewa::create([
                'user_id' => $user->id,
                'kamar_id' => $kamar->id,
                'nik' => '1234567890123' . sprintf('%03d', $i),
                'tanggal_masuk' => date('Y-m-d'),
                'status' => ($i <= 8) ? 'aktif' : 'nonaktif',
                'no_wali' => '081234567890',
                'nama_wali' => 'Wali Dummy',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
            ]);
        }

        // Test basic pagination (limit 10)
        $response = $this->actingAs($this->admin)
            ->get(route('admin.penyewa.index'));

        $response->assertStatus(200);
        $response->assertSee('Showing');
        $response->assertSee('1');
        $response->assertSee('10');
        $response->assertSee('15');
        $response->assertSee('?page=2');

        // Test filtering by search term (search matches 'Khusus')
        $responseSearch = $this->actingAs($this->admin)
            ->get(route('admin.penyewa.index', ['search' => 'Khusus']));

        $responseSearch->assertStatus(200);
        $responseSearch->assertSee('Tenant Khusus');
        $responseSearch->assertDontSee('Penyewa Ke-1');

        // Test filtering by status
        $responseStatus = $this->actingAs($this->admin)
            ->get(route('admin.penyewa.index', ['status' => 'nonaktif']));

        $responseStatus->assertStatus(200);
        // There are 7 nonaktif tenants (15 - 8 = 7)
        $responseStatus->assertDontSee('?page=2');
    }
```
- Arti: Membuat 15 penyewa (8 aktif, 7 nonaktif, indeks ke-5 bernama `Tenant Khusus`), mengecek paginasi 10 baris, filter pencarian `Khusus`, dan filter `status=nonaktif` yang hanya 7 baris sehingga tidak ada halaman 2.
- Fungsi: `sprintf('%03d', $i)` menjaga panjang NIK tetap 16 digit dan nomor HP unik.
- Kegunaan: Memastikan fitur pencarian nama (relasi `user`) dan filter status pada tabel penyewa bekerja baik.
- Manfaat & Dampak: Sekaligus menguji relasi `whereHas('user', ...)` untuk pencarian nama.

#### Baris 246-346: Paginasi, pencarian, dan state preservation log notifikasi global
```php
    public function test_admin_notifikasi_global_pagination_and_search(): void
    {
        // Non-admin / Guest rejection check
        $responseGuest = $this->get(route('admin.notifikasi.index'));
        $responseGuest->assertRedirect();

        $responseNonAdmin = $this->actingAs($this->tenantUser)
            ->get(route('admin.notifikasi.index'));
        $responseNonAdmin->assertStatus(403);
        // ... pembuatan $kamar, $penyewa, $anotherUser, $anotherPenyewa (baris 260-300) ...
        // Create 12 log entries
        for ($i = 1; $i <= 12; $i++) {
            \App\Models\LogNotifikasi::create([
                'penyewa_id' => ($i === 5) ? $anotherPenyewa->id : $penyewa->id,
                'channel' => ($i % 2 === 0) ? 'whatsapp' : 'email',
                'event' => 'tagihan_baru',
                'status' => ($i <= 6) ? 'sukses' : 'gagal',
                'pesan' => 'Pesan ke-' . $i,
            ]);
        }

        // Access as Admin
        $response = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi.index'));
        $response->assertStatus(200);

        // Check strict pagination (limit 10)
        $response->assertSee('Showing');
        $response->assertSee('1');
        $response->assertSee('10');
        $response->assertSee('12');
        $response->assertSee('?page=2');

        // Test search filter
        $responseSearch = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi.index', ['search' => 'Spesifik']));
        $responseSearch->assertStatus(200);
        $responseSearch->assertSee('Penyewa Spesifik Search');
        
        // Assert state preservation
        for ($i = 1; $i <= 10; $i++) {
            \App\Models\LogNotifikasi::create([
                'penyewa_id' => $anotherPenyewa->id,
                'channel' => 'whatsapp',
                'event' => 'tagihan_baru',
                'status' => 'sukses',
                'pesan' => 'Pesan Spesifik ke-' . $i,
            ]);
        }
        $responseSearchMulti = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi.index', ['search' => 'Spesifik']));
        $responseSearchMulti->assertStatus(200);
        $responseSearchMulti->assertSee('search=Spesifik');
        $responseSearchMulti->assertSee('page=2');
    }
```
- Arti: Mengecek guest redirect dan penyewa 403, membuat dua penyewa (kamar `N-101`, `nik` 9876543210987654 dan 9876543210987655) serta 12 log notifikasi (baris 5 milik `Penyewa Spesifik Search`), memverifikasi limit 10, filter `search=Spesifik`, lalu menambah 10 log lagi untuk memastikan tautan halaman 2 tetap membawa `search=Spesifik` dan `page=2`.
- Fungsi: Total 11 log cocok memaksa munculnya halaman 2 hasil pencarian, sehingga pemanggilan `->withQueryString()` pada paginator teruji.
- Kegunaan: Agar saat admin klik "Next" di hasil pencarian log notifikasi, kata kuncinya tidak hilang dan me-reset tabel.
- Manfaat & Dampak: Sekaligus menguji proteksi otorisasi dan pencarian lintas relasi ke nama penyewa.

#### Baris 348-403: Paginasi, pencarian, dan state preservation notifikasi khusus
```php
    public function test_admin_notifikasi_khusus_pagination_and_search(): void
    {
        $responseGuest = $this->get(route('admin.notifikasi-khusus.index'));
        $responseGuest->assertRedirect();

        $responseNonAdmin = $this->actingAs($this->tenantUser)
            ->get(route('admin.notifikasi-khusus.index'));
        $responseNonAdmin->assertStatus(403);

        // Create 12 system activity logs
        for ($i = 1; $i <= 12; $i++) {
            \App\Models\NotifikasiKhusus::create([
                'sumber' => ($i <= 6) ? 'reservasi' : 'tagihan',
                'tipe_aktivitas' => ($i === 5) ? 'aktivitas_khusus' : 'pendaftaran_baru',
                'deskripsi' => 'Deskripsi log aktivitas ke-' . $i,
                'user_id' => $this->admin->id,
                'data_detail' => ['test' => $i]
            ]);
        }

        // Access as Admin
        $response = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi-khusus.index'));
        $response->assertStatus(200);

        // Check strict pagination (limit 10)
        $response->assertSee('Showing');
        $response->assertSee('1');
        $response->assertSee('10');
        $response->assertSee('12');
        $response->assertSee('?page=2');

        // Test search filter
        $responseSearch = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi-khusus.index', ['search' => 'aktivitas_khusus']));
        $responseSearch->assertStatus(200);
        $responseSearch->assertSee('AKTIVITAS KHUSUS');

        // Test state preservation
        for ($i = 1; $i <= 10; $i++) {
            \App\Models\NotifikasiKhusus::create([
                'sumber' => 'reservasi',
                'tipe_aktivitas' => 'aktivitas_khusus',
                'deskripsi' => 'Deskripsi khusus ' . $i,
                'user_id' => $this->admin->id,
            ]);
        }
        $responseSearchMulti = $this->actingAs($this->admin)
            ->get(route('admin.notifikasi-khusus.index', ['search' => 'khusus']));
        $responseSearchMulti->assertStatus(200);
        $responseSearchMulti->assertSee('search=khusus');
        $responseSearchMulti->assertSee('page=2');
    }
```
- Arti: Pola yang sama untuk `admin.notifikasi-khusus.index`: cek guest/403, buat 12 log, cek limit 10, cari `aktivitas_khusus` (tampil terformat `AKTIVITAS KHUSUS`), lalu tambah 10 log lagi untuk mengecek `search=khusus` ikut terbawa ke `page=2`.
- Fungsi: Menguji pencarian berdasarkan `tipe_aktivitas` dan `withQueryString()` pada tabel log aktivitas.
- Kegunaan: Memastikan admin bisa menelusuri ratusan log sistem lintas halaman tanpa kehilangan filter.
- Manfaat & Dampak: Sekaligus menguji bahwa nilai snake_case `aktivitas_khusus` tetap tampil ramah sebagai `AKTIVITAS KHUSUS`.

#### Baris 405-458: Paginasi, pencarian, dan state preservation peraturan
```php
    public function test_admin_peraturan_pagination_and_search(): void
    {
        $responseGuest = $this->get(route('admin.peraturan.index'));
        $responseGuest->assertRedirect();

        $responseNonAdmin = $this->actingAs($this->tenantUser)
            ->get(route('admin.peraturan.index'));
        $responseNonAdmin->assertStatus(403);

        // Create 12 Peraturan entries
        for ($i = 1; $i <= 12; $i++) {
            \App\Models\Peraturan::create([
                'judul' => ($i === 3) ? 'Aturan Khusus Merokok' : 'Aturan Kebersihan Ke-' . $i,
                'deskripsi' => 'Deskripsi aturan ke-' . $i,
                'ikon' => 'sparkles',
                'urutan' => $i,
            ]);
        }

        $response = $this->actingAs($this->admin)
            ->get(route('admin.peraturan.index'));
        $response->assertStatus(200);

        // Check strict pagination (limit 10)
        $response->assertSee('Showing');
        $response->assertSee('1');
        $response->assertSee('10');
        $response->assertSee('12');
        $response->assertSee('?page=2');

        // Test search filter
        $responseSearch = $this->actingAs($this->admin)
            ->get(route('admin.peraturan.index', ['search' => 'Merokok']));
        $responseSearch->assertStatus(200);
        $responseSearch->assertSee('Aturan Khusus Merokok');

        // Test state preservation
        for ($i = 1; $i <= 10; $i++) {
            \App\Models\Peraturan::create([
                'judul' => 'Aturan Khusus Tambahan ' . $i,
                'deskripsi' => 'Deskripsi ' . $i,
                'ikon' => 'sparkles',
                'urutan' => 20 + $i,
            ]);
        }
        $responseSearchMulti = $this->actingAs($this->admin)
            ->get(route('admin.peraturan.index', ['search' => 'Khusus']));
        $responseSearchMulti->assertStatus(200);
        $responseSearchMulti->assertSee('search=Khusus');
        $responseSearchMulti->assertSee('page=2');
    }
```
- Arti: Mengecek guest/403, paginasi limit 10 untuk 12 `Peraturan`, pencarian `Merokok`, dan persistensi `search=Khusus` pada halaman 2 setelah ditambah 10 entri.
- Fungsi: Memverifikasi perilaku paginator dan query filter pada `AdminPeraturanController::index()`.
- Kegunaan: Menjaga halaman tata tertib kost tetap rapi saat item bertambah banyak.
- Manfaat & Dampak: Konsisten dengan standar paginasi seluruh modul admin lainnya.

#### Baris 460-522: Paginasi, pencarian, filter status, dan state preservation galeri
```php
    public function test_admin_gallery_pagination_and_search(): void
    {
        $responseGuest = $this->get(route('admin.gallery.index'));
        $responseGuest->assertRedirect();

        $responseNonAdmin = $this->actingAs($this->tenantUser)
            ->get(route('admin.gallery.index'));
        $responseNonAdmin->assertStatus(403);

        // Create 12 Gallery entries
        for ($i = 1; $i <= 12; $i++) {
            \App\Models\Gallery::create([
                'judul' => ($i === 4) ? 'Foto Kamar Khusus' : 'Suasana Kost Ke-' . $i,
                'deskripsi' => 'Deskripsi foto ke-' . $i,
                'foto' => 'galleries/dummy' . $i . '.jpg',
                'urutan' => $i,
                'is_active' => ($i <= 6),
            ]);
        }

        $response = $this->actingAs($this->admin)
            ->get(route('admin.gallery.index'));
        $response->assertStatus(200);

        // Check strict pagination (limit 10)
        $response->assertSee('Showing');
        $response->assertSee('1');
        $response->assertSee('10');
        $response->assertSee('12');
        $response->assertSee('?page=2');

        // Test search filter
        $responseSearch = $this->actingAs($this->admin)
            ->get(route('admin.gallery.index', ['search' => 'Kamar']));
        $responseSearch->assertStatus(200);
        $responseSearch->assertSee('Foto Kamar Khusus');

        // Test status active filter
        $responseActive = $this->actingAs($this->admin)
            ->get(route('admin.gallery.index', ['status' => 'inactive']));
        $responseActive->assertStatus(200);
        $responseActive->assertDontSee('?page=2');

        // Test state preservation
        for ($i = 1; $i <= 10; $i++) {
            \App\Models\Gallery::create([
                'judul' => 'Foto Khusus Tambahan ' . $i,
                'deskripsi' => 'Deskripsi ' . $i,
                'foto' => 'galleries/dummy_extra_' . $i . '.jpg',
                'urutan' => 20 + $i,
                'is_active' => true,
            ]);
        }
        $responseSearchMulti = $this->actingAs($this->admin)
            ->get(route('admin.gallery.index', ['search' => 'Khusus']));
        $responseSearchMulti->assertStatus(200);
        $responseSearchMulti->assertSee('search=Khusus');
        $responseSearchMulti->assertSee('page=2');
    }
}
```
- Arti: Mengecek guest/403, limit 10 untuk 12 `Gallery` (6 aktif, 6 nonaktif), pencarian `Kamar`, filter `status=inactive` (hanya 6 item sehingga tanpa `?page=2`), dan persistensi `search=Khusus` lintas halaman.
- Fungsi: Menguji paginasi, pencarian judul, filter boolean `is_active` via string `inactive`, dan `withQueryString()`.
- Kegunaan: Memastikan manajemen galeri foto admin cepat dibuka dan mudah dicari.
- Manfaat & Dampak: Melengkapi `AdminGalleryTest` yang sebelumnya hanya fokus pada CRUD satu item.

**Catatan Baris Kritis**
- Baris 28-29: Sama seperti `AdminDashboardDeepTest`, email `asri-asep@gmail.com` dan password `asriasep48` ditulis langsung di kode.
- Baris 94-98 (dan pola serupa di method lain): Memanggil `assertSee('1')`, `assertSee('10')`, `assertSee('15')` secara terpisah cukup lemah karena angka tersebut bisa cocok di mana saja dalam HTML; `assertSee('?page=2')` menjadi sinyal paginasi yang lebih kuat.

---

## `tests/Feature/AdminPengeluaranTest.php` (376 baris)

**Konteks File**
File ini menguji penuh modul pencatatan pengeluaran operasional kost di `admin.pengeluaran.*`. Di dalamnya ada 15 method test yang meliputi akses index/show/ekspor (beserta 403 non-admin), tambah pengeluaran tanpa nota dan dengan upload nota, validasi field wajib dan penolakan file PDF pada nota, ubah pengeluaran (mengganti nota lama sekaligus menghapusnya, serta mempertahankan nota lama bila tidak mengunggah baru), hapus pengeluaran beserta file notanya, grouping query `AND` antara `search` dan `kategori`, serta ekspor PDF dan CSV.

### Bedah Per Baris / Blok Kode

#### Baris 1-58: Namespace, impor, `setUp`, dan proteksi halaman index
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Pengeluaran;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class AdminPengeluaranTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.pengeluaran.test@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->user = User::create([
            'nama' => 'Penyewa Biasa',
            'email' => 'penyewa.pengeluaran.test@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }

    public function test_admin_bisa_mengakses_halaman_pengeluaran(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.pengeluaran.index'));

        $response->assertStatus(200);
        $response->assertSee('Daftar Pengeluaran Operasional Kost');
        $response->assertSee('Tambah Pengeluaran');
    }

    public function test_non_admin_tidak_bisa_mengakses_halaman_pengeluaran(): void
    {
        $response = $this->actingAs($this->user)
            ->get(route('admin.pengeluaran.index'));

        $response->assertStatus(403);
    }
```
- Arti: Membuat admin dan penyewa di `setUp()`, lalu mengecek admin bisa membuka `admin.pengeluaran.index` sementara penyewa mendapat 403.
- Fungsi: Menyiapkan aktor dasar dan menguji middleware role pada endpoint indeks.
- Kegunaan: Menjaga data biaya operasional kost hanya tampil untuk pengelola.
- Manfaat & Dampak: Pemakaian email spesifik (`admin.pengeluaran.test@example.com`) membuat pesan error DB gampang dilacak kalau ada kegagalan.

#### Baris 60-110: Tambah pengeluaran tanpa nota dan dengan nota
```php
    public function test_admin_bisa_menambah_pengeluaran_tanpa_nota(): void
    {
        $payload = [
            'nama_pengeluaran' => 'Beli Sapu dan Pel',
            'kategori' => 'operasional',
            'nominal' => 75000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            'keterangan' => 'Untuk kebersihan area kost umum.',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.pengeluaran.store'), $payload);

        $response->assertRedirect(route('admin.pengeluaran.index'));
        $response->assertSessionHas('success', 'Pencatatan pengeluaran berhasil ditambahkan.');

        $this->assertDatabaseHas('pengeluaran', [
            'nama_pengeluaran' => 'Beli Sapu dan Pel',
            'kategori' => 'operasional',
            'nominal' => 75000.00,
        ]);

        $pengeluaran = Pengeluaran::where('nama_pengeluaran', 'Beli Sapu dan Pel')->first();
        $this->assertNotNull($pengeluaran);
        $this->assertEquals(date('Y-m-d'), $pengeluaran->tanggal_pengeluaran->format('Y-m-d'));
    }

    public function test_admin_bisa_menambah_pengeluaran_dengan_nota(): void
    {
        Storage::fake('public');

        $file = UploadedFile::fake()->create('nota_beli.jpg', 150, 'image/jpeg');

        $payload = [
            'nama_pengeluaran' => 'Service AC Kamar 104',
            'kategori' => 'maintenance',
            'nominal' => 120000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            'bukti_nota' => $file,
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.pengeluaran.store'), $payload);

        $response->assertRedirect(route('admin.pengeluaran.index'));
        $response->assertSessionHas('success', 'Pencatatan pengeluaran berhasil ditambahkan.');

        $pengeluaran = Pengeluaran::first();
        $this->assertNotNull($pengeluaran->bukti_nota);
        Storage::disk('public')->assertExists($pengeluaran->bukti_nota);
    }
```
- Arti: Test pertama menyimpan pengeluaran Rp75.000 tanpa lampiran dan mengecek casting tanggal (`->format('Y-m-d')`) plus nominal `75000.00`. Test kedua mengunggah `nota_beli.jpg` ke disk palsu `public` dan memverifikasi file tersimpan.
- Fungsi: Menguji sifat opsional (`nullable`) kolom `bukti_nota` sekaligus jalur upload file.
- Kegunaan: Admin tetap bisa mencatat pengeluaran kecil tanpa struk maupun melampirkan foto kuitansi servis.
- Manfaat & Dampak: Memanggil `$pengeluaran->tanggal_pengeluaran->format(...)` ikut memverifikasi kolom tersebut di-cast ke `Carbon`/date pada model `Pengeluaran`.

#### Baris 112-143: Validasi kolom wajib dan format file nota
```php
    public function test_validation_saat_tambah_pengeluaran_kolom_wajib_kosong(): void
    {
        $payload = [
            'nama_pengeluaran' => '',
            'kategori' => '',
            'nominal' => '',
            'tanggal_pengeluaran' => '',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.pengeluaran.store'), $payload);

        $response->assertSessionHasErrors(['nama_pengeluaran', 'kategori', 'nominal', 'tanggal_pengeluaran']);
    }

    public function test_validation_saat_tambah_pengeluaran_format_nota_salah(): void
    {
        $file = UploadedFile::fake()->create('document.pdf', 300, 'application/pdf');

        $payload = [
            'nama_pengeluaran' => 'Pembayaran Wifi',
            'kategori' => 'utilitas',
            'nominal' => 350000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            'bukti_nota' => $file,
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.pengeluaran.store'), $payload);

        $response->assertSessionHasErrors(['bukti_nota']);
    }
```
- Arti: Menguji penolakan saat empat field wajib dikosongkan dan saat `bukti_nota` diisi file PDF alih-alih gambar.
- Fungsi: Memastikan aturan validasi `required` dan `image`/`mimes` di controller atau FormRequest bekerja.
- Kegunaan: Menjaga kualitas data akuntansi dan keamanan upload file (hanya format gambar yang diizinkan untuk nota).
- Manfaat & Dampak: Mencegah upload file non-gambar yang bisa gagal tampil di preview modal `<img>`.

#### Baris 145-215: Update pengeluaran (ganti nota) dan hapus pengeluaran beserta nota
```php
    public function test_admin_bisa_mengubah_pengeluaran(): void
    {
        Storage::fake('public');

        $fileLama = UploadedFile::fake()->create('lama.png', 50, 'image/png');
        $pathLama = $fileLama->store('nota_pengeluaran', 'public');

        $pengeluaran = Pengeluaran::create([
            'nama_pengeluaran' => 'Beli Lampu Cadangan',
            'kategori' => 'lainnya',
            'nominal' => 45000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            'bukti_nota' => $pathLama,
        ]);

        Storage::disk('public')->assertExists($pathLama);

        $fileBaru = UploadedFile::fake()->create('baru.jpg', 100, 'image/jpeg');

        $payload = [
            'nama_pengeluaran' => 'Beli Lampu Cadangan Update',
            'kategori' => 'utilitas',
            'nominal' => 50000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            'bukti_nota' => $fileBaru,
        ];

        $response = $this->actingAs($this->admin)
            ->put(route('admin.pengeluaran.update', $pengeluaran->id), $payload);

        $response->assertRedirect(route('admin.pengeluaran.index'));
        $response->assertSessionHas('success', 'Pencatatan pengeluaran berhasil diperbarui.');

        $pengeluaran->refresh();
        $this->assertEquals('Beli Lampu Cadangan Update', $pengeluaran->nama_pengeluaran);
        $this->assertEquals(50000, $pengeluaran->nominal);
        $this->assertEquals('utilitas', $pengeluaran->kategori);
        
        // Assert old file deleted and new file uploaded
        Storage::disk('public')->assertMissing($pathLama);
        Storage::disk('public')->assertExists($pengeluaran->bukti_nota);
    }

    public function test_admin_bisa_menghapus_pengeluaran(): void
    {
        Storage::fake('public');

        $file = UploadedFile::fake()->create('nota.jpg', 100, 'image/jpeg');
        $path = $file->store('nota_pengeluaran', 'public');

        $pengeluaran = Pengeluaran::create([
            'nama_pengeluaran' => 'Service Mesin Air',
            'kategori' => 'maintenance',
            'nominal' => 250000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            'bukti_nota' => $path,
        ]);

        Storage::disk('public')->assertExists($path);

        $response = $this->actingAs($this->admin)
            ->delete(route('admin.pengeluaran.destroy', $pengeluaran->id));

        $response->assertRedirect(route('admin.pengeluaran.index'));
        $response->assertSessionHas('success', 'Pencatatan pengeluaran berhasil dihapus.');

        $this->assertDatabaseMissing('pengeluaran', [
            'id' => $pengeluaran->id,
        ]);
        Storage::disk('public')->assertMissing($path);
    }
```
- Arti: Test `mengubah` mengganti `lama.png` dengan `baru.jpg` dan memastikan file lama hilang sementara file baru ada. Test `menghapus` menghapus record dan memastikan baris DB serta file nota sama-sama hilang.
- Fungsi: Memverifikasi siklus hidup file di disk `public` folder `nota_pengeluaran`.
- Kegunaan: Mencegah penumpukan file nota bekas yang sudah tidak direferensikan.
- Manfaat & Dampak: Lebih rapi daripada `AdminGalleryTest` karena pengecekan `assertMissing` file lama dilakukan tuntas di kedua aksi.

#### Baris 217-249: Halaman detail pengeluaran dan penolakan 403
```php
    public function test_admin_bisa_melihat_detail_pengeluaran(): void
    {
        $pengeluaran = Pengeluaran::create([
            'nama_pengeluaran' => 'Service Pompa Air',
            'kategori' => 'maintenance',
            'nominal' => 150000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            'keterangan' => 'Pompa air macet di area parkir.',
        ]);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.pengeluaran.show', $pengeluaran->id));

        $response->assertStatus(200);
        $response->assertSee('Detail Pengeluaran Operasional');
        $response->assertSee('Service Pompa Air');
        $response->assertSee('Rp 150.000');
    }

    public function test_non_admin_tidak_bisa_melihat_detail_pengeluaran(): void
    {
        $pengeluaran = Pengeluaran::create([
            'nama_pengeluaran' => 'Service Pompa Air',
            'kategori' => 'maintenance',
            'nominal' => 150000,
            'tanggal_pengeluaran' => date('Y-m-d'),
        ]);

        $response = $this->actingAs($this->user)
            ->get(route('admin.pengeluaran.show', $pengeluaran->id));

        $response->assertStatus(403);
    }
```
- Arti: Mengecek admin bisa melihat detail `Service Pompa Air` lengkap dengan format `Rp 150.000`, sedangkan penyewa mendapat 403.
- Fungsi: Menguji route `admin.pengeluaran.show` untuk dua role berbeda.
- Kegunaan: Admin memeriksa keterangan lengkap dan bukti nota tiap transaksi.
- Manfaat & Dampak: Mencegah kebocoran nota pengeluaran lewat tebakan ID (`/admin/pengeluaran/1`).

#### Baris 251-327: Grouping query `AND` dan mempertahankan nota lama saat update tanpa upload
```php
    public function test_grouping_query_search_dan_kategori(): void
    {
        // Create matching search but different category
        $p1 = Pengeluaran::create([
            'nama_pengeluaran' => 'Pembayaran Wifi',
            'kategori' => 'utilitas',
            'nominal' => 350000,
            'tanggal_pengeluaran' => date('Y-m-d'),
        ]);

        // Create matching category but different search term
        $p2 = Pengeluaran::create([
            'nama_pengeluaran' => 'Service AC Kamar',
            'kategori' => 'maintenance',
            'nominal' => 150000,
            'tanggal_pengeluaran' => date('Y-m-d'),
        ]);

        // Search for 'Wifi' with category 'maintenance' should yield NO results because of grouping logic (AND)
        $response = $this->actingAs($this->admin)
            ->get(route('admin.pengeluaran.index', [
                'search' => 'Wifi',
                'kategori' => 'maintenance',
            ]));

        $response->assertStatus(200);
        $response->assertDontSee('Pembayaran Wifi');
        $response->assertDontSee('Service AC Kamar');

        // Search for 'Wifi' with category 'utilitas' should yield Pembayaran Wifi
        $response = $this->actingAs($this->admin)
            ->get(route('admin.pengeluaran.index', [
                'search' => 'Wifi',
                'kategori' => 'utilitas',
            ]));

        $response->assertStatus(200);
        $response->assertSee('Pembayaran Wifi');
    }

    public function test_update_pengeluaran_tanpa_unggah_nota_baru_mempertahankan_nota_lama(): void
    {
        Storage::fake('public');

        $fileLama = UploadedFile::fake()->create('nota_lama.jpg', 100, 'image/jpeg');
        $pathLama = $fileLama->store('nota_pengeluaran', 'public');

        $pengeluaran = Pengeluaran::create([
            'nama_pengeluaran' => 'Pembayaran Listrik',
            'kategori' => 'utilitas',
            'nominal' => 500000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            'bukti_nota' => $pathLama,
        ]);

        Storage::disk('public')->assertExists($pathLama);

        $payload = [
            'nama_pengeluaran' => 'Pembayaran Listrik Mei',
            'kategori' => 'utilitas',
            'nominal' => 550000,
            'tanggal_pengeluaran' => date('Y-m-d'),
            // 'bukti_nota' is not provided in payload
        ];

        $response = $this->actingAs($this->admin)
            ->put(route('admin.pengeluaran.update', $pengeluaran->id), $payload);

        $response->assertRedirect(route('admin.pengeluaran.index'));

        $pengeluaran->refresh();
        $this->assertEquals('Pembayaran Listrik Mei', $pengeluaran->nama_pengeluaran);
        $this->assertEquals(550000, $pengeluaran->nominal);
        // Assert the old file is NOT deleted and is still referenced
        $this->assertEquals($pathLama, $pengeluaran->bukti_nota);
        Storage::disk('public')->assertExists($pathLama);
    }
```
- Arti: Test pertama memverifikasi bahwa `search=Wifi` digabung dengan `kategori=maintenance` menghasilkan kosong (karena klausa `orWhere` pencarian dibungkus dalam kurung `where(fn($q) => ...)`), sedangkan `search=Wifi&kategori=utilitas` menampilkan `Pembayaran Wifi`. Test kedua memastikan edit teks tanpa field `bukti_nota` tidak menghapus atau menimpa path nota lama.
- Fungsi: Menangkap dua bug klasik Laravel: `orWhere` bocor keluar dari `AND` filter kategori, dan `$validated` menimpa kolom file menjadi `null`.
- Kegunaan: Pencarian akurat dan edit pengeluaran aman tanpa kehilangan struk lama.
- Manfaat & Dampak: Keduanya merupakan test regresi yang sangat jelas tujuan dan cakupannya.

#### Baris 329-376: Ekspor PDF/CSV pengeluaran dan proteksi 403
```php
    public function test_admin_bisa_ekspor_pdf_pengeluaran(): void
    {
        Pengeluaran::create([
            'nama_pengeluaran' => 'Service Pompa',
            'kategori' => 'maintenance',
            'nominal' => 150000,
            'tanggal_pengeluaran' => date('Y-m-d'),
        ]);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.pengeluaran.exportPdf', ['kategori' => 'maintenance']));

        $response->assertStatus(200);
        $response->assertHeader('Content-Type', 'application/pdf');
        $this->assertNotEmpty($response->streamedContent());
    }

    public function test_admin_bisa_ekspor_excel_pengeluaran(): void
    {
        Pengeluaran::create([
            'nama_pengeluaran' => 'Pembayaran Wifi',
            'kategori' => 'utilitas',
            'nominal' => 350000,
            'tanggal_pengeluaran' => date('Y-m-d'),
        ]);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.pengeluaran.exportExcel', ['kategori' => 'utilitas']));

        $response->assertStatus(200);
        $response->assertHeader('Content-Type', 'text/csv; charset=utf-8');
        
        $content = $response->streamedContent();
        $this->assertStringContainsString('Pembayaran Wifi', $content);
        $this->assertStringContainsString('UTILITAS', $content);
    }

    public function test_non_admin_tidak_bisa_ekspor_pengeluaran(): void
    {
        $responsePdf = $this->actingAs($this->user)
            ->get(route('admin.pengeluaran.exportPdf'));
        $responsePdf->assertStatus(403);

        $responseExcel = $this->actingAs($this->user)
            ->get(route('admin.pengeluaran.exportExcel'));
        $responseExcel->assertStatus(403);
    }
}
```
- Arti: Mengecek ekspor PDF mengembalikan stream non-kosong bertipe `application/pdf`, ekspor Excel (format CSV) mengembalikan `text/csv; charset=utf-8` berisi `Pembayaran Wifi` dan `UTILITAS`, lalu memastikan penyewa mendapat 403 di kedua endpoint ekspor.
- Fungsi: Berbeda dari `AdminLaporanTest`, di sini `exportPdf` juga dibaca lewat `$response->streamedContent()` untuk memastikan byte PDF benar-benar ter-generate.
- Kegunaan: Menguji unduh laporan pengeluaran dan mencegah kebocoran file ke penyewa.
- Manfaat & Dampak: Pengecekan 403 pada kedua route ekspor jauh lebih aman dibanding `AdminLaporanTest` yang belum mengetes 403 pada route ekspornya.

**Catatan Baris Kritis**
- Baris 251-289: Guard regresi untuk operator precedence SQL `WHERE (nama LIKE ? OR keterangan LIKE ?) AND kategori = ?`. Jika closure grouping `where(...)` di controller dihapus, baris `Service AC Kamar` atau `Pembayaran Wifi` bakal bocor.
- Baris 366-375: Memastikan endpoint ekspor laporan pengeluaran PDF dan CSV terkunci 403 bagi non-admin.

---

## `tests/Feature/AdminPenyewaCrudAuditTest.php` (539 baris)

**Konteks File**
File ini mengaudit seluruh aturan bisnis sensitif pada manajemen penyewa (`admin.penyewa.*`): pendaftaran dengan deposit kustom, pembuatan otomatis `Tagihan` lunas dan `Pembayaran` tunai saat registrasi manual, update deposit, validasi ketersediaan kamar saat reaktivasi penyewa (maintenance vs sudah ditempati penyewa aktif lain), aturan hapus aman (tolak jika punya tagihan; soft delete `penyewa` & `users` plus hard delete `log_notifikasi` jika bersih), siklus `harga_sewa` individual terhadap kenaikan harga kamar global di `BillingService`, serta ekspor PDF dan CSV (termasuk filter gabungan).

### Bedah Per Baris / Blok Kode

#### Baris 1-67: `setUp` dan registrasi penyewa dengan deposit kustom
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminPenyewaCrudAuditTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private Kamar $kamar;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);
    }

    public function test_admin_can_register_new_tenant_with_custom_deposit(): void
    {
        $response = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), [
                'nama' => 'Tenant Deposit Custom',
                'email' => 'tenantcustom@example.com',
                'no_hp' => '081234567800',
                'nik' => '1234567890123456',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Tenant',
                'no_wali' => '081234567899',
                'tipe_sewa' => 'bulanan',
                'durasi' => 2,
                'deposit' => 500000, // Custom deposit
            ]);

        $response->assertRedirect(route('admin.penyewa.index'));
        
        $penyewa = Penyewa::where('nik', '1234567890123456')->first();
        $this->assertNotNull($penyewa);
        $this->assertEquals(500000, (int)$penyewa->deposit);
    }
```
- Arti: Membuat admin dan kamar 101 `tersedia` di `setUp()`, lalu mendaftarkan penyewa baru dengan `deposit => 500000` (berbeda dari harga kamar Rp1.000.000) dan memastikan nominal tersimpan sesuai input.
- Fungsi: Menguji bahwa controller tidak menimpa nilai deposit dengan nilai default/hardcoded bila admin mengirim nominal kustom.
- Kegunaan: Mendukung kesepakatan uang jaminan yang fleksibel per penyewa.
- Manfaat & Dampak: Casting `(int)$penyewa->deposit` menghindari mismatch tipe antara string decimal DB (`"500000.00"`) dan integer PHP.

#### Baris 69-116: Registrasi manual otomatis membuat tagihan lunas dan pembayaran cash
```php
    public function test_admin_registration_creates_lunas_tagihan_and_pembayaran(): void
    {
        // Fake events if needed, but here we want to ensure everything is actually inserted into the database.
        $response = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), [
                'nama' => 'Tenant Billing Test',
                'email' => 'tenantbilling@example.com',
                'no_hp' => '081234567809',
                'nik' => '1234567890123409',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Tenant Billing',
                'no_wali' => '081234567899',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
                'harga_sewa' => 1200000, // Custom rent price
                'deposit' => 300000,      // Custom deposit amount
            ]);

        $response->assertRedirect(route('admin.penyewa.index'));
        
        $penyewa = Penyewa::where('nik', '1234567890123409')->first();
        $this->assertNotNull($penyewa);

        // Verify Tagihan created with status 'lunas' and total nominal = 1,200,000 + 300,000 = 1,500,000
        $this->assertDatabaseHas('tagihan', [
            'penyewa_id' => $penyewa->id,
            'nominal_pokok' => 1200000,
            'nominal_total' => 1500000,
            'status' => 'lunas',
            'metode_pembayaran' => 'cash',
        ]);

        $tagihan = Tagihan::where('penyewa_id', $penyewa->id)->first();
        $this->assertNotNull($tagihan);

        // Verify Pembayaran created pointing to the tagihan
        $this->assertDatabaseHas('pembayaran', [
            'tagihan_id' => $tagihan->id,
            'nominal' => 1500000,
            'payment_type' => 'cash',
            'status_midtrans' => 'cash_confirmed',
            'dikonfirmasi_oleh' => $this->admin->id,
        ]);
    }
```
- Arti: Mendaftarkan penyewa manual dengan `harga_sewa` Rp1.200.000 dan `deposit` Rp300.000, lalu memastikan sistem otomatis mencatat `Tagihan` lunas (`nominal_pokok` 1.200.000, `nominal_total` 1.500.000, `metode_pembayaran` `cash`) dan `Pembayaran` (`nominal` 1.500.000, `status_midtrans` `cash_confirmed`, `dikonfirmasi_oleh` ID admin).
- Fungsi: Menguji alur transaksi pendaftaran walk-in agar uang sewa awal + deposit langsung masuk ke pembukuan.
- Kegunaan: Saat calon penghuni daftar langsung di lokasi dan bayar tunai, admin tidak perlu membuat tagihan dan mengonfirmasi pembayaran secara terpisah.
- Manfaat & Dampak: Menjaga dashboard pemasukan dan laporan keuangan langsung sinkron dengan pendaftaran manual.

#### Baris 118-169: Update deposit dan nama penyewa
```php
    public function test_admin_can_update_tenant_deposit(): void
    {
        // 1. Create a tenant first
        $tenantUser = User::create([
            'nama' => 'Tenant Lawas',
            'email' => 'tenantlawas@example.com',
            'no_hp' => '081234567822',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $tenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1122334455667788',
            'tanggal_masuk' => date('Y-m-d'),
            'nama_wali' => 'Wali Lawas',
            'no_wali' => '081234567899',
            'deposit' => 1000000,
            'status' => 'aktif',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        // 2. Perform update
        $response = $this->actingAs($this->admin)
            ->put(route('admin.penyewa.update', $penyewa->id), [
                'nama' => 'Tenant Lawas Updated',
                'email' => 'tenantlawas@example.com',
                'no_hp' => '081234567822',
                'nik' => '1122334455667788',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Lawas',
                'no_wali' => '081234567899',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
                'status' => 'aktif',
                'deposit' => 800000, // Update deposit
                'harga_sewa' => 1000000,
            ]);

        $response->assertRedirect(route('admin.penyewa.index'));
        
        $penyewa->refresh();
        $this->assertEquals(800000, (int)$penyewa->deposit);
        $this->assertEquals('Tenant Lawas Updated', $penyewa->user->nama);
    }
```
- Arti: Memperbarui `deposit` dari 1.000.000 menjadi 800.000 sekaligus mengganti nama user menjadi `Tenant Lawas Updated`, sambil mengirim `email`, `no_hp`, dan `nik` lama yang sama.
- Fungsi: Menguji update dua tabel (`penyewa` dan `users`) sekaligus memverifikasi aturan `unique` mengabaikan ID record milik sendiri.
- Kegunaan: Form edit profil penyewa di panel admin.
- Manfaat & Dampak: Kalau `Rule::unique()->ignore(...)` rusak, submit dengan email/NIK yang tidak berubah langsung gagal.

#### Baris 171-264: Validasi ketersediaan kamar saat reaktivasi penyewa
```php
    public function test_reactivating_tenant_validates_room_availability(): void
    {
        // ... buat $user1 dan $penyewaNonaktif (status 'nonaktif') di $this->kamar (baris 177-197) ...

        // 2. Ensure room status is NOT tersedia (e.g. set to maintenance)
        $this->kamar->update(['status' => 'maintenance']);

        // 3. Reactivate -> Should fail because room is in maintenance
        $response = $this->actingAs($this->admin)
            ->put(route('admin.penyewa.update', $penyewaNonaktif->id), [
                'nama' => 'Penyewa Nonaktif',
                'email' => 'nonaktif@example.com',
                'no_hp' => '081234567811',
                'nik' => '1111222233334444',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali 1',
                'no_wali' => '081234567899',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
                'status' => 'aktif', // Trying to set back to active
                'deposit' => 1000000,
                'harga_sewa' => 1000000,
            ]);

        $response->assertSessionHasErrors(['kamar_id']);

        // 4. Reset room to 'terisi' and create ANOTHER active tenant in it (baris 223-243) ...
        // 5. Try to reactivate first tenant on same room -> Should fail because room is occupied by another active tenant
        $response = $this->actingAs($this->admin)
            ->put(route('admin.penyewa.update', $penyewaNonaktif->id), [
                // ... payload sama dengan status 'aktif' (baris 248-260) ...
            ]);

        $response->assertSessionHasErrors(['status']);
    }
```
- Arti: Membuat `$penyewaNonaktif` di kamar 101 (`nik` 1111222233334444). Pertama, kamar diubah ke `maintenance` lalu admin mencoba mengubah status penyewa ke `aktif`; server menolak dengan error pada `kamar_id`. Kedua, kamar diubah ke `terisi` dan diisi `$user2` (`Penyewa Aktif Lain`, `nik` 5555666677778888); percobaan reaktivasi kembali ditolak dengan error pada `status`.
- Fungsi: Menguji dua jalur validasi terpisah di `AdminPenyewaController::update()` ketika status berpindah dari `nonaktif` ke `aktif`.
- Kegunaan: Mencegah satu kamar dihuni dua penyewa aktif sekaligus (double-occupancy) atau ditempati saat sedang diperbaiki.
- Manfaat & Dampak: Perbedaan key error (`kamar_id` vs `status`) juga terdokumentasi jelas oleh test ini.

#### Baris 266-355: Pembatasan hapus penyewa dan cascade soft delete
```php
    public function test_tenant_deletion_restrictions_and_cascade(): void
    {
        // ... buat $user1 + $penyewaClean + 1 LogNotifikasi (baris 272-301) ...
        // ... buat $user2 + $penyewaDirty + 1 Tagihan pending TGH-TEST-DELETE (baris 304-336) ...

        // 3. Try to delete Penyewa with bills -> Should fail
        $response = $this->actingAs($this->admin)
            ->delete(route('admin.penyewa.destroy', $penyewaDirty->id));

        $response->assertSessionHas('error', 'Penyewa tidak dapat dihapus karena memiliki riwayat tagihan.');
        $this->assertDatabaseHas('penyewa', ['id' => $penyewaDirty->id]);
        $this->assertDatabaseHas('users', ['id' => $user2->id]);

        // 4. Delete Penyewa without bills -> Should succeed and delete user and cascade delete notifications
        $response = $this->actingAs($this->admin)
            ->delete(route('admin.penyewa.destroy', $penyewaClean->id));

        $response->assertRedirect(route('admin.penyewa.index'));
        $response->assertSessionHas('success', 'Penyewa berhasil dihapus.');
        $this->assertSoftDeleted('penyewa', ['id' => $penyewaClean->id]);
        $this->assertSoftDeleted('users', ['id' => $user1->id]);
        $this->assertDatabaseMissing('log_notifikasi', ['penyewa_id' => $penyewaClean->id]);
    }
```
- Arti: Membuat dua penyewa: `$penyewaClean` (hanya punya `LogNotifikasi` welcome gagal) dan `$penyewaDirty` (punya `Tagihan` pending). Menghapus `$penyewaDirty` gagal dengan flash error dan kedua tabel tetap ada; menghapus `$penyewaClean` sukses dengan soft delete di `penyewa` dan `users`, serta hard delete pada `log_notifikasi`.
- Fungsi: Menguji proteksi riwayat penagihan dan strategi penghapusan bertingkat (soft delete akun + bersih-bersih log).
- Kegunaan: Melindungi laporan keuangan dari penghapusan penyewa yang pernah ditagih, sambil tetap mengizinkan admin menghapus salah input pendaftaran yang belum punya tagihan.
- Manfaat & Dampak: Log notifikasi yang ikut terhapus memastikan tidak ada baris log yatim saat penyewa bersih dihapus.

#### Baris 357-454: Siklus `harga_sewa` individual vs kenaikan harga kamar di `BillingService`
```php
    public function test_tenant_harga_sewa_lifecycle_and_billing(): void
    {
        // 1. Register tanpa harga_sewa -> default ke harga_bulan kamar 1000000 (baris 363-381)
        // 2. Buat $kamar2 (harga_bulan 1500000), register $penyewaCustom dengan harga_sewa 1200000 (baris 385-412)
        // 3. Update $penyewaCustom harga_sewa menjadi 1100000 (baris 415-434)

        // 4. Change the room's price globally, and trigger BillingService.
        // The generated bill should use the tenant's individual harga_sewa, not the room's global price.
        $kamar2->update(['harga_bulan' => 2000000]); // Raised globally
        
        // Advance time to next month so that generateTagihanBulanan creates a new tagihan record
        \Illuminate\Support\Carbon::setTestNow(\Illuminate\Support\Carbon::now()->addMonth());

        $billingService = app(\App\Services\BillingService::class);
        $billingService->generateTagihanBulanan();

        // Reset Carbon test now
        \Illuminate\Support\Carbon::setTestNow();

        // Check the latest created Tagihan for this tenant
        $tagihan = Tagihan::where('penyewa_id', $penyewaCustom->id)->orderBy('id', 'desc')->first();
        $this->assertNotNull($tagihan);
        // It should match $penyewaCustom->harga_sewa (1100000), not the new room price (2000000)
        $this->assertEquals(1100000, (int)$tagihan->nominal_pokok);
    }
```
- Arti: Menguji empat langkah berurutan: (1) daftar tanpa `harga_sewa` mengambil default Rp1.000.000 dari kamar; (2) daftar dengan harga kustom Rp1.200.000 di kamar Rp1.500.000; (3) update `harga_sewa` ke Rp1.100.000; (4) menaikkan `harga_bulan` kamar secara global ke Rp2.000.000, memajukan jam `Carbon::setTestNow()` satu bulan, menjalankan `BillingService::generateTagihanBulanan()`, lalu memastikan tagihan baru tetap Rp1.100.000 (bukan Rp2.000.000).
- Fungsi: `Carbon::setTestNow()` memanipulasi waktu sistem di dalam PHP sehingga tagihan bulan berikutnya bisa dibuat, lalu `setTestNow()` tanpa argumen mengembalikan jam ke waktu nyata.
- Kegunaan: Mengunci harga kontrak masing-masing penghuni lama agar tidak ikut melonjak otomatis saat pengelola menaikkan tarif kamar untuk penghuni baru.
- Manfaat & Dampak: Catatan kecil, kalau terjadi exception sebelum baris 447, `setTestNow()` tidak sempat dipanggil ulang (sebaiknya dibungkus `try/finally`, meski Laravel `TestCase` terbaru umumnya ikut mereset `Carbon` di `tearDown`).

#### Baris 456-539: Ekspor PDF dan CSV penyewa (tunggal dan filter gabungan)
```php
    public function test_admin_can_export_penyewa_pdf(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.penyewa.exportPdf', ['status' => 'aktif']));

        $response->assertStatus(200);
        $response->assertHeader('Content-Type', 'application/pdf');
        $this->assertStringContainsString('attachment', $response->headers->get('Content-Disposition'));
        $this->assertStringContainsString('laporan-penyewa-', $response->headers->get('Content-Disposition'));
    }

    public function test_admin_can_export_penyewa_csv(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.penyewa.exportCsv', ['status' => 'aktif']));

        $response->assertStatus(200);
        $response->assertHeader('Content-Type', 'text/csv; charset=utf-8');
        $this->assertStringContainsString('attachment', $response->headers->get('Content-Disposition'));
        $this->assertStringContainsString('laporan-penyewa-', $response->headers->get('Content-Disposition'));
        
        $content = $response->streamedContent();
        $this->assertStringContainsString("\xEF\xBB\xBF", $content); // UTF-8 BOM
        $this->assertStringContainsString('LAPORAN DATA PENYEWA KOST', $content);
    }

    public function test_admin_can_export_penyewa_with_combined_filters(): void
    {
        // ... buat kamar 888, user 'Penyewa Unik Ekspor', penyewa aktif (baris 494-522) ...

        // PDF export with combined filter
        $responsePdf = $this->actingAs($this->admin)
            ->get(route('admin.penyewa.exportPdf', ['search' => 'Penyewa Unik Ekspor', 'status' => 'aktif']));
        $responsePdf->assertStatus(200);
        $responsePdf->assertHeader('Content-Type', 'application/pdf');

        // CSV export with combined filter
        $responseCsv = $this->actingAs($this->admin)
            ->get(route('admin.penyewa.exportCsv', ['search' => 'Penyewa Unik Ekspor', 'status' => 'aktif']));
        $responseCsv->assertStatus(200);
        
        $content = $responseCsv->streamedContent();
        $this->assertStringContainsString('Penyewa Unik Ekspor', $content);
        $this->assertStringContainsString('Kamar 888', $content);
    }
}
```
- Arti: Mengecek ekspor PDF (`laporan-penyewa-`), ekspor CSV (UTF-8 BOM dan judul `LAPORAN DATA PENYEWA KOST`), serta ekspor PDF/CSV dengan filter gabungan `search` dan `status` yang menampilkan `Penyewa Unik Ekspor` dan `Kamar 888`.
- Fungsi: Memverifikasi header `Content-Type`, `Content-Disposition`, serta isi stream CSV.
- Kegunaan: Memberi admin fitur unduh direktori penghuni yang sinkron dengan filter aktif di tabel.
- Manfaat & Dampak: Pengecekan prefix `laporan-penyewa-` (bukan nama persis) mengakomodasi timestamp dinamis pada nama file unduhan.

**Catatan Baris Kritis**
- Baris 97-115: Mengunci pembuatan otomatis `Tagihan` lunas (`harga_sewa + deposit`) dan `Pembayaran` tunai (`cash_confirmed`) saat pendaftaran manual.
- Baris 220 & 263: Menjaga pencegahan double-occupancy saat reaktivasi penyewa nonaktif.
- Baris 441: Pemakaian `Carbon::now()->addMonth()` rawan bergeser bulan (misalnya 31 Januari + 1 bulan = 3 Maret di Carbon 2/3 tanpa `addMonthNoOverflow()`), walau tetap pindah ke bulan berbeda sehingga tagihan baru tetap terbit.

---

## `tests/Feature/AdminPenyewaRefactoredViewsTest.php` (141 baris)

**Konteks File**
File ini adalah regression smoke test untuk empat halaman Blade manajemen penyewa (`index`, `show`, `create`, dan `edit`) setelah proses refactor. Fokusnya bukan pada alur bisnis mutasi data, melainkan memastikan tiap view tetap merender dengan status 200, memakai nama view yang tepat, mempertahankan atribut `data-testid` untuk kebutuhan E2E, dan menyertakan pemanggilan `checkValidity()` pada form agar submit ganda tidak mengunci tombol ketika form HTML5 invalid.

### Bedah Per Baris / Blok Kode

#### Baris 1-30: Namespace, impor atribut `#[Test]`, dan `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;

class AdminPenyewaRefactoredViewsTest extends TestCase
{
    use RefreshDatabase;

    protected User $admin;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);
    }
```
- Arti: Mengimpor model `Kamar`, `Penyewa`, `User`, trait `RefreshDatabase`, dan atribut PHPUnit 10+ `#[Test]`, lalu menyiapkan satu akun admin di `setUp()`.
- Fungsi: Menjalankan migrasi bersih dan membuat properti `$this->admin` sebelum setiap method.
- Kegunaan: Menyiapkan sesi login admin untuk merender keempat view Blade penyewa.
- Manfaat & Dampak: Properti diberi visibility `protected` dan atribut `#[Test]` dipakai sebagai pengganti prefix `test_` pada nama method.

#### Baris 32-42: Test view `index` dan keberadaan `data-testid`
```php
    #[Test]
    public function admin_can_view_penyewa_index_page_with_flash_component_and_test_ids()
    {
        $response = $this->actingAs($this->admin)->get(route('admin.penyewa.index'));

        $response->assertStatus(200);
        $response->assertViewIs('admin.penyewa.index');
        $response->assertSee('Daftar Penyewa Kost');
        $response->assertSee('data-testid="search-input"', false);
        $response->assertSee('data-testid="tenant-table"', false);
    }
```
- Arti: Membuka `admin.penyewa.index` sebagai admin dan memastikan view yang dipakai adalah `admin.penyewa.index`, judul tampil, serta atribut `data-testid="search-input"` dan `data-testid="tenant-table"` ada di HTML mentah.
- Fungsi: Parameter kedua `false` mencegah tanda kutip ganda pada atribut HTML di-escape saat dicocokkan.
- Kegunaan: Menjaga selector stabil yang dipakai oleh test browser/Playwright/Dusk agar tidak ikut terhapus saat merapikan markup Blade.
- Manfaat & Dampak: Kalau seseorang mengganti komponen input atau tabel tanpa menyalin `data-testid`, test ini langsung memberi peringatan.

#### Baris 44-86: Test view `show` profil penyewa
```php
    #[Test]
    public function show_view_renders_eager_loaded_tagihan_count_without_direct_db_query()
    {
        $user = User::create([
            'nama' => 'Penyewa Test',
            'email' => 'penyewa@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'terisi',
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'nama_wali' => 'Wali Test',
            'no_wali' => '081234567890',
            'tanggal_masuk' => '2026-01-01',
            'tipe_sewa' => 'bulanan',
            'durasi' => 6,
            'harga_sewa' => 1000000,
            'deposit' => 1000000,
            'status' => 'aktif',
        ]);

        $response = $this->actingAs($this->admin)->get(route('admin.penyewa.show', $penyewa->id));

        $response->assertStatus(200);
        $response->assertViewIs('admin.penyewa.show');
        $response->assertSee('Detail Profil Penyewa');
        $response->assertSee('1234567890123456');
        $response->assertSee('Wali Test');
    }
```
- Arti: Membuat user, kamar, dan penyewa aktif, lalu membuka halaman detail penyewa dan mengecek view `admin.penyewa.show` beserta judul, NIK, dan nama wali.
- Fungsi: Memastikan halaman detail merender tanpa error setelah refactor pemindahan query dari Blade ke controller.
- Kegunaan: Menguji tampilan profil penyewa di panel admin.
- Manfaat & Dampak: Meski nama method menyebut `without_direct_db_query`, di dalam test tidak ada pemanggilan `DB::enableQueryLog()` atau `assertQueryCount`; artinya test hanya membuktikan halaman tetap render normal setelah refactor.

#### Baris 88-141: Test view `create` dan `edit` dengan guard `checkValidity()`
```php
    #[Test]
    public function create_view_renders_safe_submit_form_and_flash_component()
    {
        $response = $this->actingAs($this->admin)->get(route('admin.penyewa.create'));

        $response->assertStatus(200);
        $response->assertViewIs('admin.penyewa.create');
        $response->assertSee('Form Registrasi Penyewa');
        $response->assertSee('checkValidity()', false);
    }

    #[Test]
    public function edit_view_renders_safe_submit_form_and_flash_component()
    {
        $user = User::create([
            'nama' => 'Penyewa Edit',
            'email' => 'edit@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567893',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'terisi',
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '9876543210987654',
            'nama_wali' => 'Wali Edit',
            'no_wali' => '081987654321',
            'tanggal_masuk' => '2026-01-01',
            'tipe_sewa' => 'bulanan',
            'durasi' => 6,
            'harga_sewa' => 1000000,
            'deposit' => 1000000,
            'status' => 'aktif',
        ]);

        $response = $this->actingAs($this->admin)->get(route('admin.penyewa.edit', $penyewa->id));

        $response->assertStatus(200);
        $response->assertViewIs('admin.penyewa.edit');
        $response->assertSee('Form Edit Data Penyewa');
        $response->assertSee('checkValidity()', false);
    }
}
```
- Arti: Membuka halaman `create` dan `edit` penyewa lalu mengecek nama view, judul form, dan adanya potongan JavaScript `checkValidity()`.
- Fungsi: Memverifikasi handler submit (biasanya Alpine/JS) mengecek validitas form HTML5 sebelum menonaktifkan tombol submit.
- Kegunaan: Mencegah tombol "Simpan" macet disabled ketika admin lupa mengisi satu field `required`.
- Manfaat & Dampak: Memberi jaminan cepat terhadap kedua form tanpa harus menjalankan browser penuh.

**Catatan Baris Kritis**
- Baris 45-86: Nama method mengklaim `renders_eager_loaded_tagihan_count_without_direct_db_query`, tetapi tidak ada assertion jumlah query atau `Model::preventLazyLoading()`; jika di masa depan view kembali memanggil query langsung di Blade, test ini tidak akan mendeteksinya.

---

## `tests/Feature/AdminPenyewaSanitizationTest.php` (125 baris)

**Konteks File**
File ini menguji sanitasi input dan pencegahan alokasi kamar ganda saat admin mendaftarkan penyewa baru melalui `POST admin.penyewa.store`. `Queue::fake()` dipakai di kedua method agar job notifikasi welcome atau email pendaftaran tidak ikut dieksekusi.

### Bedah Per Baris / Blok Kode

#### Baris 1-40: Namespace, impor `Queue`, dan `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;
use Tests\TestCase;

class AdminPenyewaSanitizationTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private Kamar $kamar;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '6281234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);
    }
```
- Arti: Membuat admin dengan `no_hp` berformat `62...` dan satu kamar 101 `tersedia` sebelum tiap method test.
- Fungsi: Menyiapkan aktor dan target kamar bersih di database.
- Kegunaan: Menjadi fixture kedua skenario sanitasi dan duplikasi kamar.
- Manfaat & Dampak: Ringkas dan terfokus hanya pada data yang diperlukan.

#### Baris 42-75: Sanitasi nomor HP/wali ke awalan `62` dan parsing format Rupiah
```php
    public function test_it_sanitizes_phone_numbers_and_forces_62_prefix(): void
    {
        Queue::fake();

        $response = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), [
                'nama' => 'Tenant Baru',
                'email' => 'tenantbaru@example.com',
                'no_hp' => '081234567895', // Starts with 0
                'nik' => '1234567890123456',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Tenant',
                'no_wali' => '+6281234567896', // Has + and 62
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
                'deposit' => '1.000.000', // Format Rupiah
                'harga_sewa' => '1.200.000', // Format Rupiah
            ]);

        $response->assertRedirect(route('admin.penyewa.index'));
        
        // Assert stored user phone number has 62 prefix
        $user = User::where('email', 'tenantbaru@example.com')->first();
        $this->assertNotNull($user);
        $this->assertEquals('6281234567895', $user->no_hp);

        // Assert stored tenant wali phone has 62 prefix and deposit/harga_sewa formatted as float
        $penyewa = $user->penyewa;
        $this->assertNotNull($penyewa);
        $this->assertEquals('6281234567896', $penyewa->no_wali);
        $this->assertEquals(1000000, floatval($penyewa->deposit));
        $this->assertEquals(1200000, floatval($penyewa->harga_sewa));
    }
```
- Arti: Mengirim `no_hp` diawali `0`, `no_wali` diawali `+62`, serta `deposit` dan `harga_sewa` bertitik pemisah ribuan (`1.000.000`, `1.200.000`). Lalu mengecek keempatnya tersimpan bersih sebagai `6281234567895`, `6281234567896`, `1000000`, dan `1200000`.
- Fungsi: Menguji `prepareForValidation()` pada FormRequest atau helper sanitasi controller yang membersihkan non-digit dan menormalkan kode negara.
- Kegunaan: Agar nomor telepon seragam untuk pengiriman WhatsApp Fonnte dan pengecekan `unique`, serta input Rupiah bermasker titik dari UI bisa langsung diproses.
- Manfaat & Dampak: Mencegah admin memasukkan nomor yang sama dua kali dalam format berbeda (`0812...` vs `62812...`) atau menyimpan `1.000.000` terpotong menjadi `1`.

#### Baris 77-125: Pencegahan alokasi kamar ganda
```php
    public function test_it_prevents_duplicate_room_allocations(): void
    {
        Queue::fake();

        // Create tenant manually first to take the room
        $tenantUser = User::create([
            'nama' => 'Tenant Lama',
            'email' => 'tenantlama@example.com',
            'no_hp' => '6281234567890',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
        
        Penyewa::create([
            'user_id' => $tenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1111111111111111',
            'tanggal_masuk' => date('Y-m-d'),
            'nama_wali' => 'Wali Lama',
            'no_wali' => '6281234567899',
            'deposit' => 1000000,
            'harga_sewa' => 1000000,
            'status' => 'aktif',
        ]);
        
        // Update kamar status to terisi
        $this->kamar->update(['status' => 'terisi']);

        // Admin tries to assign another tenant to the same room
        $response = $this->from(route('admin.penyewa.create'))
            ->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), [
                'nama' => 'Tenant Baru',
                'email' => 'tenantbaru@example.com',
                'no_hp' => '081234567895',
                'nik' => '2222222222222222',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Baru',
                'no_wali' => '081234567896',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
            ]);

        $response->assertRedirect(route('admin.penyewa.create'));
        $response->assertSessionHasErrors(['kamar_id']);
    }
}
```
- Arti: Menempatkan `Tenant Lama` di kamar 101 dan mengubah status kamar menjadi `terisi`, lalu mencoba mendaftarkan `Tenant Baru` ke `kamar_id` yang sama dan memastikan server redirect balik ke form `create` dengan error pada `kamar_id`.
- Fungsi: Menguji validasi backend ketersediaan kamar pada `admin.penyewa.store` secara langsung, tanpa bergantung pada filter dropdown HTML di browser.
- Kegunaan: Melindungi dari double-booking saat dua admin membuka form registrasi bersamaan atau saat request dimodifikasi langsung.
- Manfaat & Dampak: Memakai `from(route('admin.penyewa.create'))` memastikan redirect target tepat ke halaman form.

**Catatan Baris Kritis**
- Baris 67 & 72: Normalisasi `no_hp` dan `no_wali` ke prefix `62` jadi prasyarat penting bagi validasi unik dan integrasi Fonnte.
- Baris 122-123: Menutup celah race/manipulasi `kamar_id` pada saat pendaftaran penyewa baru.

---

## `tests/Feature/AdminPortalSecurityAuditPart2Test.php` (211 baris)

**Konteks File**
File ini adalah bagian kedua dari suite audit keamanan portal admin dan guest chat. Ada empat skenario di dalamnya: tamu dilarang mengirim pesan ke thread chat yang sudah `closed` (403), proteksi IDOR lintas-thread saat tamu menyelipkan query `session_token` milik orang lain, eksekusi dua perintah Artisan pruning (`log-notifikasi:clear` dan `chat-guest:prune`) untuk data lebih dari 90 hari, serta normalisasi nomor HP pada update profil admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-54: Namespace, impor, dan `setUp` admin plus dua thread guest chat
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\GuestChatThread;
use App\Models\GuestChatMessage;
use App\Models\LogNotifikasi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Tests\TestCase;

class AdminPortalSecurityAuditPart2Test extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private GuestChatThread $activeThread;
    private GuestChatThread $closedThread;

    protected function setUp(): void
    {
        parent::setUp();

        // Create Admin user
        $this->admin = User::create([
            'nama' => 'Admin Utama',
            'email' => 'admin.kost@gmail.com',
            'password' => bcrypt('AdminPassword123'),
            'no_hp' => '6281233334444',
            'role' => 'admin',
            'is_active' => 1,
            'require_password_change' => false
        ]);

        // Create active chat thread
        $this->activeThread = GuestChatThread::create([
            'session_token' => hash('sha256', 'token-active-123'),
            'name' => 'Penyewa Aktif',
            'no_hp' => '6281299999999',
            'status' => 'active'
        ]);

        // Create closed chat thread
        $this->closedThread = GuestChatThread::create([
            'session_token' => hash('sha256', 'token-closed-456'),
            'name' => 'Penyewa Selesai',
            'no_hp' => '6281288888888',
            'status' => 'closed'
        ]);
    }
```
- Arti: Membuat admin dan dua `GuestChatThread` (`active` dan `closed`) dengan `session_token` disimpan dalam bentuk hash SHA-256.
- Fungsi: Menirukan penyimpanan token aman di produksi (server menyimpan hash, sementara klien memegang plaintext token `token-active-123` / `token-closed-456`).
- Kegunaan: Memberi dua identitas tamu berbeda untuk menguji proteksi thread tertutup dan IDOR.
- Manfaat & Dampak: Hashing SHA-256 memastikan jika isi tabel bocor, penyerang tidak bisa langsung memakai `session_token` mentah dari DB.

#### Baris 56-95: Blokir pesan ke thread tertutup dan proteksi IDOR lintas-thread
```php
    public function test_guest_cannot_send_message_to_closed_chat_thread(): void
    {
        // Use X-Guest-Chat-Token header to bypass cookie encryption issues in feature tests
        $response = $this->withHeader('X-Guest-Chat-Token', 'token-closed-456')
            ->postJson(route('guest-chat.send'), [
                'message' => 'Halo, saya butuh bantuan lagi.'
            ]);

        $response->assertStatus(403);
        $response->assertJsonFragment([
            'success' => false,
            'message' => 'Obrolan ini telah ditutup secara permanen oleh Admin.'
        ]);
    }

    public function test_guest_chat_idor_protection_cross_read(): void
    {
        // Add a message in the closed thread
        GuestChatMessage::create([
            'guest_chat_thread_id' => $this->closedThread->id,
            'sender_type' => 'guest',
            'message' => 'Rahasia Tamu Lain'
        ]);

        // Accessing using active thread header, but trying to query/bypass with closed thread parameter
        $response = $this->withHeader('X-Guest-Chat-Token', 'token-active-123')
            ->getJson(route('guest-chat.messages', ['session_token' => 'token-closed-456']));

        // It should load the messages of the active thread (empty) rather than the closed thread's messages
        $response->assertStatus(200);
        $response->assertJsonMissing([
            'message' => 'Rahasia Tamu Lain'
        ]);
    }
```
- Arti: Test 1 mengirim pesan ke `guest-chat.send` dengan header `X-Guest-Chat-Token: token-closed-456` dan memastikan server menolak dengan 403. Test 2 menaruh pesan rahasia di `closedThread`, lalu memanggil `guest-chat.messages` memakai header `token-active-123` sambil menyisipkan query `?session_token=token-closed-456`, dan memastikan `Rahasia Tamu Lain` tidak ikut keluar.
- Fungsi: Memverifikasi backend membaca identitas thread dari header/cookie terotentikasi, bukan menelan mentah parameter query string `session_token`.
- Kegunaan: Mencegah spam pada obrolan yang sudah ditutup dan mencegah tamu mengintip riwayat chat tamu lain.
- Manfaat & Dampak: Penggunaan `X-Guest-Chat-Token` menghindari kerepotan enkripsi cookie pada PHPUnit tanpa mematikan middleware keamanan lain.

#### Baris 97-189: Pengujian perintah Artisan `log-notifikasi:clear` dan `chat-guest:prune`
```php
    public function test_log_and_chat_guest_pruning_commands(): void
    {
        // ... buat $kamar, $penyewaUser, $penyewa untuk FK (baris 103-136) ...

        // 1. Create a log older than 90 days using raw query to bypass Eloquent timestamp overwrite
        $oldLogId = DB::table('log_notifikasi')->insertGetId([
            'penyewa_id' => $penyewa->id,
            'channel' => 'whatsapp',
            'event' => 'tagihan_baru',
            'status' => 'sukses',
            'pesan' => 'Pesan Lama Sekali',
            'created_at' => now()->subDays(95),
        ]);

        // 2. Create a log newer than 90 days
        $newLogId = DB::table('log_notifikasi')->insertGetId([
            'penyewa_id' => $penyewa->id,
            'channel' => 'whatsapp',
            'event' => 'tagihan_baru',
            'status' => 'sukses',
            'pesan' => 'Pesan Baru',
            'created_at' => now()->subDays(10),
        ]);

        // 3. Create a closed guest chat thread older than 90 days using raw query
        $oldThreadId = DB::table('guest_chat_threads')->insertGetId([
            'session_token' => hash('sha256', 'old-token-789'),
            'name' => 'Guest Lama',
            'no_hp' => '6281233330000',
            'status' => 'closed',
            'created_at' => now()->subDays(95),
            'updated_at' => now()->subDays(95),
        ]);

        DB::table('guest_chat_messages')->insert([
            'guest_chat_thread_id' => $oldThreadId,
            'sender_type' => 'guest',
            'message' => 'Pesan Obrolan Lama',
            'created_at' => now()->subDays(95),
            'updated_at' => now()->subDays(95),
        ]);

        // Run the pruning commands
        $exitCodeClear = Artisan::call('log-notifikasi:clear');
        $exitCodePrune = Artisan::call('chat-guest:prune');

        $this->assertEquals(0, $exitCodeClear);
        $this->assertEquals(0, $exitCodePrune);

        // Verify the old entries are deleted and new ones remain
        $this->assertDatabaseMissing('log_notifikasi', ['id' => $oldLogId]);
        $this->assertDatabaseHas('log_notifikasi', ['id' => $newLogId]);

        $this->assertDatabaseMissing('guest_chat_threads', ['id' => $oldThreadId]);
        $this->assertDatabaseMissing('guest_chat_messages', ['message' => 'Pesan Obrolan Lama']);
    }
```
- Arti: Menyisipkan log notifikasi berusia 95 hari dan 10 hari, serta thread chat tertutup berusia 95 hari beserta pesannya memakai `DB::table()->insertGetId()`, lalu menjalankan `Artisan::call('log-notifikasi:clear')` dan `Artisan::call('chat-guest:prune')`, mengecek exit code `0`, dan memastikan hanya data berusia >90 hari yang terhapus (termasuk cascade ke `guest_chat_messages`).
- Fungsi: Query builder langsung melewati mutator timestamp Eloquent sehingga `created_at` dan `updated_at` mundur 95 hari tersimpan persis.
- Kegunaan: Menguji kebijakan retensi data 90 hari agar database tidak membengkak oleh log dan chat lama.
- Manfaat & Dampak: Sekaligus menguji bahwa log baru (10 hari) tetap utuh dan tidak ikut tersapu.

#### Baris 191-211: Normalisasi nomor HP saat update profil admin
```php
    public function test_admin_phone_number_normalization_on_profile_update(): void
    {
        $response = $this->actingAs($this->admin)
            ->patch(route('admin.profile.update'), [
                'nama' => 'Admin Utama Baru',
                'email' => 'admin.kost@gmail.com',
                'no_hp' => '0812-3456-7890', // dirty format
            ]);

        $response->assertRedirect(route('admin.profile.edit'));
        $response->assertSessionHas('success', 'Profil admin berhasil diperbarui!');

        // Check if DB stored normalized value
        $this->admin->refresh();
        $this->assertEquals('6281234567890', $this->admin->no_hp);
        $this->assertEquals('Admin Utama Baru', $this->admin->nama);
    }
}
```
- Arti: Mengirim `no_hp` berformat tanda hubung `0812-3456-7890` ke `PATCH admin.profile.update`, lalu memastikan nilai di database tersimpan bersih sebagai `6281234567890`.
- Fungsi: Menguji sanitasi karakter pemisah (`-`) dan konversi prefix `0` -> `62` di jalur update profil admin.
- Kegunaan: Memastikan nomor kontak admin konsisten saat dipakai untuk notifikasi sistem atau pengecekan unik.
- Manfaat & Dampak: Melengkapi `AdminProfileTest` yang hanya menguji input `081298765432` tanpa tanda hubung.

**Catatan Baris Kritis**
- Baris 62-95: Menjamin keamanan akses guest chat (blokir kirim ke thread `closed` dan proteksi IDOR lewat manipulasi query parameter `session_token`).
- Baris 177-188: Memastikan kebijakan pruning 90 hari berjalan bersih tanpa menghapus data yang masih baru.

---

## `tests/Feature/AdminPortalSecurityAuditTest.php` (184 baris)

**Konteks File**
File ini adalah bagian pertama dari suite audit keamanan portal admin. Ada tiga isu spesifik yang diuji: verifikasi signature SHA-512 webhook Midtrans saat `gross_amount` dikirim sebagai angka bulat `150000` (bukan string `"150000.00"`), batas maksimum durasi paket promo di pengaturan situs (`bulanan` maks 12, `mingguan` maks 8), serta soft delete penyewa ber-NIK 16 digit yang menempelkan sufiks `_deleted_` tanpa meledak karena kolom kependekan (truncation error).

### Bedah Per Baris / Blok Kode

#### Baris 1-32: Namespace, impor, dan `setUp` admin
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Setting;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminPortalSecurityAuditTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;

    protected function setUp(): void
    {
        parent::setUp();

        // Create Admin user
        $this->admin = User::create([
            'nama' => 'Admin Utama',
            'email' => 'admin.kost@gmail.com',
            'password' => bcrypt('AdminPassword123'),
            'no_hp' => '6281233334444',
            'role' => 'admin',
            'is_active' => 1,
            'require_password_change' => false
        ]);
    }
```
- Arti: Menyiapkan kelas test audit bagian 1 dengan `RefreshDatabase` dan satu akun admin aktif.
- Fungsi: Menyediakan sesi admin untuk test pengaturan promo dan penghapusan penyewa.
- Kegunaan: Fixture ringan bagi ketiga test keamanan dan integritas data di bawahnya.
- Manfaat & Dampak: `Setting` diimpor pada baris 8 meski tidak dipanggil langsung (tidak mengganggu eksekusi PHP).

#### Baris 34-54: Verifikasi signature webhook Midtrans untuk mismatch desimal
```php
    public function test_midtrans_webhook_signature_verification_handles_decimal_mismatch(): void
    {
        config(['midtrans.server_key' => 'dummy-midtrans-key-123']);

        // Midtrans computes signature with 2 decimal places (e.g. "150000.00")
        $expectedSignature = hash('sha512', 'order-abc-123' . '200' . '150000.00' . 'dummy-midtrans-key-123');

        // Test sending with whole number float (150000) - signature should still match!
        $response = $this->postJson(route('api.midtrans.callback'), [
            'order_id' => 'order-abc-123',
            'status_code' => '200',
            'gross_amount' => 150000, // Sends as integer
            'signature_key' => $expectedSignature
        ]);

        // It should NOT return 403 Forbidden (mismatch signature)
        $response->assertStatus(404); // 404 is acceptable since the order_id doesn't exist in DB
    }
```
- Arti: Menyetel `midtrans.server_key` sementara, menghitung `signature_key` SHA-512 menggunakan `'150000.00'`, lalu mengirim callback JSON dengan `'gross_amount' => 150000` (integer) dan memastikan server melewati pemeriksaan signature (mengembalikan 404 karena `order-abc-123` tidak ada, bukan 403 mismatch).
- Fungsi: Menguji normalisasi `number_format(..., 2, '.', '')` atau fallback signature di controller webhook Midtrans.
- Kegunaan: Mencegah webhook pembayaran asli tertolak 403 hanya karena serializer JSON/proxy mengubah `"150000.00"` menjadi `150000`.
- Manfaat & Dampak: Status 404 jadi bukti paling bersih bahwa pengecekan signature lolos tanpa perlu menyiapkan dummy order penuh.

#### Baris 56-122: Validasi batas durasi paket promo di `admin.settings.update`
```php
    public function test_promo_package_validation_limits(): void
    {
        // 1. Bulanan: max 12 (13 should fail)
        $response = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), [
                // ... seluruh field wajib setting situs: logo_text, logo_icon, hero_*, contact_*, google_maps_embed, bank_*, about_* (baris 64-82) ...
                'promo_pkg1_name' => 'Promo Bulanan',
                'promo_pkg1_type' => 'bulanan',
                'promo_pkg1_duration' => 13, // Over limit 12!
                'promo_pkg1_discount' => 10,
                'promo_pkg1_desc' => 'Diskon sewa bulanan',
            ]);

        $response->assertSessionHasErrors('promo_pkg1_duration');

        // 2. Mingguan: max 8 (9 should fail)
        $response2 = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), [
                // ... seluruh field wajib setting situs yang sama (baris 95-113) ...
                'promo_pkg1_name' => 'Promo Mingguan',
                'promo_pkg1_type' => 'mingguan',
                'promo_pkg1_duration' => 9, // Over limit 8!
                'promo_pkg1_discount' => 5,
                'promo_pkg1_desc' => 'Diskon sewa mingguan',
            ]);

        $response2->assertSessionHasErrors('promo_pkg1_duration');
    }
```
- Arti: Mengirim form penuh `admin.settings.update` (mencakup field wajib `logo_text`, `logo_icon`, `hero_*`, `contact_*`, `google_maps_embed`, `bank_*`, `about_*`) sebanyak dua kali: pertama dengan `promo_pkg1_type = 'bulanan'` dan `promo_pkg1_duration = 13` (melebihi batas 12), kedua dengan `promo_pkg1_type = 'mingguan'` dan `promo_pkg1_duration = 9` (melebihi batas 8). Keduanya harus gagal dengan error pada `promo_pkg1_duration`.
- Fungsi: Menguji aturan validasi kondisional berdasarkan tipe promo pada controller/FormRequest settings.
- Kegunaan: Mencegah admin tak sengaja memasang promo durasi absurd yang mengacaukan perhitungan diskon reservasi.
- Manfaat & Dampak: Semua field wajib lain diisi valid agar error benar-benar terisolasi pada `promo_pkg1_duration`.

#### Baris 124-184: Soft delete penyewa ber-NIK 16 digit dengan sufiks `_deleted_`
```php
    public function test_tenant_soft_delete_with_long_nik_does_not_truncate(): void
    {
        // ... buat $kamar A101, $penyewaUser (email penyewa@gmail.com, no_hp 628987654321, nik 1234567890123555), dan $penyewa (baris 130-165) ...

        // 4. Send DELETE request to soft delete the tenant
        $response = $this->actingAs($this->admin)
            ->delete(route('admin.penyewa.destroy', $penyewa->id));

        $response->assertRedirect(route('admin.penyewa.index'));
        $response->assertSessionHas('success', 'Penyewa berhasil dihapus.');

        // 5. Verify databases: they must be soft deleted and contain the appended suffix without error
        $deletedPenyewa = Penyewa::onlyTrashed()->find($penyewa->id);
        $this->assertNotNull($deletedPenyewa);
        $this->assertStringContainsString('1234567890123555_deleted_', $deletedPenyewa->nik);

        $deletedUser = User::onlyTrashed()->find($penyewaUser->id);
        $this->assertNotNull($deletedUser);
        $this->assertStringContainsString('628987654321_deleted_', $deletedUser->no_hp);
        $this->assertStringContainsString('penyewa@gmail.com_deleted_', $deletedUser->email);
    }
}
```
- Arti: Membuat penyewa dengan NIK 16 digit `1234567890123555`, lalu menghapusnya lewat `DELETE admin.penyewa.destroy`. Kemudian memeriksa via `onlyTrashed()` bahwa `nik`, `no_hp`, dan `email` telah diberi akhiran `_deleted_` (biasanya diikuti timestamp) tanpa error `Data too long for column`.
- Fungsi: Menguji dua hal sekaligus: migrasi pelebaran panjang kolom `nik`/`no_hp`/`email` (sebelumnya `VARCHAR(16)` akan error saat ditambah `_deleted_...`) dan mekanisme pelepasan constraint `UNIQUE` agar NIK/email/HP yang sama bisa mendaftar ulang di kemudian hari.
- Kegunaan: Mendukung skenario mantan penyewa atau salah input yang dihapus lalu didaftarkan kembali.
- Manfaat & Dampak: Tanpa sufiks `_deleted_`, soft delete pada kolom berindeks unik akan memblokir pendaftaran ulang orang yang sama.

**Catatan Baris Kritis**
- Baris 37-54: Menjaga verifikasi signature SHA-512 Midtrans tetap kompatibel saat `gross_amount` datang sebagai integer; jangan lupa webhook harus tetap menolak `signature_key` palsu dengan 403 (yang umumnya diuji di klaster API).
- Baris 175-182: Memverifikasi pelepasan constraint `UNIQUE` saat soft delete tidak memicu truncation error (catatan: bila test dijalankan di SQLite, SQLite tidak menegakkan batas panjang `VARCHAR`, sehingga bug truncation hanya benar-benar teruji ketika suite jalan di MySQL/MariaDB strict mode).

---

## `tests/Feature/AdminProfileTest.php` (223 baris)

**Konteks File**
File ini menguji halaman pengaturan akun admin (`admin.profile.edit` dan `admin.profile.update`) melalui 9 method test. Cakupannya meliputi akses halaman, penolakan guest/penyewa, update profil tanpa mengganti password, update profil dengan mengganti password, validasi domain email wajib `@gmail.com`, validasi format nomor HP Indonesia, validasi unik email dan nomor HP terhadap user lain, rendering aman saat `updated_at` bernilai `null`, serta validasi kecocokan `password_confirmation`.

### Bedah Per Baris / Blok Kode

#### Baris 1-51: Namespace, impor `Hash`, dan `setUp` tiga user
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Hash;
use Tests\TestCase;

class AdminProfileTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $penyewa;
    private User $otherUser;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Asep',
            'email' => 'asri-asep@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '6281234567890',
            'role' => 'admin',
            'is_active' => 1,
            'require_password_change' => 0,
        ]);

        $this->penyewa = User::create([
            'nama' => 'Penyewa Kost',
            'email' => 'penyewa@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '6281234567891',
            'role' => 'penyewa',
            'is_active' => 1,
            'require_password_change' => 0,
        ]);

        $this->otherUser = User::create([
            'nama' => 'User Lain',
            'email' => 'userlain@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '6281234567892',
            'role' => 'penyewa',
            'is_active' => 1,
            'require_password_change' => 0,
        ]);
    }
```
- Arti: Membuat tiga user: `$this->admin` (subjek utama), `$this->penyewa` (untuk tes 403), dan `$this->otherUser` (untuk tes bentrok email/no_hp unik).
- Fungsi: Menyiapkan seluruh akun dengan `require_password_change => 0` dan `password` yang diketahui (`password123`) agar `Hash::check` bisa diverifikasi.
- Kegunaan: Fixture bersama bagi 9 method test profil admin.
- Manfaat & Dampak: Semua email sudah memakai `@gmail.com` menyesuaikan aturan domain aplikasi.

#### Baris 53-73: Akses halaman edit profil dan proteksi guest/penyewa
```php
    public function test_admin_can_access_profile_edit_page(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.profile.edit'));

        $response->assertStatus(200);
        $response->assertSee('Pengaturan Akun');
        $response->assertSee($this->admin->email);
    }

    public function test_guest_and_tenant_cannot_access_profile_edit_page(): void
    {
        // Guest redirect
        $response = $this->get(route('admin.profile.edit'));
        $response->assertRedirect(route('admin.login'));

        // Tenant forbidden
        $response = $this->actingAs($this->penyewa)
            ->get(route('admin.profile.edit'));
        $response->assertStatus(403);
    }
```
- Arti: Mengecek admin mendapat 200 dengan teks `Pengaturan Akun` dan emailnya sendiri; guest dilempar ke `admin.login`; penyewa ditolak 403.
- Fungsi: Menguji rendering form profil serta middleware autentikasi dan role.
- Kegunaan: Memastikan profil admin hanya bisa diakses oleh admin.
- Manfaat & Dampak: Pengecekan `$this->admin->email` memverifikasi data profil yang sedang login benar-benar ter-bind ke form.

#### Baris 75-119: Update profil tanpa password dan dengan password baru
```php
    public function test_admin_can_update_profile_info_without_password(): void
    {
        $payload = [
            'nama' => 'Asep Update',
            'email' => 'asep-baru@gmail.com',
            'no_hp' => '081298765432',
        ];

        $response = $this->actingAs($this->admin)
            ->from(route('admin.profile.edit'))
            ->patch(route('admin.profile.update'), $payload);

        $response->assertRedirect(route('admin.profile.edit'));
        $response->assertSessionHas('success', 'Profil admin berhasil diperbarui!');

        $this->admin->refresh();
        $this->assertEquals('Asep Update', $this->admin->nama);
        $this->assertEquals('asep-baru@gmail.com', $this->admin->email);
        $this->assertEquals('6281298765432', $this->admin->no_hp);
        $this->assertTrue(Hash::check('password123', $this->admin->password));
    }

    public function test_admin_can_update_profile_info_with_password(): void
    {
        $payload = [
            'nama' => 'Asep Update',
            'email' => 'asep-baru@gmail.com',
            'no_hp' => '081298765432',
            'password' => 'newPassword123',
            'password_confirmation' => 'newPassword123',
        ];

        $response = $this->actingAs($this->admin)
            ->from(route('admin.profile.edit'))
            ->patch(route('admin.profile.update'), $payload);

        $response->assertRedirect(route('admin.profile.edit'));
        $response->assertSessionHas('success', 'Profil admin berhasil diperbarui!');

        $this->admin->refresh();
        $this->assertEquals('Asep Update', $this->admin->nama);
        $this->assertEquals('asep-baru@gmail.com', $this->admin->email);
        $this->assertEquals('6281298765432', $this->admin->no_hp);
        $this->assertTrue(Hash::check('newPassword123', $this->admin->password));
    }
```
- Arti: Test pertama mengubah nama, email, dan `no_hp` (dinormalisasi dari `0812...` ke `62812...`) tanpa mengirim `password`, lalu memastikan hash lama `password123` tetap cocok. Test kedua ikut mengirim `password` + `password_confirmation` dan memastikan hash baru `newPassword123` aktif.
- Fungsi: `Hash::check()` memverifikasi password disimpan dalam bentuk ter-hash (bukan plaintext) dan tidak tertimpa `null`/string kosong saat field password dibiarkan kosong.
- Kegunaan: Admin bisa mengganti nama/nomor telepon tanpa harus selalu mengetik ulang sandi baru.
- Manfaat & Dampak: Menjaga dari bug fatal di mana admin terkunci keluar dari akun setelah mengedit email karena kolom `password` tertimpa hash kosong.

#### Baris 121-185: Validasi domain Gmail, format nomor HP, dan keunikan email/HP
```php
    public function test_admin_profile_update_validation_email_must_be_gmail(): void
    {
        $payload = [
            'nama' => 'Asep Update',
            'email' => 'asep@yahoo.com', // Not a gmail address
            'no_hp' => '081298765432',
        ];

        $response = $this->actingAs($this->admin)
            ->from(route('admin.profile.edit'))
            ->patch(route('admin.profile.update'), $payload);

        $response->assertRedirect(route('admin.profile.edit'));
        $response->assertSessionHasErrors('email');

        $this->admin->refresh();
        $this->assertNotEquals('asep@yahoo.com', $this->admin->email);
    }

    public function test_admin_profile_update_validation_no_hp_format(): void
    {
        $payload = [
            'nama' => 'Asep Update',
            'email' => 'asep@gmail.com',
            'no_hp' => '12345', // Invalid Indonesian phone format
        ];

        $response = $this->actingAs($this->admin)
            ->from(route('admin.profile.edit'))
            ->patch(route('admin.profile.update'), $payload);

        $response->assertRedirect(route('admin.profile.edit'));
        $response->assertSessionHasErrors('no_hp');
    }

    public function test_admin_profile_update_validation_unique_email_and_no_hp(): void
    {
        // Email match another user
        $payload = [
            'nama' => 'Asep Update',
            'email' => $this->otherUser->email,
            'no_hp' => '081298765432',
        ];

        $response = $this->actingAs($this->admin)
            ->from(route('admin.profile.edit'))
            ->patch(route('admin.profile.update'), $payload);

        $response->assertRedirect(route('admin.profile.edit'));
        $response->assertSessionHasErrors('email');

        // Phone number match another user
        $payload = [
            'nama' => 'Asep Update',
            'email' => 'asep@gmail.com',
            'no_hp' => $this->otherUser->no_hp,
        ];

        $response = $this->actingAs($this->admin)
            ->from(route('admin.profile.edit'))
            ->patch(route('admin.profile.update'), $payload);

        $response->assertRedirect(route('admin.profile.edit'));
        $response->assertSessionHasErrors('no_hp');
    }
```
- Arti: Tiga skenario penolakan validasi: `asep@yahoo.com` ditolak karena bukan `@gmail.com`, `12345` ditolak karena bukan format nomor HP Indonesia, serta email dan `no_hp` milik `$this->otherUser` ditolak karena duplikat.
- Fungsi: Menguji custom validation rule (domain Gmail, regex/rule nomor HP Indonesia) dan `unique:users` di `AdminProfileController` / FormRequest.
- Kegunaan: Menjaga konsistensi identitas akun di seluruh sistem (termasuk kompatibilitas Google OAuth dan Fonnte).
- Manfaat & Dampak: Mencegah error duplicate key 500 dari database atau bentrok identitas antar akun.

#### Baris 187-223: Guard null `updated_at` dan konfirmasi password tidak cocok
```php
    public function test_admin_profile_page_renders_safely_when_updated_at_is_null(): void
    {
        // Arrange
        $this->admin->updated_at = null;
        $this->admin->saveQuietly();

        // Act
        $response = $this->actingAs($this->admin)
            ->get(route('admin.profile.edit'));

        // Assert
        $response->assertStatus(200);
        $response->assertSee('Belum pernah');
    }

    public function test_admin_profile_update_fails_when_password_confirmation_mismatches(): void
    {
        // Arrange
        $payload = [
            'nama' => 'Admin Test',
            'email' => 'admin-test@gmail.com',
            'no_hp' => '081234567890',
            'password' => 'Password123',
            'password_confirmation' => 'DifferentPassword123',
        ];

        // Act
        $response = $this->actingAs($this->admin)
            ->from(route('admin.profile.edit'))
            ->patch(route('admin.profile.update'), $payload);

        // Assert
        $response->assertRedirect(route('admin.profile.edit'));
        $response->assertSessionHasErrors('password');
    }
}
```
- Arti: Test pertama mengosongkan `updated_at` memakai `saveQuietly()` (tanpa memicu event model) lalu memastikan halaman profil tetap tampil 200 dengan teks `Belum pernah`. Test kedua mengirim `password` dan `password_confirmation` yang berbeda dan memastikan server menolak dengan error di field `password`.
- Fungsi: Menguji null-safe operator/fallback di Blade (`$user->updated_at?->... ?? 'Belum pernah'`) dan aturan validasi `confirmed`.
- Kegunaan: Menghindari crash `Call to a member function diffForHumans() on null` pada akun admin hasil seeding/migrasi manual, sekaligus mencegah salah ketik saat ganti sandi.
- Manfaat & Dampak: Dua test kecil ini menutup edge case yang sangat umum ditemui di produksi.

**Catatan Baris Kritis**
- Baris 94 & 118: Memastikan update profil tanpa password tidak menghapus hash sandi lama, dan update dengan password benar-benar meng-hash sandi baru.

---

## `tests/Feature/AdminRefactoredPaginationTest.php` (269 baris)

**Konteks File**
File ini menguji paginasi dan pencarian pada lima modul admin tambahan yang di-refactor belakangan (melengkapi `AdminPaginationTest`): laporan keuangan (dengan dua paginator independen `page_tagihan` dan `page_pengeluaran` sekaligus cek ringkasan total keseluruhan), ulasan pelanggan (`admin.reviews.index`), keluhan penghuni (`admin.keluhan.index`), daftar thread guest chat via JSON AJAX (`admin.guest-chats.threads`), dan FAQ (`admin.faq.index`).

### Bedah Per Baris / Blok Kode

#### Baris 1-73: Namespace, impor, dan `setUp` empat entity dasar
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pengeluaran;
use App\Models\CustomerReview;
use App\Models\Keluhan;
use App\Models\GuestChatThread;
use App\Models\Faq;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminRefactoredPaginationTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $tenantUser;
    private Kamar $kamar;
    private Penyewa $penyewa;

    protected function setUp(): void
    {
        parent::setUp();

        // 1. Create Admin
        $this->admin = User::create([
            'nama' => 'Admin Asep',
            'email' => 'asri-asep@gmail.com',
            'password' => bcrypt('asriasep48'),
            'no_hp' => '6281234567890',
            'role' => 'admin',
            'require_password_change' => false,
            'is_active' => 1,
        ]);

        // 2. Create Tenant User
        $this->tenantUser = User::create([
            'nama' => 'Tenant Budi',
            'email' => 'tenant-budi@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '6281234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        // 3. Create Kamar
        $this->kamar = Kamar::create([
            'nomor_kamar' => '201',
            'lantai' => 2,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'terisi'
        ]);

        // 4. Create Penyewa
        $this->penyewa = Penyewa::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'aktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Budi',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);
    }
```
- Arti: Mengimpor sembilan model yang terlibat lalu membuat admin, user penyewa, kamar 201, dan penyewa aktif di `setUp()`.
- Fungsi: Menyiapkan aktor dan referensi relasi untuk seluruh lima method test paginasi di bawahnya.
- Kegunaan: Mempermudah pembuatan data `Tagihan` dan `Keluhan` yang butuh foreign key ke `kamar` dan `penyewa`.
- Manfaat & Dampak: Seperti `AdminDashboardDeepTest` dan `AdminPaginationTest`, file ini juga memuat kredensial hardcoded `asri-asep@gmail.com` / `asriasep48`.

#### Baris 75-140: Dual paginator independen dan total keseluruhan pada laporan keuangan
```php
    public function test_admin_laporan_keuangan_pagination_and_overall_summary(): void
    {
        // Create 15 unique tenant users, tenants and tagihan records (lunas) in June 2026 to see total masuk overall sum
        for ($i = 1; $i <= 15; $i++) {
            $user = User::create([
                'nama' => 'Penyewa Ke-' . $i,
                'email' => 'penyewa' . $i . '@example.com',
                'password' => bcrypt('password123'),
                'no_hp' => '628999999' . sprintf('%03d', $i),
                'role' => 'penyewa',
                'is_active' => 1,
            ]);

            $penyewa = Penyewa::create([
                'user_id' => $user->id,
                'kamar_id' => $this->kamar->id,
                'nik' => '1234567890123' . sprintf('%03d', $i),
                'tanggal_masuk' => date('Y-m-d'),
                'status' => 'aktif',
                'no_wali' => '081234567890',
                'nama_wali' => 'Wali Dummy',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
            ]);

            Tagihan::create([
                'penyewa_id' => $penyewa->id,
                'order_id' => 'TGH-LPR-' . $i,
                'periode_bulan' => 6,
                'periode_tahun' => 2026,
                'tanggal_tagihan' => '2026-06-01',
                'tanggal_jatuh_tempo' => '2026-06-10',
                'nominal_pokok' => 100000,
                'nominal_total' => 100000,
                'status' => 'lunas',
            ]);
        }

        // Create 12 pengeluaran records (nominal 50000 each)
        for ($i = 1; $i <= 12; $i++) {
            Pengeluaran::create([
                'tanggal_pengeluaran' => '2026-06-02',
                'nama_pengeluaran' => 'Pengeluaran Ke-' . $i,
                'kategori' => 'operasional',
                'nominal' => 50000,
                'keterangan' => 'Keterangan ' . $i
            ]);
        }

        $response = $this->actingAs($this->admin)
            ->get(route('admin.laporan.index', ['bulan' => 6, 'tahun' => 2026]));

        $response->assertStatus(200);

        // Verify overall summaries (Total Pemasukan: 1.5M, Total Pengeluaran: 600k, Saldo: 900k)
        $response->assertViewHas('totalMasuk', 1500000);
        $response->assertViewHas('totalKeluar', 600000);
        $response->assertViewHas('saldoBersih', 900000);

        // Verify independent pagination page parameters exist in HTML
        $response->assertSee('page_tagihan=2');
        $response->assertSee('page_pengeluaran=2');
    }
```
- Arti: Membuat 15 tagihan lunas (masing-masing Rp100.000 -> total Rp1.500.000) dan 12 pengeluaran (masing-masing Rp50.000 -> total Rp600.000) pada Juni 2026. Lalu mengecek tiga angka view (`totalMasuk` 1.500.000, `totalKeluar` 600.000, `saldoBersih` 900.000) dan dua parameter halaman terpisah (`page_tagihan=2` dan `page_pengeluaran=2`).
- Fungsi: Membuktikan bahwa agregasi `SUM()` dihitung dari seluruh query sebelum `paginate()`, bukan dari 10 baris di halaman aktif saja (kalau salah hitung, `totalMasuk` bakal jadi 1.000.000 dan `totalKeluar` 500.000).
- Kegunaan: Halaman laporan memiliki dua tabel (tagihan dan pengeluaran) sekaligus; menamai parameter halaman secara terpisah membuat klik "Next" di tabel tagihan tidak ikut memindah halaman tabel pengeluaran.
- Manfaat & Dampak: Menangkap dua bug klasik sekaligus: salah hitung total akibat paginasi dan tabrakan parameter `?page=` antar dua tabel.

#### Baris 142-207: Paginasi dan pencarian modul `CustomerReview` dan `Keluhan`
```php
    public function test_admin_customer_reviews_pagination_and_search(): void
    {
        // Create 12 reviews
        for ($i = 1; $i <= 12; $i++) {
            CustomerReview::create([
                'nama' => ($i === 5) ? 'Reviewer Khusus' : 'Pelanggan Ke-' . $i,
                'pekerjaan' => 'Penyewa',
                'bintang' => 5,
                'ulasan' => 'Ulasan Kost Asri ' . $i,
            ]);
        }

        $response = $this->actingAs($this->admin)
            ->get(route('admin.reviews.index'));

        $response->assertStatus(200);
        // Verify pagination (limit 10)
        $response->assertSee('Showing');
        $response->assertSee('10');
        $response->assertSee('12');
        $response->assertSee('?page=2');

        // Test search
        $responseSearch = $this->actingAs($this->admin)
            ->get(route('admin.reviews.index', ['search' => 'Khusus']));
        $responseSearch->assertStatus(200);
        $responseSearch->assertSee('Reviewer Khusus');
        $responseSearch->assertDontSee('Pelanggan Ke-1');
    }

    public function test_admin_keluhan_pagination_and_search(): void
    {
        // Create 12 keluhan
        for ($i = 1; $i <= 12; $i++) {
            Keluhan::create([
                'penyewa_id' => $this->penyewa->id,
                'judul' => ($i === 7) ? 'Keluhan Kamar Bocor Khusus' : 'Masalah Air Ke-' . $i,
                'kategori' => 'kamar',
                'deskripsi' => 'Deskripsi keluhan ' . $i,
                'status' => 'pending',
            ]);
        }

        $response = $this->actingAs($this->admin)
            ->get(route('admin.keluhan.index'));

        $response->assertStatus(200);
        // Verify pagination (limit 10)
        $response->assertSee('Showing');
        $response->assertSee('10');
        $response->assertSee('12');
        $response->assertSee('?page=2');

        // Test search
        $responseSearch = $this->actingAs($this->admin)
            ->get(route('admin.keluhan.index', ['search' => 'Bocor']));
        $responseSearch->assertStatus(200);
        $responseSearch->assertSee('Keluhan Kamar Bocor Khusus');
        $responseSearch->assertDontSee('Masalah Air Ke-1');
    }
```
- Arti: Masing-masing membuat 12 baris (`CustomerReview` dan `Keluhan`), mengecek limit paginasi 10 (`?page=2`), lalu mengetes parameter `search` (`Khusus` dan `Bocor`) agar hanya entri yang cocok tampil.
- Fungsi: Memverifikasi paginasi HTML dan filter pencarian server-side pada dua modul manajemen konten/layanan.
- Kegunaan: Menjaga halaman ulasan dan tiket keluhan tetap ringan dan gampang dicari admin.
- Manfaat & Dampak: Pemakaian `assertDontSee` memastikan baris pertama yang tidak cocok benar-benar tersaring.

#### Baris 209-269: Paginasi JSON thread guest chat dan modul FAQ
```php
    public function test_admin_guest_chats_threads_ajax_pagination(): void
    {
        // Create 12 guest chat threads
        for ($i = 1; $i <= 12; $i++) {
            GuestChatThread::create([
                'name' => 'Guest Ke-' . $i,
                'no_hp' => '08123456789' . $i,
                'session_token' => 'token-' . $i,
                'status' => 'active',
            ]);
        }

        $response = $this->actingAs($this->admin)
            ->json('GET', route('admin.guest-chats.threads'));

        $response->assertStatus(200);

        // Verify JSON contains standard pagination keys
        $threadsData = $response->json('threads');
        $this->assertEquals(1, $threadsData['current_page']);
        $this->assertEquals(2, $threadsData['last_page']);
        $this->assertCount(10, $threadsData['data']);
        $this->assertEquals(12, $threadsData['total']);
    }

    public function test_admin_faq_pagination_and_search(): void
    {
        // Create 12 FAQ entries
        for ($i = 1; $i <= 12; $i++) {
            Faq::create([
                'pertanyaan' => ($i === 8) ? 'Apakah bisa bayar harian khusus?' : 'Pertanyaan Ke-' . $i,
                'jawaban' => 'Jawaban Ke-' . $i,
                'urutan' => $i,
                'is_active' => true,
            ]);
        }

        $response = $this->actingAs($this->admin)
            ->get(route('admin.faq.index'));

        $response->assertStatus(200);
        // Verify pagination (limit 10)
        $response->assertSee('Showing');
        $response->assertSee('10');
        $response->assertSee('12');
        $response->assertSee('?page=2');

        // Test search
        $responseSearch = $this->actingAs($this->admin)
            ->get(route('admin.faq.index', ['search' => 'harian']));
        $responseSearch->assertStatus(200);
        $responseSearch->assertSee('Apakah bisa bayar harian khusus?');
        $responseSearch->assertDontSee('Pertanyaan Ke-1');
    }
}
```
- Arti: Test guest chat membuat 12 thread, memanggil `GET admin.guest-chats.threads` sebagai JSON, lalu mengecek objek `threads` memiliki `current_page = 1`, `last_page = 2`, `data` berisi 10 item, dan `total = 12`. Test FAQ membuat 12 entri, mengecek limit 10, dan mencari kata `harian`.
- Fungsi: Menguji format paginasi standar Laravel `LengthAwarePaginator` di dalam key JSON `threads` serta paginasi HTML + search untuk FAQ.
- Kegunaan: Workspace live chat admin di sisi frontend mengonsumsi metadata `current_page`/`last_page` untuk tombol "Muat lebih banyak" atau pindah halaman, sedangkan FAQ memudahkan admin mengelola daftar pertanyaan umum.
- Manfaat & Dampak: Assertion langsung pada field JSON (`current_page`, `last_page`, `count(data)`, `total`) jauh lebih ketat daripada pengecekan string HTML.

**Catatan Baris Kritis**
- Baris 33-34: Mengandung email `asri-asep@gmail.com` dan password `asriasep48` yang di-hardcode.
- Baris 133-139: Mengunci keakuratan angka ringkasan laporan keuangan (`totalMasuk`, `totalKeluar`, `saldoBersih`) agar tidak terpotong oleh paginasi, plus memastikan kedua paginator memakai query parameter terpisah (`page_tagihan` dan `page_pengeluaran`).

---

## `tests/Feature/AdminReservasiRefactoredViewsTest.php` (142 baris)

**Konteks File**
File ini menguji view dan komponen Blade modul reservasi admin setelah refactor: halaman indeks dengan filter status huruf besar (`PENDING`) dan `search`, halaman detail (`show`) saat relasi user disimulasikan `null`, serta rendering langsung komponen Blade `<x-reservation-status-badge>` untuk tiga status (`pending`, `lunas`, `batal`).

### Bedah Per Baris / Blok Kode

#### Baris 1-29: Namespace, impor, dan `setUp` admin
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\Reservasi;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminReservasiRefactoredViewsTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Test',
            'email' => 'admin_refactor@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567890',
            'role' => 'admin',
            'is_active' => 1,
        ]);
    }
```
- Arti: Membuat satu akun admin bersih dengan `RefreshDatabase` sebelum tiap method test.
- Fungsi: Menyiapkan sesi admin untuk mengakses `admin.reservasi.index` dan `show`.
- Kegunaan: Fixture dasar bagi ketiga test tampilan reservasi.
- Manfaat & Dampak: Sederhana dan terisolasi.

#### Baris 31-74: Render view `index` dengan parameter `status` dan `search`
```php
    public function test_admin_reservasi_index_view_renders_successfully(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1200000,
            'status' => 'tersedia',
        ]);

        $user = User::create([
            'nama' => 'John Doe',
            'email' => 'johndoe@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $reservasi = Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1200000,
            'is_dp' => false,
            'status' => 'pending',
            'order_id' => 'RSV-VIEW-TEST-1',
        ]);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.reservasi.index', ['status' => 'PENDING', 'search' => 'John']));

        $response->assertStatus(200);
        $response->assertSee('Daftar Reservasi Kamar');
        $response->assertSee('RSV-VIEW-TEST-1');
        $response->assertSee('John Doe');
    }
```
- Arti: Membuat reservasi `RSV-VIEW-TEST-1` berstatus `'pending'` (huruf kecil), lalu memanggil `admin.reservasi.index` dengan `status=PENDING` (huruf besar) dan `search=John`, dan memastikan datanya tetap muncul.
- Fungsi: Memverifikasi normalisasi case-insensitive (`strtolower`) pada parameter filter status serta pencarian nama pemesan.
- Kegunaan: Menjaga halaman daftar reservasi tahan terhadap variasi huruf besar/kecil di query string.
- Manfaat & Dampak: Sekaligus menguji bahwa halaman hasil refactor tidak memunculkan error Blade atau variabel undefined.

#### Baris 76-123: Render view `show` saat relasi user disimulasikan `null`
```php
    public function test_admin_reservasi_show_view_renders_safely_when_user_is_null(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '103',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1200000,
            'status' => 'tersedia',
        ]);

        $user = User::create([
            'nama' => 'User Deleted',
            'email' => 'deleted@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567899',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $reservasi = Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1200000,
            'is_dp' => true,
            'nominal_dp' => 360000,
            'nominal_sisa' => 840000,
            'status' => 'dp',
            'order_id' => 'RSV-VIEW-TEST-NULL-USER',
        ]);

        // Simulasikan relasi user bernilai null (misal user terhapus atau bermasalah)
        $reservasi->setRelation('user', null);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.reservasi.show', $reservasi->id));

        $response->assertStatus(200);
        $response->assertSee('Detail Reservasi');
        $response->assertSee('RSV-VIEW-TEST-NULL-USER');
    }
```
- Arti: Membuat reservasi DP, memanggil `$reservasi->setRelation('user', null)` pada instance in-memory, lalu mengirim GET ke `admin.reservasi.show` dan mengecek status 200.
- Fungsi: Berniat menguji apakah view `show` aman terhadap relasi `user` yang `null` (misalnya user sudah di-soft-delete).
- Kegunaan: Mencegah halaman detail reservasi crash 500 saat data pemesan sudah tidak ada.
- Manfaat & Dampak: Ada catatan penting di baris 115: `setRelation('user', null)` hanya mengubah objek `$reservasi` di memori test; saat `get(route('admin.reservasi.show', $reservasi->id))` berjalan, controller memuat ulang `Reservasi` baru dari database sehingga relasi `user` masih terisi `User Deleted` kecuali `$user->delete()` benar-benar dipanggil.

#### Baris 125-142: Pengujian komponen Blade `<x-reservation-status-badge>`
```php
    public function test_status_badge_component_renders_correct_badge_classes(): void
    {
        $viewPending = $this->blade('<x-reservation-status-badge status="pending" />');
        $viewPending->assertSee('admin-badge-warning');
        $viewPending->assertSee('PENDING');

        $viewLunas = $this->blade('<x-reservation-status-badge status="lunas" />');
        $viewLunas->assertSee('admin-badge-success');
        $viewLunas->assertSee('LUNAS');

        $viewBatal = $this->blade('<x-reservation-status-badge status="batal" />');
        $viewBatal->assertSee('admin-badge-danger');
        $viewBatal->assertSee('BATAL');
    }
}
```
- Arti: Me-render langsung komponen Blade `<x-reservation-status-badge>` memakai `$this->blade()` untuk tiga status (`pending`, `lunas`, `batal`) dan memastikan masing-masing memakai kelas CSS (`admin-badge-warning`, `admin-badge-success`, `admin-badge-danger`) serta label huruf kapital.
- Fungsi: Helper `InteractsWithViews::blade()` mengompilasi dan mengeksekusi template Blade terisolasi tanpa melewati router/controller.
- Kegunaan: Menguji komponen UI badge status reservasi yang dipakai ulang di halaman indeks dan detail.
- Manfaat & Dampak: Sangat cepat dijalankan dan langsung menangkap jika ada typo nama kelas warna atau salah pemetaan status.

**Catatan Baris Kritis**
- Baris 115: `$reservasi->setRelation('user', null)` tidak memengaruhi request HTTP berikutnya karena controller me-query ulang `Reservasi` dari DB. Agar benar-benar menguji skenario user `null` (soft-deleted), panggil `$user->delete()` sebelum melakukan `get(...)`.

---

## `tests/Feature/AdminReservasiTest.php` (151 baris)

**Konteks File**
File ini adalah test inti konfirmasi reservasi DP oleh admin (`POST admin.reservasi.konfirmasi`) dengan `Event::fake([ReservasiDikonfirmasi::class])`. Ada tiga skenario: konfirmasi berhasil beserta seluruh efek transisi data (status reservasi, pembuatan `Penyewa`, kamar jadi `terisi`, pembuatan `Tagihan` sisa DP, dan dispatch event `ReservasiDikonfirmasi`), penolakan 403 bagi non-admin, serta validasi input (`nik`, `nama_wali`, `no_wali`).

### Bedah Per Baris / Blok Kode

#### Baris 1-69: Namespace, impor, dan `setUp` reservasi DP
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Events\ReservasiDikonfirmasi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class AdminReservasiTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;
    private Kamar $kamar;
    private Reservasi $reservasiDp;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->user = User::create([
            'nama' => 'Penyewa Dummy',
            'email' => 'penyewa@dummy.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $this->kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        $this->reservasiDp = Reservasi::create([
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1000000,
            'is_dp' => true,
            'nominal_dp' => 300000,
            'nominal_sisa' => 700000,
            'status' => 'dp',
            'order_id' => 'RSV-ADMIN-TEST'
        ]);
    }
```
- Arti: Membuat admin, user penyewa, kamar 101 `tersedia`, dan satu `Reservasi` berstatus `dp` (total Rp1.000.000, DP Rp300.000, sisa Rp700.000).
- Fungsi: Menyiapkan kondisi reservasi siap konfirmasi sebelum tiap method test jalan.
- Kegunaan: Dipakai ulang oleh ketiga method (sukses konfirmasi, 403 non-admin, dan gagal validasi).
- Manfaat & Dampak: Fixture terpusat membuat tiap method test singkat dan gampang dipindai.

#### Baris 71-119: Konfirmasi reservasi berhasil, transisi data, dan dispatch event
```php
    public function test_admin_berhasil_mengonfirmasi_reservasi_dan_memicu_transisi_data(): void
    {
        Event::fake([ReservasiDikonfirmasi::class]);

        $response = $this->actingAs($this->admin)
            ->post(route('admin.reservasi.konfirmasi', $this->reservasiDp->id), [
                'nik' => '1234567890123456',
                'nama_wali' => 'Wali Dummy',
                'no_wali' => '081234567890',
                'catatan_admin' => 'Verifikasi KTP dan berkas berhasil.'
            ]);

        $response->assertRedirect(route('admin.reservasi.index'));
        $response->assertSessionHas('success');

        // Assert Reservasi updated in database
        $this->reservasiDp->refresh();
        $this->assertEquals('dikonfirmasi', $this->reservasiDp->status);
        $this->assertEquals('Verifikasi KTP dan berkas berhasil.', $this->reservasiDp->catatan_admin);
        $this->assertEquals($this->admin->id, $this->reservasiDp->dikonfirmasi_oleh);
        $this->assertNotNull($this->reservasiDp->penyewa_id);

        // Assert Penyewa record created
        $this->assertDatabaseHas('penyewa', [
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'nama_wali' => 'Wali Dummy',
            'no_wali' => '081234567890',
            'status' => 'aktif',
        ]);

        // Assert Kamar status updated to terisi
        $this->kamar->refresh();
        $this->assertEquals('terisi', $this->kamar->status);

        // Assert sisa DP tagihan created
        $this->assertDatabaseHas('tagihan', [
            'penyewa_id' => $this->reservasiDp->penyewa_id,
            'nominal_total' => 700000,
            'status' => 'pending'
        ]);

        // Assert event was dispatched
        Event::assertDispatched(ReservasiDikonfirmasi::class);
    }
```
- Arti: Memalsukan khusus event `ReservasiDikonfirmasi` (sehingga model observer/event Eloquent lain tetap jalan), mengirim form konfirmasi reservasi, lalu mengecek lima dampak sekaligus: `reservasi` menjadi `dikonfirmasi` dengan `dikonfirmasi_oleh` dan `penyewa_id` terisi; baris `penyewa` aktif tercipta; `kamar` menjadi `terisi`; `tagihan` pending sebesar sisa DP Rp700.000 tercipta; dan event `ReservasiDikonfirmasi` terpanggil.
- Fungsi: Menguji integrasi controller dengan service transisi reservasi dalam satu transaksi database.
- Kegunaan: Ini adalah alur utama pengubahan calon penghuni yang baru bayar DP menjadi penghuni aktif beserta tagihan pelunasannya.
- Manfaat & Dampak: Scoped `Event::fake([ReservasiDikonfirmasi::class])` jauh lebih aman dibanding `Event::fake()` kosong karena tidak mematikan event internal Eloquent (`creating`/`updating`).

#### Baris 121-151: Penolakan 403 non-admin dan validasi input konfirmasi
```php
    public function test_non_admin_tidak_bisa_mengonfirmasi_reservasi(): void
    {
        $response = $this->actingAs($this->user)
            ->post(route('admin.reservasi.konfirmasi', $this->reservasiDp->id), [
                'nik' => '1234567890123456',
                'nama_wali' => 'Wali Dummy',
                'no_wali' => '081234567890',
            ]);

        $response->assertStatus(403);
    }

    public function test_validasi_input_konfirmasi_reservasi(): void
    {
        // NIK not 16 digits, invalid phone format
        $response = $this->actingAs($this->admin)
            ->post(route('admin.reservasi.konfirmasi', $this->reservasiDp->id), [
                'nik' => '12345',
                'nama_wali' => '',
                'no_wali' => 'invalid-phone',
            ]);

        $response->assertSessionHasErrors(['nik', 'nama_wali', 'no_wali']);
    }
}
```
- Arti: Pertama memastikan user penyewa mendapat 403 saat mencoba menembak endpoint konfirmasi reservasi; kedua memastikan admin mendapat error validasi pada `nik`, `nama_wali`, dan `no_wali` jika mengirim data cacat.
- Fungsi: Menguji middleware otorisasi dan aturan validasi request konfirmasi.
- Kegunaan: Mencegah calon penghuni mengonfirmasi reservasinya sendiri dan menjaga data identitas wajib tetap lengkap sebelum masuk tabel `penyewa`.
- Manfaat & Dampak: Menutup celah eskalasi hak akses pada aksi finansial sensitif.

**Catatan Baris Kritis**
- Baris 90-118: Memverifikasi atomisitas transisi reservasi DP menjadi penyewa aktif + kamar `terisi` + tagihan sisa Rp700.000 + event `ReservasiDikonfirmasi`.
- Baris 124-134: Menutup celah self-approval oleh penyewa biasa.

---

## `tests/Feature/AdminReservasiWorkflowTest.php` (342 baris)

**Konteks File**
File ini adalah pelengkap `AdminReservasiTest` yang menguji alur kerja penuh manajemen reservasi di panel admin dari awal sampai akhir (7 method test): tampilan indeks, tampilan detail lengkap dengan rincian DP dan sisa tagihan, detail aturan validasi NIK/no_wali (termasuk non-numerik dan prefix invalid), konfirmasi sukses tanpa `Event::fake()`, pembatalan reservasi pending (`admin.reservasi.batal`), penghapusan permanen reservasi berstatus `batal` (`admin.reservasi.destroy`), dan proteksi 403 lintas tiga route (`index`, `show`, `konfirmasi`).

### Bedah Per Baris / Blok Kode

#### Baris 1-66: Namespace, impor, dan `setUp` admin, user, dan dua kamar
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\Penyewa;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AdminReservasiWorkflowTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;
    private Kamar $kamar101;
    private Kamar $kamar102;

    protected function setUp(): void
    {
        parent::setUp();

        // Admin Account
        $this->admin = User::create([
            'nama' => 'Admin Asep',
            'email' => 'asri-asep@gmail.com',
            'password' => bcrypt('asriasep48'),
            'no_hp' => '6281234567890',
            'role' => 'admin',
            'require_password_change' => false,
            'is_active' => 1,
        ]);

        // Tenant/Guest User Account
        $this->user = User::create([
            'nama' => 'Rudi Gunawan',
            'email' => 'rudi@example.com',
            'password' => bcrypt('password123'),
            'no_hp' => '081234567895',
            'role' => 'penyewa',
            'is_active' => 1,
            'require_password_change' => false,
        ]);

        // Seed Rooms
        $this->kamar101 = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'vip',
            'luas_m2' => 24.0,
            'harga_bulan' => 1400000,
            'status' => 'tersedia',
        ]);

        $this->kamar102 = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 18.0,
            'harga_bulan' => 950000,
            'status' => 'tersedia',
        ]);
    }
```
- Arti: Membuat admin (`Admin Asep`), user (`Rudi Gunawan`), kamar VIP `101` (Rp1.400.000), dan kamar deluxe `102` (Rp950.000, tidak terpakai di method manapun).
- Fungsi: Menyiapkan aktor dan kamar `tersedia` sebelum tiap method membuat record `Reservasi` sesuai skenarionya.
- Kegunaan: Memberi fleksibilitas agar setiap method bisa menyetel status reservasi awal yang berbeda (`dp`, `pending`, `batal`).
- Manfaat & Dampak: Kredensial `asri-asep@gmail.com` / `asriasep48` kembali muncul di sini.

#### Baris 68-126: Halaman indeks dan detail reservasi
```php
    public function test_admin_can_access_index_and_see_reservations(): void
    {
        $reservasi = Reservasi::create([
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar101->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1400000,
            'status' => 'dp',
            'is_dp' => true,
            'nominal_dp' => 420000,
            'nominal_sisa' => 980000,
            'order_id' => 'RSV-DP-RUDI'
        ]);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.reservasi.index'));

        $response->assertStatus(200);
        $response->assertSee('RSV-DP-RUDI');
        $response->assertSee('Rudi Gunawan');
        $response->assertSee('Kamar 101');
        $response->assertSee('DP');
    }

    public function test_admin_can_view_reservation_detail(): void
    {
        // ... Reservasi RSV-DP-RUDI yang sama (baris 103-116) ...

        $response = $this->actingAs($this->admin)
            ->get(route('admin.reservasi.show', $reservasi->id));

        $response->assertStatus(200);
        $response->assertSee('RSV-DP-RUDI');
        $response->assertSee('Rp 1.400.000');
        $response->assertSee('Uang Muka (DP): Rp 420.000');
        $response->assertSee('Sisa Tagihan: Rp 980.000');
    }
```
- Arti: Membuat `RSV-DP-RUDI` (30% DP = Rp420.000, sisa = Rp980.000), lalu mengecek tampilan di `index` (kode order, nama, kamar, label `DP`) dan di `show` (format nominal Rupiah total, DP, dan sisa tagihan).
- Fungsi: Menguji tampilan data reservasi DP pada kedua halaman baca admin.
- Kegunaan: Memastikan admin melihat rincian uang muka dan sisa yang akurat sebelum menekan tombol konfirmasi.
- Manfaat & Dampak: Mengecek format string literal Rupiah (`Rp 1.400.000`, `Rp 420.000`, `Rp 980.000`) menangkap kesalahan `number_format`.

#### Baris 128-183: Tiga kasus validasi NIK dan nomor wali saat konfirmasi
```php
    public function test_nik_validation_constraints_on_confirmation(): void
    {
        // ... buat Reservasi RSV-DP-RUDI (baris 133-146) ...

        // 1. NIK shorter than 16 digits
        $response = $this->actingAs($this->admin)
            ->from(route('admin.reservasi.show', $reservasi->id))
            ->post(route('admin.reservasi.konfirmasi', $reservasi->id), [
                'nik' => '12345',
                'nama_wali' => 'Wali Rudi',
                'no_wali' => '081234567896',
            ]);

        $response->assertRedirect(route('admin.reservasi.show', $reservasi->id));
        $response->assertSessionHasErrors(['nik']);

        // 2. NIK non-numeric
        $response = $this->actingAs($this->admin)
            ->from(route('admin.reservasi.show', $reservasi->id))
            ->post(route('admin.reservasi.konfirmasi', $reservasi->id), [
                'nik' => 'abcdefghijklmnop',
                'nama_wali' => 'Wali Rudi',
                'no_wali' => '081234567896',
            ]);

        $response->assertRedirect(route('admin.reservasi.show', $reservasi->id));
        $response->assertSessionHasErrors(['nik']);

        // 3. No HP wali validation (regex check)
        $response = $this->actingAs($this->admin)
            ->from(route('admin.reservasi.show', $reservasi->id))
            ->post(route('admin.reservasi.konfirmasi', $reservasi->id), [
                'nik' => '1234567890123456',
                'nama_wali' => 'Wali Rudi',
                'no_wali' => '1234567', // invalid start
            ]);

        $response->assertRedirect(route('admin.reservasi.show', $reservasi->id));
        $response->assertSessionHasErrors(['no_wali']);
    }
```
- Arti: Menguji tiga input tidak valid satu per satu: NIK kurang dari 16 digit (`12345`), NIK 16 karakter tapi huruf (`abcdefghijklmnop`), dan `no_wali` berawalan bukan `08`/`62`/`+62` (`1234567`). Semuanya harus redirect balik ke `admin.reservasi.show` dengan error di field terkait.
- Fungsi: Menguji `digits:16` / regex `^[0-9]{16}$` dan aturan format nomor HP Indonesia secara terpisah (bukan digabung dalam satu payload).
- Kegunaan: Memastikan NIK yang masuk selalu tepat 16 angka dan nomor wali valid untuk dihubungi saat darurat atau penagihan M2.
- Manfaat & Dampak: Pengujian terpisah membuktikan tiap aturan validasi bekerja mandiri.

#### Baris 185-240: Konfirmasi sukses tanpa `Event::fake()`
```php
    public function test_successful_reservation_confirmation_and_transition(): void
    {
        // ... buat Reservasi RSV-DP-RUDI (baris 190-203) ...

        $response = $this->actingAs($this->admin)
            ->post(route('admin.reservasi.konfirmasi', $reservasi->id), [
                'nik' => '1234567890123456',
                'nama_wali' => 'Wali Rudi',
                'no_wali' => '081234567896',
                'catatan_admin' => 'Dokumen lengkap dan verified.',
            ]);

        $response->assertRedirect(route('admin.reservasi.index'));
        $response->assertSessionHas('success');

        // Check reservasi status and fields
        $reservasi->refresh();
        $this->assertEquals('dikonfirmasi', $reservasi->status);
        $this->assertEquals('Dokumen lengkap dan verified.', $reservasi->catatan_admin);
        $this->assertEquals($this->admin->id, $reservasi->dikonfirmasi_oleh);

        // Check Kamar status transition to terisi
        $this->kamar101->refresh();
        $this->assertEquals('terisi', $this->kamar101->status);

        // Check Penyewa record created
        $penyewa = Penyewa::where('user_id', $this->user->id)->first();
        $this->assertNotNull($penyewa);
        $this->assertEquals('1234567890123456', $penyewa->nik);
        $this->assertEquals('Wali Rudi', $penyewa->nama_wali);
        $this->assertEquals('081234567896', $penyewa->no_wali);
        $this->assertEquals('aktif', $penyewa->status);

        // Check Tagihan generated for nominal_sisa
        $this->assertDatabaseHas('tagihan', [
            'penyewa_id' => $penyewa->id,
            'nominal_total' => 980000,
            'status' => 'pending'
        ]);
    }
```
- Arti: Mirip dengan `AdminReservasiTest`, tetapi tidak memanggil `Event::fake()`, sehingga seluruh listener `ReservasiDikonfirmasi` ikut berjalan (dengan angka DP Rp420.000 / sisa Rp980.000).
- Fungsi: Memverifikasi jalur penuh termasuk eksekusi listener event tidak melempar exception.
- Kegunaan: Memberi kepercayaan tambahan bahwa integrasi listener (misalnya pencatatan notifikasi) tidak rusak.
- Manfaat & Dampak: Perhatikan baris 231: `no_wali` dicek tetap `'081234567896'` (tidak dinormalisasi ke `62...`, berbeda dari jalur `admin.penyewa.store` di `AdminPenyewaSanitizationTest`).

#### Baris 242-301: Pembatalan reservasi dan penghapusan permanen reservasi batal
```php
    public function test_admin_can_cancel_reservation(): void
    {
        // ... buat Reservasi RSV-PENDING-RUDI berstatus 'pending' (baris 247-260) ...

        $response = $this->actingAs($this->admin)
            ->post(route('admin.reservasi.batal', $reservasi->id));

        $response->assertRedirect(route('admin.reservasi.index'));
        $response->assertSessionHas('success');

        $reservasi->refresh();
        $this->assertEquals('batal', $reservasi->status);
    }

    public function test_admin_can_permanently_delete_cancelled_reservation(): void
    {
        // ... buat Reservasi RSV-BATAL-RUDI berstatus 'batal' (baris 277-290) ...

        $response = $this->actingAs($this->admin)
            ->delete(route('admin.reservasi.destroy', $reservasi->id));

        $response->assertRedirect(route('admin.reservasi.index'));
        $response->assertSessionHas('success');

        $this->assertDatabaseMissing('reservasi', [
            'id' => $reservasi->id
        ]);
    }
```
- Arti: Pertama membatalkan reservasi `pending` lewat `POST admin.reservasi.batal` dan memastikan status berubah ke `batal`. Kedua menghapus permanen reservasi `batal` lewat `DELETE admin.reservasi.destroy` dan memastikan record hilang dari tabel `reservasi`.
- Fungsi: Menguji dua aksi lifecycle akhir pada reservasi yang tidak berlanjut ke check-in.
- Kegunaan: Memungkinkan admin membatalkan booking yang hangus dan membersihkan daftar reservasi batal.
- Manfaat & Dampak: Melengkapi `AdminReservasiTest` yang hanya menguji konfirmasi.

#### Baris 303-342: Proteksi 403 non-admin di tiga route reservasi
```php
    public function test_non_admin_cannot_access_reservation_routes(): void
    {
        // ... buat Reservasi RSV-DP-RUDI (baris 308-321) ...

        // Try access index
        $response = $this->actingAs($this->user)
            ->get(route('admin.reservasi.index'));
        $response->assertStatus(403);

        // Try access show
        $response = $this->actingAs($this->user)
            ->get(route('admin.reservasi.show', $reservasi->id));
        $response->assertStatus(403);

        // Try post confirmation
        $response = $this->actingAs($this->user)
            ->post(route('admin.reservasi.konfirmasi', $reservasi->id), [
                'nik' => '1234567890123456',
                'nama_wali' => 'Wali Rudi',
                'no_wali' => '081234567896',
            ]);
        $response->assertStatus(403);
    }
}
```
- Arti: Menembak `index`, `show`, dan `konfirmasi` memakai sesi penyewa `$this->user` dan memastikan ketiganya mengembalikan 403.
- Fungsi: Memverifikasi middleware role admin berlaku di seluruh route yang dicek (baik GET maupun POST).
- Kegunaan: Menjaga data pemesanan calon penghuni lain tidak bisa diakses penyewa.
- Manfaat & Dampak: Route `batal` dan `destroy` belum diuji 403 secara eksplisit di sini, meski berada di grup middleware yang sama.

**Catatan Baris Kritis**
- Baris 29-30: Mengandung kredensial `asri-asep@gmail.com` / `asriasep48` yang di-hardcode.
- Baris 188: Tidak memakai `Http::fake()` maupun `Event::fake()`, sehingga bergantung pada isolasi internal service notifikasi agar tidak mengirim pesan keluar saat listener `ReservasiDikonfirmasi` berjalan.
- Baris 231: Inkonsistensi format nomor telepon lintas modul: `no_wali` disimpan mentah `081234567896` pada konfirmasi reservasi, sedangkan di pendaftaran manual penyewa dinormalisasi menjadi `62...`.

---

## `tests/Feature/AdminTagihanTest.php` (247 baris)

**Konteks File**
File ini menguji pengelolaan tagihan dan konfirmasi pembayaran tunai di `admin.tagihan.*` dengan isolasi HTTP keluar ke `api.fonnte.com/*` di `setUp()`. Enam method test di dalamnya mencakup halaman indeks, penolakan 403 non-admin, halaman detail, konfirmasi pembayaran tunai (termasuk pembuatan record `Pembayaran` dan dispatch event `PembayaranCashDikonfirmasi`), pencegahan konfirmasi ganda untuk tagihan yang sudah `lunas`, serta validasi panjang maksimal `catatan` (500 karakter).

### Bedah Per Baris / Blok Kode

#### Baris 1-82: Namespace, impor, `Http::fake` Fonnte, dan `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;
use App\Events\PembayaranCashDikonfirmasi;

class AdminTagihanTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $tenantUser;
    private Kamar $kamar;
    private Penyewa $penyewa;

    protected function setUp(): void
    {
        parent::setUp();

        // Isolasi HTTP request external
        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan terisolasi oleh Fonnte Mock',
            ], 200),
        ]);

        // ... pembuatan $admin, $tenantUser, $kamar (101), $penyewa aktif (baris 38-81) ...
    }
```
- Arti: Memasang `Http::fake()` khusus untuk domain `api.fonnte.com/*` agar semua pemanggilan API WhatsApp mengembalikan JSON sukses 200, lalu membuat admin (`asri-asep@gmail.com`, password `password`), user penyewa (`Penyewa Budi`), kamar `101` (`terisi`), dan record `Penyewa` aktif (`tanggal_billing => 1`, `deposit => 200000`).
- Fungsi: Mencegah request jaringan keluar ke layanan Fonnte saat listener/controller mengirim notifikasi lunas.
- Kegunaan: Menjaga suite tagihan berjalan cepat, offline, dan tidak pernah mengirim pesan WhatsApp sungguhan.
- Manfaat & Dampak: Dibanding file test lain yang mengandalkan mock internal service, penggunaan `Http::fake()` eksplisit di sini jauh lebih jelas dan aman.

#### Baris 84-146: Halaman indeks, penolakan 403, dan halaman detail tagihan
```php
    public function test_admin_can_access_billing_index(): void
    {
        Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-TEST-101',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'pending',
        ]);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.tagihan.index'));

        $response->assertStatus(200);
        $response->assertSee('Daftar Tagihan Kost');
        $response->assertSee('TGH-TEST-101');
        $response->assertSee('Penyewa Budi');
        $response->assertSee('Kamar 101');
    }

    public function test_non_admin_cannot_access_billing_index(): void
    {
        $response = $this->actingAs($this->tenantUser)
            ->get(route('admin.tagihan.index'));

        $response->assertStatus(403); // Forbidden atau redirect ke dashboard
    }

    public function test_admin_can_access_billing_show(): void
    {
        $tagihan = Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-TEST-102',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'pending',
        ]);

        $response = $this->actingAs($this->admin)
            ->get(route('admin.tagihan.show', $tagihan->id));

        $response->assertStatus(200);
        $response->assertSee('TGH-TEST-102');
        $response->assertSee('Detail Tagihan');
        $response->assertSee('Konfirmasi Pembayaran Cash');
    }
```
- Arti: Mengecek daftar tagihan menampilkan kode, nama penyewa, dan kamar; penyewa biasa ditolak 403; dan halaman detail tagihan pending menampilkan tombol/bagian `Konfirmasi Pembayaran Cash`.
- Fungsi: Menguji rendering dua view utama billing dan middleware otorisasi admin.
- Kegunaan: Memastikan admin bisa memeriksa invoice bulanan dan mengakses form pelunasan tunai.
- Manfaat & Dampak: Pengecekan teks `Konfirmasi Pembayaran Cash` ikut memastikan tombol aksi memang tersedia untuk status `pending`.

#### Baris 148-191: Konfirmasi pembayaran tunai sukses dan dispatch event
```php
    public function test_admin_can_confirm_cash_payment(): void
    {
        Event::fake([PembayaranCashDikonfirmasi::class]);

        $tagihan = Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-TEST-103',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'pending',
        ]);

        $response = $this->actingAs($this->admin)
            ->post(route('admin.tagihan.konfirmasiCash', $tagihan->id), [
                'catatan' => 'Pembayaran lunas cash ke Asep',
            ]);

        $response->assertRedirect(route('admin.tagihan.show', $tagihan->id));
        $response->assertSessionHas('success', 'Pembayaran cash dikonfirmasi.');

        $tagihan->refresh();
        $this->assertEquals('lunas', $tagihan->status);
        $this->assertEquals('cash', $tagihan->metode_pembayaran);
        $this->assertEquals('Pembayaran lunas cash ke Asep', $tagihan->keterangan);

        $this->assertDatabaseHas('pembayaran', [
            'tagihan_id' => $tagihan->id,
            'payment_type' => 'cash',
            'nominal' => 1000000,
            'status_midtrans' => 'cash_confirmed',
            'dikonfirmasi_oleh' => $this->admin->id,
        ]);

        Event::assertDispatched(PembayaranCashDikonfirmasi::class, function ($event) use ($tagihan) {
            return $event->pembayaran->tagihan_id === $tagihan->id;
        });
    }
```
- Arti: Memalsukan khusus event `PembayaranCashDikonfirmasi`, mengirim `POST admin.tagihan.konfirmasiCash` dengan catatan, lalu memverifikasi redirect ke halaman detail, update `tagihan` (`status = lunas`, `metode_pembayaran = cash`, `keterangan`), terciptanya baris `pembayaran` (`cash_confirmed`, `dikonfirmasi_oleh = admin->id`), dan event terkirim membawa objek `$event->pembayaran` yang merujuk ke `$tagihan->id`.
- Fungsi: Menguji alur pelunasan tunai beserta payload event yang dipakai listener notifikasi/audit.
- Kegunaan: Dipakai setiap kali penyewa membayar uang sewa langsung ke penjaga/admin tanpa melalui Midtrans.
- Manfaat & Dampak: Closure pada `Event::assertDispatched` mengecek bahwa event membawa objek pembayaran untuk `$tagihan->id` yang tepat, alih-alih cukup mengecek event pernah dipicu.

#### Baris 193-247: Penolakan konfirmasi ulang tagihan lunas dan validasi panjang `catatan`
```php
    public function test_admin_cannot_confirm_cash_payment_for_already_lunas_bill(): void
    {
        $tagihan = Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-TEST-104',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'lunas',
            'metode_pembayaran' => 'cash',
        ]);

        $response = $this->actingAs($this->admin)
            ->post(route('admin.tagihan.konfirmasiCash', $tagihan->id), [
                'catatan' => 'Mencoba konfirmasi ulang',
            ]);

        $response->assertRedirect();
        $response->assertSessionHas('error', 'Tagihan sudah lunas atau tidak valid.');
    }

    public function test_cash_confirmation_requires_valid_catatan(): void
    {
        $tagihan = Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-TEST-105',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'pending',
        ]);

        // Test catatan terlalu panjang (> 500 karakter)
        $response = $this->actingAs($this->admin)
            ->post(route('admin.tagihan.konfirmasiCash', $tagihan->id), [
                'catatan' => str_repeat('a', 501),
            ]);

        $response->assertSessionHasErrors(['catatan']);
        $tagihan->refresh();
        $this->assertEquals('pending', $tagihan->status);
    }
}
```
- Arti: Test pertama menolak konfirmasi ulang pada tagihan yang sudah `lunas` dengan pesan error `'Tagihan sudah lunas atau tidak valid.'`. Test kedua mengirim `catatan` sepanjang 501 karakter (`str_repeat('a', 501)`) dan memastikan validasi gagal dengan status tagihan tetap `pending`.
- Fungsi: Menguji idempotensi/guard status dan batas panjang input `max:500` pada `catatan`.
- Kegunaan: Mencegah satu tagihan dicatat lunas dua kali (double-entry di tabel `pembayaran`) akibat double-click admin, serta melindungi kolom database dari string terlalu panjang.
- Manfaat & Dampak: Pengecekan ulang `$tagihan->status === 'pending'` pada test validasi memastikan tidak ada perubahan parsial saat validasi gagal.

**Catatan Baris Kritis**
- Baris 31-36: `Http::fake()` mengisolasi seluruh panggilan ke `api.fonnte.com/*` agar test tidak mengirim WhatsApp sungguhan.
- Baris 196-218: Guard anti double-confirmation; menjaga tabel `pembayaran` dan total pemasukan tidak tercatat ganda.
