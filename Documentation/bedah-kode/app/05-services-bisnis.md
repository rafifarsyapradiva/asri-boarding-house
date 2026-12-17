[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode klaster 05: Services bisnis inti, pembayaran, dan PDF

Klaster ini membedah 10 file inti di dalam `app/Services/` dengan total 1.454 baris kode PHP. Di sinilah seluruh aturan bisnis berat `asri-boarding-house` tinggal: pendaftaran penyewa manual, penagihan bulanan otomatis, perhitungan denda keterlambatan, kalkulasi harga plus DP reservasi, transisi calon penghuni menjadi penyewa aktif, pembayaran tunai, analitik dashboard, integrasi HTTP ke Midtrans Snap dan WhatsApp Fonnte, sampai kontrak cetak PDF berbasis Dompdf.

## `app/Services/AdminPenyewaService.php` (114 baris)

**Konteks File**
File ini menangani logika bisnis admin saat melihat daftar penyewa dan mendaftarkan penyewa baru secara manual lewat panel admin. `App\Http\Controllers\Admin\PenyewaController` memanggil `getPenyewaQuery()` di halaman index, cetak PDF, serta ekspor data, lalu memanggil `registerPenyewa()` saat admin menyimpan form pendaftaran penyewa baru. Service ini bergantung pada `BillingService` untuk langsung mencatat tagihan awal lunas, dan melempar `KirimWelcomeMessageJob` ke queue begitu transaksi database selesai.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Deklarasi namespace, import dependensi, dan konstruktor
```php
<?php

namespace App\Services;

use App\Models\Penyewa;
use App\Models\User;
use App\Models\Kamar;
use App\Jobs\KirimWelcomeMessageJob;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Carbon\Carbon;
use Exception;

class AdminPenyewaService
{
    public function __construct(
        protected BillingService $billingService
    ) {}
```
- Arti: Mendefinisikan class `AdminPenyewaService` di namespace `App\Services`, menarik model Eloquent (`Penyewa`, `User`, `Kamar`), job antrean `KirimWelcomeMessageJob`, utilitas HTTP/DB/tanggal, serta menyuntikkan `BillingService` lewat constructor property promotion PHP 8.
- Fungsi: Laravel Service Container otomatis menyiapkan instance `BillingService` lalu mengikatnya ke properti `$this->billingService` setiap kali `AdminPenyewaService` di-resolve oleh controller.
- Kegunaan: Menyediakan titik masuk terpusat untuk query penyewa dan pendaftaran manual penyewa di panel admin, sekaligus menjaga agar urusan pembuatan tagihan awal tetap didelegasikan ke `BillingService`.
- Manfaat & Dampak: Karena dependensi masuk lewat konstruktor, `BillingService` gampang di-mock saat menulis unit test. Kalau konstruktor atau injeksi ini dihapus, pemanggilan `$this->billingService->injectManualPenyewaLunas(...)` di baris 105 bakal langsung melempar fatal error undefined property/method.

#### Baris 20-32: Signature `getPenyewaQuery` dan query dasar dengan soft delete
```php
    /**
     * Get filtered query for Penyewa.
     *
     * @param array{search?: string, status?: string}|\Illuminate\Http\Request $filters
     * @return \Illuminate\Database\Eloquent\Builder
     */
    public function getPenyewaQuery(array|Request $filters = [])
    {
        if ($filters instanceof Request) {
            $filters = $filters->all();
        }

        $query = Penyewa::withTrashed()->with(['user', 'kamar'])->withCount('tagihan');
```
- Arti: Method menerima parameter `$filters` bertipe union (`array` atau objek `Request`), menormalkannya menjadi array, lalu membangun query Eloquent `Penyewa` yang ikut menyertakan data soft-deleted, eager load relasi `user` dan `kamar`, plus hitung jumlah `tagihan`.
- Fungsi: Menyiapkan instance `Illuminate\Database\Eloquent\Builder` tanpa langsung mengeksekusi SQL (`get()` atau `paginate()`), sehingga pemanggil bebas memilih mau mempaginasi, mengambil semua baris, atau memakai `cursor()` untuk ekspor.
- Kegunaan: Dipakai di `Admin\PenyewaController` untuk menampilkan tabel penyewa, mengekspor laporan PDF, dan melakukan streaming CSV agar filter pencarian dan status selalu konsisten di ketiga fitur itu.
- Manfaat & Dampak: Eager loading `with(['user', 'kamar'])` dan `withCount('tagihan')` menahan lonjakan query N+1 saat menampilkan puluhan baris penyewa. Jika `withTrashed()` dibuang, admin kehilangan jejak penyewa lama yang sudah di-soft-delete saat memfilter histori.

#### Baris 34-52: Filter pencarian multi-relasi dan scope status
```php
        if (!empty($filters['search'])) {
            $search = $filters['search'];
            $query->where(function ($q) use ($search) {
                $q->whereHas('user', function ($sq) use ($search) {
                    $sq->withTrashed()->where('nama', 'like', "%{$search}%")
                      ->orWhere('email', 'like', "%{$search}%")
                      ->orWhere('no_hp', 'like', "%{$search}%");
                })->orWhereHas('kamar', function ($sq) use ($search) {
                    $sq->withTrashed()->where('nomor_kamar', 'like', "%{$search}%");
                })->orWhere('nik', 'like', "%{$search}%");
            });
        }

        if (!empty($filters['status'])) {
            $query->filterStatus($filters['status']);
        }

        return $query;
    }
```
- Arti: Ketika kata kunci `search` terisi, query membungkus kondisi `OR` di dalam satu grup `where(function ...)` untuk mencari kecocokan parsial (`LIKE`) pada nama, email, dan nomor HP di tabel `users`, nomor kamar di tabel `kamars`, serta kolom `nik` di tabel `penyewas`, lalu menerapkan local scope `filterStatus()` jika filter status diisi.
- Fungsi: Menghasilkan klausa SQL `EXISTS (...)` lewat `whereHas` sambil menyertakan record `user` atau `kamar` yang berstatus soft-deleted (`withTrashed()`), kemudian mengembalikan objek Builder yang siap dieksekusi.
- Kegunaan: Memungkinkan admin mencari penyewa dari satu kotak pencarian saja, baik lewat nama akun, email, nomor WhatsApp, nomor kamar, maupun NIK KTP.
- Manfaat & Dampak: Pembungkusan `where(function ($q) ...)` menjaga prioritas operator SQL `AND` vs `OR` supaya kondisi `filterStatus` di bawahnya tidak bocor digabung dengan `OR`. Catatan teknis: di dalam `whereHas('user', ...)` baris 38-40, `where('nama', ...)->orWhere('email', ...)->orWhere('no_hp', ...)` digabungkan langsung tanpa sub-grup tambahan; di MySQL/SQLite dengan `withTrashed()` tidak ada filter `deleted_at IS NULL`, tapi karena Laravel membungkus subquery `EXISTS` dengan kondisi relasi `users.id = penyewas.user_id AND (...)` saat menambahkan closure, urutan prioritas tetap perlu diawasi jika suatu hari ditambah syarat lain di closure `user`.

#### Baris 54-69: Pembukaan transaksi DB dan pembuatan akun `User` penyewa baru
```php
    /**
     * Register new penyewa in DB transaction.
     */
    public function registerPenyewa(array $data, int $adminId): Penyewa
    {
        $penyewa = DB::transaction(function () use ($data, $adminId) {
            $user = User::create([
                'nama'                    => $data['nama'],
                'email'                   => trim(strtolower($data['email'])),
                'no_hp'                   => $data['no_hp'],
                'password'                => bcrypt($data['no_hp']),
                'role'                    => 'penyewa',
                'is_active'               => 1,
                'require_password_change' => true,
            ]);
```
- Arti: Memulai transaksi database atomik untuk seluruh proses pendaftaran manual, lalu membuat record `User` dengan email yang dirapikan ke huruf kecil tanpa spasi dan password sementara berupa nomor HP yang di-hash memakai `bcrypt`.
- Fungsi: Menyimpan baris baru ke tabel `users` dengan flag `role = 'penyewa'`, `is_active = 1`, dan `require_password_change = true` agar sistem memaksa penyewa mengganti kata sandi saat login pertama kali.
- Kegunaan: Dipakai saat calon penyewa mendaftar langsung ke admin (misalnya via WhatsApp atau datang ke lokasi) dan belum memiliki akun portal penyewa.
- Manfaat & Dampak: Membungkus langkah ini dalam `DB::transaction()` menjamin tidak ada akun `User` yatim (orphan) yang tertinggal di database kalau kamar ternyata sudah terisi atau pembuatan tagihan di baris bawah gagal. Jika `trim(strtolower(...))` dihapus, email dengan huruf kapital atau spasi tak sengaja bisa lolos jadi duplikat logis atau menyulitkan login.

#### Baris 70-75: Penguncian baris kamar dengan `lockForUpdate()` dan validasi ketersediaan
```php
            // Row locking to prevent concurrent tenant assignment to the same room
            $kamar = Kamar::where('id', $data['kamar_id'])->lockForUpdate()->firstOrFail();
            if ($kamar->status !== 'tersedia') {
                throw new Exception('Kamar ini sudah terisi oleh penyewa lain.');
            }
```
- Arti: Mengambil baris `Kamar` target sambil memasang pessimistic write lock di database (`SELECT ... FOR UPDATE`), lalu langsung menggagalkan transaksi jika status kamarnya bukan `'tersedia'`.
- Fungsi: Memaksa transaksi lain yang mencoba membaca atau memodifikasi baris `kamars` dengan ID yang sama untuk menunggu sampai transaksi ini commit atau rollback. Jika `status !== 'tersedia'`, `Exception` dilempar dan Laravel otomatis membatalkan pembuatan `User` di langkah sebelumnya.
- Kegunaan: Mencegah race condition ketika dua admin bersamaan memasukkan dua penyewa berbeda ke satu kamar yang sama, atau ketika ada reservasi online masuk tepat di detik yang sama.
- Manfaat & Dampak: Tanpa `lockForUpdate()`, dua request paralel bisa sama-sama melihat status `'tersedia'` lalu menciptakan dua penyewa aktif di satu kamar. Jika pengecekan status ini dihapus, kamar yang sedang `terisi` atau `maintenance` bisa tertimpa penghuni baru.

#### Baris 76-88: Penentuan nominal deposit, harga sewa, dan tanggal keluar kontrak
```php
            $deposit = isset($data['deposit']) && $data['deposit'] !== null ? $data['deposit'] : $kamar->harga_bulan;
            $hargaSewa = isset($data['harga_sewa']) && $data['harga_sewa'] !== null ? $data['harga_sewa'] : $kamar->harga_bulan;

            $tanggalMasuk = Carbon::parse($data['tanggal_masuk']);
            $tipeSewa = $data['tipe_sewa'];
            $durasi = intval($data['durasi']);

            $tanggalKeluarSeharusnya = match ($tipeSewa) {
                'harian'   => $tanggalMasuk->copy()->addDays($durasi)->toDateString(),
                'mingguan' => $tanggalMasuk->copy()->addWeeks($durasi)->toDateString(),
                default    => $tanggalMasuk->copy()->addMonths($durasi)->toDateString(),
            };
```
- Arti: Menetapkan nilai default deposit dan harga sewa ke `$kamar->harga_bulan` bila admin tidak mengisinya (sambil tetap mengizinkan angka `0` karena memakai cek `!== null`), lalu menghitung tanggal akhir kontrak berdasarkan tipe sewa (`harian`, `mingguan`, atau bulanan sebagai default) dan durasi.
- Fungsi: Mem-parsing `tanggal_masuk` ke objek Carbon, menyalinnya dengan `copy()` sebelum menambahkan hari/minggu/bulan supaya tanggal awal tidak ikut termutasi, lalu memformatnya ke string `YYYY-MM-DD`.
- Kegunaan: Mendukung fleksibilitas harga negosiasi maupun deposit nol rupiah oleh admin, sekaligus mengisi jadwal berakhirnya masa sewa secara otomatis untuk keperluan pemantauan overdue harian/mingguan dan kontrak bulanan.
- Manfaat & Dampak: Pemakaian `isset(...) && ... !== null` mencegah bug klasik di PHP di mana deposit `0` dianggap falsy oleh `empty()` lalu mendadak ditimpa harga kamar penuh. Jika `match` ini dihapus, `PenyewaObserver::creating()` akan mengisi `tanggal_keluar_seharusnya` dengan default 12 bulan tanpa peduli apakah penyewa sebenarnya hanya sewa 3 hari.

#### Baris 89-108: Penyimpanan record `Penyewa` dan injeksi tagihan awal lunas
```php
            $penyewa = Penyewa::create([
                'user_id'                   => $user->id,
                'kamar_id'                  => $kamar->id,
                'harga_sewa'                => $hargaSewa,
                'nik'                       => $data['nik'],
                'tanggal_masuk'             => $data['tanggal_masuk'],
                'tanggal_keluar_seharusnya' => $tanggalKeluarSeharusnya,
                'nama_wali'                 => $data['nama_wali'] ?? '-',
                'no_wali'                   => $data['no_wali'] ?? '-',
                'deposit'                   => $deposit,
                'status'                    => 'aktif',
                'tanggal_billing'           => 1,
                'tipe_sewa'                 => $tipeSewa,
                'durasi'                    => $durasi,
            ]);

            $this->billingService->injectManualPenyewaLunas($penyewa, $adminId);

            return $penyewa;
        });
```
- Arti: Menyimpan profil `Penyewa` baru dengan status langsung `'aktif'` dan `tanggal_billing = 1`, lalu memanggil `BillingService::injectManualPenyewaLunas()` di dalam transaksi yang sama untuk membentuk tagihan awal lunas plus catatan pembayarannya.
- Fungsi: Saat `Penyewa::create()` berjalan, `PenyewaObserver::created()` otomatis terpanggil di dalam transaksi dan mengubah status baris `Kamar` yang sedang dikunci menjadi `'terisi'`. Selanjutnya, `injectManualPenyewaLunas()` membuka nested transaction (savepoint) untuk membuat `Tagihan` berstatus `'lunas'` serta `Pembayaran` tunai yang dikonfirmasi oleh `$adminId`.
- Kegunaan: Menyatukan pembuatan akun, aktivasi kamar, dan pembukuan uang muka/sewa awal manual dalam satu aksi atomik dari form admin.
- Manfaat & Dampak: Kalau pencatatan tagihan atau pembayaran gagal, perubahan status kamar dan akun user ikut ter-rollback rapi. Perlu dipahami pula bahwa `injectManualPenyewaLunas()` memicu event `PembayaranCashDikonfirmasi` masih di dalam closure transaksi ini, sehingga jika listener sinkron di event tersebut lempar error, seluruh pendaftaran akan batal.

#### Baris 110-114: Dispatch welcome message ke queue setelah commit
```php
        KirimWelcomeMessageJob::dispatch($penyewa);

        return $penyewa;
    }
}
```
- Arti: Mengirim job `KirimWelcomeMessageJob` ke sistem antrean Laravel setelah blok `DB::transaction()` selesai di-commit, lalu mengembalikan objek `$penyewa` ke controller.
- Fungsi: Menjadwalkan pengiriman pesan selamat datang (termasuk informasi akun/login) secara asynchronous tanpa menahan respons HTTP admin, dan memastikan data `$penyewa` sudah benar-benar ada di database saat worker membaca job.
- Kegunaan: Memberi tahu penyewa baru via WhatsApp/kanal notifikasi bahwa akun dan kamar mereka sudah aktif.
- Manfaat & Dampak: Menaruh `dispatch()` di luar transaksi mencegah race condition klasik di mana queue worker sudah mengambil job sebelum transaksi database sempat commit, yang biasanya berujung `ModelNotFoundException`. Selain itu, gangguan pada broker queue atau API eksternal tidak lagi membatalkan penyimpanan penyewa yang sebenarnya sudah sah.

**Catatan Baris Kritis**
- Baris 64: Password awal akun user baru diset memakai `bcrypt($data['no_hp'])`. Ini aman hanya selama middleware/flow pengecekan `require_password_change` (baris 67) benar-benar memaksa user mengganti password saat login pertama, karena nomor HP mudah ditebak pihak luar.
- Baris 71-74: `Kamar::where('id', $data['kamar_id'])->lockForUpdate()->firstOrFail()` adalah pagar utama anti double-assignment kamar. Urutan lock pada `kamars` di sini selaras dengan `ReservasiService::buatReservasi()` dan `Admin\ReservasiController::konfirmasi()`, sehingga risiko deadlock lintas fitur tetap rendah.
- Baris 105: `injectManualPenyewaLunas()` dipanggil di dalam `DB::transaction()` dan di dalamnya memicu `event(new PembayaranCashDikonfirmasi($pembayaran))`. Perubahan pada listener event tersebut bisa membuat seluruh transaksi pendaftaran ikut rollback jika terjadi exception tak tertangani.

## `app/Services/BillingService.php` (496 baris)

**Konteks File**
File terbesar di folder `app/Services/` ini mengatur seluruh siklus hidup tagihan di `asri-boarding-house`. Dua perintah Artisan terjadwal (`GenerateBulananTagihan` dan `ProsesKeterlambatanTagihan`) memanggil `generateTagihanBulanan()` serta `prosesKeterlambatan()`. Selain itu, `TransisiPenyewaService` memanggil `injectSisaDp()` dan `injectLunasPenuh()`, `AdminPenyewaService` memanggil `injectManualPenyewaLunas()`, dan `Admin\PenyewaController::perpanjang()` memanggil `perpanjangKontrakManual()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Namespace, import model/event, dan konstanta rate denda
```php
<?php

namespace App\Services;

use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Models\Reservasi;
use App\Events\TagihanDibuat;
use App\Events\PembayaranBerhasil;
use App\Events\ReminderPenyewa;
use App\Events\DendaDikenakan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Log;

class BillingService
{
    /**
     * Rate denda flat rate 5%
     */
    public const DENDA_RATE = 0.05;
```
- Arti: Menyiapkan class `BillingService` beserta seluruh model finansial (`Penyewa`, `Tagihan`, `Pembayaran`, `Reservasi`), empat event domain notifikasi (`TagihanDibuat`, `PembayaranBerhasil`, `ReminderPenyewa`, `DendaDikenakan`), facade database/log, dan satu konstanta `DENDA_RATE = 0.05` (5%).
- Fungsi: Mendefinisikan satu sumber kebenaran angka persentase denda flat (`self::DENDA_RATE`) agar kalkulasi denda otomatis di scheduler maupun denda langsung memakai tarif yang persis sama.
- Kegunaan: Menjadi pusat orkestrasi penagihan rutin, penalti keterlambatan, konversi tagihan reservasi, serta perpanjangan kontrak manual.
- Manfaat & Dampak: Mengubah besaran denda di masa depan cukup menyentuh baris 23 tanpa berburu angka `0.05` yang tercecer. Catatan kecil: `use Illuminate\Support\Facades\Auth;` di baris 15 saat ini tidak terpakai di body class karena `adminId` sudah dioper eksplisit lewat parameter method.

#### Baris 25-45: Persiapan periode bulanan dan query chunking penyewa aktif
```php
    /**
     * Mengorkestrasi pembentukan tagihan bulanan secara otomatis bagi penyewa aktif.
     */
    public function generateTagihanBulanan(): void
    {
        try {
            $now = Carbon::now();
            $periodeBulan = $now->month;
            $periodeTahun = $now->year;
            
            // Tanggal tagihan diatur selalu tanggal 1 bulan berjalan
            $tanggalTagihan = Carbon::create($periodeTahun, $periodeBulan, 1)->toDateString();
            // Tanggal jatuh tempo selalu tanggal 10 bulan berjalan (grace period terikat 10 hari)
            $tanggalJatuhTempo = Carbon::create($periodeTahun, $periodeBulan, 10)->toDateString();

            // Optimasi pemrosesan data massal menggunakan chunking
            Penyewa::where('status', 'aktif')
                ->where('tipe_sewa', 'bulanan')
                ->where('tanggal_masuk', '<=', $tanggalTagihan)
                ->with(['kamar'])
                ->chunkById(100, function ($penyewaList) use ($now, $periodeBulan, $periodeTahun, $tanggalTagihan, $tanggalJatuhTempo) {
```
- Arti: Menghitung bulan dan tahun saat ini, mengunci tanggal tagihan selalu pada tanggal 1 dan jatuh tempo selalu tanggal 10, lalu menarik penyewa bulanan aktif yang sudah masuk paling lambat tanggal 1 tersebut dalam batch 100 baris memakai `chunkById(100)`.
- Fungsi: Menjalankan query bertahap berbasis `WHERE id > last_id LIMIT 100` dengan eager load relasi `kamar` untuk menghindari lonjakan RAM saat jumlah penghuni makin banyak. Filter `tipe_sewa = 'bulanan'` mengeluarkan penyewa harian/mingguan, sementara `tanggal_masuk <= $tanggalTagihan` memastikan penghuni yang baru terjadwal masuk di tengah bulan tidak ditagih dua kali di awal bulan.
- Kegunaan: Dieksekusi otomatis oleh command `GenerateBulananTagihan` setiap awal bulan untuk menerbitkan tagihan sewa rutin.
- Manfaat & Dampak: Memakai `chunkById` alih-alih `chunk` (offset/limit) jauh lebih aman terhadap pergeseran baris jika ada perubahan status penyewa di tengah eksekusi scheduler. Kalau filter `tipe_sewa = 'bulanan'` dihapus, penyewa harian atau mingguan bakal ikut ditagih sewa bulanan penuh secara keliru.

#### Baris 46-55: Proteksi kontrak reservasi aktif (`hasActiveCoveredContract`)
```php
                    foreach ($penyewaList as $penyewa) {
                        try {
                            // Proteksi Kontrak Aktif (Full Payment Upfront & DP Multi-Bulan):
                            // Lewati penyewa jika tanggal tagihan bulan ini masih tercakup
                            // oleh rentang kontrak reservasi yang sudah dibayar / ditagihkan di muka.
                            if ($penyewa->hasActiveCoveredContract($tanggalTagihan)) {
                                Log::info("Penyewa ID {$penyewa->id} dilewati dari penagihan bulanan karena masih dalam masa kontrak reservasi aktif.");
                                continue;
                            }
```
- Arti: Sebelum mencetak tagihan tiap penyewa, sistem mengecek apakah tanggal 1 bulan ini masih masuk rentang kontrak reservasi multi-bulan yang sudah dilunasi atau ditagihkan di muka lewat `$penyewa->hasActiveCoveredContract($tanggalTagihan)`.
- Fungsi: Jika bernilai `true`, sistem menulis log informasi lalu `continue` ke penyewa berikutnya sehingga tidak ada tagihan baru yang dibuat untuk periode ini.
- Kegunaan: Mencegah double billing bagi penghuni yang membayar 3, 6, atau 12 bulan sekaligus di awal melalui skema reservasi full payment maupun DP multi-bulan.
- Manfaat & Dampak: Tanpa pengecekan ini, penyewa yang sudah bayar lunas 6 bulan di depan akan langsung menerima tagihan bulanan baru pada bulan ke-2, merusak kepercayaan penghuni dan mengacaukan buku kas.

#### Baris 56-85: Transaksi pembuatan tagihan antiduplikasi (`firstOrCreate`) dan penanganan race condition
```php
                            $createdTagihan = null;
                            try {
                                DB::transaction(function () use ($penyewa, $now, $periodeBulan, $periodeTahun, $tanggalTagihan, $tanggalJatuhTempo, &$createdTagihan) {
                                    $orderId = "TGH-{$penyewa->id}-" . $now->format('Ym');
                                    $nominalPokok = ($penyewa->harga_sewa !== null && (float)$penyewa->harga_sewa > 0)
                                        ? $penyewa->harga_sewa
                                        : ($penyewa->kamar ? $penyewa->kamar->harga_bulan : 0);

                                    // Gunakan firstOrCreate untuk antiduplikasi data
                                    $tagihan = Tagihan::firstOrCreate([
                                        'penyewa_id' => $penyewa->id,
                                        'periode_bulan' => $periodeBulan,
                                        'periode_tahun' => $periodeTahun,
                                    ], [
                                        'order_id' => $orderId,
                                        'tanggal_tagihan' => $tanggalTagihan,
                                        'tanggal_jatuh_tempo' => $tanggalJatuhTempo,
                                        'nominal_pokok' => $nominalPokok,
                                        'nominal_total' => $nominalPokok,
                                        'status' => 'pending',
                                    ]);

                                    if ($tagihan->wasRecentlyCreated) {
                                        $createdTagihan = $tagihan;
                                    }
                                });
                            } catch (\Illuminate\Database\UniqueConstraintViolationException $e) {
                                Log::info("Tagihan bulanan untuk Penyewa ID {$penyewa->id} sudah dibuat oleh proses lain (unique constraint).");
                            }
```
- Arti: Membentuk `order_id` deterministik berformat `TGH-{id}-{YYYYMM}`, menentukan `nominal_pokok` dari `harga_sewa` khusus penyewa (fallback ke harga bulanan kamar jika kosong/nol), lalu memakai `Tagihan::firstOrCreate()` di dalam transaksi DB serta menangkap `UniqueConstraintViolationException` jika ada proses paralel yang mendahului.
- Fungsi: Mengecek apakah pasangan `(penyewa_id, periode_bulan, periode_tahun)` sudah ada; jika belum, baris `tagihan` baru disisipkan dan disimpan ke referensi `$createdTagihan` hanya bila `$tagihan->wasRecentlyCreated` bernilai `true`. Jika dua worker cron jalan bersamaan dan sama-sama melewati SELECT `firstOrCreate`, constraint unik di tabel `tagihans` menolak INSERT kedua, lalu `catch` meredamnya dengan log informatif tanpa mematikan loop penyewa lain.
- Kegunaan: Menjadikan scheduler tagihan bulanan bersifat idempotent: aman dijalankan ulang berkali-kali dalam bulan yang sama tanpa menimbulkan tagihan kembar.
- Manfaat & Dampak: Memakai `$penyewa->harga_sewa` terlebih dahulu menjaga harga negosiasi/kontrak penyewa lama tidak ikut melonjak kalau tarif kamar dinaikkan di kemudian hari. Menangkap `UniqueConstraintViolationException` di luar `DB::transaction` membuat satu bentrokan concurrency tidak menggagalkan ratusan penyewa lain di chunk yang sama.

#### Baris 86-98: Dispatch event `TagihanDibuat` di luar transaksi dan isolasi error per penyewa
```php
                            if ($createdTagihan) {
                                event(new TagihanDibuat($createdTagihan));
                            }
                        } catch (\Exception $e) {
                            Log::error("Gagal membuat tagihan bulanan untuk Penyewa ID {$penyewa->id}: " . $e->getMessage());
                        }
                    }
                });
        } catch (\Exception $e) {
            Log::error("Gagal menjalankan generateTagihanBulanan: " . $e->getMessage());
            throw $e;
        }
    }
```
- Arti: Memicu event `TagihanDibuat` hanya jika tagihan memang baru tercipta dan transaksi sudah selesai commit, sambil membungkus tiap iterasi penyewa dengan `try-catch` terpisah dari `try-catch` global method.
- Fungsi: Memisahkan kegagalan data atau notifikasi pada satu penyewa (dicatat ke `Log::error`, loop tetap lanjut ke penyewa berikutnya) dari kegagalan fatal level query/koneksi DB (dicatat lalu dilempar ulang dengan `throw $e` agar scheduler/command tahu proses gagal total).
- Kegunaan: Memastikan listener notifikasi WA/Email tagihan baru tidak pernah menerima tagihan yang belum commit atau tagihan lama yang sudah pernah dikirim.
- Manfaat & Dampak: Jika `event(new TagihanDibuat(...))` ditaruh di dalam `DB::transaction`, error di layanan notifikasi bisa membatalkan simpan tagihan, atau lebih parah lagi, notifikasi terkirim padahal transaksi rollback. Pola isolasi per penyewa juga mencegah satu record bermasalah menyandera seluruh penagihan kost di tanggal 1.

#### Baris 100-126: Awal `prosesKeterlambatan()`, locking baris tagihan, dan cek lintas bulan
```php
    /**
     * Memproses keterlambatan pembayaran tagihan.
     */
    public function prosesKeterlambatan(): void
    {
        try {
            $hariIni = Carbon::today();

            // Optimasi chunking untuk mencegah penumpukan memori (memory leak) pada data massal
            Tagihan::whereIn('status', ['pending', 'terlambat'])
                ->where('tanggal_jatuh_tempo', '<', $hariIni)
                ->chunkById(100, function ($overdueTagihan) use ($hariIni) {
                    foreach ($overdueTagihan as $tagihan) {
                        try {
                            $eventsToFire = [];
                            DB::transaction(function () use ($tagihan, $hariIni, &$eventsToFire) {
                                // Kunci data secara eksklusif menggunakan lockForUpdate()
                                $tagihanLocked = Tagihan::where('id', $tagihan->id)->lockForUpdate()->first();

                                if (!$tagihanLocked || !in_array($tagihanLocked->status, ['pending', 'terlambat'])) {
                                    return;
                                }

                                // Cek apakah sudah melewati bulan periode tagihan berjalan (aman dari month overflow Carbon)
                                $isBulanBerikutnya = ($hariIni->year > $tagihanLocked->periode_tahun) ||
                                    ($hariIni->year === $tagihanLocked->periode_tahun && $hariIni->month > $tagihanLocked->periode_bulan);
```
- Arti: Mengambil seluruh tagihan berstatus `'pending'` atau `'terlambat'` yang jatuh temponya sudah lewat dari hari ini secara bertahap per 100 baris, mengunci masing-masing baris dengan `lockForUpdate()`, memverifikasi ulang statusnya, lalu menentukan apakah tanggal hari ini sudah pindah ke bulan/tahun setelah periode tagihan.
- Fungsi: Pengecekan ulang status setelah `lockForUpdate()` melindungi kasus di mana penyewa baru saja membayar lunas (lewat webhook Midtrans atau kasir tunai) tepat saat scheduler sedang berjalan. Perbandingan eksplisit `year` dan `month` menentukan transisi dari masa tenggang bulan berjalan menuju bulan penalti denda tanpa memakai `addMonth()` yang rawan overflow di tanggal 29-31.
- Kegunaan: Dijalankan rutin oleh command `ProsesKeterlambatanTagihan` untuk membedakan tunggakan yang masih di bulan yang sama (cukup pengingat) dengan tunggakan yang sudah lewat ganti bulan (kena denda 5%).
- Manfaat & Dampak: Mengunci baris sebelum memeriksa status dan menulis denda menutup celah race condition antara callback Midtrans yang menandai tagihan `lunas` dengan cron denda yang menambah `nominal_denda`. Kalau pengecekan ulang status di baris 119 dihapus, tagihan yang barusan lunas bisa tetap dipaksa jadi `'terlambat'` plus denda.

#### Baris 127-159: Cabang lintas bulan, gerbang idempotensi denda 5%, dan pengingat lanjutan
```php
                                if ($isBulanBerikutnya) {
                                    // Proteksi Idempotensi: Kunci gerbang nominal_denda == 0
                                    if ($tagihanLocked->nominal_denda == 0) {
                                        $nominalDenda = $tagihanLocked->nominal_pokok * self::DENDA_RATE;
                                        $tagihanLocked->nominal_denda = $nominalDenda;
                                        $tagihanLocked->nominal_total += $nominalDenda;
                                        $tagihanLocked->status = 'terlambat';

                                        // Pastikan bulan_keterlambatan minimal bernilai 3 agar NotifikasiService mengirim notifikasi denda
                                        if ($tagihanLocked->bulan_keterlambatan < 3) {
                                            $tagihanLocked->bulan_keterlambatan = 3;
                                        }

                                        $tambahanKeterangan = "Denda keterlambatan flat 5% dikenakan karena melampaui bulan periode berjalan.";
                                        $tagihanLocked->keterangan = $tagihanLocked->keterangan
                                            ? $tagihanLocked->keterangan . ' ' . $tambahanKeterangan
                                            : $tambahanKeterangan;

                                        $tagihanLocked->save();

                                        // Sinkronisasi ke objek asli
                                        $tagihan->fill($tagihanLocked->toArray());

                                        $eventsToFire[] = new DendaDikenakan($tagihan);
                                    } else {
                                        // Jika denda sudah dikenakan, pastikan status tetap 'terlambat' di DB
                                        if ($tagihanLocked->status !== 'terlambat') {
                                            $tagihanLocked->status = 'terlambat';
                                            $tagihanLocked->save();
                                        }
                                        $eventsToFire[] = new ReminderPenyewa($tagihanLocked);
                                    }
```
- Arti: Jika sudah lewat bulan periode tagihan dan `nominal_denda` masih `0`, hitung denda flat 5% dari `nominal_pokok`, tambahkan ke `nominal_total`, ubah status jadi `'terlambat'`, naikkan `bulan_keterlambatan` minimal ke `3`, tempelkan catatan denda ke `keterangan`, simpan, lalu antrekan event `DendaDikenakan`. Jika denda sudah pernah dikenakan sebelumnya (`nominal_denda != 0`), pastikan statusnya `'terlambat'` dan cukup kirim event `ReminderPenyewa`.
- Fungsi: Menerapkan aturan denda sekali saja (flat 5%, tidak berbunga setiap hari meski cron berjalan tiap hari). Sinkronisasi `$tagihan->fill($tagihanLocked->toArray())` memastikan payload model yang dibawa event sesuai state database terbaru.
- Kegunaan: Memberi penalti finansial tepat satu kali saat penunggak melewati pergantian bulan, lalu tetap mengingatkan mereka pada hari-hari berikutnya tanpa menggandakan denda.
- Manfaat & Dampak: Gerbang `if ($tagihanLocked->nominal_denda == 0)` yang digabung dengan `lockForUpdate()` adalah jaminan agar denda tidak menumpuk berkali-kali. Perhatikan nilai ajaib `bulan_keterlambatan = 3`: komentar di baris 135 menjelaskan bahwa `NotifikasiService` mengandalkan nilai `>= 3` untuk memicu template pesan denda, jadi mengubah angka ini sembarangan akan mematahkan alur notifikasi denda.

#### Baris 160-185: Cabang masa keringanan bulan berjalan, eksekusi event pasca-commit, dan penanganan error
```php
                                } else {
                                    // Masih berada di bulan berjalan yang sama (Masa Keringanan): Bebas denda, hanya trigger reminder
                                    if ($tagihanLocked->bulan_keterlambatan === 0) {
                                        $tagihanLocked->bulan_keterlambatan = 1;
                                    }
                                    $tagihanLocked->status = 'terlambat';
                                    $tagihanLocked->save();

                                    $tagihan->fill($tagihanLocked->toArray());
                                    $eventsToFire[] = new ReminderPenyewa($tagihan);
                                }
                            });

                            // Pemicuan event di luar database transaction untuk mencegah rollback berantai
                            foreach ($eventsToFire as $evt) {
                                event($evt);
                            }
                        } catch (\Exception $e) {
                            Log::error("Gagal memproses keterlambatan untuk Tagihan ID {$tagihan->id}: " . $e->getMessage());
                        }
                    }
                });
        } catch (\Exception $e) {
            Log::error("Gagal menjalankan prosesKeterlambatan: " . $e->getMessage());
            throw $e;
        }
    }
```
- Arti: Ketika tagihan sudah melewati jatuh tempo (tanggal 10) tetapi masih di bulan yang sama, sistem menaikkan `bulan_keterlambatan` dari `0` menjadi `1`, mengubah status ke `'terlambat'` tanpa menambah denda, lalu menampung event `ReminderPenyewa`. Begitu transaksi selesai commit, semua event di `$eventsToFire` baru ditembakkan.
- Fungsi: Mengumpulkan event di array lokal selama transaksi berjalan, lalu memanggil `event($evt)` setelah commit berhasil sehingga perubahan denda dan status di database sudah permanen sebelum listener WA/email bekerja.
- Kegunaan: Menjalankan masa tenggang (tanggal 11 sampai akhir bulan) berupa peringatan halus ke penyewa tanpa beban denda tambahan.
- Manfaat & Dampak: Menunda `event($evt)` ke luar transaksi melindungi mutasi finansial dari rollback tidak perlu seandainya server SMTP atau Fonnte sedang timeout. Seperti di `generateTagihanBulanan()`, error pada satu tagihan hanya dicatat ke log dan tidak menghentikan pemrosesan tagihan lainnya.

#### Baris 187-225: Method `terapkanDendaDirect()` untuk penerapan denda instan yang idempotent
```php
    /**
     * Menerapkan denda flat 5% secara langsung (idempotent & atomik).
     */
    public function terapkanDendaDirect(Tagihan $tagihan): void
    {
        try {
            DB::transaction(function () use ($tagihan) {
                // Lock data menggunakan lockForUpdate untuk mengantisipasi race condition
                $tagihanLocked = Tagihan::where('id', $tagihan->id)->lockForUpdate()->first();

                if ($tagihanLocked && in_array($tagihanLocked->status, ['pending', 'terlambat']) && $tagihanLocked->nominal_denda == 0) {
                    $nominalDenda = $tagihanLocked->nominal_pokok * self::DENDA_RATE;
                    $tagihanLocked->nominal_denda = $nominalDenda;
                    $tagihanLocked->nominal_total += $nominalDenda;

                    // Pastikan bulan_keterlambatan minimal bernilai 3 agar NotifikasiService mengirim notifikasi denda
                    if ($tagihanLocked->bulan_keterlambatan < 3) {
                        $tagihanLocked->bulan_keterlambatan = 3;
                    }

                    // Perbarui kolom keterangan secara atomik
                    $tambahanKeterangan = "Denda keterlambatan flat 5% dikenakan karena melampaui bulan periode berjalan.";
                    $tagihanLocked->keterangan = $tagihanLocked->keterangan
                        ? $tagihanLocked->keterangan . ' ' . $tambahanKeterangan
                        : $tambahanKeterangan;

                    $tagihanLocked->save();

                    // Sinkronisasi data ke objek tagihan asli
                    $tagihan->fill($tagihanLocked->toArray());

                    event(new DendaDikenakan($tagihan));
                }
            });
        } catch (\Exception $e) {
            Log::error("Gagal menerapkan denda direct untuk Tagihan ID {$tagihan->id}: " . $e->getMessage());
            throw $e;
        }
    }
```
- Arti: Menerapkan denda flat 5% langsung ke satu instance `Tagihan` secara atomik dengan syarat statusnya `'pending'` atau `'terlambat'` dan `nominal_denda == 0`, lalu memicu event `DendaDikenakan`.
- Fungsi: Membuka transaksi DB, mengunci baris `tagihan` lewat `lockForUpdate()`, menghitung `nominal_pokok * self::DENDA_RATE`, memperbarui `nominal_denda`, `nominal_total`, `bulan_keterlambatan`, serta `keterangan`, menyinkronkan atribut model asal `$tagihan`, dan menembakkan event `DendaDikenakan`.
- Kegunaan: Menyediakan titik masuk terisolasi bila kode atau test ingin langsung mengenakan denda 5% ke satu tagihan tanpa harus menunggu scheduler harian memindai seluruh tabel.
- Manfaat & Dampak: Berbeda dengan `prosesKeterlambatan()`, method ini tidak mengubah `$tagihanLocked->status` ke `'terlambat'` jika sebelumnya masih `'pending'`, dan memicu `event(new DendaDikenakan($tagihan))` masih di dalam closure `DB::transaction()` (bukan setelah commit). Jika listener `DendaDikenakan` gagal dengan exception, perubahan denda di baris 213 akan ikut dibatalkan oleh rollback.

#### Baris 227-260: Method `injectSisaDp()`, jatuh tempo dinamis, dan `firstOrCreate` tagihan sisa DP
```php
    /**
     * Inject sisa DP ke tagihan bulan pertama calon penyewa (Koreksi Finansial v2.1).
     */
    public function injectSisaDp(Penyewa $penyewa, float $nominalSisa): void
    {
        $tanggalMasuk = Carbon::parse($penyewa->tanggal_masuk);
        $bulanMulai = $tanggalMasuk->month;
        $tahunMulai = $tanggalMasuk->year;

        // Hitung jatuh tempo dinamis khusus pelunasan Sisa DP
        $waktuKedatangan = $tanggalMasuk->copy()->startOfDay();
        $waktuToleransi24Jam = now()->addDay()->startOfDay();
        
        $jatuhTempoSisaDp = $waktuKedatangan->greaterThan($waktuToleransi24Jam) 
                            ? $waktuKedatangan 
                            : $waktuToleransi24Jam;

        // firstOrCreate mencegah duplikasi jika admin klik konfirmasi dua kali
        $tagihan = Tagihan::firstOrCreate(
            ['penyewa_id' => $penyewa->id, 'periode_bulan' => $bulanMulai, 'periode_tahun' => $tahunMulai],
            [
                'order_id'            => sprintf('TGH-%d-%04d%02d', $penyewa->id, $tahunMulai, $bulanMulai),
                'tanggal_tagihan'     => Carbon::create($tahunMulai, $bulanMulai, 1),
                'tanggal_jatuh_tempo' => $jatuhTempoSisaDp,
                'nominal_pokok'       => $nominalSisa, // Set pokok sebesar sisa kewajiban (70%) agar sinkron dengan total untuk Midtrans & Denda
                'nominal_denda'       => 0,
                'nominal_total'       => $nominalSisa,
                'keterangan'          => sprintf(
                    'Tagihan bulan pertama (Skema DP Reservasi). Sisa wajib dilunasi: Rp %s.',
                    number_format($nominalSisa, 0, ',', '.')
                ),
                'status'              => 'pending',
            ]
        );
```
- Arti: Membuat tagihan pelunasan sisa DP (70% dari total harga sewa) untuk periode bulan masuk penyewa dengan jatuh tempo dinamis, memilih tanggal paling akhir antara hari kedatangan penyewa atau 24 jam sejak sekarang.
- Fungsi: Menyetel baik `nominal_pokok` maupun `nominal_total` sebesar `$nominalSisa` (bukan harga sewa penuh 100%) lalu menyimpannya lewat `Tagihan::firstOrCreate()` dengan kunci unik `(penyewa_id, periode_bulan, periode_tahun)`.
- Kegunaan: Dipanggil oleh `TransisiPenyewaService::transisi()` ketika admin mengonfirmasi reservasi bertipe DP (`is_dp = true` dan `nominal_sisa > 0`).
- Manfaat & Dampak: Menyetel `nominal_pokok = $nominalSisa` menghindarkan ketidaksinkronan saat Midtrans memeriksa `gross_amount == sum(item_details)` dan memastikan denda 5% nanti dihitung dari sisa kewajiban, bukan dari total harga yang sebagian sudah dibayar lewat DP. Aturan jatuh tempo dinamis juga memberi kelonggaran minimal 1 hari bila admin mengonfirmasi reservasi tepat pada hari H kedatangan atau sesudahnya.

#### Baris 262-286: Reset tagihan lama jika sudah ada, hapus pembayaran lama, dan trigger event
```php
        // Antisipasi dua kondisi:
        // (A) Tagihan sudah dibuat scheduler sebelum admin konfirmasi → update nominal
        // (B) Tagihan dari masa sewa SEBELUMNYA (penyewa checkout lalu reservasi ulang) → reset penuh ke pending
        if (!$tagihan->wasRecentlyCreated) {
            $tagihan->update([
                'nominal_pokok'     => $nominalSisa,
                'nominal_denda'     => 0,
                'nominal_total'     => $nominalSisa,
                'status'            => 'pending',         // WAJIB: reset dari 'lunas' lama jika ini tagihan lama
                'tanggal_bayar'     => null,              // Hapus tanggal bayar lama agar tidak membingungkan
                'metode_pembayaran' => null,              // Hapus metode pembayaran lama
                'keterangan'        => sprintf(
                    'Tagihan bulan pertama (Penyesuaian DP). Sisa kewajiban: Rp %s.',
                    number_format($nominalSisa, 0, ',', '.')
                ),
            ]);

            // Hapus record pembayaran lama dari masa sewa sebelumnya agar nota tidak mengacu ke transaksi lama
            $tagihan->pembayaran()->delete();
        }

        if ($tagihan->wasRecentlyCreated) {
            event(new TagihanDibuat($tagihan));
        }
    }
```
- Arti: Jika baris tagihan untuk periode bulan masuk ternyata sudah ada sebelumnya (`!$tagihan->wasRecentlyCreated`), sistem menimpa nominalnya dengan `$nominalSisa`, mereset statusnya kembali ke `'pending'`, mengosongkan `tanggal_bayar` dan `metode_pembayaran`, serta menghapus semua record `pembayaran` yang menempel pada tagihan tersebut. Event `TagihanDibuat` hanya ditembakkan bila tagihan memang baru dibuat.
- Fungsi: Menangani dua skenario nyata: scheduler tanggal 1 yang terlanjur mencetak tagihan penuh sebelum admin menekan tombol konfirmasi reservasi, atau penyewa lama yang baru checkout di bulan ini lalu langsung reservasi ulang di bulan yang sama memakai record `Penyewa` hasil `restore()`.
- Kegunaan: Memastikan penghuni yang kembali masuk dengan skema DP melihat tagihan sisa 70% berstatus `'pending'`, bukannya tertipu status `'lunas'` milik kontrak lamanya.
- Manfaat & Dampak: Penghapusan `$tagihan->pembayaran()->delete()` bersifat destruktif bagi riwayat pembayaran periode yang sama jika penyewa checkout dan reservasi ulang pada bulan dan tahun identik. Selain itu, perhatikan bahwa blok update baris 266-277 tidak ikut memperbarui `tanggal_jatuh_tempo` ke `$jatuhTempoSisaDp`, sehingga tagihan hasil overwrite mewarisi tanggal jatuh tempo lama; dan karena `event(new TagihanDibuat)` hanya jalan saat `wasRecentlyCreated`, jalur overwrite tidak mengirim notifikasi tagihan baru.

#### Baris 288-341: Method `injectLunasPenuh()` dan pembentukan tagihan lunas reservasi online
```php
    /**
     * Inject tagihan lunas penuh (Full Payment) calon penyewa.
     */
    public function injectLunasPenuh(Penyewa $penyewa, Reservasi $reservasi, ?int $adminId = null): void
    {
        $tanggalMasuk = Carbon::parse($penyewa->tanggal_masuk);
        $bulanMulai = $tanggalMasuk->month;
        $tahunMulai = $tanggalMasuk->year;

        DB::transaction(function () use ($penyewa, $reservasi, $bulanMulai, $tahunMulai, $adminId) {
            $durasi = (int) ($reservasi->durasi ?? 1);
            $satuan = match ($reservasi->tipe_sewa) {
                'harian' => 'hari',
                'mingguan' => 'minggu',
                default => 'bulan',
            };
            $keteranganFullPayment = $durasi > 1
                ? "Tagihan sewa {$durasi} {$satuan} lunas via Reservasi Online (Full Payment)."
                : 'Tagihan bulan pertama lunas via Reservasi Online (Full Payment).';

            // Cek jika tagihan sudah terlanjur dibuat oleh scheduler
            $tagihan = Tagihan::where([
                'penyewa_id' => $penyewa->id,
                'periode_bulan' => $bulanMulai,
                'periode_tahun' => $tahunMulai
            ])->first();

            if ($tagihan) {
                $tagihan->update([
                    'nominal_pokok' => $reservasi->total_harga,
                    'nominal_denda' => 0,
                    'nominal_total' => $reservasi->total_harga,
                    'status' => 'lunas',
                    'metode_pembayaran' => $reservasi->metode_pembayaran,
                    'keterangan' => $keteranganFullPayment,
                ]);
            } else {
                // [1] Buat Tagihan dengan status langsung 'lunas'
                $tagihan = Tagihan::create([
                    'penyewa_id'          => $penyewa->id,
                    'order_id'            => sprintf('TGH-%d-%04d%02d', $penyewa->id, $tahunMulai, $bulanMulai),
                    'periode_bulan'       => $bulanMulai,
                    'periode_tahun'       => $tahunMulai,
                    'tanggal_tagihan'     => Carbon::create($tahunMulai, $bulanMulai, 1),
                    'tanggal_jatuh_tempo' => Carbon::create($tahunMulai, $bulanMulai, 10),
                    'nominal_pokok'       => $reservasi->total_harga,
                    'nominal_denda'       => 0,
                    'nominal_total'       => $reservasi->total_harga,
                    'bulan_keterlambatan' => 0,
                    'status'              => 'lunas',
                    'metode_pembayaran'   => $reservasi->metode_pembayaran,
                    'keterangan'          => $keteranganFullPayment,
                ]);
            }
```
- Arti: Membuka transaksi database untuk menyinkronkan reservasi full payment yang sudah dibayar lunas ke tabel `tagihans`, baik dengan memperbarui tagihan yang terlanjur terbuat oleh scheduler maupun membuat baris tagihan baru berstatus `'lunas'` sebesar `$reservasi->total_harga`.
- Fungsi: Menyusun teks `keterangan` yang membedakan durasi lebih dari satu unit (misalnya 3 bulan atau 7 hari) dengan durasi tunggal, mengecek keberadaan tagihan pada periode `(penyewa_id, bulanMulai, tahunMulai)`, lalu mengisi `nominal_pokok`, `nominal_total`, `status = 'lunas'`, serta `metode_pembayaran` sesuai data reservasi.
- Kegunaan: Dipanggil `TransisiPenyewaService::transisi()` saat reservasi non-DP berstatus `'lunas'` dikonfirmasi oleh admin menjadi penghuni aktif.
- Manfaat & Dampak: Mencatat tagihan lunas di awal membuat histori pembayaran penyewa di portal langsung muncul rapi dan mencegah scheduler menerbitkan tagihan duplikat pada bulan masuk yang sama. Kalau pengecekan `$tagihan` di baris 309 dihapus dan langsung `Tagihan::create()`, konfirmasi reservasi setelah scheduler tanggal 1 jalan bakal meledak terkena unique constraint violation.

#### Baris 343-357: Pencatatan `Pembayaran` reservasi lunas dan event `PembayaranBerhasil`
```php
            // [2] Buat record Pembayaran (digunakan untuk otorisasi dan history, nota di-generate secara client-side)
            $pembayaran = Pembayaran::create([
                'tagihan_id'       => $tagihan->id,
                'transaction_id'   => $reservasi->transaction_id ?? sprintf('PAY-RSV-%d-%d', $reservasi->id, time()),
                'payment_type'     => $reservasi->metode_pembayaran === 'midtrans' ? 'midtrans' : 'cash',
                'nominal'          => $reservasi->total_harga,
                'status_midtrans'  => $reservasi->metode_pembayaran === 'midtrans' ? 'settlement' : 'cash_confirmed',
                'dikonfirmasi_oleh' => $reservasi->metode_pembayaran === 'cash' ? $adminId : null,
                'tanggal_bayar'    => $reservasi->tanggal_konfirmasi ?? Carbon::now(),
            ]);

            // [3] Trigger event → Dompdf cetak PDF nota + kirim WA/Email konfirmasi
            event(new PembayaranBerhasil($pembayaran));
        });
    }
```
- Arti: Membuat baris transaksi di tabel `pembayarans` dengan membedakan metode `'midtrans'` (status `'settlement'`, tanpa `dikonfirmasi_oleh`) melawan `'cash'` (status `'cash_confirmed'`, mencatat `$adminId`), lalu memicu event `PembayaranBerhasil`.
- Fungsi: Melengkapi tagihan lunas dengan bukti bayar resmi agar muncul di buku pemasukan dashboard (`DashboardAnalyticsService` menghitung `Pembayaran` berstatus `'settlement'` / `'cash_confirmed'`) serta di halaman riwayat nota penyewa.
- Kegunaan: Menjembatani alur pembayaran dari modul Reservasi ke modul Tagihan dan Pembayaran sehingga akuntansi pemasukan tetap satu pintu setelah reservasi dikonfirmasi.
- Manfaat & Dampak: Pembuatan record `Pembayaran` di sini bekerja berpasangan dengan perubahan status `Reservasi` menjadi `'dikonfirmasi'` di `TransisiPenyewaService`: begitu status reservasi pindah dari `'lunas'` ke `'dikonfirmasi'`, `DashboardAnalyticsService` berhenti menghitung `$reservasiFull` dan beralih menghitung `$pembayaranPokok` dari baris ini sehingga omzet tidak tercatat ganda.

#### Baris 359-415: Method `injectManualPenyewaLunas()` untuk pendaftaran manual via admin
```php
    /**
     * Inject tagihan lunas penuh (Full Payment) untuk pendaftaran manual penyewa baru.
     */
    public function injectManualPenyewaLunas(Penyewa $penyewa, ?int $adminId = null): void
    {
        $tanggalMasuk = Carbon::parse($penyewa->tanggal_masuk);
        $bulanMulai = $tanggalMasuk->month;
        $tahunMulai = $tanggalMasuk->year;

        DB::transaction(function () use ($penyewa, $bulanMulai, $tahunMulai, $adminId) {
            $nominalPokok = $penyewa->harga_sewa ?? ($penyewa->kamar ? $penyewa->kamar->harga_bulan : 0);
            $deposit = $penyewa->deposit ?? 0;
            $nominalTotal = $nominalPokok + $deposit;

            // Cek jika tagihan sudah terlanjur dibuat oleh scheduler
            $tagihan = Tagihan::where([
                'penyewa_id' => $penyewa->id,
                'periode_bulan' => $bulanMulai,
                'periode_tahun' => $tahunMulai
            ])->first();

            if ($tagihan) {
                $tagihan->update([
                    'nominal_pokok' => $nominalPokok,
                    'nominal_denda' => 0,
                    'nominal_total' => $nominalTotal,
                    'status' => 'lunas',
                    'metode_pembayaran' => 'cash',
                    'keterangan' => sprintf(
                        'Tagihan awal lunas via Pendaftaran Manual WhatsApp (Sewa: Rp %s, Deposit: Rp %s).',
                        number_format($nominalPokok, 0, ',', '.'),
                        number_format($deposit, 0, ',', '.')
                    ),
                ]);
            } else {
                // [1] Buat Tagihan dengan status langsung 'lunas'
                $tagihan = Tagihan::create([
                    'penyewa_id'          => $penyewa->id,
                    'order_id'            => sprintf('TGH-MNL-%d-%04d%02d', $penyewa->id, $tahunMulai, $bulanMulai),
                    'periode_bulan'       => $bulanMulai,
                    'periode_tahun'       => $tahunMulai,
                    'tanggal_tagihan'     => Carbon::create($tahunMulai, $bulanMulai, 1),
                    'tanggal_jatuh_tempo' => Carbon::create($tahunMulai, $bulanMulai, 10),
                    'nominal_pokok'       => $nominalPokok,
                    'nominal_denda'       => 0,
                    'nominal_total'       => $nominalTotal,
                    'bulan_keterlambatan' => 0,
                    'status'              => 'lunas',
                    'metode_pembayaran'   => 'cash',
                    'keterangan'          => sprintf(
                        'Tagihan awal lunas via Pendaftaran Manual WhatsApp (Sewa: Rp %s, Deposit: Rp %s).',
                        number_format($nominalPokok, 0, ',', '.'),
                        number_format($deposit, 0, ',', '.')
                    ),
                ]);
            }
```
- Arti: Menghitung total kewajiban awal penyewa manual (`harga_sewa + deposit`), lalu memperbarui tagihan periode masuk jika sudah ada atau membuat tagihan baru dengan prefiks `TGH-MNL-` berstatus `'lunas'` dan metode `'cash'`.
- Fungsi: Membukukan uang masuk pendaftaran manual (sewa bulan pertama ditambah uang jaminan/deposit) secara langsung ke tabel `tagihans` dengan rincian nominal sewa dan deposit tertulis jelas di kolom `keterangan`.
- Kegunaan: Dipanggil dari `AdminPenyewaService::registerPenyewa()` saat admin mendaftarkan penghuni baru tanpa melewati alur reservasi online.
- Manfaat & Dampak: Prefix `TGH-MNL-` memudahkan admin dan auditor membedakan tagihan hasil input manual dengan tagihan bulanan otomatis (`TGH-`) atau perpanjangan (`TGH-EXT-`). Perhatikan pula bahwa `$nominalTotal` menggabungkan sewa pokok dan deposit dalam satu tagihan lunas; kalau suatu saat deposit dipisah ke akun liabilitas tersendiri, rumus baris 371 ini perlu disesuaikan agar laba dashboard tidak menganggap deposit sebagai pendapatan murni.

#### Baris 416-430: Pencatatan `Pembayaran` tunai manual dan event `PembayaranCashDikonfirmasi`
```php
            // [2] Buat record Pembayaran (digunakan untuk otorisasi dan history, nota di-generate secara client-side)
            $pembayaran = Pembayaran::create([
                'tagihan_id'       => $tagihan->id,
                'transaction_id'   => sprintf('PAY-MNL-%d-%d', $penyewa->id, time()),
                'payment_type'     => 'cash',
                'nominal'          => $nominalTotal,
                'status_midtrans'  => 'cash_confirmed',
                'dikonfirmasi_oleh' => $adminId,
                'tanggal_bayar'    => Carbon::now(),
            ]);

            // [3] Trigger event → Dompdf cetak PDF nota + kirim WA/Email konfirmasi
            event(new \App\Events\PembayaranCashDikonfirmasi($pembayaran));
        });
    }
```
- Arti: Menyimpan baris `Pembayaran` tunai dengan ID transaksi `PAY-MNL-{penyewa_id}-{timestamp}`, status `'cash_confirmed'`, ID admin yang mengonfirmasi, dan menembakkan event `PembayaranCashDikonfirmasi`.
- Fungsi: Memastikan uang tunai dari pendaftaran manual langsung masuk ke rekap pemasukan bulanan dan memicu listener konfirmasi pembayaran tunai.
- Kegunaan: Memberikan jejak audit siapa admin yang menerima pembayaran awal sekaligus mengaktifkan akses cetak nota untuk penyewa baru tersebut.
- Manfaat & Dampak: Karena `time()` beresolusi detik dan dipasangkan dengan `$penyewa->id` yang baru dibuat, risiko bentrok `transaction_id` praktis nihil. Namun, pemanggilan `event(...)` berada di dalam `DB::transaction()`, sehingga kegagalan listener sinkron akan ikut me-rollback transaksi pendaftaran manual ini.

#### Baris 432-471: Method `perpanjangKontrakManual()`, strict unit matching, dan kalkulasi tarif perpanjangan
```php
    /**
     * Perpanjangan kontrak manual untuk penyewa harian/mingguan yang overdue.
     */
    public function perpanjangKontrakManual(Penyewa $penyewa, int $durasiTambahan, string $tipeSewa): Tagihan
    {
        return DB::transaction(function () use ($penyewa, $durasiTambahan, $tipeSewa) {
            // Validasi Strict Unit Matching
            if ($tipeSewa !== $penyewa->tipe_sewa) {
                throw new \InvalidArgumentException('Unit perpanjangan harus sama dengan tipe sewa awal penyewa.');
            }

            if ($penyewa->status !== 'aktif' || !in_array($penyewa->tipe_sewa, ['harian', 'mingguan'])) {
                throw new \InvalidArgumentException('Hanya penyewa harian/mingguan aktif yang dapat diperpanjang secara manual.');
            }

            $kamar = $penyewa->kamar;
            if (!$kamar) {
                throw new \Exception('Penyewa tidak memiliki kamar yang valid.');
            }

            // Tentukan tanggal mulai perpanjangan: tanggal keluar seharusnya yang lama
            $tanggalMulaiPerpanjangan = $penyewa->tanggal_keluar_seharusnya ?? $penyewa->tanggal_masuk;

            // Hitung tanggal keluar baru
            $tanggalKeluarBaru = Carbon::parse($tanggalMulaiPerpanjangan);
            if ($tipeSewa === 'harian') {
                $tanggalKeluarBaru->addDays($durasiTambahan);
                $tarifPerUnit = $kamar->harga_harian ?? ($kamar->harga_bulan / 30);
            } else {
                $tanggalKeluarBaru->addWeeks($durasiTambahan);
                $tarifPerUnit = $kamar->harga_mingguan ?? ($kamar->harga_bulan / 4);
            }

            $nominalTagihan = ceil($tarifPerUnit * $durasiTambahan);

            // Update info penyewa (akumulasikan durasi dan ubah tanggal_keluar_seharusnya)
            $penyewa->durasi = $penyewa->durasi + $durasiTambahan;
            $penyewa->tanggal_keluar_seharusnya = $tanggalKeluarBaru->toDateString();
            $penyewa->save();
```
- Arti: Memvalidasi bahwa penyewa berstatus `'aktif'`, bertipe `'harian'` atau `'mingguan'`, dan unit perpanjangan yang diminta sama persis dengan `tipe_sewa` awal; lalu menambah hari/minggu dari `tanggal_keluar_seharusnya` lama, menghitung tarif prorata dengan pembulatan ke atas `ceil()`, dan memperbarui kolom `durasi` serta `tanggal_keluar_seharusnya` milik penyewa.
- Fungsi: Menjaga aturan bisnis agar penyewa bulanan (yang sudah punya scheduler bulanan otomatis) dan penyewa nonaktif tidak diproses di jalur perpanjangan manual, serta menghindari perubahan unit campur aduk antara harian dan mingguan dalam satu kontrak. Jika `harga_harian` atau `harga_mingguan` di tabel `kamars` null, sistem memakai fallback `harga_bulan / 30` (harian) atau `harga_bulan / 4` (mingguan).
- Kegunaan: Dipanggil dari `Admin\PenyewaController::perpanjang()` saat penghuni harian atau mingguan ingin menambah hari/minggu menginap.
- Manfaat & Dampak: Memakai `tanggal_keluar_seharusnya` lama sebagai titik awal perpanjangan (bukan tanggal hari ini) mencegah celah hari menginap gratis jika penyewa baru lapor perpanjangan setelah lewat 1-2 hari overdue. Pembulatan `ceil()` memastikan nominal tagihan berupa rupiah bulat yang tidak memiliki pecahan desimal saat dikirim ke Midtrans.

#### Baris 472-496: Pembuatan tagihan perpanjangan `TGH-EXT-...` dan event `TagihanDibuat`
```php
            // Buat tagihan baru untuk masa perpanjangan
            $now = Carbon::now();
            $orderId = "TGH-EXT-{$penyewa->id}-" . $now->format('YmdHis');

            $tagihan = Tagihan::create([
                'penyewa_id' => $penyewa->id,
                'order_id' => $orderId,
                'periode_bulan' => $now->month,
                'periode_tahun' => $now->year,
                'tanggal_tagihan' => $now->toDateString(),
                'tanggal_jatuh_tempo' => $now->copy()->addDays(2)->toDateString(), // Tempo cepat untuk perpanjangan harian/mingguan
                'nominal_pokok' => $nominalTagihan,
                'nominal_total' => $nominalTagihan,
                'status' => 'pending',
                'keterangan' => "Tagihan Perpanjangan Manual ({$durasiTambahan} {$tipeSewa}) untuk Kamar {$kamar->nomor_kamar}."
            ]);

            event(new TagihanDibuat($tagihan));

            return $tagihan;
        });
    }
}

// Billing Pipeline: Automated periodic invoice generation bypassing active full-payment leases.
```
- Arti: Membuat record `Tagihan` baru berstatus `'pending'` dengan `order_id` berbasis timestamp detik (`TGH-EXT-{id}-{YmdHis}`), tenggat jatuh tempo singkat 2 hari sejak hari ini, lalu menembakkan event `TagihanDibuat` dan mengembalikan objek `$tagihan`.
- Fungsi: Menambahkan tagihan perpanjangan ke portal penyewa agar bisa dibayar via Midtrans ataupun tunai oleh admin dalam satu transaksi atomik bersama pembaruan durasi penyewa.
- Kegunaan: Menyelesaikan proses perpanjangan kontrak jangka pendek sekaligus memberitahu penyewa lewat listener `TagihanDibuat`.
- Manfaat & Dampak: Perlu kehati-hatian terhadap constraint unik tabel `tagihans` apabila kolom `(penyewa_id, periode_bulan, periode_tahun)` masih punya unique index: jika penyewa harian memperpanjang dua kali di bulan yang sama, `Tagihan::create()` dengan `periode_bulan = $now->month` dan `periode_tahun = $now->year` akan membentur unique index tersebut (kecuali skema migrasi sudah melonggarkannya). Selain itu, `event(new TagihanDibuat($tagihan))` masih dipanggil di dalam closure `DB::transaction()`.

**Catatan Baris Kritis**
- Baris 51-54: `$penyewa->hasActiveCoveredContract($tanggalTagihan)` menjadi benteng utama agar penyewa yang membayar multi-bulan di muka tidak ditagih dua kali setiap tanggal 1.
- Baris 65-84: Kombinasi `Tagihan::firstOrCreate()` dalam transaksi dan `catch (UniqueConstraintViolationException)` mencegah tagihan kembar ketika scheduler berjalan paralel, sekaligus mengisolasi bentrokan per penyewa.
- Baris 117-158: Kombinasi `lockForUpdate()`, re-validasi status (`pending`/`terlambat`), perbandingan bulan-tahun anti overflow Carbon, dan gerbang `nominal_denda == 0` menjaga denda flat 5% tidak pernah dihitung ganda maupun menimpa tagihan yang barusan lunas.
- Baris 195-219: `terapkanDendaDirect()` mengunci baris tagihan dan memeriksa `nominal_denda == 0`, tetapi tidak mengubah kolom `status` menjadi `'terlambat'` dan menembakkan `DendaDikenakan` di dalam transaksi DB.
- Baris 265-281: `injectSisaDp()` menghapus seluruh record `$tagihan->pembayaran()->delete()` ketika menimpa tagihan lama pada periode bulan yang sama, dan tidak memperbarui kolom `tanggal_jatuh_tempo` pada cabang update tersebut.
- Baris 476-487: `perpanjangKontrakManual()` langsung memakai `Tagihan::create()` dengan `periode_bulan` dan `periode_tahun` bulan berjalan; pastikan constraint DB mendukung banyak tagihan perpanjangan dalam satu bulan kalender.

## `app/Services/ReservasiService.php` (127 baris)

**Konteks File**
File ini menjadi pusat aturan kalkulasi harga reservasi, pengecekan bentrok tanggal (double booking), pembuatan reservasi baru, dan pembatalan reservasi. `App\Http\Controllers\Public\LandingController` memanggil `hitungHarga()` untuk simulasi harga di halaman depan agar angka di kalkulator publik selalu sama dengan angka saat checkout, sedangkan `App\Http\Controllers\Penyewa\ReservasiController` memanggil `buatReservasi()` dan `batalkanReservasi()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Deklarasi namespace, import model, dan definisi class
```php
<?php

namespace App\Services;

use App\Models\Kamar;
use App\Models\Reservasi;
use Illuminate\Support\Facades\DB;
use Illuminate\Validation\ValidationException;

class ReservasiService
{
```
- Arti: Mendefinisikan class `ReservasiService` yang berinteraksi dengan model `Kamar` dan `Reservasi`, facade `DB` untuk kontrol transaksi/locking, serta `ValidationException` untuk mengembalikan error validasi terstruktur ke form Laravel.
- Fungsi: Menyiapkan kelas service murni tanpa dependensi konstruktor (stateless) sehingga bisa langsung di-inject ke controller publik maupun portal penyewa.
- Kegunaan: Memisahkan perhitungan harga dan pengaman jadwal kamar dari controller agar kedua jalur (publik dan penyewa) berbagi logika yang persis sama.
- Manfaat & Dampak: Menggunakan `ValidationException` membuat penolakan double booking otomatis ditangani oleh exception handler Laravel menjadi respons redirect plus flash error di web atau HTTP 422 di permintaan JSON/AJAX.

#### Baris 12-40: Method `hitungHarga()` dengan diskon durasi dan pecahan DP
```php
    /**
     * Calculate dynamic pricing based on rental type and duration.
     */
    public function hitungHarga(Kamar $kamar, string $tipeSewa, int $durasi): array
    {
        $hargaDasar = $kamar->harga_bulan;
        $dpPercentage = config('reservasi.dp_percentage', 0.30);

        $totalHarga = match ($tipeSewa) {
            'harian'   => ($kamar->harga_harian ?? ($hargaDasar / 30)) * $durasi,
            'mingguan' => ($kamar->harga_mingguan ?? ($hargaDasar / 4)) * $durasi,
            'bulanan'  => $hargaDasar * $durasi,
            default    => $hargaDasar * $durasi,
        };

        $discount = \App\Models\Setting::getDiscountForDuration($tipeSewa, $durasi);
        if ($discount > 0) {
            $totalHarga = $totalHarga * (1 - ($discount / 100));
        }

        $nominalDp = $totalHarga * $dpPercentage;
        $nominalSisa = $totalHarga - $nominalDp;

        return [
            'total_harga' => round($totalHarga, 2),
            'nominal_dp' => round($nominalDp, 2),
            'nominal_sisa' => round($nominalSisa, 2),
        ];
    }
```
- Arti: Menghitung total biaya sewa berdasarkan tarif kamar sesuai `tipeSewa` (dengan fallback `harga_bulan / 30` untuk harian dan `harga_bulan / 4` untuk mingguan), memotong harga dengan persentase diskon durasi dari tabel `settings`, lalu memecahnya menjadi `nominal_dp` (default 30% dari `config/reservasi.php`) dan `nominal_sisa` (70%), semuanya dibulatkan dua angka di belakang koma.
- Fungsi: Menjalankan perhitungan finansial di sisi server dan mengembalikan array asosiatif berisi `total_harga`, `nominal_dp`, dan `nominal_sisa`.
- Kegunaan: Dipakai di `LandingController` untuk menampilkan rincian estimasi harga kamar secara real time dan di `buatReservasi()` untuk mengunci angka tagihan resmi saat reservasi dibuat.
- Manfaat & Dampak: Karena dihitung di satu tempat di server, manipulasi input harga dari browser/DevTools tidak akan memengaruhi nominal reservasi yang tersimpan. Perhatikan satu detail pembulatan di baris 36-38: karena `round(..., 2)` dilakukan terpisah untuk `total_harga`, `nominal_dp`, dan `nominal_sisa`, dalam kasus angka pecahan berulang bisa muncul selisih 0,01 rupiah (sebelum akhirnya di-cast ke integer rupiah saat dikirim ke Midtrans).

#### Baris 42-69: Method `cekDoubleBooking()` dengan proteksi lock transaksi dan cek penghuni aktif
```php
    /**
     * Check if a room is already booked on the specified date range.
     */
    public function cekDoubleBooking(Kamar $kamar, string $tanggalMulai, string $tanggalSelesai): bool
    {
        $query = Reservasi::query()
            ->overlapDengan($kamar->id, $tanggalMulai, $tanggalSelesai)
            ->aktif();

        if (DB::transactionLevel() > 0) {
            $query->lockForUpdate();
        }

        $hasOverlapReservasi = $query->exists();

        $hasOverlapPenyewa = \App\Models\Penyewa::where('kamar_id', $kamar->id)
            ->where('status', 'aktif')
            ->where(function ($q) use ($tanggalMulai, $tanggalSelesai) {
                $q->where('tanggal_masuk', '<=', $tanggalSelesai)
                  ->where(function ($sub) use ($tanggalMulai) {
                      $sub->where('tanggal_keluar', '>=', $tanggalMulai)
                          ->orWhereNull('tanggal_keluar');
                  });
            })
            ->exists();

        return $hasOverlapReservasi || $hasOverlapPenyewa;
    }
```
- Arti: Mengecek dua sumber bentrok sekaligus untuk satu kamar pada rentang `$tanggalMulai` sampai `$tanggalSelesai`: pertama memeriksa baris `Reservasi` aktif yang beririsan (memasang `lockForUpdate()` hanya jika sedang berada di dalam transaksi DB), kedua memeriksa tabel `penyewas` aktif yang periode tinggalnya bertabrakan atau belum punya `tanggal_keluar` (masih menghuni tanpa batas keluar).
- Fungsi: Mengeksekusi dua query `EXISTS` ringan tanpa menarik seluruh model ke memori, lalu mengembalikan `true` jika salah satu sumber menunjukkan kamar sedang terpakai.
- Kegunaan: Dipanggil langsung oleh `buatReservasi()` untuk menolak booking bertabrakan, dan juga bisa dipanggil standalone di luar transaksi (karena pengecekan `DB::transactionLevel() > 0` menghindari error/perilaku lock sia-sia di luar transaksi).
- Manfaat & Dampak: Pengecekan ke tabel `Penyewa` aktif di baris 57-66 menutup celah bagi penghuni yang masuk lewat pendaftaran manual admin (yang tidak punya baris `Reservasi`). Jika blok `$hasOverlapPenyewa` ini dibuang, kamar yang sudah dihuni penyewa manual bisa tetap dibooking dari website publik.

#### Baris 71-95: Awal `buatReservasi()`, penguncian baris kamar, kalkulasi tanggal selesai, dan validasi bentrok
```php
    /**
     * Create a new reservation atomically under a database transaction.
     */
    public function buatReservasi(array $data): Reservasi
    {
        return DB::transaction(function () use ($data) {
            $kamar = Kamar::lockForUpdate()->findOrFail($data['kamar_id']);

            if (!isset($data['tanggal_selesai'])) {
                $tanggalMulai = \Illuminate\Support\Carbon::parse($data['tanggal_mulai']);
                $tanggalSelesai = match ($data['tipe_sewa']) {
                    'harian'   => $tanggalMulai->copy()->addDays((int)$data['durasi']),
                    'mingguan' => $tanggalMulai->copy()->addWeeks((int)$data['durasi']),
                    'bulanan'  => $tanggalMulai->copy()->addMonths((int)$data['durasi']),
                    default    => $tanggalMulai->copy()->addMonths((int)$data['durasi']),
                };
                $data['tanggal_selesai'] = $tanggalSelesai->toDateString();
            }

            if ($this->cekDoubleBooking($kamar, $data['tanggal_mulai'], $data['tanggal_selesai'])) {
                throw ValidationException::withMessages([
                    'kamar_id' => 'Kamar sudah ter-booking pada rentang tanggal tersebut.'
                ]);
            }
```
- Arti: Memulai transaksi DB, langsung mengunci baris `Kamar` tujuan lewat `Kamar::lockForUpdate()->findOrFail(...)`, menghitung `tanggal_selesai` otomatis dari `tanggal_mulai` ditambah durasi jika belum dikirim pemanggil, lalu menolak proses dengan `ValidationException` bila `cekDoubleBooking()` mendeteksi bentrokan.
- Fungsi: Menjadikan baris `kamars` sebagai titik serialisasi (mutex di level database): semua request yang hendak memesan kamar yang sama terpaksa antre satu per satu di baris 77 sebelum masuk ke `cekDoubleBooking()`.
- Kegunaan: Dipanggil `Penyewa\ReservasiController` saat calon penghuni menekan tombol buat reservasi kamar.
- Manfaat & Dampak: Mengunci `kamars` lebih dulu sebelum `reservasis` (di baris 52 dalam `cekDoubleBooking()`) menetapkan konvensi urutan lock global (`kamars` lalu `reservasis`) yang juga diikuti oleh `Admin\ReservasiController::konfirmasi()` dan `Api\SnapTokenController::generateReservasi()`. Tanpa lock pada baris `Kamar` di awal, dua calon penyewa yang mengklik pesan bersamaan pada kamar kosong yang belum punya record di tabel `reservasis` bakal sama-sama lolos `cekDoubleBooking()` dan memicu double booking.

#### Baris 96-114: Generasi `order_id`, penyimpanan `Reservasi`, dan pemicuan event `ReservasiDibuat`
```php
            $userId = $data['user_id'];
            $timestamp = time() . '-' . rand(1000, 9999);
            $orderId = "RSV-{$userId}-{$timestamp}";

            $rincianHarga = $this->hitungHarga($kamar, $data['tipe_sewa'], $data['durasi']);

            $reservasi = Reservasi::create(array_merge($data, [
                'order_id' => $orderId,
                'total_harga' => $rincianHarga['total_harga'],
                'nominal_dp' => $rincianHarga['nominal_dp'],
                'nominal_sisa' => $rincianHarga['nominal_sisa'],
                'status' => 'pending',
            ]));

            event(new \App\Events\ReservasiDibuat($reservasi));

            return $reservasi;
        });
    }
```
- Arti: Membentuk kode pesanan unik berformat `RSV-{userId}-{epoch}-{4 digit acak}`, menghitung ulang harga lewat `hitungHarga()`, menimpa field sensitif (`order_id`, `total_harga`, `nominal_dp`, `nominal_sisa`, `status = 'pending'`) pada array `$data` lewat `array_merge()`, menyimpan record `Reservasi`, menembakkan event `ReservasiDibuat`, dan mengembalikan objek reservasi.
- Fungsi: Menyimpan transaksi reservasi baru dalam keadaan menunggu pembayaran (`pending`) sambil memastikan angka finansial dan status tidak bisa disusupi dari input `$data` karena key hasil server berada di argumen kedua `array_merge()`.
- Kegunaan: Menyelesaikan tahap pemesanan kamar dan mengabarkan admin/penyewa melalui listener `ReservasiDibuat`.
- Manfaat & Dampak: Penambahan `rand(1000, 9999)` di belakang `time()` menekan risiko tabrakan `order_id` jika satu user mengirim dua request di detik yang sama. Catatan: `event(new ReservasiDibuat($reservasi))` dipanggil di dalam `DB::transaction()`, sehingga error pada listener sinkron akan menggagalkan penyimpanan reservasi. Selain itu, ketika penyewa nanti membuka pembayaran Midtrans, `MidtransService::createSnapTokenReservasi()` akan menimpa `order_id` ini dengan format `RSV-{reservasi_id}-{timestamp}` agar sesuai transaksi Midtrans terbaru.

#### Baris 116-127: Method `batalkanReservasi()` dan penutup class
```php
    /**
     * Cancel a pending reservation.
     */
    public function batalkanReservasi(Reservasi $reservasi): void
    {
        DB::transaction(function () use ($reservasi) {
            $reservasi->update(['status' => 'batal']);
        });
    }
}

// Reservation State Engine: Guard against double-booking and room overlap collisions.
```
- Arti: Membungkus pembaruan status reservasi menjadi `'batal'` ke dalam satu blok `DB::transaction()`.
- Fungsi: Mengubah kolom `status` pada baris `reservasis` menjadi `'batal'` sehingga reservasi tidak lagi masuk scope `aktif()` dan tanggal kamar otomatis terbuka kembali bagi calon penyewa lain.
- Kegunaan: Dipanggil `Penyewa\ReservasiController` saat penyewa membatalkan reservasi yang masih tertunda.
- Manfaat & Dampak: Method ini sendiri tidak mengecek apakah status saat ini masih `'pending'` dan tidak memasang `lockForUpdate()`; validasi status saat ini sepenuhnya bergantung pada controller pemanggil. Jika suatu hari ada jalur lain memanggil `batalkanReservasi()` secara langsung tanpa validasi status, reservasi yang sudah `'lunas'` atau `'dikonfirmasi'` bisa terlanjur berubah jadi `'batal'`.

**Catatan Baris Kritis**
- Baris 20-39: Rumus harga, diskon durasi dari `Setting`, serta pecahan DP 30%/70% di `hitungHarga()` mengendalikan semua angka reservasi di sisi publik maupun checkout. Salah ubah di sini langsung mengacaukan nominal yang ditagihkan ke Midtrans dan sisa tagihan DP.
- Baris 51-53 dan 77: Urutan lock `Kamar::lockForUpdate()` dulu di `buatReservasi()` lalu `Reservasi::lockForUpdate()` di `cekDoubleBooking()` menjadi kunci utama anti double booking sekaligus pencegah deadlock dengan `Admin\ReservasiController::konfirmasi()` dan `Api\SnapTokenController::generateReservasi()`.
- Baris 57-66: Pengecekan overlap terhadap `Penyewa` aktif hanya mengecek `tanggal_keluar` (bukan `tanggal_keluar_seharusnya`), sehingga kamar dengan penghuni aktif yang belum checkout selalu dianggap terisi untuk tanggal mendatang mana pun.
- Baris 119-124: `batalkanReservasi()` tidak memverifikasi status asal `'pending'` di level service; keamanan transisi state bergantung pada pengecekan di controller pemanggil.

## `app/Services/TransisiPenyewaService.php` (112 baris)

**Konteks File**
File ini mengorkestrasi perpindahan status dari calon penghuni yang sudah membayar reservasi (DP maupun lunas penuh) menjadi `Penyewa` aktif di `asri-boarding-house`. Pemanggil utamanya adalah `App\Http\Controllers\Admin\ReservasiController::konfirmasi()`, yang terlebih dahulu membuka `DB::transaction()` dan mengunci baris `Kamar` sebelum memanggil `transisi()`. Di dalam alurnya, service ini bekerja sama dengan `BillingService` dan memicu event `ReservasiDikonfirmasi`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, import dependensi, dan konstruktor
```php
<?php

namespace App\Services;

use App\Models\Reservasi;
use App\Models\Penyewa;
use App\Events\ReservasiDikonfirmasi;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Log;

class TransisiPenyewaService
{
    /**
     * Create a new service instance.
     */
    public function __construct(protected BillingService $billingService)
    {
    }
```
- Arti: Mendeklarasikan class `TransisiPenyewaService` dengan import model `Reservasi`, `Penyewa`, event `ReservasiDikonfirmasi`, utilitas transaksi/tanggal/log, serta injeksi `BillingService` di konstruktor.
- Fungsi: Memastikan service memiliki akses ke `BillingService` untuk memproses tagihan sisa DP atau mencatat pelunasan penuh saat konversi penyewa berjalan.
- Kegunaan: Menjadi jembatan antara modul pra-huni (Reservasi) dan modul operasional kost (Penyewa & Tagihan).
- Manfaat & Dampak: Pemisahan tanggung jawab ke `BillingService` menjaga file ini fokus pada sinkronisasi status reservasi dan profil penyewa tanpa menduplikasi logika akuntansi tagihan.

#### Baris 21-39: Guard validasi status reservasi dan pengecekan idempotensi
```php
    /**
     * Orkestrasikan pemindahan data calon penyewa menjadi penyewa aktif kost.
     */
    public function transisi(Reservasi $reservasi, int $adminId, array $data = []): Penyewa
    {
        // Pengecekan validitas metode pembayaran dan status
        if ($reservasi->status === 'batal') {
            throw new \Exception('Reservasi telah dibatalkan. Tidak dapat dikonfirmasi.');
        }

        if ($reservasi->metode_pembayaran === 'midtrans' && $reservasi->status === 'pending') {
            throw new \Exception('Reservasi belum dibayar. Tidak dapat dikonfirmasi.');
        }

        // IDEMPOTENCY CHECK
        if ($reservasi->status === 'dikonfirmasi' && $reservasi->penyewa) {
            return $reservasi->penyewa;
        }
```
- Arti: Menolak konfirmasi bila reservasi berstatus `'batal'` atau memakai Midtrans tetapi masih `'pending'`, lalu langsung mengembalikan objek `$reservasi->penyewa` jika reservasi sudah berstatus `'dikonfirmasi'` dan terhubung ke penyewa.
- Fungsi: Bertindak sebagai tiga lapis pagar awal sebelum menyentuh transaksi database: menolak state terlarang sambil mengizinkan metode `'cash'` yang masih `'pending'` (bila ada jalur konfirmasi tunai) serta mencegah duplikasi aksi saat tombol konfirmasi terklik dua kali.
- Kegunaan: Melindungi integritas data ketika admin tidak sengaja mengirim ulang form konfirmasi atau mencoba memproses reservasi Midtrans yang belum dibayar.
- Manfaat & Dampak: Pengecekan idempotensi baris 36-38 membuat pemanggilan ulang pada reservasi yang sudah terkonfirmasi tidak akan memicu `injectSisaDp()` atau `injectLunasPenuh()` untuk kedua kalinya. Kalau guard baris 31-33 dihapus, admin bisa mengaktifkan penghuni Midtrans yang sebenarnya belum melakukan transfer uang sepeser pun.

#### Baris 40-66: Pencarian record penyewa lama (termasuk soft-deleted) dan penyusunan `$dataUpdate`
```php
        $penyewaBaru = DB::transaction(function () use ($reservasi, $adminId, $data) {
            // Cari record penyewa lama milik user yang sama (termasuk yang soft-deleted)
            // Ini terjadi saat penyewa yang sudah checkout ingin reservasi ulang.
            $penyewa = Penyewa::withTrashed()
                ->where('user_id', $reservasi->user_id)
                ->latest()
                ->first();

            $hargaSewa = ($reservasi->tipe_sewa === 'bulanan' && $reservasi->durasi > 0)
                ? ($reservasi->total_harga / $reservasi->durasi)
                : ($reservasi->kamar ? $reservasi->kamar->harga_bulan : 0);

            $dataUpdate = [
                'kamar_id'        => $reservasi->kamar_id,
                'harga_sewa'      => $hargaSewa,
                'nik'             => $data['nik'] ?? '',
                'tanggal_masuk'   => $reservasi->tanggal_mulai ? $reservasi->tanggal_mulai->toDateString() : date('Y-m-d'),
                'tanggal_keluar'  => null,
                'nama_wali'       => $data['nama_wali'] ?? '',
                'no_wali'         => $data['no_wali'] ?? '',
                'deposit'         => $data['deposit'] ?? 0,
                'status'          => 'aktif',
                'tanggal_billing' => 1,
                'tipe_sewa'       => $reservasi->tipe_sewa,
                'durasi'          => $reservasi->durasi,
            ];
```
- Arti: Membuka transaksi DB (otomatis menjadi savepoint karena `Admin\ReservasiController::konfirmasi()` sudah membuka transaksi luar), mencari record `Penyewa` terbaru milik `user_id` tersebut termasuk yang sudah di-soft-delete, menghitung `harga_sewa` per bulan dari `total_harga / durasi` untuk sewa bulanan (sudah memuat potongan diskon durasi), lalu menyusun array atribut penyewa aktif.
- Fungsi: Mempersiapkan data profil penghuni agar siap dipakai baik untuk pemulihan penyewa lama maupun pembuatan penyewa baru, sambil mereset `tanggal_keluar` menjadi `null` dan menyetel `status = 'aktif'` serta `tanggal_billing = 1`.
- Kegunaan: Mendukung skenario repeat customer (mantan penghuni yang sudah checkout lalu kembali menyewa kamar di kost ini tanpa melanggar relasi 1-ke-1 `user_id` pada tabel `penyewas`).
- Manfaat & Dampak: Pembagian `$reservasi->total_harga / $reservasi->durasi` menyimpan harga efektif per bulan pasca-diskon ke kolom `harga_sewa`. Satu hal yang patut dicermati: `$dataUpdate` tidak mengisi kolom `tanggal_keluar_seharusnya`, sehingga pada `Penyewa::create()` baru, `PenyewaObserver::creating()` akan mengisinya dengan default 12 bulan (bukan `$reservasi->tanggal_selesai`), sedangkan pada `restore()` penyewa lama nilai `tanggal_keluar_seharusnya` dari kontrak terdahulu akan tetap terbawa.

#### Baris 67-81: Langkah 1A (restore penyewa lama) vs Langkah 1B (buat penyewa baru)
```php
            if ($penyewa) {
                // Langkah 1A: Penyewa lama ditemukan — restore dan update datanya
                // PenyewaObserver::updated() otomatis mengubah status kamar ke 'terisi'
                $penyewa->restore(); // pulihkan jika soft-deleted
                // Bersihkan NIK lama yang mungkin punya suffix '_deleted_...'
                if (str_contains($penyewa->nik ?? '', '_deleted_')) {
                    $dataUpdate['nik'] = $data['nik'] ?? '';
                }
                $penyewa->update($dataUpdate);
            } else {
                // Langkah 1B: Penyewa baru pertama kali — buat record baru
                // PenyewaObserver::created() otomatis mengubah status kamar ke 'terisi'
                $penyewa = Penyewa::create(array_merge($dataUpdate, ['user_id' => $reservasi->user_id]));
            }
```
- Arti: Jika record `Penyewa` milik user sudah ada, pulihkan dulu soft delete-nya dengan `restore()`, periksa apakah NIK lamanya memiliki akhiran `_deleted_` (dari proses soft-delete sebelumnya) agar terganti dengan NIK baru, lalu jalankan `update($dataUpdate)`. Jika belum pernah ada, buat record baru memakai `Penyewa::create()`.
- Fungsi: Mengaktifkan baris `Penyewa` sekaligus memicu `PenyewaObserver` (`updated()` untuk cabang restore ketika `status` berubah menjadi `'aktif'`, atau `created()` untuk cabang baru) yang secara otomatis mengubah status `Kamar` tujuan menjadi `'terisi'`.
- Kegunaan: Menjaga konsistensi satu record aktif per akun penghuni dan sinkronisasi status kamar tanpa perlu kode manual duplikat untuk mengubah kolom `kamars.status`.
- Manfaat & Dampak: Jika mantan penghuni yang dulu berstatus `'nonaktif'` kembali masuk lewat cabang 1A, `status` berubah dari `'nonaktif'` ke `'aktif'` sehingga `PenyewaObserver::updated()` jalan normal dan kamar jadi `'terisi'`. Namun jika karena suatu kondisi aneh record lama masih berstatus `'aktif'` sebelum di-update (misalnya pindah kamar), `wasChanged('status')` di observer akan bernilai `false`, sehingga kamar baru tidak ikut berubah jadi `'terisi'` secara otomatis.

#### Baris 83-99: Langkah 2 (routing billing DP/lunas) dan Langkah 3 (update induk reservasi)
```php
            // Langkah 2 (Routing Billing)
            if ($reservasi->is_dp && $reservasi->nominal_sisa > 0) {
                $this->billingService->injectSisaDp($penyewa, $reservasi->nominal_sisa);
            } elseif ($reservasi->status === 'lunas') {
                $this->billingService->injectLunasPenuh($penyewa, $reservasi, $adminId);
            }

            // Langkah 3 (Update Induk Reservasi)
            $reservasi->update([
                'status' => 'dikonfirmasi',
                'penyewa_id' => $penyewa->id,
                'dikonfirmasi_oleh' => $adminId,
                'tanggal_konfirmasi' => Carbon::now(),
            ]);

            return $penyewa;
        });
```
- Arti: Mengarahkan pembukuan tagihan pertama sesuai skema pembayaran reservasi (`injectSisaDp()` jika DP masih menyisakan kewajiban, atau `injectLunasPenuh()` jika sudah lunas penuh), lalu mengunci status `Reservasi` menjadi `'dikonfirmasi'` beserta tautan `penyewa_id`, `dikonfirmasi_oleh`, dan `tanggal_konfirmasi`.
- Fungsi: Menyatukan pembaruan profil penyewa, pembentukan tagihan/pembayaran pertama, dan penutupan status reservasi ke dalam satu unit transaksi atomik.
- Kegunaan: Memastikan tidak pernah terjadi kondisi setengah jadi di mana penyewa sudah aktif di kamar tetapi tagihan sisa DP 70% tidak tercipta, atau reservasi sudah `'dikonfirmasi'` tetapi tidak punya `penyewa_id`.
- Manfaat & Dampak: Urutan eksekusi baris 84-88 sebelum baris 91 sangat menentukan: pengecekan `elseif ($reservasi->status === 'lunas')` harus terjadi sebelum `$reservasi->update(['status' => 'dikonfirmasi', ...])` mengubah statusnya. Kalau urutan Langkah 2 dan Langkah 3 dibalik, `injectLunasPenuh()` tidak akan pernah terpanggil.

#### Baris 101-112: Logging sukses dan pemicuan event `ReservasiDikonfirmasi`
```php
        Log::info('Proses konversi data reservasi menjadi penyewa aktif berhasil diselesaikan.', [
            'reservasi_id' => $reservasi->id,
            'penyewa_id' => $penyewaBaru->id,
            'admin_id' => $adminId
        ]);

        // Langkah 4 (Pemicu Event Bus)
        event(new ReservasiDikonfirmasi($reservasi, $penyewaBaru));

        return $penyewaBaru;
    }
}
```
- Arti: Mencatat audit log berisi ID reservasi, ID penyewa baru, dan ID admin pelaku konfirmasi, kemudian menembakkan event `ReservasiDikonfirmasi` dan mengembalikan objek `$penyewaBaru`.
- Fungsi: Memberi tahu seluruh listener terkait (seperti notifikasi WA/Email bahwa reservasi resmi dikonfirmasi dan kamar siap ditempati) sambil meninggalkan jejak operasional di log aplikasi.
- Kegunaan: Melengkapi alur konfirmasi reservasi dari sisi observabilitas dan komunikasi otomatis ke penghuni baru.
- Manfaat & Dampak: Di dalam file ini sendiri, `event(new ReservasiDikonfirmasi(...))` ditaruh di luar `DB::transaction()` baris 40-99. Namun saat dipanggil dari `Admin\ReservasiController::konfirmasi()`, controller tersebut sudah membungkus pemanggilan `transisi()` dalam `DB::transaction()` luar, sehingga event ini secara efektif tetap berjalan sebelum commit akhir controller selesai.

**Catatan Baris Kritis**
- Baris 27-38: Validasi status `'batal'`, blokir Midtrans berstatus `'pending'`, dan pengecekan idempotensi `'dikonfirmasi'` adalah pengaman langsung terhadap aktivasi penyewa bodong dan penagihan ganda.
- Baris 52-65: `$dataUpdate` tidak menetapkan `tanggal_keluar_seharusnya` dari `$reservasi->tanggal_selesai`, sehingga penyewa baru akan mendapat default 12 bulan dari `PenyewaObserver::creating()` (berpengaruh untuk penyewa harian/mingguan dari reservasi online bila suatu saat membutuhkan perpanjangan manual).
- Baris 84-96: Routing `injectSisaDp()` vs `injectLunasPenuh()` wajib dijalankan sebelum `$reservasi->update(['status' => 'dikonfirmasi'])` karena cabang `elseif` membaca `$reservasi->status === 'lunas'`.
- Baris 108: Meski berada di luar `DB::transaction()` internal method ini, pemanggilan dari `Admin\ReservasiController::konfirmasi()` masih berada dalam transaksi DB terluar, sehingga listener sinkron yang melempar exception tetap bisa me-rollback seluruh konfirmasi.

## `app/Services/TagihanService.php` (68 baris)

**Konteks File**
File ringkas ini melayani operasional harian admin pada menu manajemen tagihan di `App\Http\Controllers\Admin\TagihanController`. Hanya ada dua tugas utama: mengonfirmasi pelunasan tagihan secara tunai lewat `confirmCashPayment()` dan menyediakan daftar tagihan terfilter plus terpaginasi lewat `getFilteredPaginatedTagihan()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Deklarasi namespace, import model/event, dan definisi class
```php
<?php

namespace App\Services;

use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Events\PembayaranCashDikonfirmasi;
use Illuminate\Support\Facades\DB;
use Carbon\Carbon;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;

class TagihanService
{
```
- Arti: Mendefinisikan class `TagihanService` yang mengelola model `Tagihan` dan `Pembayaran`, event `PembayaranCashDikonfirmasi`, transaksi DB, `Carbon`, serta kontrak return type `LengthAwarePaginator`.
- Fungsi: Menyiapkan struktur service khusus fitur administrasi tagihan tanpa state internal.
- Kegunaan: Memindahkan query filter tabel dan mutasi pembayaran tunai keluar dari `Admin\TagihanController` supaya controller tetap ramping.
- Manfaat & Dampak: Menggunakan kontrak `LengthAwarePaginator` sebagai return type membuat caller dan IDE langsung tahu bahwa hasil pencarian mendukung pagination link Laravel.

#### Baris 14-40: Method `confirmCashPayment()` untuk pelunasan tunai oleh admin
```php
    /**
     * Konfirmasi pembayaran tunai dalam transaksi database.
     */
    public function confirmCashPayment(Tagihan $tagihan, int $adminId, ?string $catatan = null): Pembayaran
    {
        return DB::transaction(function () use ($tagihan, $adminId, $catatan) {
            $pembayaran = Pembayaran::create([
                'tagihan_id'        => $tagihan->id,
                'transaction_id'    => sprintf('CASH-%d-%d', $tagihan->id, time()),
                'payment_type'      => 'cash',
                'nominal'           => $tagihan->nominal_total,
                'status_midtrans'   => 'cash_confirmed',
                'dikonfirmasi_oleh' => $adminId,
                'tanggal_bayar'     => Carbon::now(),
            ]);

            $tagihan->update([
                'status'            => 'lunas',
                'metode_pembayaran' => 'cash',
                'keterangan'        => $catatan ?: $tagihan->keterangan,
            ]);

            event(new PembayaranCashDikonfirmasi($pembayaran));

            return $pembayaran;
        });
    }
```
- Arti: Di dalam satu `DB::transaction()`, sistem membuat baris `Pembayaran` tunai senilai `$tagihan->nominal_total` dengan `transaction_id` berformat `CASH-{tagihan_id}-{epoch}`, mengubah status tagihan menjadi `'lunas'` dan `metode_pembayaran = 'cash'`, mempertahankan keterangan lama bila `$catatan` kosong (`$catatan ?: $tagihan->keterangan`), lalu menembakkan event `PembayaranCashDikonfirmasi`.
- Fungsi: Menyimpan bukti transaksi tunai dan menutup status tagihan secara bersamaan, kemudian mengembalikan instance `Pembayaran` yang baru dibuat.
- Kegunaan: Dipakai saat penyewa membayar sewa bulanan atau sisa DP langsung pakai uang tunai ke pengurus kost dan admin mengklik konfirmasi tunai di dashboard.
- Manfaat & Dampak: Transaksi DB memastikan tidak akan muncul tagihan `'lunas'` tanpa bukti `Pembayaran`, atau sebaliknya. Namun ada dua celah concurrency yang wajib diperhatikan: baris `$tagihan` tidak dikunci dengan `lockForUpdate()` dan tidak ada pengecekan ulang `$tagihan->status !== 'lunas'` di dalam method ini. Jika dua admin mengklik tombol konfirmasi tunai bersamaan (atau webhook Midtrans masuk di detik yang sama), bisa tercipta dua baris `Pembayaran` untuk satu tagihan yang sama dan membuat omzet dashboard tercatat ganda.

#### Baris 42-68: Method `getFilteredPaginatedTagihan()` untuk pencarian dan paginasi tabel admin
```php
    /**
     * Ambil data tagihan terpaginasi berdasarkan filter.
     */
    public function getFilteredPaginatedTagihan(array $filters, int $perPage = 10): LengthAwarePaginator
    {
        $query = Tagihan::with(['penyewa.user', 'penyewa.kamar']);

        if (!empty($filters['search'])) {
            $search = $filters['search'];
            $query->where(function ($q) use ($search) {
                $q->where('order_id', 'like', "%{$search}%")
                  ->orWhereHas('penyewa.user', fn($qu) => $qu->where('nama', 'like', "%{$search}%"))
                  ->orWhereHas('penyewa.kamar', fn($qk) => $qk->where('nomor_kamar', 'like', "%{$search}%"));
            });
        }

        if (!empty($filters['status'])) {
            $query->where('status', strtolower($filters['status']));
        }

        return $query->orderBy('created_at', 'desc')
                     ->paginate($perPage)
                     ->withQueryString();
    }
}

// Financial Audit: Synchronize bank transfer reconciliations with tenant ledger.
```
- Arti: Membangun query `Tagihan` lengkap dengan eager load relasi bertingkat `penyewa.user` dan `penyewa.kamar`, memfilter kata kunci `search` pada `order_id`, nama user penyewa, atau nomor kamar, memfilter `status` yang dinormalkan ke huruf kecil, lalu mengurutkan dari yang terbaru dan mempaginasinya sambil mempertahankan parameter query URL (`withQueryString()`).
- Fungsi: Mengeksekusi query tabel daftar tagihan dengan batas halaman default 10 baris per halaman agar halaman admin tetap cepat dan link halaman 2, 3, dst. tidak mereset filter pencarian yang sedang aktif.
- Kegunaan: Menyuplai data tabel utama di halaman manajemen tagihan admin (`Admin\TagihanController::index()`).
- Manfaat & Dampak: Tanpa `with(['penyewa.user', 'penyewa.kamar'])`, merender 10 baris tabel saja akan memicu puluhan query tambahan. Berbeda dengan `AdminPenyewaService::getPenyewaQuery()`, query di sini tidak memakai `withTrashed()` pada relasi `penyewa`, `user`, maupun `kamar`, sehingga pencarian nama atau nomor kamar untuk tagihan milik penyewa yang sudah di-soft-delete tidak akan cocok pada `orWhereHas(...)`.

**Catatan Baris Kritis**
- Baris 19-39: `confirmCashPayment()` tidak memanggil `Tagihan::where('id', $tagihan->id)->lockForUpdate()->first()` dan tidak memeriksa ulang apakah status tagihan sudah `'lunas'`. Tanpa lock di sini, double-click cepat atau bentrokan dengan callback Midtrans dapat menciptakan record `Pembayaran` ganda pada satu tagihan.
- Baris 36: `event(new PembayaranCashDikonfirmasi($pembayaran))` dipicu di dalam `DB::transaction()`. Jika listener sinkron gagal (misalnya saat cetak nota atau kirim notifikasi tanpa queue), status `'lunas'` ikut di-rollback.

## `app/Services/DashboardAnalyticsService.php` (231 baris)

**Konteks File**
File ini mengumpulkan seluruh angka KPI dan seri data grafik 12 bulan untuk halaman dashboard utama admin. `App\Http\Controllers\Admin\DashboardController` menyuntikkan service ini dan langsung meneruskan array hasil `getDashboardMetrics()` ke view Blade dashboard. Di dalam file ini, enam tabel (`kamars`, `tagihans`, `pembayarans`, `reservasis`, `pengeluarans`, dan `whatsapp_clicks`) dirangkum sekaligus dengan adaptasi dialek SQL agar tetap lolos baik di MySQL produksi maupun SQLite saat PHPUnit berjalan.

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Namespace, import enam model analitik, dan awal `getDashboardMetrics()`
```php
<?php

namespace App\Services;

use App\Models\Kamar;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Models\Reservasi;
use App\Models\Pengeluaran;
use App\Models\WhatsappClick;
use Carbon\Carbon;
use Illuminate\Support\Facades\DB;

class DashboardAnalyticsService
{
    /**
     * Get all dashboard metrics data.
     */
    public function getDashboardMetrics(): array
    {
        $now = Carbon::now();
```
- Arti: Mengimpor enam model sumber metrik plus `Carbon` dan facade `DB`, lalu mengambil timestamp saat ini `$now` satu kali di awal `getDashboardMetrics()`.
- Fungsi: Menjadi patokan bulan dan tahun tunggal (`$now->month`, `$now->year`) yang dipakai bersama di seluruh query kartu ringkasan dashboard supaya tidak ada selisih bulan bila dashboard dibuka tepat pergantian tengah malam akhir bulan.
- Kegunaan: Menjadi pintu utama agregasi KPI untuk halaman beranda panel admin.
- Manfaat & Dampak: Semua kalkulasi analitik terpusat di satu class, sehingga `Admin\DashboardController` tetap bersih dari puluhan baris SQL mentah.

#### Baris 23-38: Agregasi single-pass statistik kamar dan tingkat hunian (`occupancyRate`)
```php
        // 1. Room metrics (using single-pass aggregated query)
        $roomStats = Kamar::withTrashed()
            ->selectRaw("
                COUNT(CASE WHEN deleted_at IS NULL THEN 1 END) as total,
                COUNT(CASE WHEN deleted_at IS NULL AND status = 'terisi' THEN 1 END) as terisi,
                COUNT(CASE WHEN deleted_at IS NULL AND status = 'tersedia' THEN 1 END) as tersedia,
                COUNT(CASE WHEN deleted_at IS NULL AND status = 'maintenance' THEN 1 END) as maintenance
            ")
            ->first();

        $totalKamar = (int) ($roomStats->total ?? 0);
        $kamarTerisi = (int) ($roomStats->terisi ?? 0);
        $kamarTersedia = (int) ($roomStats->tersedia ?? 0);
        $kamarMaintenance = (int) ($roomStats->maintenance ?? 0);
        $occupancyRate = $totalKamar > 0 ? round(($kamarTerisi / $totalKamar) * 100, 1) : 0;
```
- Arti: Mengambil jumlah total kamar aktif, terisi, tersedia, dan maintenance dalam satu kali sapuan query SQL memakai ekspresi kondisional `COUNT(CASE WHEN ...)`, lalu mengonversinya ke integer dan menghitung persentase hunian 1 angka di belakang koma.
- Fungsi: Menggantikan empat query `Kamar::where('status', ...)->count()` terpisah menjadi satu query agregasi tunggal ke tabel `kamars`, sambil memberi pagar `$totalKamar > 0` agar tidak pernah terkena error `DivisionByZeroError` saat database kost masih kosong.
- Kegunaan: Mengisi kartu ringkasan kamar dan indikator persentase okupansi di bagian atas dashboard admin.
- Manfaat & Dampak: Mengurangi 3 round-trip query database setiap kali admin membuka dashboard. Penggunaan `withTrashed()` diikuti pengecekan manual `deleted_at IS NULL` di dalam `CASE WHEN` menghasilkan angka kamar aktif yang sama seperti query tanpa `withTrashed()`, sekaligus mempermudah bila suatu hari ingin ikut menghitung jumlah kamar arsip di query yang sama.

#### Baris 39-57: Arus kas bulan ini dari pembayaran tagihan dan uang muka (DP) reservasi
```php
        // 2. Current Month Cash Flow Metrics
        $pembayaranPokok = Pembayaran::whereMonth('tanggal_bayar', $now->month)
            ->whereYear('tanggal_bayar', $now->year)
            ->whereIn('status_midtrans', ['settlement', 'capture', 'success', 'cash_confirmed'])
            ->sum('nominal');

        $reservasiDp = Reservasi::where('is_dp', true)
            ->whereIn('status', ['dp', 'dikonfirmasi'])
            ->where(function ($q) use ($now) {
                $q->whereMonth('tanggal_konfirmasi', $now->month)
                  ->whereYear('tanggal_konfirmasi', $now->year)
                  ->orWhere(function ($sq) use ($now) {
                      $sq->whereNull('tanggal_konfirmasi')
                         ->whereMonth('updated_at', $now->month)
                         ->whereYear('updated_at', $now->year);
                  });
            })
            ->sum('nominal_dp');
```
- Arti: Menjumlahkan seluruh pembayaran tagihan yang sukses pada bulan ini (`settlement`, `capture`, `success`, atau `cash_confirmed`) ke `$pembayaranPokok`, lalu menjumlahkan uang muka `nominal_dp` dari reservasi bertipe DP yang sudah dibayar (`dp`) maupun sudah dikonfirmasi (`dikonfirmasi`), memakai `tanggal_konfirmasi` atau fallback `updated_at` bila admin belum menekan konfirmasi.
- Fungsi: Menarik dua komponen pertama pendapatan kas bulan berjalan. Untuk reservasi DP yang masih berstatus `'dp'` (sudah dibayar lewat Midtrans tetapi belum dikonfirmasi admin), kolom `tanggal_konfirmasi` masih `NULL`, sehingga cabang `orWhere` memakai `updated_at` sebagai tanggal pencatatan kas.
- Kegunaan: Memastikan uang muka 30% yang sudah masuk rekening kost tetap tercatat dalam omzet bulan berjalan meskipun admin belum menyelesaikan transisi penyewa.
- Manfaat & Dampak: Alasan `$reservasiDp` tetap menyertakan status `'dikonfirmasi'` berkaitan langsung dengan `BillingService::injectSisaDp()`: saat reservasi DP dikonfirmasi, sistem hanya membuat tagihan `pending` untuk sisa 70% tanpa membuat record `Pembayaran` untuk DP 30%, sehingga DP 30% tidak akan tercatat ganda di `$pembayaranPokok`.

#### Baris 58-78: Pemasukan reservasi full payment, total pemasukan, pengeluaran, dan laba bersih
```php
        $reservasiFull = Reservasi::where('is_dp', false)
            ->whereIn('status', ['lunas'])
            ->where(function ($q) use ($now) {
                $q->whereMonth('tanggal_konfirmasi', $now->month)
                  ->whereYear('tanggal_konfirmasi', $now->year)
                  ->orWhere(function ($sq) use ($now) {
                      $sq->whereNull('tanggal_konfirmasi')
                         ->whereMonth('updated_at', $now->month)
                         ->whereYear('updated_at', $now->year);
                  });
            })
            ->sum('total_harga');

        $totalPemasukan = $pembayaranPokok + $reservasiDp + $reservasiFull;

        $totalPengeluaran = Pengeluaran::whereMonth('tanggal_pengeluaran', $now->month)
            ->whereYear('tanggal_pengeluaran', $now->year)
            ->sum('nominal');

        $keuntunganBersih = $totalPemasukan - $totalPengeluaran;
```
- Arti: Menjumlahkan `total_harga` dari reservasi non-DP yang masih berstatus `'lunas'` saja (tidak termasuk `'dikonfirmasi'`), menggabungkan ketiganya menjadi `$totalPemasukan`, menjumlahkan biaya operasional di tabel `pengeluarans` bulan ini, lalu mengurangkannya menjadi `$keuntunganBersih`.
- Fungsi: Menghitung ringkasan laba rugi kas bulan berjalan tanpa menghitung dua kali pemasukan reservasi lunas penuh.
- Kegunaan: Mengisi kartu Total Pemasukan, Total Pengeluaran, dan Keuntungan Bersih di dashboard admin.
- Manfaat & Dampak: Filter `whereIn('status', ['lunas'])` di baris 59 adalah desain anti double-counting yang rapi: ketika reservasi full payment baru dibayar Midtrans (`status = 'lunas'`), belum ada baris di tabel `pembayarans`, sehingga uangnya diambil dari `$reservasiFull`. Begitu admin mengonfirmasi via `TransisiPenyewaService`, `BillingService::injectLunasPenuh()` membuat baris `Pembayaran` (masuk ke `$pembayaranPokok`) dan status reservasi berubah menjadi `'dikonfirmasi'` (keluar dari `$reservasiFull`). Jika `'dikonfirmasi'` sampai ditambahkan ke baris 59, semua pemasukan full payment akan dihitung dua kali lipat.

#### Baris 79-97: Statistik tagihan belum lunas dan rincian bucket keterlambatan
```php
        // 3. Unpaid Invoice Breakdown
        $tagihanBelumLunas = Tagihan::where('status', 'pending')->count();
        $breakdownTerlambat = [
            'pending' => Tagihan::where('status', 'pending')
                ->where(function ($q) {
                    $q->whereDate('tanggal_jatuh_tempo', '>=', Carbon::today())
                      ->orWhere('bulan_keterlambatan', 0);
                })->count(),
            '1_bulan' => Tagihan::where('status', 'pending')
                ->whereDate('tanggal_jatuh_tempo', '<', Carbon::today())
                ->where('bulan_keterlambatan', 1)->count(),
            '2_bulan' => Tagihan::where('status', 'pending')
                ->whereDate('tanggal_jatuh_tempo', '<', Carbon::today())
                ->where('bulan_keterlambatan', 2)->count(),
            '3_bulan_plus' => Tagihan::where('status', 'pending')
                ->whereDate('tanggal_jatuh_tempo', '<', Carbon::today())
                ->where('bulan_keterlambatan', '>=', 3)->count(),
        ];
```
- Arti: Menghitung jumlah tagihan berstatus `'pending'` secara total lalu memecahnya ke empat kategori (`pending`, `1_bulan`, `2_bulan`, dan `3_bulan_plus`) berdasarkan perbandingan `tanggal_jatuh_tempo` terhadap hari ini dan nilai kolom `bulan_keterlambatan`.
- Fungsi: Menjalankan lima query `COUNT(*)` terpisah ke tabel `tagihans` untuk mengisi kartu tunggakan di dashboard.
- Kegunaan: Memberi admin gambaran seberapa banyak tagihan yang masih menunggu bayar beserta tingkat keparahan tunggakannya.
- Manfaat & Dampak: Di blok ini ada ketidaksinkronan logika yang wajib diperhatikan terhadap `BillingService::prosesKeterlambatan()`. Saat tagihan melewati jatuh tempo dan diproses scheduler keterlambatan (`BillingService.php` baris 133 dan 164), kolom `status` di database diubah dari `'pending'` menjadi `'terlambat'`. Karena baris 80-95 di sini hanya menyaring `where('status', 'pending')` (bukan `whereIn('status', ['pending', 'terlambat'])`), seluruh tagihan yang sudah diproses `prosesKeterlambatan()` tidak akan terhitung di `$tagihanBelumLunas` maupun di bucket `'1_bulan'`, `'2_bulan'`, dan `'3_bulan_plus'`.

#### Baris 98-116: Metrik reservasi tertunda/terkonfirmasi dan analitik klik WhatsApp
```php
        // 4. Reservation Metrics
        $reservasiPendingKonfirmasi = Reservasi::whereIn('status', ['dp', 'lunas'])->count();
        $reservasiDikonfirmasiBulanIni = Reservasi::where('status', 'dikonfirmasi')
            ->whereMonth('tanggal_konfirmasi', $now->month)
            ->whereYear('tanggal_konfirmasi', $now->year)
            ->count();

        // 5. WhatsApp Click Metrics
        $totalWaClicksBulanIni = WhatsappClick::whereMonth('created_at', $now->month)
            ->whereYear('created_at', $now->year)
            ->count();

        $waClicksBreakdown = WhatsappClick::whereMonth('created_at', $now->month)
            ->whereYear('created_at', $now->year)
            ->selectRaw('source, count(*) as count')
            ->groupBy('source')
            ->orderBy('count', 'desc')
            ->get();
```
- Arti: Menghitung jumlah reservasi yang sudah dibayar (DP maupun lunas) tetapi menunggu tombol konfirmasi admin, jumlah reservasi yang dikonfirmasi bulan ini, total klik tombol WhatsApp di landing page bulan ini, serta sebaran klik WhatsApp dikelompokkan berdasarkan kolom `source` dari terbanyak ke tersedikit.
- Fungsi: Mengukur beban antrean kerja admin (`reservasiPendingKonfirmasi`) dan efektivitas tombol CTA WhatsApp per posisi halaman (`source`).
- Kegunaan: Menampilkan lencana peringatan reservasi butuh konfirmasi serta widget analitik prospek WhatsApp di dashboard admin.
- Manfaat & Dampak: Memisahkan `$reservasiPendingKonfirmasi` (hanya `'dp'` dan `'lunas'`, tidak termasuk `'pending'` yang belum bayar) membantu admin langsung fokus pada calon penyewa yang sudah menyetor uang.

#### Baris 117-146: Pengambilan data grafik 12 bulan, tagihan terbaru, dan pengembalian payload dashboard
```php
        // 6. Chart.js 12 Months Aggregation
        $chartData = $this->get12MonthsFinancialChart();

        // 7. Latest Invoices
        $latestTagihan = Tagihan::with(['penyewa.user', 'penyewa.kamar'])
            ->orderBy('created_at', 'desc')
            ->paginate(10)
            ->withQueryString();

        return [
            'totalKamar'                    => $totalKamar,
            'kamarTerisi'                   => $kamarTerisi,
            'occupancyRate'                 => $occupancyRate,
            'kamarTersedia'                 => $kamarTersedia,
            'kamarMaintenance'              => $kamarMaintenance,
            'totalPemasukan'                => $totalPemasukan,
            'totalPengeluaran'              => $totalPengeluaran,
            'keuntunganBersih'              => $keuntunganBersih,
            'tagihanBelumLunas'             => $tagihanBelumLunas,
            'breakdownTerlambat'            => $breakdownTerlambat,
            'reservasiPendingKonfirmasi'    => $reservasiPendingKonfirmasi,
            'reservasiDikonfirmasiBulanIni' => $reservasiDikonfirmasiBulanIni,
            'labelsBulan'                   => $chartData['labelsBulan'],
            'dataPemasukan'                 => $chartData['dataPemasukan'],
            'dataPengeluaran'               => $chartData['dataPengeluaran'],
            'latestTagihan'                 => $latestTagihan,
            'totalWaClicksBulanIni'         => $totalWaClicksBulanIni,
            'waClicksBreakdown'             => $waClicksBreakdown,
        ];
    }
```
- Arti: Memanggil helper internal `get12MonthsFinancialChart()`, mengambil 10 tagihan terbaru lengkap dengan relasi `penyewa.user` dan `penyewa.kamar` dalam format paginasi, lalu mengemas seluruh 18 variabel dashboard ke dalam satu array asosiatif.
- Fungsi: Menyatukan seluruh data metrik, grafik Chart.js, dan tabel aktivitas tagihan terbaru ke dalam struktur key yang siap langsung di-pass ke Blade `view('admin.dashboard', $metrics)`.
- Kegunaan: Menjadi kontrak data tunggal antara `DashboardAnalyticsService`, `Admin\DashboardController`, dan template Blade dashboard admin.
- Manfaat & Dampak: Eager loading pada `$latestTagihan` menjaga tabel aktivitas terbaru tetap hemat query. Mengubah satu pun nama key di array return baris 126-145 tanpa memperbarui Blade dashboard akan langsung memicu error undefined variable di halaman admin.

#### Baris 148-173: Awal `get12MonthsFinancialChart()` dan penyesuaian dialek SQLite vs MySQL
```php
    /**
     * Get 12 months financial chart data.
     */
    private function get12MonthsFinancialChart(): array
    {
        $labelsBulan = [];
        $dataPemasukan = [];
        $dataPengeluaran = [];

        $startRange = Carbon::now()->startOfMonth()->subMonths(11);
        $endRange = Carbon::now()->endOfMonth();

        $isSqlite = DB::connection()->getDriverName() === 'sqlite';

        if ($isSqlite) {
            $selectPembayaran = "strftime('%Y', tanggal_bayar) as year, strftime('%m', tanggal_bayar) as month, SUM(nominal) as total";
            $selectDp = "strftime('%Y', coalesce(tanggal_konfirmasi, updated_at)) as year, strftime('%m', coalesce(tanggal_konfirmasi, updated_at)) as month, SUM(nominal_dp) as total";
            $selectFull = "strftime('%Y', coalesce(tanggal_konfirmasi, updated_at)) as year, strftime('%m', coalesce(tanggal_konfirmasi, updated_at)) as month, SUM(total_harga) as total";
            $selectPengeluaran = "strftime('%Y', tanggal_pengeluaran) as year, strftime('%m', tanggal_pengeluaran) as month, SUM(nominal) as total";
        } else {
            $selectPembayaran = "YEAR(tanggal_bayar) as year, MONTH(tanggal_bayar) as month, SUM(nominal) as total";
            $selectDp = "YEAR(COALESCE(tanggal_konfirmasi, updated_at)) as year, MONTH(COALESCE(tanggal_konfirmasi, updated_at)) as month, SUM(nominal_dp) as total";
            $selectFull = "YEAR(COALESCE(tanggal_konfirmasi, updated_at)) as year, MONTH(COALESCE(tanggal_konfirmasi, updated_at)) as month, SUM(total_harga) as total";
            $selectPengeluaran = "YEAR(tanggal_pengeluaran) as year, MONTH(tanggal_pengeluaran) as month, SUM(nominal) as total";
        }
```
- Arti: Menentukan jendela waktu 12 bulan terakhir (mulai tanggal 1 dari 11 bulan lalu hingga akhir bulan ini), mendeteksi apakah koneksi database aktif memakai driver `sqlite`, lalu menyiapkan potongan ekspresi `SELECT` ekstraksi tahun dan bulan memakai `strftime()` untuk SQLite atau `YEAR()`/`MONTH()` untuk MySQL/MariaDB.
- Fungsi: Menghindari error SQL syntax karena SQLite tidak mengenal fungsi `YEAR()` dan `MONTH()` milik MySQL.
- Kegunaan: Memastikan fitur dashboard bisa berjalan lancar di lingkungan produksi (MySQL) sekaligus diuji otomatis memakai SQLite in-memory di PHPUnit.
- Manfaat & Dampak: Pemakaian `startOfMonth()->subMonths(11)` menghindari bug Carbon month overflow yang bisa muncul jika hari ini tanggal 31 dan langsung memanggil `subMonths(11)` tanpa `startOfMonth()` terlebih dahulu. Jika percabangan `$isSqlite` dihapus, semua feature test dashboard yang memakai SQLite akan langsung crash.

#### Baris 174-208: Empat query agregasi bulanan dan pengindeksan `YYYY-MM`
```php
        $pembayaranMonthly = Pembayaran::selectRaw($selectPembayaran)
            ->whereBetween('tanggal_bayar', [$startRange->toDateString(), $endRange->toDateString()])
            ->whereIn('status_midtrans', ['settlement', 'capture', 'success', 'cash_confirmed'])
            ->groupBy('year', 'month')
            ->get()
            ->keyBy(fn($item) => "{$item->year}-" . str_pad($item->month, 2, '0', STR_PAD_LEFT));

        $reservasiDpMonthly = Reservasi::selectRaw($selectDp)
            ->where('is_dp', true)
            ->whereIn('status', ['dp', 'dikonfirmasi'])
            ->whereBetween(
                DB::raw('COALESCE(tanggal_konfirmasi, updated_at)'),
                [$startRange->startOfDay()->toDateTimeString(), $endRange->endOfDay()->toDateTimeString()]
            )
            ->groupBy('year', 'month')
            ->get()
            ->keyBy(fn($item) => "{$item->year}-" . str_pad($item->month, 2, '0', STR_PAD_LEFT));

        $reservasiFullMonthly = Reservasi::selectRaw($selectFull)
            ->where('is_dp', false)
            ->whereIn('status', ['lunas'])
            ->whereBetween(
                DB::raw('COALESCE(tanggal_konfirmasi, updated_at)'),
                [$startRange->startOfDay()->toDateTimeString(), $endRange->endOfDay()->toDateTimeString()]
            )
            ->groupBy('year', 'month')
            ->get()
            ->keyBy(fn($item) => "{$item->year}-" . str_pad($item->month, 2, '0', STR_PAD_LEFT));

        $pengeluaranMonthly = Pengeluaran::selectRaw($selectPengeluaran)
            ->whereBetween('tanggal_pengeluaran', [$startRange->toDateString(), $endRange->toDateString()])
            ->groupBy('year', 'month')
            ->get()
            ->keyBy(fn($item) => "{$item->year}-" . str_pad($item->month, 2, '0', STR_PAD_LEFT));
```
- Arti: Menjalankan empat query `GROUP BY year, month` (masing-masing untuk pembayaran tagihan, DP reservasi, full payment reservasi berstatus `'lunas'`, dan pengeluaran) sepanjang rentang 12 bulan, lalu mengindeks hasil Collection ke kunci string seragam `YYYY-MM` memakai `str_pad(..., 2, '0', STR_PAD_LEFT)`.
- Fungsi: Mengompres potensi 48 query (4 query kali 12 bulan) menjadi hanya 4 query agregasi total. Normalisasi `str_pad` menyamakan output bulan dari MySQL (integer `1` sampai `9` tanpa nol di depan) dengan SQLite (`'01'` sampai `'09'`).
- Kegunaan: Menyiapkan lookup table O(1) di memori PHP sebelum membentuk array berurutan untuk grafik Chart.js.
- Manfaat & Dampak: Perhatikan satu detail halus pada baris 175 (`$pembayaranMonthly`): `whereBetween('tanggal_bayar', [$startRange->toDateString(), $endRange->toDateString()])` memakai format tanggal tanpa jam (`YYYY-MM-DD`). Jika kolom `tanggal_bayar` bertipe `DATETIME`/`TIMESTAMP` (di `TagihanService` dan `BillingService` diisi `Carbon::now()` yang memuat jam-menit-detik), maka transaksi yang terjadi pada hari terakhir bulan berjalan (misal `2026-12-31 14:30:00`) secara leksikografis atau komparasi timestamp dianggap lebih besar dari `'2026-12-31 00:00:00'` sehingga bisa terlewat pada tanggal terakhir bulan tersebut! Selain itu, perhatikan mutasi objek Carbon pada baris 186 (`$startRange->startOfDay()` dan `$endRange->endOfDay()`) yang memodifikasi `$startRange`/`$endRange` in-place sebelum dipakai ulang di query berikutnya (masih aman karena `startOfMonth()` memang sudah `00:00:00` dan `endOfMonth()` sudah `23:59:59`).

#### Baris 209-231: Penyusunan seri grafik 12 bulan sinkron dan penutup class
```php
        for ($i = 11; $i >= 0; $i--) {
            $date = Carbon::now()->startOfMonth()->subMonths($i);
            $key = "{$date->year}-" . str_pad($date->month, 2, '0', STR_PAD_LEFT);

            $labelsBulan[] = $date->format('M Y');

            $pemasukanBulan = $pembayaranMonthly->get($key)->total ?? 0;
            $reservasiDpBulan = $reservasiDpMonthly->get($key)->total ?? 0;
            $reservasiFullBulan = $reservasiFullMonthly->get($key)->total ?? 0;

            $dataPemasukan[] = $pemasukanBulan + $reservasiDpBulan + $reservasiFullBulan;
            $dataPengeluaran[] = $pengeluaranMonthly->get($key)->total ?? 0;
        }

        return [
            'labelsBulan'     => $labelsBulan,
            'dataPemasukan'   => $dataPemasukan,
            'dataPengeluaran' => $dataPengeluaran,
        ];
    }
}

// Performance Optimization: Aggregated revenue and occupancy metric caching pipeline.
```
- Arti: Melakukan perulangan mundur dari 11 bulan lalu hingga bulan berjalan (`$i = 11` sampai `0`), mengambil total pemasukan dan pengeluaran tiap kunci `YYYY-MM` dari empat Collection di atas dengan fallback `0` untuk bulan tanpa transaksi, lalu mengembalikan tiga array sejajar (`labelsBulan`, `dataPemasukan`, `dataPengeluaran`).
- Fungsi: Menjamin Chart.js selalu menerima tepat 12 titik sumbu X kronologis (`Jan 2026`, `Feb 2026`, dst.) tanpa celah bulan bolong walaupun ada bulan tertentu yang nihil transaksi.
- Kegunaan: Memasok data mentah grafik perbandingan arus kas masuk dan keluar selama setahun terakhir di dashboard admin.
- Manfaat & Dampak: Karena tiga array diisi serempak di dalam satu loop, indeks ke-`n` di `labelsBulan`, `dataPemasukan`, dan `dataPengeluaran` dijamin selalu merujuk ke bulan yang sama. Catatan: meski komentar di baris terakhir menyebut `caching pipeline`, class ini saat ini belum memakai `Cache::remember()`, jadi setiap refresh halaman dashboard tetap mengeksekusi seluruh query ke database.

**Catatan Baris Kritis**
- Baris 45-71: Pemisahan status `['dp', 'dikonfirmasi']` untuk `$reservasiDp` melawan `['lunas']` saja untuk `$reservasiFull` adalah kunci pencegah double-counting pendapatan saat reservasi full payment dikonfirmasi menjadi baris `Pembayaran`.
- Baris 80-96: Seluruh query `$tagihanBelumLunas` dan `$breakdownTerlambat` hanya memfilter `where('status', 'pending')`. Padahal `BillingService::prosesKeterlambatan()` mengubah status tagihan lewat jatuh tempo menjadi `'terlambat'`, sehingga angka tunggakan di kartu dashboard bisa jauh lebih kecil dari tunggakan riil di database.
- Baris 160-172: Percabangan dialek SQLite vs MySQL wajib dijaga sinkron setiap kali rumus agregasi grafik diubah agar test suite (SQLite) dan server produksi (MySQL) tetap selaras.
- Baris 175: `whereBetween('tanggal_bayar', [$startRange->toDateString(), $endRange->toDateString()])` memotong komponen waktu pada batas atas `$endRange`, sehingga pembayaran `DATETIME` yang terjadi pada tanggal terakhir bulan berjalan setelah pukul `00:00:00` berisiko tidak masuk ke grafik 12 bulan.

## `app/Services/MidtransService.php` (184 baris)

**Konteks File**
File ini menjadi klien HTTP langsung menuju Midtrans Snap API untuk menerbitkan token popup pembayaran (Snap Token). Pemanggil utamanya adalah `App\Http\Controllers\Api\SnapTokenController`, baik lewat `generate()` (memanggil `createSnapToken()` untuk tagihan bulanan/perpanjangan/sisa DP) maupun lewat `generateReservasi()` (memanggil `createSnapTokenReservasi()` untuk pembayaran reservasi online). Sebelum memanggil service ini, `SnapTokenController` sudah memverifikasi otorisasi Policy, mengunci baris database dengan `lockForUpdate()`, dan mengecek cache token.

### Bedah Per Baris / Blok Kode

#### Baris 1-23: Namespace, import, awal `createSnapToken()`, dan pemilihan endpoint Snap
```php
<?php

namespace App\Services;

use App\Models\Tagihan;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Carbon;

class MidtransService
{
    /**
     * Membuat token pembayaran reguler (Snap Token) dari Midtrans.
     */
    public function createSnapToken(Tagihan $tagihan): array
    {
        $penyewa = $tagihan->penyewa;
        $user = $penyewa ? $penyewa->user : null;
        $kamar = $penyewa ? $penyewa->kamar : null;

        $baseUrl = config('midtrans.is_production')
            ? 'https://app.midtrans.com/snap/v1/transactions'
            : 'https://app.sandbox.midtrans.com/snap/v1/transactions';
```
- Arti: Memuat relasi `$penyewa`, `$user`, dan `$kamar` dari objek `$tagihan`, lalu menentukan URL endpoint transaksi Midtrans Snap berdasarkan flag boolean `config('midtrans.is_production')`.
- Fungsi: Memilih secara otomatis apakah permintaan Snap dikirim ke server produksi (`app.midtrans.com`) atau sandbox uji coba (`app.sandbox.midtrans.com`).
- Kegunaan: Menyiapkan alamat gateway untuk pembayaran tagihan reguler penyewa tanpa perlu mengubah kode saat berpindah dari staging ke produksi.
- Manfaat & Dampak: Catatan kecil pada baris 16-18: variabel `$user` dan `$kamar` di sini sebenarnya tidak dipakai lagi di bawah karena baris 25 dan 66-68 membaca ulang lewat operator nullsafe `$tagihan->penyewa?->kamar?->nomor_kamar` dan `$tagihan->penyewa?->user?->...`. Meski begitu, pembacaan properti relasi di awal ini tidak berbahaya dan tetap mengisi relation cache Eloquent di objek `$tagihan`.

#### Baris 24-52: Penyusunan `item_details` dan rekonsiliasi `gross_amount`
```php
        $itemDetails = [];
        $nomorKamar = $tagihan->penyewa?->kamar?->nomor_kamar ?? '-';

        $pricePokok = (int) $tagihan->nominal_pokok;
        $priceDenda = (int) $tagihan->nominal_denda;
        $grossAmount = (int) $tagihan->nominal_total;

        // Antisipasi ketidakcocokan: Jika nominal_total tidak sesuai dengan jumlahan pokok + denda,
        // kita sesuaikan pokok agar jumlah total item detail selalu sama dengan gross_amount (nominal_total)
        if ($grossAmount !== ($pricePokok + $priceDenda)) {
            $pricePokok = $grossAmount - $priceDenda;
        }

        $itemDetails[] = [
            'id' => 'POKOK-' . $tagihan->id,
            'name' => 'Sewa Kamar ' . $nomorKamar,
            'price' => $pricePokok,
            'quantity' => 1,
        ];

        if ($priceDenda > 0) {
            $itemDetails[] = [
                'id' => 'DENDA-' . $tagihan->id,
                'name' => 'Denda Keterlambatan Kalender',
                'price' => $priceDenda,
                'quantity' => 1,
            ];
        }
```
- Arti: Mengonversi nominal pokok, denda, dan total tagihan ke integer rupiah, menyelaraskan `$pricePokok` bila hasil penjumlahan pokok + denda tidak persis sama dengan `$grossAmount`, lalu menyusun array `item_details` berisi item sewa kamar dan (jika ada) item denda keterlambatan.
- Fungsi: Memenuhi syarat ketat API Midtrans Snap yang akan menolak request dengan error HTTP 400 bila `transaction_details.gross_amount` tidak sama persis dengan jumlah `price * quantity` di `item_details`.
- Kegunaan: Menampilkan rincian biaya sewa dan denda secara transparan pada layar checkout Midtrans Snap penyewa, termasuk pada kasus nominal hasil penyesuaian atau pembulatan desimal.
- Manfaat & Dampak: Blok rekonsiliasi baris 33-35 mencegah kegagalan checkout apabila `nominal_total` sempat menyertakan komponen tambahan (seperti deposit atau koreksi admin) atau mengalami selisih pembulatan `(int)` antara pokok dan total. Jika rekonsiliasi ini dihapus, perbedaan 1 rupiah saja akan membuat tombol "Bayar Sekarang" selalu gagal dengan status 502.

#### Baris 53-76: Generasi `order_id` unik, durasi expiry hingga akhir bulan, dan payload `$params`
```php
        $timestamp = time();
        $orderId = $tagihan->order_id . '-' . $timestamp;

        $now = Carbon::now();
        $hoursUntilEndOfMonth = $now->diffInHours($now->copy()->endOfMonth());
        $duration = $hoursUntilEndOfMonth < 24 ? max(1, $hoursUntilEndOfMonth) : 24;

        $params = [
            'transaction_details' => [
                'order_id' => $orderId,
                'gross_amount' => $grossAmount,
            ],
            'customer_details' => [
                'first_name' => $tagihan->penyewa?->user?->nama ?? 'Guest',
                'email' => $tagihan->penyewa?->user?->email ?? '',
                'phone' => $tagihan->penyewa?->user?->no_hp ?? '',
            ],
            'expiry' => [
                'start_time' => $now->format('Y-m-d H:i:s O'),
                'duration' => $duration,
                'unit' => 'hours',
            ],
            'item_details' => $itemDetails,
        ];
```
- Arti: Menempelkan Unix timestamp pada belakang `$tagihan->order_id`, menghitung masa berlaku token Snap maksimal 24 jam (atau dipersingkat hingga minimal 1 jam bila sisa waktu menuju akhir bulan kurang dari 24 jam), lalu merakit payload JSON `$params` sesuai spesifikasi Midtrans Snap.
- Fungsi: Penambahan `-$timestamp` membuat penyewa bisa meminta token pembayaran baru (misal ganti metode bank atau token lama kedaluwarsa) tanpa ditolak Midtrans dengan error `order_id has already been taken`. Pembatasan expiry hingga akhir bulan mencegah token pembayaran lama (tanpa denda) masih bisa dibayar setelah bulan berganti dan denda 5% seharusnya sudah berlaku.
- Kegunaan: Mengirim struktur transaksi, identitas pembayar, batas waktu pembayaran, dan rincian item ke API Midtrans.
- Manfaat & Dampak: Format waktu `$now->format('Y-m-d H:i:s O')` menyertakan offset zona waktu (misal `+0700`) sesuai standar wajib field `expiry.start_time` Midtrans. Perlu dipastikan pula fungsi `diffInHours()` di Carbon 3 mengembalikan nilai float/int yang aman (di sini `endOfMonth()` lebih besar dari `$now`, sehingga nilainya positif, dan `max(1, ...)` menjaga durasi tidak pernah `0` meski dipanggil pukul 23:40 tanggal 31).

#### Baris 78-95: Pengiriman HTTP POST ke Midtrans dengan Basic Auth dan `X-Override-Notification`
```php
        $serverKey = config('midtrans.server_key');
        $notificationUrl = rtrim(config('app.url'), '/') . '/api/midtrans/callback';

        $response = Http::withBasicAuth($serverKey, '')
            ->withHeaders([
                'X-Override-Notification' => $notificationUrl,
            ])
            ->post($baseUrl, $params);

        if (!$response->successful()) {
            throw new \Exception('Gagal membuat token Snap Midtrans: ' . $response->body());
        }

        return [
            'snap_token' => $response->json('token'),
            'order_id' => $orderId,
        ];
    }
```
- Arti: Mengambil `server_key` dari konfigurasi, membangun URL webhook callback dari `config('app.url')` ditambah `/api/midtrans/callback`, mengirim POST JSON ke `$baseUrl` memakai HTTP Basic Auth (username = `server_key`, password kosong `''`) dan header `X-Override-Notification`, melempar `Exception` jika HTTP status bukan 2xx, lalu mengembalikan array `snap_token` dan `order_id`.
- Fungsi: Menjalankan integrasi server-to-server untuk memperoleh token transaksi sementara dari Midtrans sekaligus mengarahkan Midtrans agar mengirim webhook status pembayaran ke endpoint tagihan reguler.
- Kegunaan: Mengembalikan `snap_token` ke `SnapTokenController` agar frontend dapat memanggil `window.snap.pay(snap_token)`.
- Manfaat & Dampak: Header `X-Override-Notification` memungkinkan satu akun Midtrans melayani dua webhook berbeda (`/api/midtrans/callback` untuk tagihan dan `/api/midtrans/callback-reservasi` untuk reservasi) tanpa harus gonta-ganti pengaturan manual di dashboard Midtrans. Namun karena `Http::post()` di sini tidak memasang `timeout()`, gangguan jaringan di pihak Midtrans bisa menahan worker PHP cukup lama hingga batas default Guzzle/PHP.

#### Baris 97-136: Awal `createSnapTokenReservasi()`, nominal DP/full, dan pemotongan nama item 50 karakter
```php
    /**
     * Membuat token pembayaran (Snap Token) dari Midtrans khusus untuk Reservasi Online.
     */
    public function createSnapTokenReservasi(\App\Models\Reservasi $reservasi): array
    {
        $user = $reservasi->user;
        $kamar = $reservasi->kamar;

        $baseUrl = config('midtrans.is_production')
            ? 'https://app.midtrans.com/snap/v1/transactions'
            : 'https://app.sandbox.midtrans.com/snap/v1/transactions';

        $grossAmount = $reservasi->is_dp ? $reservasi->nominal_dp : $reservasi->total_harga;
        
        $timestamp = time();
        $orderId = "RSV-{$reservasi->id}-{$timestamp}";

        $itemName = sprintf('Reservasi Kamar %s — %s (%d %s)',
            $kamar ? $kamar->nomor_kamar : '-',
            ucfirst($reservasi->tipe_sewa),
            $reservasi->durasi,
            $reservasi->tipe_sewa
        );
        if ($reservasi->is_dp) {
            $itemName .= ' [DP 30%]';
        } else {
            $itemName .= ' [Full Payment]';
        }

        // Midtrans Snap name length limit is 50 characters
        if (strlen($itemName) > 50) {
            $itemName = substr($itemName, 0, 47) . '...';
        }

        $itemDetails = [[
            'id' => 'RSV-' . $reservasi->id,
            'price' => (int) $grossAmount,
            'quantity' => 1,
            'name' => $itemName,
        ]];
```
- Arti: Memilih nominal yang harus dibayar (`nominal_dp` bila skema DP, atau `total_harga` bila lunas penuh), menyusun `order_id` baru berpola `RSV-{reservasi_id}-{timestamp}`, merakit label nama item berisi nomor kamar, tipe sewa, durasi, serta label `[DP 30%]` atau `[Full Payment]`, lalu memangkasnya agar tidak melebihi batas 50 karakter milik Midtrans Snap.
- Fungsi: Menjamin payload item reservasi mematuhi validasi panjang karakter `item_details[].name` dari Midtrans (maksimal 50 karakter) serta mencocokkan harga dengan skema pembayaran yang dipilih calon penghuni.
- Kegunaan: Dipakai saat calon penyewa menekan tombol bayar pada halaman detail reservasi online.
- Manfaat & Dampak: Ada detail teknis pada baris 114 dan 127-128: template string memakai karakter em dash Unicode U+2014 (3 byte UTF-8), sedangkan pemotongan memakai `strlen()` dan `substr()` yang bekerja berdasarkan jumlah byte, bukan karakter. Jika panjang string melewati 50 byte dan byte ke-47 kebetulan membelah karakter multibyte, `substr()` berpotensi menghasilkan byte UTF-8 cacat; memakai `mb_strlen()` dan `mb_substr()` jauh lebih aman.

#### Baris 138-167: Payload Snap reservasi, callback khusus reservasi, dan eksekusi HTTP POST
```php
        $params = [
            'transaction_details' => [
                'order_id' => $orderId,
                'gross_amount' => (int) $grossAmount,
            ],
            'customer_details' => [
                'first_name' => $user ? $user->nama : 'Guest',
                'email' => $user ? $user->email : '',
                'phone' => $user ? $user->no_hp : '',
            ],
            'expiry' => [
                'start_time' => Carbon::now()->format('Y-m-d H:i:s O'),
                'duration' => 24,
                'unit' => 'hours',
            ],
            'item_details' => $itemDetails,
        ];

        $serverKey = config('midtrans.server_key');
        $notificationUrl = rtrim(config('app.url'), '/') . '/api/midtrans/callback-reservasi';

        $response = Http::withBasicAuth($serverKey, '')
            ->withHeaders([
                'X-Override-Notification' => $notificationUrl,
            ])
            ->post($baseUrl, $params);

        if (!$response->successful()) {
            throw new \Exception('Gagal membuat token Snap Midtrans untuk Reservasi: ' . $response->body());
        }
```
- Arti: Merakit parameter transaksi reservasi dengan durasi kedaluwarsa tetap 24 jam, mengarahkan header `X-Override-Notification` ke endpoint `/api/midtrans/callback-reservasi`, mengeksekusi HTTP POST dengan Basic Auth `server_key`, dan melempar `Exception` bila Midtrans membalas status error.
- Fungsi: Memisahkan jalur notifikasi webhook reservasi dari jalur webhook tagihan bulanan agar controller callback masing-masing tidak perlu menebak apakah `order_id` berasal dari tabel `tagihans` atau `reservasis`.
- Kegunaan: Menghasilkan token Snap bagi calon penyewa dengan batas bayar 24 jam sesuai kebijakan `config/reservasi.php`.
- Manfaat & Dampak: Jika URL `APP_URL` di `.env` masih berupa `http://localhost` di server produksi, header `X-Override-Notification` ini akan memerintahkan Midtrans mengirim webhook ke alamat localhost yang tak terjangkau, sehingga status pembayaran tidak pernah otomatis berubah ke `'dp'` atau `'lunas'`.

#### Baris 169-184: Sinkronisasi `order_id` dan `snap_token` ke tabel `reservasis` dan pengembalian hasil
```php
        $snapToken = $response->json('token');

        // Update order_id dan snap_token di database agar sinkron saat callback terpicu
        $reservasi->update([
            'order_id' => $orderId,
            'snap_token' => $snapToken,
        ]);

        return [
            'snap_token' => $snapToken,
            'order_id' => $orderId,
        ];
    }
}

// Payment Gateway: Core Midtrans Snap payload builder and server-side signature validation.
```
- Arti: Mengambil field `token` dari JSON respons Midtrans, langsung menyimpan `$orderId` terbaru dan `$snapToken` ke baris `reservasis` di database, lalu mengembalikan array berisi `snap_token` dan `order_id`.
- Fungsi: Memastikan ketika Midtrans nanti menembak `/api/midtrans/callback-reservasi` membawa `order_id = "RSV-{id}-{timestamp}"`, query pencarian `Reservasi::where('order_id', ...)` di callback controller menemukan baris yang tepat.
- Kegunaan: Menjaga sinkronisasi ID transaksi antara sistem kost dan gateway Midtrans, terutama ketika penyewa merefresh atau menghasilkan ulang token Snap setelah token lama kedaluwarsa.
- Manfaat & Dampak: Jika blok `$reservasi->update(...)` di baris 172-175 dihapus, `order_id` di tabel `reservasis` masih memegang format awal dari `ReservasiService::buatReservasi()` (`RSV-{userId}-{time}-{rand}`), sehingga semua webhook Midtrans yang mengirim `RSV-{reservasiId}-{time}` akan gagal mencocokkan reservasi dan pembayaran tidak pernah terkonfirmasi.

**Catatan Baris Kritis**
- Baris 20-22 dan 105-107: Pemilihan endpoint produksi vs sandbox hanya melihat `config('midtrans.is_production')`. Salah menyetel `MIDTRANS_IS_PRODUCTION` atau memakai sandbox key di endpoint produksi langsung menolak seluruh transaksi dengan HTTP 401.
- Baris 33-35: Penyesuaian `$pricePokok = $grossAmount - $priceDenda` sangat sensitif bagi kelolosan validasi Midtrans Snap (`gross_amount == sum(item_details)`).
- Baris 57-58: Pemotongan masa berlaku token di akhir bulan melindungi tarif tanpa denda agar tidak bisa dibayar setelah masuk bulan baru; logika serupa juga diduplikasi di `SnapTokenController` baris 50-52 untuk TTL cache, jadi keduanya harus tetap sinkron bila diubah.
- Baris 78-85 dan 156-163: Pemakaian `X-Override-Notification` bergantung penuh pada akurasi `APP_URL` dan menyertakan `server_key` lewat HTTP Basic Auth; tidak adanya `Http::timeout(...)` di kedua method membuka risiko hanging request bila API Midtrans melambat.
- Baris 127-129: Pemotongan string memakai `strlen()`/`substr()` pada label yang berisi karakter multibyte UTF-8 di baris 114 sebaiknya diubah ke `mb_strlen()`/`mb_substr()` untuk mencegah pemotongan di tengah byte karakter.
- Baris 172-175: Update `order_id` dan `snap_token` wajib dieksekusi di dalam transaksi yang sudah mengunci `Reservasi` (seperti di `SnapTokenController::generateReservasi()`) agar webhook Midtrans selalu cocok dengan baris database terbaru.

## `app/Services/FonnteService.php` (82 baris)

**Konteks File**
File ini menjadi adapter pengiriman pesan WhatsApp ke layanan pihak ketiga Fonnte API. `App\Services\NotifikasiService` menyuntikkan `FonnteService` untuk menembakkan berbagai notifikasi otomatis ke penyewa dan admin (tagihan baru, pengingat tunggakan, denda, konfirmasi bayar, hingga pesan selamat datang). Di sini pula terdapat mode dry-run lokal agar proses pengembangan tidak membuang kuota WA sungguhan atau gagal saat token belum diisi.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, import helper, dan wrapper `formatNomor()`
```php
<?php

namespace App\Services;

use App\Helpers\PhoneNumberHelper;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;

class FonnteService
{
    public function formatNomor(?string $nomor): string
    {
        return PhoneNumberHelper::formatInternational($nomor);
    }
```
- Arti: Mendeklarasikan `FonnteService` beserta method publik `formatNomor()` yang mendelegasikan normalisasi nomor HP (misalnya mengubah `0812-3456-7890` atau `+620812...` menjadi `6281234567890`, dan menolak panjang di luar 10-15 digit) ke `PhoneNumberHelper::formatInternational()`.
- Fungsi: Menyatukan aturan pembersihan dan pemformatan nomor telepon Indonesia ke satu helper agar Fonnte tidak menolak target karena tanda strip, spasi, atau awalan `0`.
- Kegunaan: Dipakai langsung oleh `kirimPesan()` di baris 26 dan dapat dipanggil oleh pemanggil eksternal atau unit test yang ingin memeriksa hasil normalisasi nomor.
- Manfaat & Dampak: Mendelegasikan ke `PhoneNumberHelper` menghindari duplikasi regex pembersih nomor telepon di banyak file.

#### Baris 16-32: Awal `kirimPesan()` dan validasi dua tahap nomor tujuan
```php
    /**
     * Kirim pesan WhatsApp menggunakan Fonnte API.
     */
    public function kirimPesan(?string $nomor, string $pesan): bool
    {
        if (empty($nomor)) {
            Log::warning('Fonnte: target phone number is empty.');
            return false;
        }

        $nomor = $this->formatNomor($nomor);

        if (empty($nomor)) {
            Log::warning('Fonnte: target phone number format yielded empty.');
            return false;
        }
```
- Arti: Memeriksa apakah nomor input kosong/null; jika tidak, nomor dinormalisasi lewat `formatNomor()`, lalu diperiksa sekali lagi kalau-kalau hasil normalisasinya menjadi string kosong (misal input hanya berisi tanda `"-"` atau kurang dari 10 digit).
- Fungsi: Mencegah panggilan HTTP sia-sia ke server Fonnte ketika profil user tidak memiliki nomor HP valid, mencatat peringatan ke log, dan langsung mengembalikan `false`.
- Kegunaan: Melindungi antrean notifikasi dari gagal massal hanya karena ada satu data penyewa lama dengan kolom `no_hp` berisi strip atau karakter tidak valid.
- Manfaat & Dampak: Pengecekan kedua di baris 28 sangat membantu karena `PhoneNumberHelper::formatInternational()` mengembalikan `''` untuk nomor yang panjangnya di bawah 10 digit atau di atas 15 digit. Tanpa pengecekan ini, request ber-target kosong bakal tetap terbang ke API Fonnte dan memicu error dari server eksternal.

#### Baris 33-40: Mode dry-run untuk lingkungan non-testing tanpa token sungguhan
```php
        if (!app()->environment('testing') && (config('fonnte.token') === 'fonnte-token' || empty(config('fonnte.token')))) {
            Log::info('--- [FONNTE DRY RUN / LOCAL LOG] ---', [
                'target'  => $nomor,
                'message' => $pesan,
            ]);

            return true;
        }
```
- Arti: Jika aplikasi tidak sedang berjalan di environment `testing` DAN token Fonnte masih bernilai placeholder `'fonnte-token'` atau kosong, sistem tidak mengirim HTTP request sungguhan melainkan menuliskan target beserta isi pesan ke file log lalu langsung mengembalikan `true`.
- Fungsi: Menyediakan mode simulasi lokal (dry-run) sehingga developer bisa menguji seluruh alur pendaftaran, penagihan, dan pengingat WA di komputer lokal tanpa memiliki akun Fonnte berbayar, sambil tetap membiarkan test suite (`testing`) melewati gerbang ini agar `Http::fake()` di PHPUnit tetap teruji.
- Kegunaan: Memudahkan debugging isi pesan WhatsApp di `storage/logs/laravel.log` selama development atau staging.
- Manfaat & Dampak: Ada sisi berisiko yang harus diwaspadai di produksi: jika admin server lupa mengisi `FONNTE_TOKEN` di `.env` produksi (sehingga `config('fonnte.token')` kosong), baris 33 akan diam-diam masuk mode dry-run dan mengembalikan `true`, membuat sistem tampak seolah semua WA sukses terkirim padahal tidak ada satu pun pesan yang keluar ke penghuni! Kondisi `!app()->environment('testing')` juga menjelaskan mengapa unit test Fonnte dapat menguji blok `Http::post()` walau `.env.testing` memakai token dummy.

#### Baris 42-68: Eksekusi HTTP POST ke Fonnte API dengan timeout pengaman dan cek status JSON
```php
        // 3. Kirim HTTP POST request ke endpoint Fonnte dengan timeout pengaman
        try {
            $response = Http::timeout(5)
                ->connectTimeout(3)
                ->withHeaders([
                    'Authorization' => config('fonnte.token'),
                ])->post('https://api.fonnte.com/send', [
                    'target'      => $nomor,
                    'message'     => $pesan,
                    'countryCode' => '62',
                    'delay'       => '2',
                ]);

            $responseData = $response->json();
            $statusInJson = $responseData['status'] ?? false;
            $isFonnteStatusSuccess = ($statusInJson === true || $statusInJson === 'true');

            $sukses = $response->successful() && $isFonnteStatusSuccess;

            if (!$sukses) {
                Log::warning('Fonnte gagal kirim', [
                    'nomor' => $nomor,
                    'response' => $response->body(),
                ]);
            }

            return $sukses;
```
- Arti: Mengirim permintaan POST ke `https://api.fonnte.com/send` memakai batas tunggu total 5 detik dan koneksi 3 detik, menyertakan token pada header `Authorization` beserta payload `target`, `message`, `countryCode = '62'`, dan `delay = '2'` (jeda 2 detik antar pengiriman di sisi Fonnte), lalu memeriksa bahwa HTTP status 2xx sekaligus properti JSON `status` bernilai boolean `true` atau string `'true'`.
- Fungsi: Mengevaluasi keberhasilan pengiriman secara ketat karena API Fonnte terkadang membalas HTTP 200 OK tetapi membawa payload `{"status": false, "reason": "invalid token / device disconnected"}`. Bila gagal, seluruh isi body respons dicatat sebagai `Log::warning`.
- Kegunaan: Mengirim pesan WhatsApp operasional ke penghuni dan pengelola kost sekaligus menurunkan risiko nomor WA diblokir lewat parameter `delay = '2'`.
- Manfaat & Dampak: Timeout pendek (5 detik / 3 detik) menjaga request web atau worker queue tidak tersandera berlama-lama jika server Fonnte sedang gangguan. Namun perlu diperhatikan ketidaksinkronan dengan `config/fonnte.php`: file konfigurasi sudah menyediakan kunci `fonnte.url`, `fonnte.timeout` (15), dan `fonnte.connect_timeout` (5), tetapi baris 44-48 masih menuliskannya secara hardcoded (`5`, `3`, `'https://api.fonnte.com/send'`). Artinya mengubah `FONNTE_URL` atau `FONNTE_TIMEOUT` di `.env` saat ini tidak akan berpengaruh sampai baris ini membaca nilai dari `config('fonnte.*')`.

#### Baris 69-82: Penanganan exception jaringan (rethrow di `testing`, return `false` di runtime normal)
```php
        } catch (\Throwable $e) {
            Log::error('Fonnte request exception', [
                'nomor' => $nomor,
                'error' => $e->getMessage(),
            ]);
            if (app()->environment('testing')) {
                throw $e;
            }
            return false;
        }
    }
}

// Messaging Gateway: WhatsApp notification delivery via Fonnte API with rate limiting.
```
- Arti: Menangkap segala jenis error/exception (`\Throwable`, termasuk `ConnectionException` saat timeout), mencatat detail nomor dan pesan error ke `Log::error`, melempar ulang exception bila sedang berjalan di environment `testing`, atau mengembalikan `false` di environment selain testing.
- Fungsi: Meredam gangguan jaringan WhatsApp agar tidak menjatuhkan alur bisnis utama (seperti transaksi tagihan atau konfirmasi reservasi) di produksi, namun tetap membiarkan kegagalan terlihat terang-terangan di test suite agar test tidak diam-diam menelan exception.
- Kegunaan: Menjaga ketahanan aplikasi ketika layanan pihak ketiga Fonnte sedang down atau koneksi DNS server bermasalah.
- Manfaat & Dampak: Di produksi, mengembalikan `false` memberi sinyal ke `NotifikasiService` atau job queue bahwa pengiriman gagal tanpa memicu HTTP 500 di layar pengguna. Sebaliknya, di PHPUnit, `throw $e` mempermudah assertion `expectException()` saat menguji perilaku error jaringan.

**Catatan Baris Kritis**
- Baris 33-40: Syarat dry-run memeriksa `!app()->environment('testing') && (config('fonnte.token') === 'fonnte-token' || empty(config('fonnte.token')))`. Jika `FONNTE_TOKEN` sampai kosong di server produksi, pengiriman WA diam-diam dianggap sukses (`return true`) dan hanya masuk log tanpa peringatan error.
- Baris 44-48: Nilai `timeout(5)`, `connectTimeout(3)`, dan URL `'https://api.fonnte.com/send'` masih ditulis statis dan mengabaikan kunci `config('fonnte.timeout')`, `config('fonnte.connect_timeout')`, serta `config('fonnte.url')` di `config/fonnte.php`.
- Baris 55-59: Validasi ganda `$response->successful() && ($statusInJson === true || $statusInJson === 'true')` wajib dipertahankan karena Fonnte kerap mengembalikan HTTP 200 dengan body `{"status": false}` saat perangkat WhatsApp terputus.
- Baris 74-77: Perbedaan perilaku `catch` antara `testing` (rethrow) dan non-testing (`return false`) perlu diingat saat menulis test agar tidak kaget melihat exception dilempar pada simulasi timeout.

## `app/Services/PdfGeneratorInterface.php` (17 baris)

**Konteks File**
File interface ini mendefinisikan kontrak tunggal pembuatan file PDF untuk seluruh aplikasi `asri-boarding-house`. `App\Providers\AppServiceProvider::register()` mengikat interface ini sebagai singleton ke implementasi konkret `DompdfGenerator`. Saat ini, `App\Http\Controllers\Admin\LaporanController` dan `App\Http\Controllers\Admin\PenyewaController` menyuntikkan `PdfGeneratorInterface` lewat konstruktor untuk mengekspor laporan keuangan dan data penyewa ke format PDF.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Namespace dan deklarasi interface
```php
<?php

namespace App\Services;

interface PdfGeneratorInterface
```
- Arti: Mendeklarasikan interface `PdfGeneratorInterface` di namespace `App\Services`.
- Fungsi: Menyediakan abstraksi kontrak layanan PDF agar controller dan komponen lain bergantung pada interface, bukan langsung pada library pihak ketiga seperti Dompdf.
- Kegunaan: Menerapkan prinsip Dependency Inversion sehingga lapisan HTTP tidak terikat erat pada mesin render PDF tertentu.
- Manfaat & Dampak: Ketika menulis feature test untuk ekspor laporan PDF di `LaporanController` atau `PenyewaController`, developer cukup me-mock `PdfGeneratorInterface` di Laravel Container tanpa harus menjalankan proses render HTML-ke-PDF sungguhan yang lambat.

#### Baris 6-17: Signature kontrak method `generate()`
```php
{
    /**
     * Generate PDF from a view path and data.
     *
     * @param string $view
     * @param array $data
     * @param string $paper
     * @param string $orientation
     * @return string Raw PDF binary data
     */
    public function generate(string $view, array $data = [], string $paper = 'A4', string $orientation = 'portrait'): string;
}
```
- Arti: Menetapkan satu method `generate()` yang menerima nama Blade view (`$view`), array data view (`$data`, default kosong), ukuran kertas (`$paper`, default `'A4'`), dan orientasi halaman (`$orientation`, default `'portrait'`), lalu wajib mengembalikan string biner mentah dokumen PDF.
- Fungsi: Menjadi perjanjian tipe parameter dan nilai balik bagi setiap class generator PDF (saat ini `DompdfGenerator`, dan di masa depan bisa diganti ke Browsershot, Snappy, atau mPDF cukup dengan mengubah binding di `AppServiceProvider`).
- Kegunaan: Dipanggil oleh `Admin\LaporanController` dan `Admin\PenyewaController` untuk mendapatkan byte PDF yang kemudian dikirim ke browser sebagai respons download atau inline preview dengan header `Content-Type: application/pdf`.
- Manfaat & Dampak: Mengembalikan raw binary string memberi fleksibilitas bagi pemanggil untuk memilih apakah PDF mau langsung di-stream ke browser, diunduh sebagai file, disimpan ke disk storage, atau dilampirkan ke email. Mengubah signature di sini akan langsung memaksa penyesuaian pada `DompdfGenerator` dan semua mock di test suite.

**Catatan Baris Kritis**
- File ini murni definisi kontrak interface datar tanpa jalur eksekusi keamanan, pembayaran, atau mutasi database; perubahan signature method di baris 16 hanya berdampak pada kompatibilitas kelas implementasi (`DompdfGenerator`) dan controller pemanggil.

## `app/Services/DompdfGenerator.php` (23 baris)

**Konteks File**
File ini adalah implementasi konkret dari `PdfGeneratorInterface` yang membungkus library `Dompdf\Dompdf`. `App\Providers\AppServiceProvider::register()` mendaftarkannya lewat `$this->app->singleton(PdfGeneratorInterface::class, DompdfGenerator::class)` sehingga setiap controller yang meminta `PdfGeneratorInterface` (`Admin\LaporanController` dan `Admin\PenyewaController`) otomatis menerima instance kelas ini.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, import `Dompdf`, dan deklarasi implementasi interface
```php
<?php

namespace App\Services;

use Dompdf\Dompdf;

class DompdfGenerator implements PdfGeneratorInterface
{
```
- Arti: Mendefinisikan class `DompdfGenerator` yang mengimpor engine `Dompdf\Dompdf` dan menyatakan mematuhi kontrak `PdfGeneratorInterface`.
- Fungsi: Menghubungkan abstraksi PDF milik aplikasi dengan paket pihak ketiga `dompdf/dompdf` yang terpasang lewat Composer.
- Kegunaan: Menjadi mesin perender PDF aktual yang dipakai admin saat mencetak laporan keuangan dan daftar penyewa.
- Manfaat & Dampak: Karena library `Dompdf` hanya diimpor di file 23 baris ini saja, jika suatu saat tim ingin mengganti mesin render ke Chromium/Browsershot untuk dukungan CSS modern (Grid/Flexbox), tidak ada satu pun controller yang perlu diubah.

#### Baris 9-23: Implementasi `generate()` dari Blade HTML ke binary PDF
```php
    /**
     * Generate PDF from a view path and data.
     */
    public function generate(string $view, array $data = [], string $paper = 'A4', string $orientation = 'portrait'): string
    {
        $html = view($view, $data)->render();

        $dompdf = new Dompdf();
        $dompdf->loadHtml($html);
        $dompdf->setPaper($paper, $orientation);
        $dompdf->render();

        return $dompdf->output();
    }
}
```
- Arti: Merender file Blade `$view` bersama `$data` menjadi string HTML penuh, membuat objek `new Dompdf()` baru per pemanggilan, memuat HTML tersebut, menetapkan ukuran kertas dan orientasi halaman, merender layout PDF di memori, lalu mengembalikan string biner PDF dari `$dompdf->output()`.
- Fungsi: Mengonversi template HTML/CSS Blade menjadi berkas PDF biner yang siap dikirim dalam HTTP response atau disimpan ke storage.
- Kegunaan: Menggerakkan seluruh fitur ekspor PDF di panel admin (`Admin\LaporanController` dan `Admin\PenyewaController`).
- Manfaat & Dampak: Membuat `new Dompdf()` baru di dalam method `generate()` adalah pilihan yang tepat walau `DompdfGenerator` didaftarkan sebagai `singleton` di `AppServiceProvider`, karena setiap pemanggilan mendapat state canvas Dompdf yang benar-benar bersih tanpa sisa HTML dari dokumen sebelumnya. Satu batasan yang perlu diketahui: konstruktor `new Dompdf()` tanpa `Options` memakai setelan default (`isRemoteEnabled = false`), sehingga gambar eksternal berbasis URL `http://`/`https://` tidak akan dimuat (hal ini justru melindungi server dari SSRF via tag `<img>` di HTML PDF, tetapi berarti aset logo di template PDF harus berupa file lokal atau base64 data URI).

**Catatan Baris Kritis**
- Baris 14-17: `view($view, $data)->render()` diteruskan langsung ke `$dompdf->loadHtml($html)`. Keamanan dari HTML/CSS injection atau SSRF bergantung pada escaping Blade (`{{ }}`) di template PDF yang dipanggil serta tetap nonaktifnya opsi `isRemoteEnabled` pada instance `new Dompdf()` default (baris 16).
- Baris 19-21: Proses `$dompdf->render()` berjalan sinkron di memori PHP; merender tabel ribuan baris dalam satu PDF bisa memicu kehabisan memori (`memory_limit`) atau timeout request jika pemanggil tidak membatasi rentang data laporan.
