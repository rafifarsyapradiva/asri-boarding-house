[Kembali ke indeks master tests/](../kode-tests.md)

# Bedah kode tests/ klaster 07: Feature tests penyewa, keluhan, profil, security, middleware, soft deletes, PDF, dan audit

Dokumen ini mengulas 18 file feature test di `tests/Feature/` dengan total 3.249 baris PHP. Isinya mencakup pengecekan ketersediaan kamar, verifikasi composite index database, alur keluhan penyewa dan admin, segmentasi pasar sewa offline melawan online, audit lima middleware, rendering layout dan view PDF, dashboard penyewa, riwayat notifikasi, peraturan kost, validasi registrasi penyewa, manajemen profil beserta aksesibilitas alert, pembatasan akses route dan rate limiter, verifikasi patch keamanan, serta perilaku soft delete dan cascade relasi.

---

## `tests/Feature/CheckerOptimizationsTest.php` (149 baris)

**Konteks File**
File ini menguji endpoint JSON pengecekan ketersediaan kamar (`landing.cekKetersediaan`) yang dipanggil pengunjung dari halaman depan atau katalog kamar. Ada dua hal yang diuji: penolakan input tanggal yang salah format atau fiktif dengan status 422, serta aturan batas hari transisi (overlap tepat di hari checkout penyewa aktif maupun hari selesai reservasi lunas).

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, impor kelas, dan properti fixture
```php
<?php

namespace Tests\Feature;


use PHPUnit\Framework\Attributes\Test;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class CheckerOptimizationsTest extends TestCase
{
    use RefreshDatabase;

    private Kamar $kamar;
    private User $tenant;
```
- Arti: Membuka file PHP di namespace `Tests\Feature`, mengimpor atribut `Test`, empat model domain (`Kamar`, `Penyewa`, `Reservasi`, `User`), trait `RefreshDatabase`, dan kelas dasar `TestCase`. Dua properti private disiapkan untuk menampung kamar dan akun penyewa contoh di setiap test.
- Fungsi: Composer memetakan kelas ini ke direktori `tests/Feature/`. Ketika PHPUnit mengeksekusi tiap method, `RefreshDatabase` memastikan skema tabel tersedia dan membatalkan perubahan data lewat rollback transaksi setelah method selesai.
- Kegunaan: Memberi lingkungan terisolasi untuk menguji query ketersediaan kamar pada endpoint `landing.cekKetersediaan` tanpa mencemari data antar skenario.
- Manfaat & Dampak: Deklarasi typed property (`private Kamar $kamar`) mencegah kesalahan penugasan tipe saat menyiapkan data. Baris 6 (`use PHPUnit\Framework\Attributes\Test;`) sebenarnya tidak dipakai di mana pun karena seluruh method sudah memakai awalan `test_`, jadi impor itu aman dihapus jika suatu saat dilakukan perapihan linting.

#### Baris 21-45: Persiapan kamar dan user penyewa di `setUp`
```php
    protected function setUp(): void
    {
        parent::setUp();

        // Create a test room
        $this->kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'vip',
            'luas_m2' => 20,
            'harga_bulan' => 1500000.00,
            'deskripsi' => 'Kamar VIP Nyaman',
            'status' => 'tersedia',
        ]);

        // Create a test tenant user
        $this->tenant = User::create([
            'nama' => 'Penyewa Test',
            'email' => 'penyewa@test.com',
            'password' => bcrypt('password'),
            'no_hp' => '6281234567890',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Menjalankan `setUp()` induk terlebih dahulu, lalu memasukkan satu baris `Kamar` berstatus `tersedia` (nomor 101, tipe `vip`) dan satu baris `User` ber-role `penyewa` ke database.
- Fungsi: PHPUnit otomatis memanggil `setUp()` sebelum setiap method test jalan. Pemanggilan `parent::setUp()` mem-boot container Laravel, konfigurasi testing, dan trait `RefreshDatabase` sebelum Eloquent mengeksekusi query `INSERT`.
- Kegunaan: Menyediakan data dasar kamar kosong dan akun penyewa yang dipakai ulang oleh dua skenario overlap di bawahnya.
- Manfaat & Dampak: Memusatkan pembuatan fixture menghindari duplikasi `Kamar::create` dan `User::create` di tiap method. Sisi kecilnya, `test_invalid_date_format_returns_422_json` yang sebenarnya hanya menguji validasi input tetap ikut menanggung biaya dua query `INSERT` dan satu proses `bcrypt()`.

#### Baris 47-78: Pengujian validasi format tanggal dan tanggal fiktif
```php
    /**
     * Test validation failure with invalid dates and formats.
     */
    public function test_invalid_date_format_returns_422_json(): void
    {
        // 1. Wrong format date string (DD-MM-YYYY)
        $response = $this->postJson(route('landing.cekKetersediaan'), [
            'kamar_id' => 'XYZ',
            'tanggal_masuk' => '31-02-2026',
            'durasi' => -5,
        ]);

        $response->assertStatus(422)
            ->assertJson([
                'success' => false,
            ])
            ->assertJsonStructure(['success', 'message', 'errors']);

        // Check if message mentions formatting
        $this->assertStringContainsString('Format tanggal masuk harus YYYY-MM-DD', $response->json('message'));

        // 2. Fictional date formatted correctly but invalid (2026-02-31)
        $response2 = $this->postJson(route('landing.cekKetersediaan'), [
            'tanggal_masuk' => '2026-02-31',
            'durasi' => 1,
        ]);

        $response2->assertStatus(422)
            ->assertJson([
                'success' => false,
            ]);
    }
```
- Arti: Mengirim dua request POST JSON ke `landing.cekKetersediaan`. Request pertama memasukkan `kamar_id` bukan angka, tanggal berformat `DD-MM-YYYY`, dan durasi negatif; request kedua memakai format `YYYY-MM-DD` tetapi memilih tanggal kalender yang tidak pernah ada (`2026-02-31`).
- Fungsi: `postJson()` mengirim header `Accept: application/json` sehingga Laravel merespons kegagalan validasi dengan JSON 422 alih-alih redirect 302. Test lalu memverifikasi flag `success: false`, keberadaan kunci `success`, `message`, dan `errors`, serta potongan pesan format tanggal.
- Kegunaan: Mencegah bug parsing `Carbon` (atau exception 500) ketika klien mengirim payload korup dari frontend atau manipulasi API langsung.
- Manfaat & Dampak: Pengecekan tanggal fiktif (`2026-02-31`) memastikan validasi memakai pengecekan kalender ketat (`date_format:Y-m-d` atau `checkdate`), bukan cuma mencocokkan pola angka pakai regex. Kalau aturan validasi tanggal diubah jadi longgar, test kedua akan merah. Perlu diperhatikan juga bahwa test pertama tidak mengecek apakah `errors` berisi kunci `kamar_id` dan `durasi`, padahal keduanya ikut dikirim invalid.

#### Baris 80-113: Pengujian batas overlap untuk penyewa aktif
```php
    /**
     * Test overlap boundary for active tenants.
     */
    public function test_tenant_overlap_exact_boundary(): void
    {
        $startDate = now()->format('Y-m-d');
        $endDate = now()->addDays(30)->format('Y-m-d');

        // Create an active tenant checking out on endDate
        Penyewa::create([
            'user_id' => $this->tenant->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => $startDate,
            'tanggal_keluar' => $endDate,
            'nama_wali' => 'Wali Test',
            'no_wali' => '08123456789',
            'status' => 'aktif',
            'harga_sewa' => 1500000,
        ]);

        // Query check-in on the checkout day
        $response = $this->postJson(route('landing.cekKetersediaan'), [
            'tanggal_masuk' => $endDate,
            'durasi' => 1,
        ]);

        $response->assertStatus(200);
        $availability = $response->json('availability');
        
        // Should be marked as NOT available due to transition day boundary overlap
        $this->assertFalse($availability[$this->kamar->id]['is_available']);
        $this->assertEquals('terisi', $availability[$this->kamar->id]['status']);
    }
```
- Arti: Membuat record `Penyewa` aktif yang menempati kamar 101 dari hari ini hingga 30 hari ke depan (`$endDate`), lalu mengecek ketersediaan untuk masuk tepat di tanggal `$endDate` selama 1 bulan.
- Fungsi: Request POST JSON memicu kalkulasi rentang tanggal pada controller pengecek ketersediaan dan mengembalikan peta `availability` yang diindeks oleh `kamar_id`. Test memastikan `is_available` bernilai `false` dan `status` bernilai `'terisi'`.
- Kegunaan: Menegakkan aturan bisnis kost bahwa hari checkout tidak boleh langsung dipakai check-in penyewa baru (dipakai sebagai hari transisi atau pembersihan kamar).
- Manfaat & Dampak: Menghindari double booking di hari perpindahan penghuni. Karena query memakai `<=` dan `>=` (inklusif), perubahan operator perbandingan menjadi `<` atau `>` di controller akan langsung tertangkap test ini. Satu catatan: test hanya menguji hari tepat `$endDate`, belum menguji `$endDate + 1` hari untuk memastikan kamar benar-benar kembali berstatus tersedia.

#### Baris 115-149: Pengujian batas overlap untuk reservasi lunas
```php
    /**
     * Test overlap boundary for reservations.
     */
    public function test_reservation_overlap_exact_boundary(): void
    {
        $startDate = now()->format('Y-m-d');
        $endDate = now()->addDays(30)->format('Y-m-d');

        // Create a confirmed/active reservation ending on endDate
        Reservasi::create([
            'user_id' => $this->tenant->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => $startDate,
            'tanggal_selesai' => $endDate,
            'durasi' => 1,
            'total_harga' => 1500000,
            'status' => 'lunas',
            'order_id' => 'RSV-BOUNDARY-001',
        ]);

        // Query check-in on endDate
        $response = $this->postJson(route('landing.cekKetersediaan'), [
            'tanggal_masuk' => $endDate,
            'durasi' => 1,
        ]);

        $response->assertStatus(200);
        $availability = $response->json('availability');

        // Should be marked as NOT available due to overlap
        $this->assertFalse($availability[$this->kamar->id]['is_available']);
        $this->assertEquals('terisi', $availability[$this->kamar->id]['status']);
    }
}
```
- Arti: Membuat baris `Reservasi` bulanan berstatus `lunas` yang berakhir pada `$endDate`, kemudian menanyakan ketersediaan kamar untuk tanggal masuk `$endDate`.
- Fungsi: Memanggil endpoint `landing.cekKetersediaan` dan memeriksa bahwa kamar 101 di map JSON `availability` ditandai tidak tersedia (`is_available: false`) dengan status `'terisi'`.
- Kegunaan: Memastikan calon penghuni online yang sudah membayar lunas (meski belum dikonversi menjadi record `Penyewa` aktif) tetap memblokir slot kamar sampai hari terakhirnya.
- Manfaat & Dampak: Menjaga konsistensi aturan hari transisi antara tabel `penyewa` dan tabel `reservasi`. Jika seseorang menghapus klausa overlap pada tabel `reservasi` saat optimasi query, test ini akan menggagalkan build.

**Catatan Baris Kritis**
- Baris 6: Impor `use PHPUnit\Framework\Attributes\Test;` tidak dipakai karena semua method memakai konvensi prefix `test_`.
- Baris 53-66: Test mengirim `kamar_id => 'XYZ'` dan `durasi => -5`, tetapi tidak memakai `assertJsonValidationErrors(['kamar_id', 'durasi', 'tanggal_masuk'])`, sehingga hanya pesan `tanggal_masuk` yang terverifikasi secara eksplisit.
- Baris 85-86 dan 120-121: Pemanggilan `now()` dilakukan dua kali tanpa membekukan waktu (`Carbon::setTestNow`); jika test kebetulan melintasi tengah malam (23:59:59 ke 00:00:00), selisihnya bergeser satu hari (meski tetap menguji `$endDate` yang sama).
- Baris 102-112 dan 137-147: Belum ada assertion kasus batas negatif (`$endDate + 1 day` harus `is_available === true`), sehingga bug yang membuat kamar selalu dianggap terisi tidak akan terdeteksi di sini.

---

## `tests/Feature/CompositeIndexesTest.php` (48 baris)

**Konteks File**
File ringkas ini adalah regression test skema database yang mengecek keberadaan dua composite index pada tabel `chat_messages` dan `tagihan` setelah seluruh migration dijalankan oleh `RefreshDatabase`. Test ini memastikan optimasi indeks tidak hilang saat ada squashing atau revisi migration.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Schema;
use Tests\TestCase;

class CompositeIndexesTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendefinisikan `CompositeIndexesTest` di namespace `Tests\Feature`, mengimpor facade `Schema` untuk menginspeksi metadata tabel, serta `RefreshDatabase` untuk menjalankan migrasi.
- Fungsi: `RefreshDatabase` menerapkan seluruh file di `database/migrations/` ke koneksi database testing (biasanya SQLite in-memory atau MySQL test) sebelum test membaca daftar indeks lewat `Schema`.
- Kegunaan: Memastikan pengujian memeriksa skema database yang benar-benar dihasilkan migration, bukan kondisi manual di database lokal.
- Manfaat & Dampak: Tanpa `RefreshDatabase`, `Schema::getIndexes()` bisa membaca tabel dari database yang belum dimigrasi atau malah gagal dengan error tabel tidak ada.

#### Baris 13-32: Verifikasi composite index pada tabel `chat_messages`
```php
    /**
     * Test that the required composite indexes exist on the chat_messages and tagihan tables.
     */
    public function test_composite_indexes_exist(): void
    {
        // 1. Verify chat_messages composite index (reservasi_id, id)
        $chatMessagesIndexes = Schema::getIndexes('chat_messages');
        $hasChatIndex = collect($chatMessagesIndexes)->contains(function ($index) {
            // Check by name or columns
            $cols = $index['columns'] ?? [];

            return $index['name'] === 'chat_messages_reservasi_id_id_index'
                || (count($cols) === 2 && $cols[0] === 'reservasi_id' && $cols[1] === 'id');
        });

        $this->assertTrue(
            $hasChatIndex,
            'Composite index (reservasi_id, id) is missing on the chat_messages table.'
        );
```
- Arti: Mengambil semua indeks milik tabel `chat_messages`, lalu mengecek apakah ada indeks bernama `chat_messages_reservasi_id_id_index` atau indeks yang tepat terdiri dari dua kolom berurutan `reservasi_id` lalu `id`.
- Fungsi: `Schema::getIndexes()` (fitur bawaan Laravel 11/12 tanpa butuh `doctrine/dbal`) mengembalikan array asosiatif berisi `name`, `columns`, `type`, dan properti lainnya. `collect(...)->contains()` mengembalikan boolean pertama yang cocok, lalu ditegaskan dengan `assertTrue()`.
- Kegunaan: Indeks `(reservasi_id, id)` mempercepat query polling obrolan reservasi (`WHERE reservasi_id = ? AND id > ? ORDER BY id ASC`) tanpa full table scan.
- Manfaat & Dampak: Mengecek urutan kolom (`$cols[0]` lalu `$cols[1]`) itu tepat karena di B-Tree urutan kolom menentukan apakah indeks bisa dipakai. Namun ada celah kecil: penggunaan operator `||` membuat test tetap hijau bila seseorang mengganti isi kolom indeks (misalnya jadi `(id, reservasi_id)`) asalkan namanya tetap `chat_messages_reservasi_id_id_index`.

#### Baris 33-48: Verifikasi composite index pada tabel `tagihan`
```php
        // 2. Verify tagihan composite index (penyewa_id, status)
        $tagihanIndexes = Schema::getIndexes('tagihan');
        $hasTagihanIndex = collect($tagihanIndexes)->contains(function ($index) {
            // Check by name or columns
            $cols = $index['columns'] ?? [];

            return $index['name'] === 'tagihan_penyewa_id_status_index'
                || (count($cols) === 2 && $cols[0] === 'penyewa_id' && $cols[1] === 'status');
        });

        $this->assertTrue(
            $hasTagihanIndex,
            'Composite index (penyewa_id, status) is missing on the tagihan table.'
        );
    }
}
```
- Arti: Memeriksa tabel `tagihan` dengan pola yang sama untuk memastikan indeks `(penyewa_id, status)` atau nama `tagihan_penyewa_id_status_index` ada.
- Fungsi: Membaca metadata indeks tabel `tagihan` dari `Schema::getIndexes('tagihan')`, memeriksa kecocokan nama atau pasangan dua kolom berurutan, dan gagal dengan pesan khusus bila indeks tidak ditemukan.
- Kegunaan: Mempercepat query yang memfilter tagihan milik seorang penyewa berdasarkan statusnya (seperti menghitung tagihan `pending` atau `lunas` di dashboard penyewa dan panel admin).
- Manfaat & Dampak: Pesan error kustom langsung menyebut tabel dan kolom yang hilang sehingga developer tidak perlu menebak saat test gagal. Sama seperti blok sebelumnya, kondisi `||` memungkinkan false positive jika nama indeks dipertahankan tetapi definisi kolomnya diubah.

**Catatan Baris Kritis**
- Baris 24-25 dan 39-40: Operator `||` menerima kecocokan nama indeks saja tanpa memverifikasi bahwa kolomnya benar-benar berurutan `(reservasi_id, id)` atau `(penyewa_id, status)`. Menghapus pengecekan nama atau mengganti ke `&&` akan membuat test lebih kebal terhadap perubahan kolom yang salah urutan.

---

## `tests/Feature/KeluhanManagementTest.php` (365 baris)

**Konteks File**
File ini menguji siklus hidup fitur keluhan dari sisi penyewa dan admin. Cakupannya meliputi akses halaman daftar dan form buat keluhan, unggah foto bukti ke disk `public`, pemblokiran akses keluhan milik penyewa lain (anti-IDOR), filter status di panel admin, tanggapan admin beserta pengisian dan pengosongan `tanggal_selesai`, pengiriman notifikasi WhatsApp lewat listener Fonnte saat event `KeluhanDibuat` dan `KeluhanDitanggapi` ditembakkan, serta penolakan penyewa nonaktif.

### Bedah Per Baris / Blok Kode

#### Baris 1-26: Namespace, impor, dan deklarasi properti fixture
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Keluhan;
use App\Events\KeluhanDibuat;
use App\Events\KeluhanDitanggapi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Storage;
use Illuminate\Http\UploadedFile;
use Tests\TestCase;

class KeluhanManagementTest extends TestCase
{
    use RefreshDatabase;

    private User $tenantUser;
    private User $adminUser;
    private Penyewa $penyewa;
    private Kamar $kamar;
```
- Arti: Mengimpor model (`Kamar`, `User`, `Penyewa`, `Keluhan`), dua kelas event (`KeluhanDibuat`, `KeluhanDitanggapi`), facade mocking (`Event`, `Http`, `Storage`), serta `UploadedFile` untuk membuat file upload tiruan.
- Fungsi: Menyiapkan empat properti typed yang akan diisi di `setUp()` dan dipakai lintas delapan method test.
- Kegunaan: Memungkinkan pengujian penuh fitur keluhan tanpa mengirim request HTTP asli ke Fonnte dan tanpa menulis gambar sungguhan ke `storage/app/public`.
- Manfaat & Dampak: Semua dependensi eksternal (network dan filesystem) sudah disiapkan facade fake-nya sejak awal sehingga test berjalan cepat dan aman dijalankan offline.

#### Baris 27-83: Persiapan data domain dan fake `Http`/`Storage` di `setUp`
```php
    protected function setUp(): void
    {
        parent::setUp();

        // 1. Create room
        $this->kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 800000,
            'status' => 'tersedia',
        ]);

        // 2. Create tenant user
        $this->tenantUser = User::create([
            'nama' => 'Rafif Arsya',
            'email' => 'rafif@example.com',
            'password' => bcrypt('password123'),
            'no_hp' => '6281234567890',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        // 3. Create penyewa record
        $this->penyewa = Penyewa::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '3201234567890002',
            'tanggal_masuk' => '2026-06-01',
            'status' => 'aktif',
            'tanggal_billing' => 1,
            'deposit' => 300000,
            'nama_wali' => 'Bapak Rafif',
            'no_wali' => '6281298765431',
        ]);

        // 4. Create admin user
        $this->adminUser = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@asri.com',
            'password' => bcrypt('password123'),
            'no_hp' => '62895330031313',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        // Fake WhatsApp notifications
        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan terkirim (Mock)',
            ], 200),
        ]);

        Storage::fake('public');
    }
```
- Arti: Membangun kamar 102, user penyewa, record `Penyewa` berstatus `aktif`, dan user admin dengan `no_hp` `62895330031313`. Di bagian akhir, memalsukan semua panggilan ke `api.fonnte.com/*` dan mengganti disk `public` dengan direktori sementara.
- Fungsi: `Http::fake()` mencegat Laravel HTTP client agar langsung membalas JSON sukses HTTP 200 tanpa keluar ke internet. `Storage::fake('public')` mengarahkan penyimpanan ke folder `storage/framework/testing/disks/public` yang otomatis dibersihkan.
- Kegunaan: Melindungi nomor WhatsApp fisik agar tidak kebanjiran pesan spam saat test jalan, dan memastikan file bukti kerusakan dari test tidak mengotori penyimpanan proyek.
- Manfaat & Dampak: Kalau `Http::fake()` dihapus dan `FONNTE_TOKEN` terisi di `.env`, menjalankan suite test akan menembakkan pesan sungguhan ke WhatsApp admin dan penyewa. Perhatikan pula bahwa `no_hp` admin ditulis sebagai `'62895330031313'` (terlihat seperti nomor format nyata), dan `Http::fake()` hanya mencegat `api.fonnte.com/*`, bukan seluruh host luar.

#### Baris 85-97: Akses halaman index dan create keluhan oleh penyewa aktif
```php
    /**
     * Test tenant can access complaint index and create form.
     */
    public function test_tenant_can_access_complaint_pages(): void
    {
        $response = $this->actingAs($this->tenantUser)
            ->get(route('penyewa.keluhan.index'));
        $response->assertStatus(200);

        $response = $this->actingAs($this->tenantUser)
            ->get(route('penyewa.keluhan.create'));
        $response->assertStatus(200);
    }
```
- Arti: Login sebagai `$this->tenantUser` (penyewa aktif) lalu membuka route `penyewa.keluhan.index` dan `penyewa.keluhan.create`. Keduanya harus membalas 200 OK.
- Fungsi: `actingAs()` mensimulasikan sesi autentikasi pada guard default sehingga middleware `auth`, pengecekan role, dan `EnsureTenantIsActive` ikut dieksekusi.
- Kegunaan: Memastikan penyewa aktif bisa melihat daftar keluhannya dan membuka formulir pelaporan baru.
- Manfaat & Dampak: Bertindak sebagai smoke test untuk route, controller, dan Blade view; kalau ada variabel view yang kurang atau middleware salah konfigurasi, status akan berubah jadi 302, 403, atau 500.

#### Baris 99-134: Pengiriman keluhan baru beserta foto bukti dan dispatch event
```php
    /**
     * Test tenant can submit a new complaint.
     */
    public function test_tenant_can_submit_complaint_successfully(): void
    {
        Event::fake([KeluhanDibuat::class]);

        $file = UploadedFile::fake()->create('damage.jpg', 100, 'image/jpeg');

        $response = $this->actingAs($this->tenantUser)
            ->post(route('penyewa.keluhan.store'), [
                'judul' => 'Kran Wastafel Bocor',
                'kategori' => 'kamar',
                'deskripsi' => 'Kran wastafel di dalam kamar mandi bocor terus menerus.',
                'foto_bukti' => $file,
            ]);

        $response->assertRedirect(route('penyewa.keluhan.index'));
        $response->assertSessionHas('success', 'Keluhan Anda berhasil dikirim.');

        // Assert data exists in database
        $this->assertDatabaseHas('keluhan', [
            'penyewa_id' => $this->penyewa->id,
            'judul' => 'Kran Wastafel Bocor',
            'kategori' => 'kamar',
            'status' => 'pending',
        ]);

        $keluhan = Keluhan::first();
        $this->assertNotNull($keluhan->foto_bukti);
        Storage::disk('public')->assertExists($keluhan->foto_bukti);

        Event::assertDispatched(KeluhanDibuat::class, function ($event) use ($keluhan) {
            return $event->keluhan->id === $keluhan->id;
        });
    }
```
- Arti: Memalsukan hanya event `KeluhanDibuat`, membuat file upload tiruan `damage.jpg` berukuran 100 KB bertipe `image/jpeg`, lalu mengirim POST ke `penyewa.keluhan.store`. Setelah itu mengecek redirect, flash message, record di database, keberadaan file di disk `public`, dan apakah event `KeluhanDibuat` dilempar untuk keluhan tersebut.
- Fungsi: `Event::fake([KeluhanDibuat::class])` bersifat selektif sehingga event model Eloquent (seperti `creating`/`created`) tetap jalan normal. `UploadedFile::fake()->create()` membuat file dummy tanpa butuh ekstensi GD (berbeda dengan `->image()`). `assertExists()` memverifikasi path yang tersimpan di kolom `foto_bukti` benar-benar ada di disk fake.
- Kegunaan: Menguji jalur utama pembuatan keluhan dari awal sampai akhir, termasuk bahwa status awal otomatis diset `'pending'` dan notifikasi event terpicu.
- Manfaat & Dampak: Memakai `create()` alih-alih `image()` membuat test tetap jalan di mesin tanpa PHP GD, namun jika suatu saat validasi di controller diubah memakai aturan `image` yang memeriksa magic bytes (bukan hanya `mimes` atau `mimetypes`), test ini bisa gagal.

#### Baris 136-174: Proteksi anti-IDOR pada detail keluhan penyewa lain
```php
    /**
     * Test tenant cannot view another tenant's complaint.
     */
    public function test_tenant_cannot_view_others_complaint(): void
    {
        // Create another tenant
        $otherUser = User::create([
            'nama' => 'Tenant Lain',
            'email' => 'other@example.com',
            'password' => bcrypt('password123'),
            'no_hp' => '62899999999',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
        $otherPenyewa = Penyewa::create([
            'user_id' => $otherUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '3201234567899999',
            'tanggal_masuk' => '2026-06-01',
            'status' => 'aktif',
            'tanggal_billing' => 1,
            'deposit' => 300000,
            'nama_wali' => 'Bapak Other',
            'no_wali' => '6281298765430',
        ]);

        $otherKeluhan = Keluhan::create([
            'penyewa_id' => $otherPenyewa->id,
            'judul' => 'Wifi Mati',
            'kategori' => 'fasilitas_bersama',
            'deskripsi' => 'Wifi lantai 2 mati.',
            'status' => 'pending',
        ]);

        $response = $this->actingAs($this->tenantUser)
            ->get(route('penyewa.keluhan.show', $otherKeluhan));

        $response->assertStatus(403);
    }
```
- Arti: Membuat penyewa kedua (`$otherUser` dan `$otherPenyewa`) beserta satu keluhan miliknya (`Wifi Mati`). Kemudian `$this->tenantUser` mencoba mengakses halaman `penyewa.keluhan.show` milik keluhan tersebut dan harus ditolak dengan HTTP 403 Forbidden.
- Fungsi: Laravel melakukan route model binding `$otherKeluhan` ke controller, lalu policy atau pengecekan kepemilikan (`$keluhan->penyewa_id !== $penyewa->id`) menggagalkan request dengan `abort(403)`.
- Kegunaan: Menjaga privasi laporan keluhan (termasuk foto bukti dan tanggapan admin) agar penyewa tidak bisa mengintip keluhan penghuni lain dengan mengganti ID di URL.
- Manfaat & Dampak: Kalau pengecekan kepemilikan tidak sengaja terhapus saat refactor `KeluhanController::show`, test ini langsung memberi peringatan.

#### Baris 176-209: Admin melihat semua keluhan dan memfilter berdasarkan status
```php
    /**
     * Test admin can view all complaints and filter by status.
     */
    public function test_admin_can_view_and_filter_complaints(): void
    {
        // Create complaints with different statuses
        Keluhan::create([
            'penyewa_id' => $this->penyewa->id,
            'judul' => 'Keluhan A',
            'kategori' => 'kamar',
            'deskripsi' => 'Detail A',
            'status' => 'pending',
        ]);

        Keluhan::create([
            'penyewa_id' => $this->penyewa->id,
            'judul' => 'Keluhan B',
            'kategori' => 'kamar',
            'deskripsi' => 'Detail B',
            'status' => 'selesai',
        ]);

        $response = $this->actingAs($this->adminUser)
            ->get(route('admin.keluhan.index'));
        $response->assertStatus(200);
        $response->assertSee('Keluhan A');
        $response->assertSee('Keluhan B');

        // Filter pending
        $response = $this->actingAs($this->adminUser)
            ->get(route('admin.keluhan.index', ['status' => 'pending']));
        $response->assertSee('Keluhan A');
        $response->assertDontSee('Keluhan B');
    }
```
- Arti: Membuat dua keluhan dengan status berbeda (`Keluhan A` pending, `Keluhan B` selesai). Admin membuka `admin.keluhan.index` tanpa filter untuk melihat keduanya, lalu membukanya lagi dengan query `?status=pending` untuk memastikan hanya `Keluhan A` yang tampil.
- Fungsi: `route('admin.keluhan.index', ['status' => 'pending'])` menyisipkan parameter query string. `assertSee()` dan `assertDontSee()` memeriksa isi HTML yang dirender controller.
- Kegunaan: Memverifikasi fitur daftar keluhan dan filter status yang dipakai admin sehari-hari untuk memisahkan laporan baru dari laporan yang sudah beres.
- Manfaat & Dampak: Menggunakan dua status berbeda memastikan klausa `when($request->status, ...)` di controller benar-benar berjalan, bukan selalu menampilkan seluruh baris.

#### Baris 211-243: Admin menanggapi dan menyelesaikan keluhan
```php
    /**
     * Test admin can reply and update complaint status.
     */
    public function test_admin_can_respond_and_resolve_complaint(): void
    {
        Event::fake([KeluhanDitanggapi::class]);

        $keluhan = Keluhan::create([
            'penyewa_id' => $this->penyewa->id,
            'judul' => 'AC Kurang Dingin',
            'kategori' => 'kamar',
            'deskripsi' => 'AC di kamar 102 tidak mendinginkan.',
            'status' => 'pending',
        ]);

        $response = $this->actingAs($this->adminUser)
            ->put(route('admin.keluhan.update', $keluhan), [
                'status' => 'selesai',
                'tanggapan_admin' => 'AC sudah diservis dan diganti freonnya.',
            ]);

        $response->assertRedirect(route('admin.keluhan.show', $keluhan));
        $response->assertSessionHas('success', 'Tanggapan keluhan berhasil diperbarui.');

        $keluhan->refresh();
        $this->assertEquals('selesai', $keluhan->status);
        $this->assertEquals('AC sudah diservis dan diganti freonnya.', $keluhan->tanggapan_admin);
        $this->assertNotNull($keluhan->tanggal_selesai);

        Event::assertDispatched(KeluhanDitanggapi::class, function ($event) use ($keluhan) {
            return $event->keluhan->id === $keluhan->id;
        });
    }
```
- Arti: Memalsukan event `KeluhanDitanggapi`, membuat keluhan berstatus `pending`, lalu admin mengirim `PUT` ke `admin.keluhan.update` dengan status `selesai` dan teks tanggapan. Test mengecek redirect, flash message, perubahan kolom di DB (termasuk `tanggal_selesai` terisi), dan event yang terpicu.
- Fungsi: `$keluhan->refresh()` memuat ulang atribut model dari database agar assertion tidak membaca data lama di memori. `assertNotNull($keluhan->tanggal_selesai)` memverifikasi controller otomatis mengisi timestamp selesai saat status berubah ke `selesai`.
- Kegunaan: Memastikan alur penyelesaian keluhan oleh admin sekaligus mencatat waktu selesai untuk keperluan riwayat dan memicu notifikasi ke penyewa.
- Manfaat & Dampak: Melindungi kontrak antara form tanggapan admin, penyimpanan timestamp `tanggal_selesai`, dan pemancaran event `KeluhanDitanggapi`.

#### Baris 245-286: Verifikasi pengiriman notifikasi WhatsApp melalui listener
```php
    /**
     * Test WA notification flows are triggered on events.
     */
    public function test_wa_notifications_sent_via_listeners(): void
    {
        // Enable real event/listener flows for this test
        $keluhan = Keluhan::create([
            'penyewa_id' => $this->penyewa->id,
            'judul' => 'Lampu Mati',
            'kategori' => 'kamar',
            'deskripsi' => 'Lampu kamar mandi mati.',
            'status' => 'pending',
        ]);

        // 1. Trigger KeluhanDibuat event manually to test listener
        event(new KeluhanDibuat($keluhan));

        // Verify Fonnte API was hit for admin
        Http::assertSent(function ($request) {
            return str_contains($request->url(), 'api.fonnte.com/send') &&
                   $request['target'] === '62895330031313' && // admin_wa
                   str_contains($request['message'], 'LAPORAN KELUHAN BARU') &&
                   str_contains($request['message'], '102') &&
                   str_contains($request['message'], 'Lampu Mati');
        });

        // 2. Trigger KeluhanDitanggapi event manually to test listener
        $keluhan->update([
            'status' => 'diproses',
            'tanggapan_admin' => 'Akan dikerjakan besok pagi.',
        ]);
        event(new KeluhanDitanggapi($keluhan));

        // Verify Fonnte API was hit for tenant
        Http::assertSent(function ($request) {
            return str_contains($request->url(), 'api.fonnte.com/send') &&
                   $request['target'] === '6281234567890' && // tenant no_hp
                   str_contains($request['message'], 'UPDATE KELUHAN PENYEWA') &&
                   str_contains($request['message'], 'diproses') &&
                   str_contains($request['message'], 'Akan dikerjakan besok pagi.');
        });
    }
```
- Arti: Tanpa memanggil `Event::fake()`, test menembakkan `event(new KeluhanDibuat($keluhan))` lalu memeriksa apakah listener mengirim request ke `api.fonnte.com/send` ke nomor admin `62895330031313` dengan isi pesan memuat nomor kamar `102` dan judul keluhan. Setelah itu status keluhan diubah ke `diproses`, event `KeluhanDitanggapi` ditembakkan, dan test memastikan pesan dikirim ke nomor penyewa `6281234567890`.
- Fungsi: `event()` memanggil dispatcher Laravel sungguhan sehingga listener yang terdaftar (secara sinkron di mode testing `sync`) mengeksekusi service notifikasi dan memanggil HTTP client yang sudah di-fake di `setUp()`. `Http::assertSent()` memeriksa log request yang dicegat.
- Kegunaan: Membuktikan bahwa wiring event-to-listener untuk kedua notifikasi keluhan aktif dan format isi pesan WhatsApp sesuai harapan.
- Manfaat & Dampak: Memisahkan pengujian listener dari controller membuat penyebab kegagalan cepat diketahui (apakah event tidak dilempar atau listener-nya yang rusak). Sisi rapuhnya, baris 265 membandingkan terhadap nomor `62895330031313` secara hardcoded tanpa memanggil `Config::set('reservasi.admin_wa', ...)`, jadi jika listener membaca dari config dan default env berubah, test akan gagal.

#### Baris 288-315: Pengosongan `tanggal_selesai` saat keluhan dibuka kembali
```php
    /**
     * Test admin clears tanggal_selesai when reopening complaint.
     */
    public function test_admin_clears_tanggal_selesai_when_reopening_complaint(): void
    {
        $keluhan = Keluhan::create([
            'penyewa_id' => $this->penyewa->id,
            'judul' => 'AC Kurang Dingin',
            'kategori' => 'kamar',
            'deskripsi' => 'AC di kamar 102 tidak mendinginkan.',
            'status' => 'selesai',
            'tanggal_selesai' => now()->subDay(),
            'tanggapan_admin' => 'AC sudah diservis dan diganti freonnya.',
        ]);

        $response = $this->actingAs($this->adminUser)
            ->put(route('admin.keluhan.update', $keluhan), [
                'status' => 'diproses',
                'tanggapan_admin' => 'Reopened: Teknisi harus mengecek kembali karena masih ada kebocoran.',
            ]);

        $response->assertRedirect(route('admin.keluhan.show', $keluhan));
        $response->assertSessionHas('success', 'Tanggapan keluhan berhasil diperbarui.');

        $keluhan->refresh();
        $this->assertEquals('diproses', $keluhan->status);
        $this->assertNull($keluhan->tanggal_selesai);
    }
```
- Arti: Membuat keluhan yang sudah berstatus `selesai` dengan `tanggal_selesai` kemarin, lalu admin mengubah statusnya kembali ke `diproses`. Test memastikan `tanggal_selesai` ikut di-reset menjadi `null`.
- Fungsi: Mengirim `PUT` ke `admin.keluhan.update`, me-refresh model, lalu mengecek status menjadi `'diproses'` dan `tanggal_selesai` adalah `null`.
- Kegunaan: Mencegah data inkonsisten ketika keluhan yang sempat ditutup harus dibuka ulang (misalnya masalah AC muncul lagi) namun tanggal selesai lamanya masih tertinggal di tampilan atau laporan.
- Manfaat & Dampak: Mengunci kasus regresi klasik pada state machine sederhana: transisi keluar dari status `selesai` harus membersihkan timestamp penyelesaian.

#### Baris 317-365: Penolakan penyewa nonaktif saat membuka form atau mengirim keluhan
```php
    /**
     * Test non-active tenant cannot submit or create complaint.
     */
    public function test_non_active_tenant_cannot_create_or_store_complaint(): void
    {
        // 1. Create a non-active tenant user (status: nonaktif)
        $nonActiveUser = User::create([
            'nama' => 'Penyewa Non-Aktif',
            'email' => 'nonactive@example.com',
            'password' => bcrypt('password123'),
            'no_hp' => '6281234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
        $nonActivePenyewa = Penyewa::create([
            'user_id' => $nonActiveUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '3201234567890005',
            'tanggal_masuk' => '2026-06-01',
            'status' => 'nonaktif',
            'tanggal_billing' => 1,
            'deposit' => 300000,
            'nama_wali' => 'Wali Non-Aktif',
            'no_wali' => '6281298765432',
        ]);

        // Accessing create form should redirect back with error
        $response = $this->actingAs($nonActiveUser)
            ->get(route('penyewa.keluhan.create'));
        $response->assertRedirect(route('penyewa.keluhan.index'));
        $response->assertSessionHas('error', 'Akses ditolak. Hanya penyewa aktif yang dapat membuat keluhan.');

        // Submitting store should redirect back with error
        $response = $this->actingAs($nonActiveUser)
            ->post(route('penyewa.keluhan.store'), [
                'judul' => 'Masalah Air',
                'kategori' => 'kamar',
                'deskripsi' => 'Air tidak mengalir sama sekali.',
            ]);
        $response->assertRedirect(route('penyewa.keluhan.index'));
        $response->assertSessionHas('error', 'Akses ditolak. Hanya penyewa aktif yang dapat membuat keluhan.');

        // Assert no complaint was created in the database
        $this->assertDatabaseMissing('keluhan', [
            'penyewa_id' => $nonActivePenyewa->id,
            'judul' => 'Masalah Air',
        ]);
    }
}
```
- Arti: Membuat user yang akunnya aktif (`is_active => 1`) tetapi record `Penyewa`-nya berstatus `'nonaktif'`. Ketika user ini mengakses GET `penyewa.keluhan.create` maupun POST `penyewa.keluhan.store`, keduanya harus diarahkan balik ke `penyewa.keluhan.index` dengan pesan error di session, dan tidak ada baris baru yang masuk ke tabel `keluhan`.
- Fungsi: Memverifikasi penjagaan di level controller atau middleware pada kedua aksi (`create` dan `store`), bukan hanya menyembunyikan tombol di halaman index.
- Kegunaan: Mantan penyewa masih boleh melihat riwayat keluhan lamanya (di index), tetapi tidak boleh mengirim keluhan fasilitas baru untuk kamar yang sudah tidak ia tempati.
- Manfaat & Dampak: Membedakan dengan jelas antara `users.is_active` (status akun login) dan `penyewa.status` (status kepenghunian). Menguji `store` secara langsung mencegah bypass melalui curl atau form spoofing.

**Catatan Baris Kritis**
- Baris 69 dan 265: Nomor WhatsApp `62895330031313` ditulis langsung di test tanpa menyetel `Config::set('reservasi.admin_wa', ...)` secara eksplisit; jika listener membaca dari config dan nilai env berubah, test WA akan gagal.
- Baris 75-80: `Http::fake()` hanya mencegat `api.fonnte.com/*`. Jika suatu saat kode menambahkan panggilan HTTP ke layanan eksternal lain (misalnya fallback gateway), panggilan itu bisa lolos tanpa di-mock.
- Baris 106: `UploadedFile::fake()->create()` tidak menghasilkan bytes JPEG valid; aman untuk validasi `mimes` berbasis ekstensi atau MIME header, tetapi akan gagal jika validasi diperketat ke pengecekan dimensi atau isi file gambar.
- Baris 170-173: Anti-IDOR pada `show` sudah diuji, namun belum ada test untuk memastikan penyewa tidak bisa menembak route `admin.keluhan.update` atau `admin.keluhan.index`.

---

## `tests/Feature/MarketSegmentationValidationTest.php` (257 baris)

**Konteks File**
File ini menguji pemisahan aturan bisnis antara dua segmen penyewa di `asri-boarding-house`: segmen konvensional (walk-in atau offline yang didaftarkan admin lewat `admin.penyewa.store` dengan batas durasi bulanan 12 bulan dan alokasi deposit) dan segmen digital (reservasi online lewat `penyewa.reservasi.store` yang menerima sewa harian dan mingguan). Di bagian akhir, test ini memakai refleksi PHP untuk mengecek bahwa kedua controller benar-benar menggunakan Form Request terpisah.

### Bedah Per Baris / Blok Kode

#### Baris 1-25: Namespace, impor, dan properti fixture
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Events\ReservasiDibuat;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Config;
use Tests\TestCase;

class MarketSegmentationValidationTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $tenant;
    private Kamar $kamar;
    private Kamar $kamar2;
```
- Arti: Mengimpor empat model (`Kamar`, `User`, `Penyewa`, `Reservasi`), event `ReservasiDibuat`, facade `Event`, `Http`, `Config`, serta `Carbon`. Dua properti kamar disiapkan (`$kamar` dan `$kamar2`) bersama `$admin` dan `$tenant`.
- Fungsi: `RefreshDatabase` menyiapkan tabel bersih tiap method. Baris 11 (`use Illuminate\Support\Carbon;`) tidak dipakai di file ini karena seluruh tanggal memakai `date('Y-m-d')`.
- Kegunaan: Mendukung skenario gabungan antara pendaftaran offline oleh admin dan pembuatan dua reservasi paralel oleh penyewa digital.
- Manfaat & Dampak: Menyediakan dua kamar terpisah sejak awal mencegah kegagalan overlap ketika penyewa yang sama memesan harian dan mingguan di tanggal mulai yang sama.

#### Baris 26-86: Konfigurasi queue, mocking HTTP, dan fixture di `setUp`
```php
    protected function setUp(): void
    {
        parent::setUp();

        // CONFIGURATION: QUEUE_CONNECTION=sync
        Config::set('queue.default', 'sync');

        // Target phone numbers from prompt
        Config::set('reservasi.admin_wa', '62895330031313');

        // Prevent network outbound calls with Mocking HTTP
        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan berhasil diisolasikan oleh Anti-Gravity Guard (HP Fisik Aman)',
            ], 200),
        ]);

        // Inisialisasi User Admin
        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '62895330031313', // ADMIN WA NUMBER
            'role' => 'admin',
            'is_active' => 1,
        ]);

        // Inisialisasi User Penyewa
        $this->tenant = User::create([
            'nama' => 'Penyewa Digital',
            'email' => 'tenant.digital@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '6282219575575', // TARGET TEST NO
            'role' => 'penyewa',
            'nik' => '1234567890123456',
            'nama_wali' => 'Wali Digital',
            'no_wali' => '628111111111',
            'require_password_change' => 0,
            'is_active' => 1,
        ]);

        // Inisialisasi Kamar
        $this->kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        $this->kamar2 = Kamar::create([
            'nomor_kamar' => '103',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);
    }
```
- Arti: Memaksa driver antrean ke `sync`, menyetel nomor WA admin di config `reservasi.admin_wa`, memalsukan endpoint `api.fonnte.com/*`, lalu membuat satu admin, satu penyewa digital dengan profil lengkap (`nik`, `nama_wali`, `no_wali`, `require_password_change => 0`), dan dua kamar standar seharga Rp 1.000.000 per bulan.
- Fungsi: `Config::set()` menimpa konfigurasi runtime hanya untuk siklus test ini sehingga tidak bergantung pada `.env`. Pengisian `nik`, `nama_wali`, dan `no_wali` pada `$this->tenant` membuat request dari penyewa lolos middleware `EnsureProfileIsComplete`.
- Kegunaan: Menjaga determinisme pengujian notifikasi WA dan memastikan request reservasi tidak terhenti di halaman lengkapi profil atau ganti password.
- Manfaat & Dampak: Berbeda dari `KeluhanManagementTest`, file ini sudah eksplisit menyetel `Config::set('reservasi.admin_wa', ...)`, jadi tidak mudah patah oleh perubahan env. Catatan kecilnya, `no_hp` di baris 49 dan 59 memakai nomor format lokal asli alih-alih nomor dummy standar seperti `628000000000`.

#### Baris 88-117: Validasi gagal saat durasi bulanan offline melebihi 12 bulan
```php
    /**
     * Skenario 1: Penegakan Aturan Segmen Konvensional (Walk-In / Offline)
     * Aksi Uji A (Validasi Gagal - Melebihi Batas)
     */
    public function test_conventional_segment_fails_validation_for_duration_exceeding_max_bounds(): void
    {
        $payloadShort = [
            'nama' => 'Penyewa Walk-in Short',
            'email' => 'walkin.short@example.com',
            'no_hp' => '081223344551',
            'nik' => '1234567890123451',
            'kamar_id' => $this->kamar->id,
            'tanggal_masuk' => date('Y-m-d'),
            'nama_wali' => 'Wali Offline',
            'no_wali' => '08122334455',
            'tipe_sewa' => 'bulanan',
            'durasi' => 13, // Fails: exceeds 12 months limit
        ];

        $response = $this->actingAs($this->admin)
            ->postJson(route('admin.penyewa.store'), $payloadShort);

        $response->assertStatus(422);
        $response->assertJsonValidationErrors(['durasi']);
        $response->assertJsonFragment([
            'durasi' => ['Durasi sewa bulanan maksimal 12 bulan.']
        ]);

        $this->assertDatabaseMissing('users', ['email' => 'walkin.short@example.com']);
    }
```
- Arti: Admin mengirim pendaftaran penyewa walk-in dengan `tipe_sewa` `bulanan` dan `durasi` 13 bulan. Response harus 422 dengan pesan error validasi spesifik pada field `durasi`, dan tidak ada user baru tersimpan di tabel `users`.
- Fungsi: `postJson()` memaksa respons JSON sehingga `assertJsonValidationErrors()` dan `assertJsonFragment()` bisa memeriksa isi pesan dari `StorePenyewaRequest`.
- Kegunaan: Menahan kesalahan input admin agar kontrak sewa bulanan offline tidak melebihi batas maksimal satu tahun (12 bulan).
- Manfaat & Dampak: Pengecekan `assertDatabaseMissing('users', ...)` memastikan validasi berjalan sebelum transaksi pembuatan user dieksekusi. Nama variabel `$payloadShort` di baris 94 tampak seperti sisa versi lama (saat test masih menguji durasi terlalu pendek), meski datanya sekarang menguji `durasi => 13`.

#### Baris 119-149: Validasi sukses durasi fleksibel offline dan alokasi deposit
```php
    /**
     * Skenario 1: Penegakan Aturan Segmen Konvensional (Walk-In / Offline)
     * Aksi Uji B (Validasi Berhasil & Alokasi Deposit)
     */
    public function test_conventional_segment_succeeds_for_flexible_durations_and_allocates_deposit(): void
    {
        $payloadValid = [
            'nama' => 'Penyewa Walk-in Valid',
            'email' => 'walkin.valid@example.com',
            'no_hp' => '081223344552',
            'nik' => '1234567890123452',
            'kamar_id' => $this->kamar->id,
            'tanggal_masuk' => date('Y-m-d'),
            'nama_wali' => 'Wali Offline',
            'no_wali' => '08122334455',
            'tipe_sewa' => 'bulanan',
            'durasi' => 2, // Valid: 2 months (previously rejected)
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), $payloadValid);

        $response->assertRedirect(route('admin.penyewa.index'));
        $this->assertDatabaseHas('users', ['email' => 'walkin.valid@example.com']);
        
        $penyewa = Penyewa::where('nik', '1234567890123452')->first();
        $this->assertNotNull($penyewa);
        
        // Assert financial rule: Month 1 is allocated as deposit (equal to kamar's monthly price)
        $this->assertEquals(1000000, (float)$penyewa->deposit);
    }
```
- Arti: Admin mendaftarkan penyewa walk-in untuk `durasi` 2 bulan di kamar 102 (harga Rp 1.000.000). Request harus redirect ke `admin.penyewa.index`, membuat baris `users` dan `penyewa`, serta mengisi kolom `deposit` sebesar 1.000.000 (setara 1 bulan sewa).
- Fungsi: Melakukan POST form standar, membaca kembali baris `Penyewa` berdasarkan NIK, lalu melakukan casting `(float)$penyewa->deposit` karena kolom `decimal` di Eloquent sering kembali sebagai string `'1000000.00'`.
- Kegunaan: Memverifikasi aturan pelonggaran durasi minimum offline (sebelumnya 2 bulan ditolak) sekaligus aturan keuangan alokasi deposit otomatis sebesar satu bulan harga kamar.
- Manfaat & Dampak: Melindungi perhitungan deposit agar tidak tiba-tiba nol atau berubah menjadi nilai hardcoded saat ada revisi di `PenyewaController::store` atau service pendaftarannya.

#### Baris 151-198: Fleksibilitas sewa harian dan mingguan pada segmen digital
```php
    /**
     * Skenario 2: Fleksibilitas Segmen Digital (Reservasi Online v2.1)
     * Aksi Uji A (Fleksibilitas Harian/Mingguan)
     */
    public function test_digital_segment_allows_short_rental_durations(): void
    {
        // 1. Test short daily rental (3 days)
        $payloadHarian = [
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'harian',
            'tanggal_mulai' => date('Y-m-d'),
            'durasi' => 3, // 3 days
            'is_dp' => 0,
        ];

        $responseHarian = $this->actingAs($this->tenant)
            ->post(route('penyewa.reservasi.store'), $payloadHarian);

        $responseHarian->assertStatus(302); // Redirects to payment page
        $responseHarian->assertSessionHasNoErrors();

        // 2. Test short weekly rental (1 week) using kamar2 to avoid overlap validation
        $payloadMingguan = [
            'kamar_id' => $this->kamar2->id,
            'tipe_sewa' => 'mingguan',
            'tanggal_mulai' => date('Y-m-d'),
            'durasi' => 1, // 1 week
            'is_dp' => 0,
        ];

        $responseMingguan = $this->actingAs($this->tenant)
            ->post(route('penyewa.reservasi.store'), $payloadMingguan);

        $responseMingguan->assertStatus(302);
        $responseMingguan->assertSessionHasNoErrors();

        // Assert reservations are successfully stored
        $this->assertDatabaseHas('reservasi', [
            'user_id' => $this->tenant->id,
            'tipe_sewa' => 'harian',
            'durasi' => 3,
        ]);
        $this->assertDatabaseHas('reservasi', [
            'user_id' => $this->tenant->id,
            'tipe_sewa' => 'mingguan',
            'durasi' => 1,
        ]);
    }
```
- Arti: Penyewa digital mengirim dua reservasi online: sewa harian 3 hari di kamar 102 dan sewa mingguan 1 minggu di kamar 103, keduanya tanpa DP (`is_dp => 0`). Keduanya harus sukses redirect (302) tanpa error validasi dan tersimpan di tabel `reservasi`.
- Fungsi: `StoreReservasiRequest` menerima `tipe_sewa` `'harian'` dan `'mingguan'`, controller menyimpan record baru dan mengalihkan ke halaman pembayaran. `assertDatabaseHas()` memverifikasi kedua baris tercatat.
- Kegunaan: Memastikan aturan ketat sewa bulanan di jalur offline tidak bocor ke jalur reservasi online yang memang mendukung sewa jangka pendek.
- Manfaat & Dampak: Pemakaian `$this->kamar2` pada request kedua sengaja menghindari konflik overlap tanggal mulai. Namun test ini hanya mengecek status 302 (tidak mengecek URL tujuan redirect secara persis, maupun nilai `total_harga` dan `tanggal_selesai`).

#### Baris 200-237: Pemicu event `ReservasiDibuat` dan eksekusi manual job WA admin
```php
    /**
     * Skenario 2: Fleksibilitas Segmen Digital (Reservasi Online v2.1)
     * Aksi Uji B (Pemicu Event Notifikasi)
     */
    public function test_digital_segment_dispatches_event_and_sends_whatsapp_notification_to_admin(): void
    {
        Event::fake([ReservasiDibuat::class]);

        $payload = [
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'harian',
            'tanggal_mulai' => date('Y-m-d'),
            'durasi' => 3,
            'is_dp' => 0,
        ];

        $this->actingAs($this->tenant)
            ->post(route('penyewa.reservasi.store'), $payload);

        // Verify Event is triggered
        Event::assertDispatched(ReservasiDibuat::class, function ($event) {
            return $event->reservasi->user_id === $this->tenant->id;
        });

        // Run the queue job manually to verify the WA message is sent to the admin number
        $reservasi = Reservasi::where('user_id', $this->tenant->id)->first();
        
        $job = new \App\Jobs\KirimNotifikasiAdminReservasiJob($reservasi);
        $job->handle(app(\App\Services\NotifikasiService::class));

        // Assert WhatsApp notification via Fonnte is sent directly to the Admin number
        Http::assertSent(function ($request) {
            // TODO: Kirim notifikasi WA ke admin mengenai adanya hunian dinamis berdurasi pendek
            return str_contains($request->url(), 'api.fonnte.com/send') &&
                   $request['target'] === '62895330031313' &&
                   str_contains(strtolower($request['message']), 'reservasi baru');
        });
    }
```
- Arti: Memalsukan `ReservasiDibuat`, membuat reservasi harian 3 hari, lalu mengecek event tersebut benar dilempar. Karena event sedang di-fake (sehingga listener tidak jalan), test mengambil record reservasi dari DB, membuat instance `KirimNotifikasiAdminReservasiJob` secara manual, memanggil `handle()`, lalu memeriksa `Http::assertSent` ke `api.fonnte.com/send`.
- Fungsi: `app(\App\Services\NotifikasiService::class)` menyelesaikan dependensi service dari container Laravel. `strtolower()` dipakai sebelum mencocokkan frasa `'reservasi baru'` agar tidak sensitif huruf besar-kecil.
- Kegunaan: Memverifikasi bahwa reservasi baru melempar event notifikasi dan job `KirimNotifikasiAdminReservasiJob` memformat serta mengirim pesan ke nomor WA admin.
- Manfaat & Dampak: Karena job dipanggil manual, ada satu celah uji: tautan (listener) antara `ReservasiDibuat` dan `KirimNotifikasiAdminReservasiJob` tidak ikut teruji di sini. Jika listener terhapus dari registrasi event, test ini tetap hijau. Ada juga komentar `TODO` tertinggal di baris 232.

#### Baris 239-257: Audit arsitektur Form Request via refleksi
```php
    /**
     * Audit: Pastikan pemisahan aturan tidak hardcoded di Controller melainkan
     * menggunakan Custom Form Request yang terisolasi.
     */
    public function test_architecture_uses_isolated_form_requests_for_validation(): void
    {
        // 1. Audit PenyewaController (Offline)
        $penyewaRef = new \ReflectionMethod(\App\Http\Controllers\Admin\PenyewaController::class, 'store');
        $this->assertGreaterThan(0, $penyewaRef->getNumberOfParameters());
        $penyewaParam = $penyewaRef->getParameters()[0];
        $this->assertEquals(\App\Http\Requests\StorePenyewaRequest::class, $penyewaParam->getType()?->getName());

        // 2. Audit ReservasiController (Online)
        $reservasiRef = new \ReflectionMethod(\App\Http\Controllers\Penyewa\ReservasiController::class, 'store');
        $this->assertGreaterThan(0, $reservasiRef->getNumberOfParameters());
        $reservasiParam = $reservasiRef->getParameters()[0];
        $this->assertEquals(\App\Http\Requests\StoreReservasiRequest::class, $reservasiParam->getType()?->getName());
    }
}
```
- Arti: Menggunakan `\ReflectionMethod` untuk memeriksa signature parameter pertama dari `Admin\PenyewaController::store` dan `Penyewa\ReservasiController::store`. Keduanya harus memakai type-hint `StorePenyewaRequest` dan `StoreReservasiRequest`.
- Fungsi: Refleksi PHP membaca metadata kelas tanpa menjalankan method maupun menyentuh database. Nullsafe operator `?->getName()` mencegah fatal error jika parameter pertama tidak punya type-hint (hasilnya `null` dan langsung gagal di `assertEquals`).
- Kegunaan: Menjadi pagar arsitektur agar developer tidak mengganti Form Request kembali menjadi `Illuminate\Http\Request` dan menumpuk `$request->validate()` di dalam controller.
- Manfaat & Dampak: Mudah dijalankan tanpa library tambahan seperti Pest Architecture. Kekurangannya, test berasumsi Form Request selalu menjadi parameter indeks `[0]`, dan hanya mengecek `ReflectionNamedType` (kalau suatu saat memakai union type, `getName()` tidak ada di `ReflectionUnionType`).

**Catatan Baris Kritis**
- Baris 11: Impor `Illuminate\Support\Carbon` tidak digunakan.
- Baris 94: Nama variabel `$payloadShort` tidak sesuai dengan isi uji (`durasi => 13`, batas atas), berpotensi membingungkan pembaca yang mengira ini tes batas bawah.
- Baris 206 dan 227-228: Memalsukan `ReservasiDibuat` lalu memanggil `KirimNotifikasiAdminReservasiJob::handle()` secara manual membuat wiring listener di tengahnya tidak teruji.
- Baris 249 dan 255: Mengasumsikan tipe parameter pertama adalah named type tunggal dan selalu di posisi indeks `0`.

---

## `tests/Feature/MiddlewareAuditTest.php` (413 baris)

**Konteks File**
File terbesar di klaster ini mengaudit lima middleware keamanan dan alur akses secara terisolasi memakai rute tiruan (mock routes) yang didaftarkan di `setUp()`. Total ada 23 method test yang memverifikasi `EnsurePasswordChanged`, `EnsureProfileIsComplete`, `EnsureTenantIsActive`, `RoleMiddleware`, dan `VerifyMidtransSignature`.

### Bedah Per Baris / Blok Kode

#### Baris 1-43: Namespace, impor, dan pendaftaran mock routes di `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Models\Kamar;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Tests\TestCase;

class MiddlewareAuditTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();

        // Daftarkan rute tiruan (mock routes) untuk pengujian middleware
        Route::middleware(['web', \App\Http\Middleware\EnsurePasswordChanged::class])->group(function () {
            Route::get('/test/password/check', function () { return 'passed'; })->name('some.protected.route');
            Route::get('/test/password/force-admin', function () { return 'passed-force'; })->name('admin.force-change-password');
            Route::get('/test/password/force-penyewa', function () { return 'passed-penyewa'; })->name('profile.edit');
        });

        Route::middleware(['web', \App\Http\Middleware\EnsureProfileIsComplete::class])->group(function () {
            Route::get('/test/profile/check', function () { return 'passed'; })->name('some.profile.protected');
            Route::get('/test/profil/complete', function () { return 'passed-complete'; })->name('profil.complete');
        });

        Route::middleware(['web', \App\Http\Middleware\EnsureTenantIsActive::class])->group(function () {
            Route::get('/test/tenant/check', function () { return 'passed'; })->name('some.tenant.protected');
        });

        Route::middleware(['web', \App\Http\Middleware\RoleMiddleware::class . ':admin'])->group(function () {
            Route::get('/test/role/admin-only', function () { return 'passed'; })->name('admin.only');
        });

        Route::post('/test/midtrans/webhook', function () { return 'passed'; })
            ->middleware(\App\Http\Middleware\VerifyMidtransSignature::class);
    }
```
- Arti: Mendaftarkan sembilan rute sementara berawalan `/test/...` di dalam `setUp()`. Empat grup memakai middleware `web` ditambah masing-masing middleware target (yang keempat disertai parameter `:admin`), sedangkan rute webhook Midtrans adalah POST tanpa middleware `web` (sehingga bebas CSRF) dengan `VerifyMidtransSignature`.
- Fungsi: Laravel menumpuk definisi rute ini ke router runtime untuk setiap test. Closure sederhana yang mengembalikan string `'passed'` (atau varian lainnya) memisahkan pengujian middleware dari logika controller maupun Blade view.
- Kegunaan: Menguji perilaku masing-masing middleware secara murni tanpa terpengaruh error di controller, middleware lain yang menempel di rute asli, atau perubahan tampilan.
- Manfaat & Dampak: Isolasi ini membuat test cepat dan mudah didiagnosis. Namun perhatikan baris 24, 25, dan 30: nama route `admin.force-change-password`, `profile.edit`, dan `profil.complete` menimpa definisi nama route asli aplikasi agar cocok dengan pengecualian (`$request->routeIs(...)`) di dalam middleware. Karena hanya mengetes rute tiruan, test ini tidak membuktikan bahwa middleware tersebut benar-benar sudah dipasang pada rute produksi di `routes/web.php`.

#### Baris 45-96: Audit `EnsurePasswordChanged` (5 test)
```php
    /*
    |--------------------------------------------------------------------------
    | Tests for EnsurePasswordChanged Middleware
    |--------------------------------------------------------------------------
    */

    public function test_ensure_password_changed_allows_guests()
    {
        $response = $this->get('/test/password/check');
        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_ensure_password_changed_allows_user_who_does_not_need_change()
    {
        $user = User::factory()->create(['require_password_change' => false]);
        
        $response = $this->actingAs($user)->get('/test/password/check');
        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_ensure_password_changed_redirects_admin_needing_change()
    {
        $user = User::factory()->create([
            'role' => 'admin',
            'require_password_change' => true,
        ]);

        $response = $this->actingAs($user)->get('/test/password/check');
        $response->assertRedirect(route('admin.force-change-password'));
    }

    public function test_ensure_password_changed_allows_admin_needing_change_on_excluded_route()
    {
        $user = User::factory()->create([
            'role' => 'admin',
            'require_password_change' => true,
        ]);

        $response = $this->actingAs($user)->get('/test/password/force-admin');
        $response->assertStatus(200)->assertSee('passed-force');
    }

    public function test_ensure_password_changed_redirects_penyewa_needing_change()
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'require_password_change' => true,
        ]);

        $response = $this->actingAs($user)->get('/test/password/check');
        $response->assertRedirect(route('profile.edit', ['tab' => 'password']));
    }
```
- Arti: Lima method ini menguji seluruh cabang utama `EnsurePasswordChanged`: tamu lewat (200), user dengan `require_password_change => false` lewat (200), admin dengan flag `true` diarahkan ke `admin.force-change-password`, admin dengan flag `true` yang sudah berada di rute `admin.force-change-password` lolos tanpa redirect loop, dan penyewa dengan flag `true` diarahkan ke `profile.edit` dengan query `tab=password`.
- Fungsi: `User::factory()->create()` membuat user acak dengan atribut tertentu yang dioverride. Middleware memeriksa status autentikasi, kolom boolean `require_password_change`, nama route pengecualian, dan role user untuk memilih URL tujuan redirect.
- Kegunaan: Memaksa admin baru atau penyewa walk-in (yang dibuatkan password sementara oleh admin) mengganti password terlebih dahulu sebelum memakai fitur lain.
- Manfaat & Dampak: Test `excluded_route` mencegah bug redirect loop (ERR_TOO_MANY_REDIRECTS) untuk admin. Catatan: rute tiruan `profile.edit` sudah didaftarkan di baris 25, tetapi belum ada test untuk memastikan penyewa dengan flag `true` juga lolos saat membuka `/test/password/force-penyewa` (hanya rute admin yang dicek lolos).

#### Baris 98-153: Audit `EnsureProfileIsComplete` (5 test)
```php
    /*
    |--------------------------------------------------------------------------
    | Tests for EnsureProfileIsComplete Middleware
    |--------------------------------------------------------------------------
    */

    public function test_ensure_profile_is_complete_allows_guests()
    {
        $response = $this->get('/test/profile/check');
        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_ensure_profile_is_complete_allows_admin()
    {
        $user = User::factory()->create(['role' => 'admin']);

        $response = $this->actingAs($user)->get('/test/profile/check');
        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_ensure_profile_is_complete_allows_penyewa_with_complete_profile()
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '08123456789',
            'nik' => '1234567890123456',
            'nama_wali' => 'Wali Test',
            'no_wali' => '08987654321',
        ]);

        $response = $this->actingAs($user)->get('/test/profile/check');
        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_ensure_profile_is_complete_redirects_penyewa_with_incomplete_profile()
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => 'temp_123', // temporary no_hp
            'nik' => null,
        ]);

        $response = $this->actingAs($user)->get('/test/profile/check');
        $response->assertRedirect(route('profil.complete'));
    }

    public function test_ensure_profile_is_complete_allows_excluded_routes()
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => 'temp_123',
        ]);

        $response = $this->actingAs($user)->get('/test/profil/complete');
        $response->assertStatus(200)->assertSee('passed-complete');
    }
```
- Arti: Lima test memastikan tamu dan admin selalu dibiarkan lewat, penyewa dengan keempat field terisi (`no_hp`, `nik`, `nama_wali`, `no_wali`) lolos, penyewa dengan `no_hp` sementara berawalan `temp_` dan `nik` `null` diarahkan ke `profil.complete`, serta rute `profil.complete` sendiri dikecualikan agar tidak looping.
- Fungsi: `EnsureProfileIsComplete` memeriksa role, kelengkapan data identitas (termasuk deteksi prefix `temp_` yang biasa dipakai akun hasil login Google OAuth), lalu mengembalikan `RedirectResponse` jika belum lengkap.
- Kegunaan: Memastikan calon penyewa yang mendaftar lewat Google OAuth melengkapi nomor HP, NIK, nama wali, dan nomor wali sebelum melakukan reservasi atau menggunakan portal penyewa.
- Manfaat & Dampak: Pengujian prefix `'temp_123'` menangkap kasus khusus di mana kolom `no_hp` secara teknis tidak `null` (karena constraint `NOT NULL` di DB), tetapi tetap dianggap belum lengkap oleh aturan bisnis.

#### Baris 155-201: Audit `EnsureTenantIsActive` untuk tamu, admin, dan penyewa aktif (3 test)
```php
    /*
    |--------------------------------------------------------------------------
    | Tests for EnsureTenantIsActive Middleware
    |--------------------------------------------------------------------------
    */

    public function test_ensure_tenant_is_active_allows_guests()
    {
        $response = $this->get('/test/tenant/check');
        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_ensure_tenant_is_active_allows_admin()
    {
        $user = User::factory()->create(['role' => 'admin']);

        $response = $this->actingAs($user)->get('/test/tenant/check');
        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_ensure_tenant_is_active_allows_active_tenant()
    {
        $user = User::factory()->create(['role' => 'penyewa']);
        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Asli',
            'no_wali' => '081122334455',
            'deposit' => 200000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
        ]);

        $response = $this->actingAs($user)->get('/test/tenant/check');
        $response->assertStatus(200)->assertSee('passed');
    }
```
- Arti: Tiga method ini mengonfirmasi bahwa `EnsureTenantIsActive` meloloskan tamu, admin, dan penyewa yang memiliki baris `Penyewa` berstatus `'aktif'`.
- Fungsi: Middleware mengecek relasi `penyewa` milik user dengan status `'aktif'`. Jika tamu atau admin mengakses rute yang kebetulan dipasangi middleware ini, pengecekan dilewati (pengamanan autentikasi dan role diserahkan ke middleware `auth` dan `RoleMiddleware`).
- Kegunaan: Memastikan penghuni aktif bisa membuka halaman khusus penyewa (seperti dashboard penyewa dan tagihan).
- Manfaat & Dampak: Memisahkan tanggung jawab antar middleware mencegah admin ikut terblokir bila middleware ini terpasang secara global di grup tertentu.

#### Baris 203-286: Audit `EnsureTenantIsActive` untuk penyewa nonaktif (2 test)
```php
    public function test_ensure_tenant_is_active_redirects_inactive_tenant_with_active_reservations()
    {
        $user = User::factory()->create(['role' => 'penyewa']);
        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Asli',
            'no_wali' => '081122334455',
            'deposit' => 200000,
            'status' => 'nonaktif',
            'tanggal_billing' => 1,
        ]);

        // Simulasikan reservasi yang masih pending
        Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1000000,
            'is_dp' => false,
            'status' => 'pending',
            'order_id' => 'RSV-DUMMY'
        ]);

        $response = $this->actingAs($user)->get('/test/tenant/check');
        $response->assertRedirect(route('penyewa.reservasi.dashboard'));
    }

    public function test_ensure_tenant_is_active_blocks_inactive_tenant_without_active_reservations()
    {
        $user = User::factory()->create(['role' => 'penyewa']);
        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Asli',
            'no_wali' => '081122334455',
            'deposit' => 200000,
            'status' => 'nonaktif',
            'tanggal_billing' => 1,
        ]);

        // Tidak ada reservasi, atau hanya ada reservasi 'dikonfirmasi' / 'batal'
        Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1000000,
            'is_dp' => false,
            'status' => 'batal',
            'order_id' => 'RSV-DUMMY-BATAL'
        ]);

        $response = $this->actingAs($user)->get('/test/tenant/check');
        $response->assertRedirect(route('penyewa.reservasi.dashboard'));
        $response->assertSessionHas('error', 'Akses ditolak. Halaman ini khusus untuk penyewa aktif.');
    }
```
- Arti: Membandingkan dua kondisi penyewa berstatus `'nonaktif'`. Kasus pertama punya reservasi `'pending'` sehingga diarahkan ke `penyewa.reservasi.dashboard` (tanpa mengecek pesan error). Kasus kedua hanya punya reservasi `'batal'` sehingga diarahkan ke `penyewa.reservasi.dashboard` disertai flash message error `'Akses ditolak. Halaman ini khusus untuk penyewa aktif.'`.
- Fungsi: `EnsureTenantIsActive` memeriksa apakah penyewa nonaktif masih memiliki reservasi aktif/pending; bila ada, ia dialihkan secara halus ke dashboard reservasi, dan bila tidak ada, dialihkan sambil membawa pesan error di session.
- Kegunaan: Memberi pengalaman ramah bagi calon penghuni yang masih menunggu konfirmasi atau pembayaran reservasi, sambil tetap menolak mantan penghuni yang mencoba masuk ke halaman penyewa aktif.
- Manfaat & Dampak: Di kasus pertama (baris 242), akan lebih tegas bila ditambahkan `$response->assertSessionMissing('error')` agar perbedaan perilaku antara dua cabang benar-benar terkunci. Pembuatan `Kamar` dan `Penyewa` di tiga method `EnsureTenantIsActive` ini juga berulang dan sebenarnya bisa diringkas ke helper private.

#### Baris 288-314: Audit `RoleMiddleware` (3 test)
```php
    /*
    |--------------------------------------------------------------------------
    | Tests for RoleMiddleware
    |--------------------------------------------------------------------------
    */

    public function test_role_middleware_redirects_guest_to_login()
    {
        $response = $this->get('/test/role/admin-only');
        $response->assertRedirect(route('login'));
    }

    public function test_role_middleware_allows_authorized_role()
    {
        $user = User::factory()->create(['role' => 'admin']);

        $response = $this->actingAs($user)->get('/test/role/admin-only');
        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_role_middleware_blocks_unauthorized_role()
    {
        $user = User::factory()->create(['role' => 'penyewa']);

        $response = $this->actingAs($user)->get('/test/role/admin-only');
        $response->assertStatus(403);
    }
```
- Arti: Menguji rute `/test/role/admin-only` yang dipasangi `RoleMiddleware:admin`. Tamu diarahkan ke `login`, admin lolos (200), dan penyewa ditolak dengan 403 Forbidden.
- Fungsi: `RoleMiddleware::handle()` mengecek `Auth::check()` terlebih dahulu, lalu membandingkan `$user->role` dengan argumen role yang dikirim lewat definisi route (`:admin`).
- Kegunaan: Mengamankan batasan otorisasi berbasis role antara panel admin dan portal penyewa.
- Manfaat & Dampak: Mencakup seluruh tiga skenario utama otorisasi (unauthenticated, authorized, unauthorized).

#### Baris 316-348: Audit `VerifyMidtransSignature` untuk key kosong dan field kurang (2 test)
```php
    /*
    |--------------------------------------------------------------------------
    | Tests for VerifyMidtransSignature Middleware
    |--------------------------------------------------------------------------
    */

    public function test_verify_midtrans_signature_returns_500_if_server_key_missing()
    {
        config(['midtrans.server_key' => '']);

        $response = $this->postJson('/test/midtrans/webhook', [
            'order_id' => '123',
            'status_code' => '200',
            'gross_amount' => '100000',
            'signature_key' => 'some_signature',
        ]);

        $response->assertStatus(500);
        $response->assertJson(['message' => 'Internal Server Error']);
    }

    public function test_verify_midtrans_signature_returns_400_if_payload_fields_missing()
    {
        config(['midtrans.server_key' => 'test_server_key']);

        $response = $this->postJson('/test/midtrans/webhook', [
            'order_id' => '123',
            // missing status_code, gross_amount, signature_key
        ]);

        $response->assertStatus(400);
        $response->assertJson(['message' => 'Bad Request']);
    }
```
- Arti: Test pertama mengosongkan `midtrans.server_key` dan mengharapkan HTTP 500 JSON `'Internal Server Error'`. Test kedua menyetel server key tetapi hanya mengirim `order_id` tanpa `status_code`, `gross_amount`, dan `signature_key`, sehingga mengharapkan HTTP 400 JSON `'Bad Request'`.
- Fungsi: `config([...])` mengubah nilai konfigurasi sementara. Middleware melakukan fail-closed ketika server key tidak terkonfigurasi agar tidak menghitung hash SHA-512 dengan kunci kosong.
- Kegunaan: Melindungi endpoint webhook pembayaran Midtrans dari kesalahan konfigurasi produksi dan payload tidak lengkap.
- Manfaat & Dampak: Fail-closed dengan 500 memaksa Midtrans melakukan retry webhook ketika server key sempat salah pasang, dan tidak membocorkan detail konfigurasi di pesan error.

#### Baris 350-413: Audit `VerifyMidtransSignature` untuk hash valid (2 format) dan invalid (3 test)
```php
    public function test_verify_midtrans_signature_allows_valid_signature_with_decimal_formatting()
    {
        $serverKey = 'test_server_key';
        config(['midtrans.server_key' => $serverKey]);

        $orderId = 'TRX-101';
        $statusCode = '200';
        $grossAmount = 150000;
        
        // Midtrans signature format: SHA512(order_id + status_code + gross_amount + server_key)
        // expectedSignature1 formats gross_amount to 2 decimals: 150000.00
        $payloadString = $orderId . $statusCode . '150000.00' . $serverKey;
        $signatureKey = hash('sha512', $payloadString);

        $response = $this->postJson('/test/midtrans/webhook', [
            'order_id' => $orderId,
            'status_code' => $statusCode,
            'gross_amount' => $grossAmount,
            'signature_key' => $signatureKey,
        ]);

        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_verify_midtrans_signature_allows_valid_signature_without_decimal_formatting()
    {
        $serverKey = 'test_server_key';
        config(['midtrans.server_key' => $serverKey]);

        $orderId = 'TRX-102';
        $statusCode = '200';
        $grossAmount = '150000';
        
        // expectedSignature2 uses gross_amount raw string: 150000
        $payloadString = $orderId . $statusCode . $grossAmount . $serverKey;
        $signatureKey = hash('sha512', $payloadString);

        $response = $this->postJson('/test/midtrans/webhook', [
            'order_id' => $orderId,
            'status_code' => $statusCode,
            'gross_amount' => $grossAmount,
            'signature_key' => $signatureKey,
        ]);

        $response->assertStatus(200)->assertSee('passed');
    }

    public function test_verify_midtrans_signature_blocks_invalid_signature()
    {
        config(['midtrans.server_key' => 'test_server_key']);

        $response = $this->postJson('/test/midtrans/webhook', [
            'order_id' => 'TRX-103',
            'status_code' => '200',
            'gross_amount' => '150000',
            'signature_key' => 'wrong_signature_key_hash',
        ]);

        $response->assertStatus(403);
        $response->assertJson(['message' => 'Unauthorized']);
    }
}

// Security Audit: Assert role-based access guard separation between Admin and Penyewa.
```
- Arti: Dua test pertama memverifikasi bahwa middleware menerima signature SHA-512 yang dihitung dari `order_id . status_code . gross_amount . server_key` baik ketika `gross_amount` diformat dua desimal (`'150000.00'`) maupun string mentah tanpa desimal (`'150000'`). Test terakhir mengirim signature palsu dan mengharapkan HTTP 403 `'Unauthorized'`. Baris 413 hanya komentar penutup audit keamanan (dengan akhiran baris CRLF).
- Fungsi: `hash('sha512', ...)` menghasilkan digest heksadesimal 128 karakter yang dicocokkan oleh middleware (memakai `hash_equals` untuk menghindari timing attack).
- Kegunaan: Midtrans kadang mengirim `gross_amount` sebagai `'150000.00'` (terformat dua desimal) atau angka bulat, jadi middleware mendukung kedua varian hash sambil tetap menolak webhook palsu dari pihak luar.
- Manfaat & Dampak: Menjaga pembayaran lunas tidak bisa dipalsukan oleh penyerang yang hanya menebak `order_id`. Pengujian kedua format `gross_amount` juga mencegah webhook asli Midtrans tertolak hanya gara-gara serialisasi JSON menghapus `.00`.

**Catatan Baris Kritis**
- Baris 24, 25, dan 30: Nama route tiruan menimpa route asli (`admin.force-change-password`, `profile.edit`, `profil.complete`). Test ini tidak memeriksa apakah middleware benar-benar terpasang pada rute produksi di `routes/web.php`.
- Baris 25 dan 76-96: Belum ada test untuk memastikan penyewa dengan `require_password_change => true` diizinkan mengakses rute `profile.edit` (pengecekan redirect loop hanya dilakukan untuk admin).
- Baris 242: Test `redirects_inactive_tenant_with_active_reservations` belum memanggil `assertSessionMissing('error')` untuk membedakan hasilnya secara tegas dari test berikutnya (`blocks_inactive_tenant_without_active_reservations`).
- Baris 350-410: Middleware menerima dua format `gross_amount` (`150000.00` dan `150000`); jika ada test tambahan untuk `gross_amount` bertipe string `'150000.00'` yang cocok langsung, cakupannya makin rapat.

---

## `tests/Feature/PdfMasterLayoutTest.php` (58 baris)

**Konteks File**
File ini menguji template Blade induk `resources/views/pdf/layouts/master.blade.php` yang dipakai bersama oleh seluruh dokumen PDF (laporan keuangan, pengeluaran, penyewa, dan nota pembayaran). Karena hanya merender template dengan helper `$this->view()` dan `$this->blade()`, kelas ini tidak menyentuh database maupun DOMPDF.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Namespace, impor, dan render layout dengan slot bawaan
```php
<?php

namespace Tests\Feature;


use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;

class PdfMasterLayoutTest extends TestCase
{
    #[Test]
    public function it_renders_pdf_master_layout_with_default_slots()
    {
        $view = $this->view('pdf.layouts.master', [
            'appName' => 'Asri Kost',
        ]);

        $view->assertSee('Dokumen Laporan Kost');
        $view->assertSee('Laporan ini dibuat otomatis oleh sistem manajemen Asri Kost.');
        $view->assertSee('Dicetak pada:');
    }
```
- Arti: Mendeklarasikan `PdfMasterLayoutTest` tanpa trait `RefreshDatabase`, menggunakan atribut PHP 8 `#[Test]`, lalu merender `pdf.layouts.master` hanya dengan variabel `appName`. Test mengecek judul bawaan, kalimat footer bawaan yang menyisipkan `Asri Kost`, dan label `'Dicetak pada:'`.
- Fungsi: `$this->view()` mengompilasi dan merender file Blade menjadi objek `TestView` tanpa melewati routing atau HTTP stack.
- Kegunaan: Memastikan semua `@yield(..., default)` dan `@section` fallback di layout PDF induk tetap berfungsi meskipun view anak tidak mendefinisikan judul atau footer khusus.
- Manfaat & Dampak: Eksekusinya sangat cepat karena bebas migrasi database. Jika seseorang menghapus nilai default pada `@yield('title', 'Dokumen Laporan Kost')` atau salah menulis variabel `$appName`, test ini langsung gagal.

#### Baris 23-37: Override slot `printed-at` secara deterministik
```php
    #[Test]
    public function it_supports_deterministic_printed_at_override_for_testing()
    {
        $blade = '
            @extends("pdf.layouts.master")
            @section("printed-at", "01 Jan 2026 10:00:00")
            @section("content")
                <h1>Content Test</h1>
            @endsection
        ';

        $rendered = $this->blade($blade, ['appName' => 'Asri Kost']);

        $rendered->assertSee('Dicetak pada: 01 Jan 2026 10:00:00 oleh Admin');
    }
```
- Arti: Merender string Blade inline yang mewarisi `pdf.layouts.master` sambil mengisi section `printed-at` dengan tanggal tetap `'01 Jan 2026 10:00:00'`, lalu mengecek output persis `'Dicetak pada: 01 Jan 2026 10:00:00 oleh Admin'`.
- Fungsi: `$this->blade()` mengompilasi template string sementara di memory/cache view dan mengembalikan `TestView`.
- Kegunaan: Memudahkan pengujian snapshot atau dokumen PDF lain yang butuh waktu cetak stabil tanpa bergantung pada `now()` atau `Carbon::setTestNow()`.
- Manfaat & Dampak: Mengonfirmasi bahwa layout induk juga mencetak akhiran `'oleh Admin'` secara default ketika tidak ada user login yang mengganti nama pencetak.

#### Baris 39-58: Menekan footer bawaan saat `custom-footer` diberikan
```php
    #[Test]
    public function it_suppresses_default_footer_when_custom_footer_is_provided()
    {
        $blade = '
            @extends("pdf.layouts.master")
            @section("content")
                <h1>Content Test</h1>
            @endsection
            @section("custom-footer")
                <div id="my-custom-footer">Custom Footer Content</div>
            @endsection
        ';

        $rendered = $this->blade($blade, ['appName' => 'Asri Kost']);

        $rendered->assertSee('Content Test');
        $rendered->assertSee('Custom Footer Content');
        $rendered->assertDontSee('Laporan ini dibuat otomatis oleh sistem');
    }
}
```
- Arti: Merender template turunan yang mendefinisikan section `custom-footer`. Hasilnya harus menampilkan `Content Test` dan `Custom Footer Content`, sekaligus tidak menampilkan kalimat footer bawaan.
- Fungsi: Memverifikasi percabangan `@hasSection('custom-footer') ... @else ... @endif` di dalam `pdf.layouts.master`.
- Kegunaan: Dokumen tertentu (seperti nota pembayaran atau kuitansi) butuh footer khusus berisi alamat, kontak WhatsApp, atau tanda tangan tanpa tertumpuk teks disclaimer laporan admin.
- Manfaat & Dampak: Mencegah bug footer ganda yang sering merusak batas halaman pada DOMPDF.

**Catatan Baris Kritis**
- Baris 1-58: Tidak ada jalur keamanan, otorisasi, atau mutasi database di file ini; seluruh pengujian hanya memverifikasi kompilasi HTML Blade layout PDF (belum menguji apakah DOMPDF berhasil mengonversi HTML tersebut menjadi binary PDF).

---

## `tests/Feature/PdfViewTest.php` (124 baris)

**Konteks File**
File ini bertindak sebagai smoke test rendering untuk empat view PDF utama: `pdf.laporan-keuangan`, `pdf.laporan-pengeluaran`, `pdf.laporan-penyewa`, dan `pdf.nota-pembayaran`. Data dummy disusun memakai objek `stdClass` (`(object)[...]`) dan `collect(...)` sehingga tidak memerlukan `RefreshDatabase` atau pembuatan model Eloquent.

### Bedah Per Baris / Blok Kode

#### Baris 1-44: Render view `pdf.laporan-keuangan`
```php
<?php

namespace Tests\Feature;


use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;

class PdfViewTest extends TestCase
{
    #[Test]
    public function it_renders_laporan_keuangan_pdf_view_without_errors()
    {
        $view = $this->view('pdf.laporan-keuangan', [
            'appName' => 'Asri Boarding House',
            'filterPeriode' => 'Juli 2026',
            'filterStatus' => 'Semua',
            'totalMasuk' => 15000000,
            'totalKeluar' => 5000000,
            'saldoBersih' => 10000000,
            'tagihan' => collect([
                (object)[
                    'order_id' => 'INV-001',
                    'periode_bulan' => 7,
                    'periode_tahun' => 2026,
                    'nominal_pokok' => 1500000,
                    'nominal_denda' => 0,
                    'nominal_total' => 1500000,
                    'metode_pembayaran' => 'transfer',
                    'status' => 'lunas',
                    'penyewa' => null
                ]
            ]),
            'pengeluaran' => collect([]),
            'totalPokokTabel' => 1500000,
            'totalDendaTabel' => 0,
            'totalTotalTabel' => 1500000,
            'totalPengeluaranTabel' => 0,
        ]);

        $view->assertSee('Laporan Keuangan & Penagihan', false);
        $view->assertSee('Rp 15.000.000');
        $view->assertSee('INV-001');
    }
```
- Arti: Merender `pdf.laporan-keuangan` dengan satu baris tagihan tiruan (sengaja menyetel `'penyewa' => null`) dan koleksi pengeluaran kosong, lalu mengecek judul, format mata uang `Rp 15.000.000`, dan nomor invoice `INV-001`.
- Fungsi: Argumen kedua `false` pada `$view->assertSee('Laporan Keuangan & Penagihan', false)` menonaktifkan HTML-escaping sebelum pencarian string, karena karakter `&` di template ditulis mentah (bukan `&amp;`).
- Kegunaan: Memastikan template laporan keuangan tidak melempar `ErrorException: Attempt to read property on null` ketika relasi `penyewa` pada sebuah tagihan bernilai `null`.
- Manfaat & Dampak: Karena memakai `stdClass`, test ini cepat tetapi tidak akan menangkap perubahan accessor atau method khusus model Eloquent. Selain itu, `$view->assertSee` hanya mengecek 3 teks; angka `totalKeluar` dan `saldoBersih` belum ikut ditegaskan.

#### Baris 46-68: Render view `pdf.laporan-pengeluaran`
```php
    #[Test]
    public function it_renders_laporan_pengeluaran_pdf_view_without_errors()
    {
        $view = $this->view('pdf.laporan-pengeluaran', [
            'appName' => 'Asri Boarding House',
            'filterKategori' => 'Semua',
            'filterTanggal' => 'Semua Waktu',
            'totalPengeluaran' => 250000,
            'pengeluaran' => collect([
                (object)[
                    'tanggal_pengeluaran' => now(),
                    'nama_pengeluaran' => 'Beli Sapu',
                    'kategori' => 'operasional',
                    'nominal' => 250000,
                    'keterangan' => 'Pembersihan area kost'
                ]
            ]),
        ]);

        $view->assertSee('Laporan Pengeluaran Operasional');
        $view->assertSee('Beli Sapu');
        $view->assertSee('Rp 250.000');
    }
```
- Arti: Merender `pdf.laporan-pengeluaran` dengan satu item `'Beli Sapu'` senilai 250.000 dan `tanggal_pengeluaran` berupa objek `Carbon` dari `now()`, lalu mengecek judul, nama pengeluaran, dan format `Rp 250.000`.
- Fungsi: Memverifikasi loop Blade `@foreach($pengeluaran as ...)` dan pemformatan angka serta tanggal (`format()`/`translatedFormat()`) berjalan tanpa exception.
- Kegunaan: Menjaga fitur ekspor PDF pengeluaran operasional admin bebas dari error variabel atau syntax Blade.
- Manfaat & Dampak: Memberikan objek `Carbon` di `tanggal_pengeluaran` sesuai dengan cast date pada model `Pengeluaran` asli.

#### Baris 70-94: Render view `pdf.laporan-penyewa`
```php
    #[Test]
    public function it_renders_laporan_penyewa_pdf_view_without_errors()
    {
        $view = $this->view('pdf.laporan-penyewa', [
            'appName' => 'Asri Boarding House',
            'totalDeposit' => 1000000,
            'dendaPersen' => 5,
            'penyewaList' => collect([
                (object)[
                    'user' => (object)['nama' => 'Budi Santoso', 'email' => 'budi@example.com', 'no_hp' => '08123456789'],
                    'kamar' => (object)['nomor_kamar' => '101', 'tipe' => 'Deluxe'],
                    'nik' => '3171000000000000',
                    'tipe_sewa' => 'bulanan',
                    'durasi_formatted' => '1 Bulan',
                    'tanggal_masuk' => now(),
                    'status' => 'aktif',
                    'deposit' => 1000000
                ]
            ])
        ]);

        $view->assertSee('Laporan Data Penyewa');
        $view->assertSee('Budi Santoso');
        $view->assertSee('Kamar 101');
    }
```
- Arti: Merender `pdf.laporan-penyewa` dengan satu entri penyewa tiruan yang memuat objek bersarang `user` dan `kamar`, serta properti `durasi_formatted` dan `dendaPersen`.
- Fungsi: Mengecek judul `'Laporan Data Penyewa'`, nama `'Budi Santoso'`, dan teks `'Kamar 101'` muncul di output HTML.
- Kegunaan: Menguji template daftar penyewa yang dicetak admin.
- Manfaat & Dampak: Mendokumentasikan kontrak properti yang diharapkan oleh view `pdf.laporan-penyewa` (termasuk bahwa view membutuhkan properti `durasi_formatted` yang pada model asli berupa accessor).

#### Baris 96-124: Edge case bulan tidak valid pada `pdf.nota-pembayaran`
```php
    #[Test]
    public function it_handles_invalid_month_period_gracefully_in_nota_pembayaran()
    {
        $view = $this->view('pdf.nota-pembayaran', [
            'appName' => 'Asri Boarding House',
            'contactAddress' => 'Jl. Merdeka No. 10',
            'contactWhatsapp' => '08123456789',
            'penyewa' => null,
            'pembayaran' => (object)[
                'transaction_id' => 'TRX-999',
                'tanggal_bayar' => null,
                'payment_type' => 'cash',
                'bank' => null,
                'va_number' => null
            ],
            'tagihan' => (object)[
                'periode_bulan' => 99, // Edge case bulan invalid
                'periode_tahun' => 2026,
                'nominal_pokok' => 1000000,
                'nominal_denda' => 50000,
                'nominal_total' => 1050000,
            ],
            'nominalDeposit' => 0
        ]);

        $view->assertSee('TRX-999');
        $view->assertSee('LUNAS');
    }
}
```
- Arti: Merender `pdf.nota-pembayaran` dengan `periode_bulan => 99`, `penyewa => null`, dan `tanggal_bayar => null`. Template tidak boleh crash dan tetap menampilkan `'TRX-999'` dan `'LUNAS'`.
- Fungsi: Menguji apakah pemetaan angka bulan ke nama bulan (misalnya array `$bulan[$tagihan->periode_bulan] ?? ...` atau `Carbon::createFromDate`) di dalam view memakai fallback aman alih-alih melempar `Undefined array key 99` atau error parsing tanggal.
- Kegunaan: Menjaga pencetakan nota pembayaran tetap jalan meski ada data historis yang tidak lengkap atau rusak pada kolom bulan, tanggal bayar, maupun relasi penyewa.
- Manfaat & Dampak: Mencegah regresi error 500 saat admin atau penyewa mengunduh kuitansi transaksi lama.

**Catatan Baris Kritis**
- Baris 21-33, 54-62, 77-88, dan 104-117: Data dummy berupa `stdClass` menjaga kecepatan test, tetapi tidak menjamin controller benar-benar mengirim nama variabel dan tipe yang sama, dan tidak mendeteksi jika accessor pada model Eloquent (seperti `durasi_formatted`) diubah namanya.
- Baris 121-122: Test memeriksa `'TRX-999'` dan `'LUNAS'`, namun belum memverifikasi teks fallback spesifik apa yang tampil untuk `periode_bulan => 99`.

---

## `tests/Feature/PenyewaDashboardAuditTest.php` (240 baris)

**Konteks File**
File ini mengaudit dua halaman dashboard di area penyewa: `penyewa.dashboard` (untuk penghuni aktif) dan `penyewa.reservasi.dashboard` (empty state bagi pengguna baru yang belum punya booking). Test ini juga memverifikasi kontrol akses untuk penyewa nonaktif, tamu, dan admin, serta membuktikan bahwa variabel grafik tagihan tidak menghitung ganda status `gagal`.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Namespace, impor, dan properti fixture
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Tests\TestCase;

class PenyewaDashboardAuditTest extends TestCase
{
    use RefreshDatabase;

    private User $activeTenantUser;
    private User $inactiveTenantUser;
    private User $adminUser;
    private Kamar $kamar;
```
- Arti: Mengimpor model `User`, `Kamar`, `Penyewa`, `Tagihan`, `RefreshDatabase`, dan `Carbon`. Menyiapkan tiga akun berbeda (penyewa aktif, penyewa nonaktif, admin) dan satu kamar.
- Fungsi: Menyiapkan basis uji terisolasi per method. Baris 10 (`use Illuminate\Support\Carbon;`) tidak dipakai di file ini karena tanggal menggunakan `date('Y-m-d')` dan string literal.
- Kegunaan: Menguji perbedaan hak akses dan kalkulasi statistik dashboard penyewa.
- Manfaat & Dampak: Memisahkan akun aktif dan nonaktif di properti membuat masing-masing method test tetap singkat dan gampang dibaca.

#### Baris 22-91: Persiapan kamar, penyewa aktif, penyewa nonaktif, dan admin di `setUp`
```php
    protected function setUp(): void
    {
        parent::setUp();

        // Setup Room
        $this->kamar = Kamar::create([
            'nomor_kamar' => '201',
            'lantai' => 2,
            'tipe' => 'vip',
            'luas_m2' => 24.0,
            'harga_bulan' => 1400000,
            'status' => 'terisi'
        ]);

        // Active Tenant User
        $this->activeTenantUser = User::create([
            'nama' => 'Rafif Active Tenant',
            'email' => 'active.tenant@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        Penyewa::create([
            'user_id' => $this->activeTenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'aktif',
            'no_wali' => '082219575575',
            'nama_wali' => 'Wali Active',
            'tipe_sewa' => 'bulanan',
            'durasi' => 12,
            'deposit' => 1400000,
        ]);

        // Inactive Tenant User
        $this->inactiveTenantUser = User::create([
            'nama' => 'Rafif Inactive Tenant',
            'email' => 'inactive.tenant@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        Penyewa::create([
            'user_id' => $this->inactiveTenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123457',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'nonaktif',
            'no_wali' => '082219575576',
            'nama_wali' => 'Wali Inactive',
            'tipe_sewa' => 'bulanan',
            'durasi' => 12,
            'deposit' => 1400000,
        ]);

        // Admin User
        $this->adminUser = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567893',
            'role' => 'admin',
            'is_active' => 1,
        ]);
    }
```
- Arti: Membuat kamar VIP 201 (lantai 2, Rp 1.400.000, status `terisi`), user penyewa aktif dengan record `Penyewa` berstatus `'aktif'`, user penyewa nonaktif dengan record `Penyewa` berstatus `'nonaktif'` (di kamar yang sama), dan user admin.
- Fungsi: Mengisi tabel `kamar`, `users`, dan `penyewa` sebelum setiap test dijalankan.
- Kegunaan: Memberi skenario realistis di mana mantan penghuni dan penghuni baru pernah berbagi `kamar_id` yang sama, dan memastikan middleware serta controller membedakan keduanya lewat kolom `status`.
- Manfaat & Dampak: Semua pengguna memiliki `is_active => 1`, sehingga yang diuji murni status kepenghunian (`penyewa.status`) dan `role`.

#### Baris 93-139: Akses dashboard untuk penyewa aktif, nonaktif, tamu, dan admin (4 test)
```php
    /**
     * Test active tenant can access dashboard and see relevant details.
     */
    public function test_active_tenant_can_access_dashboard_and_see_details(): void
    {
        $response = $this->actingAs($this->activeTenantUser)
            ->get(route('penyewa.dashboard'));

        $response->assertStatus(200);
        $response->assertSee('Dashboard Penyewa');
        $response->assertSee('Kamar 201');
        $response->assertSee('Lantai 2');
        $response->assertSee('vip');
        $response->assertSee('Rp 1.400.000');
    }

    /**
     * Test inactive tenant is redirected away from dashboard.
     */
    public function test_inactive_tenant_is_redirected_from_dashboard(): void
    {
        $response = $this->actingAs($this->inactiveTenantUser)
            ->get(route('penyewa.dashboard'));

        $response->assertRedirect(route('penyewa.reservasi.dashboard'));
        $response->assertSessionHas('error', 'Akses ditolak. Halaman ini khusus untuk penyewa aktif.');
    }

    /**
     * Test guest is redirected to login.
     */
    public function test_guest_is_redirected_to_login(): void
    {
        $response = $this->get(route('penyewa.dashboard'));
        $response->assertRedirect(route('penyewa.login'));
    }

    /**
     * Test admin cannot access tenant dashboard.
     */
    public function test_admin_cannot_access_tenant_dashboard(): void
    {
        $response = $this->actingAs($this->adminUser)
            ->get(route('penyewa.dashboard'));

        $response->assertStatus(403);
    }
```
- Arti: Empat test akses pada `penyewa.dashboard`. Penyewa aktif mendapat 200 dan melihat detail kamarnya (`Kamar 201`, `Lantai 2`, `vip`, `Rp 1.400.000`). Penyewa nonaktif diarahkan ke `penyewa.reservasi.dashboard` dengan pesan error. Tamu diarahkan ke `penyewa.login` (bukan `login` umum atau `admin.login`). Admin ditolak dengan 403.
- Fungsi: Menguji seluruh rantai middleware produksi (`auth`, `RoleMiddleware:penyewa`, `EnsureTenantIsActive`) ditambah rendering controller dashboard.
- Kegunaan: Memastikan hanya penghuni aktif yang bisa melihat ringkasan kamar dan tagihannya, sekaligus memastikan tamu diarahkan ke pintu login penyewa yang benar.
- Manfaat & Dampak: Berbeda dari `MiddlewareAuditTest` yang memakai rute tiruan, empat test ini menguji rute aplikasi asli `penyewa.dashboard`, sehingga membuktikan middleware benar-benar terpasang.

#### Baris 141-212: Pengujian pengelompokan variabel grafik tanpa penghitungan ganda
```php
    /**
     * Test dashboard renders correct chart variables without double counting gagal.
     */
    public function test_dashboard_renders_correct_chart_variables_without_double_counting(): void
    {
        $penyewa = $this->activeTenantUser->penyewa;

        // Bill 1: Lunas
        Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-AUDIT-LUNAS',
            'periode_bulan' => 1,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-01-01',
            'tanggal_jatuh_tempo' => '2026-01-10',
            'nominal_pokok' => 1400000,
            'nominal_total' => 1400000,
            'status' => 'lunas'
        ]);

        // Bill 2: Pending
        Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-AUDIT-PENDING',
            'periode_bulan' => 2,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-02-01',
            'tanggal_jatuh_tempo' => '2026-02-10',
            'nominal_pokok' => 1400000,
            'nominal_total' => 1400000,
            'status' => 'pending'
        ]);

        // Bill 3: Gagal (unpaid, should be under Belum Lunas, but NOT under Lainnya)
        Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-AUDIT-GAGAL',
            'periode_bulan' => 3,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-03-01',
            'tanggal_jatuh_tempo' => '2026-03-10',
            'nominal_pokok' => 1400000,
            'nominal_total' => 1400000,
            'status' => 'gagal'
        ]);

        // Bill 4: Kadaluarsa (should be under Lainnya, but NOT under Belum Lunas)
        Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-AUDIT-EXPIRED',
            'periode_bulan' => 4,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-04-01',
            'tanggal_jatuh_tempo' => '2026-04-10',
            'nominal_pokok' => 1400000,
            'nominal_total' => 1400000,
            'status' => 'kadaluarsa'
        ]);

        $response = $this->actingAs($this->activeTenantUser)
            ->get(route('penyewa.dashboard'));

        $response->assertStatus(200);

        // Verify variables passed to the view (disjoint groups)
        $response->assertViewHas('lunasCount', 1);
        $response->assertViewHas('tagihanBelumLunas', 1); // pending only (gagal excluded)
        
        $response->assertViewHas('tersedia', 1); // Lunas
        $response->assertViewHas('terisi', 1); // Belum Lunas (pending only)
        $response->assertViewHas('maintenance', 2); // Lainnya (kadaluarsa + gagal)
    }
```
- Arti: Membuat empat tagihan milik penyewa aktif dengan masing-masing satu status: `lunas`, `pending`, `gagal`, dan `kadaluarsa`. Test memeriksa lima variabel yang dikirim controller ke view: `lunasCount = 1`, `tagihanBelumLunas = 1` (hanya `pending`), `tersedia = 1` (Lunas), `terisi = 1` (Belum Lunas), dan `maintenance = 2` (`kadaluarsa` + `gagal`).
- Fungsi: `assertViewHas()` membaca data yang dikirim ke template Blade sebelum dirender, sehingga angka bisa diverifikasi langsung tanpa mem-parsing script Chart.js dari HTML.
- Kegunaan: Memastikan ketiga kelompok grafik saling lepas (disjoint): `1 + 1 + 2 = 4`, sehingga tidak ada tagihan `gagal` yang terhitung dua kali di `terisi` dan `maintenance`.
- Manfaat & Dampak: Perhatikan dua hal janggal yang tampak jelas di kode ini. Pertama, nama variabel grafik di view masih memakai istilah kamar (`tersedia`, `terisi`, `maintenance`) meski di dashboard penyewa artinya adalah Lunas, Belum Lunas, dan Lainnya (kemungkinan memakai ulang komponen chart admin). Kedua, komentar di baris 174 (`should be under Belum Lunas, but NOT under Lainnya`) bertentangan langsung dengan assertion dan komentar di baris 207-211 (`pending only (gagal excluded)` dan `Lainnya (kadaluarsa + gagal)`). Yang benar mengikuti assertion adalah kode di baris 207-211; komentar baris 174 usang dan sebaiknya diperbaiki agar tidak menyesatkan.

#### Baris 214-240: Empty state dashboard reservasi bagi penyewa baru tanpa booking
```php
    /**
     * Test tenant without reservations can access pending dashboard and see empty state.
     */
    public function test_tenant_without_reservasi_can_access_pending_dashboard_and_see_empty_state(): void
    {
        // Create user without reservations
        $newTenantUser = User::create([
            'nama' => 'Penyewa Baru Tanpa Booking',
            'email' => 'baru.tenant@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567894',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $response = $this->actingAs($newTenantUser)
            ->get(route('penyewa.reservasi.dashboard'));

        $response->assertStatus(200);
        $response->assertSee('Pemesanan Kamar Belum Ditemukan');
        $response->assertSee('Cari');
        $response->assertSee('1. Registrasi Akun');
        $response->assertSee('2. Pilih');
        $response->assertSee('Booking Kamar');
        $response->assertSee('Kembali ke Beranda');
    }
}
```
- Arti: Membuat user penyewa baru yang belum punya record `Penyewa` maupun `Reservasi`, lalu membuka `penyewa.reservasi.dashboard`. Halaman harus tampil 200 dengan teks panduan empty state dan tombol kembali ke beranda.
- Fungsi: Memastikan controller tidak memanggil properti pada `$reservasi` yang `null` saat pengguna baru pertama kali mendaftar dan membuka dashboard.
- Kegunaan: Menjaga pengalaman onboarding calon penghuni baru agar melihat panduan langkah selanjutnya, bukan halaman error atau tabel kosong tanpa arahan.
- Manfaat & Dampak: Perhatikan `assertSee('2. Pilih')` dan `assertSee('Booking Kamar')` dipecah menjadi dua assertion (menghindari masalah HTML-escaping tanda `&` seperti `'2. Pilih & Booking Kamar'`).

**Catatan Baris Kritis**
- Baris 10: Impor `Illuminate\Support\Carbon` tidak digunakan.
- Baris 174 vs 207-211: Komentar baris 174 menyebut tagihan `gagal` harus masuk `Belum Lunas`, padahal assertion baris 207 dan 211 memasukkannya ke `maintenance` (`Lainnya`). Komentar usang ini rawan membingungkan saat ada bug laporan tagihan.
- Baris 209-211: Variabel view bernama `tersedia`, `terisi`, dan `maintenance` tidak mencerminkan domain tagihan penyewa; jika nanti dirapikan di controller, ketiga baris ini harus ikut diperbarui.

---

## `tests/Feature/PenyewaNotifikasiViewTest.php` (127 baris)

**Konteks File**
File ini menguji halaman riwayat notifikasi penyewa (`penyewa.notifikasi.index`) sekaligus accessor serta method `toModalPayload()` pada model `LogNotifikasi`. Pengujian mencakup tampilan log berisi data, kondisi kosong (empty state), dan isolasi data agar penyewa A tidak bisa melihat log notifikasi milik penyewa B.

### Bedah Per Baris / Blok Kode

#### Baris 1-51: Namespace, impor, dan helper `createPenyewaUser`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\LogNotifikasi;
use App\Models\Penyewa;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PenyewaNotifikasiViewTest extends TestCase
{
    use RefreshDatabase;

    private function createPenyewaUser(string $name, string $email, string $phone, string $roomNumber): array
    {
        $user = User::create([
            'nama' => $name,
            'email' => $email,
            'password' => bcrypt('password'),
            'no_hp' => $phone,
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => $roomNumber,
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'terisi',
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '123456789' . rand(1000, 9999),
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali ' . $name,
            'no_wali' => '08123456' . rand(100, 999),
            'deposit' => 200000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        return [$user, $penyewa];
    }
```
- Arti: Membuat helper private `createPenyewaUser()` yang membangun trio `User`, `Kamar`, dan `Penyewa` aktif sekaligus, lalu mengembalikan tuple `[$user, $penyewa]` agar mudah di-destructuring oleh method test.
- Fungsi: Karena tidak memakai `setUp()`, hanya method test yang benar-benar butuh data DB yang memanggil helper ini (test accessor `LogNotifikasi` di baris 75 tidak memanggilnya).
- Kegunaan: Mempercepat penulisan skenario yang membutuhkan satu atau dua penyewa berbeda (seperti test isolasi data `userA` dan `userB`).
- Manfaat & Dampak: Lebih hemat query daripada `setUp()` untuk method yang tidak butuh user. Dua catatan kecil pada baris 39: `'123456789' . rand(1000, 9999)` menghasilkan 13 digit (bukan 16 digit seperti NIK valid) dan pemakaian `rand()` punya peluang kecil bertabrakan saat `createPenyewaUser()` dipanggil dua kali dalam satu test.

#### Baris 53-73: Tampilan riwayat notifikasi penyewa
```php
    public function test_penyewa_can_view_notification_history_index_page(): void
    {
        [$user, $penyewa] = $this->createPenyewaUser('Penyewa Notif A', 'notif.a@example.com', '628123456701', 'N101');

        LogNotifikasi::create([
            'penyewa_id' => $penyewa->id,
            'channel' => 'whatsapp',
            'event' => 'tagihan_dibuat',
            'status' => 'sukses',
            'pesan' => 'Tagihan sewa bulan ini telah terbit.',
            'created_at' => now(),
        ]);

        $response = $this->actingAs($user)->get(route('penyewa.notifikasi.index'));

        $response->assertOk();
        $response->assertSee('Riwayat Notifikasi Saya');
        $response->assertSee('tagihan dibuat');
        $response->assertSee('WhatsApp');
        $response->assertSee('Tagihan sewa bulan ini telah terbit.');
    }
```
- Arti: Membuat satu `LogNotifikasi` ber-channel `'whatsapp'` dengan event `'tagihan_dibuat'`, lalu membuka `penyewa.notifikasi.index`. Halaman harus tampil 200 dengan judul, label event yang garis bawahnya sudah diganti spasi (`'tagihan dibuat'`), label channel `'WhatsApp'`, dan isi pesannya.
- Fungsi: `[$user, $penyewa] = ...` melakukan array destructuring PHP. `assertOk()` sama dengan `assertStatus(200)`.
- Kegunaan: Memastikan penyewa bisa membaca log pesan WhatsApp atau email yang pernah dikirim sistem kepada dirinya, dengan format event yang rapi.
- Manfaat & Dampak: Sekaligus menguji integrasi accessor `formatted_event` dan label channel di dalam Blade view.

#### Baris 75-95: Pengujian accessor dan `toModalPayload` pada model `LogNotifikasi`
```php
    public function test_log_notifikasi_model_accessors_and_modal_payload(): void
    {
        $log = new LogNotifikasi([
            'channel' => 'email',
            'event' => 'reservasi_dikonfirmasi',
            'status' => 'sukses',
            'pesan' => 'Reservasi "Kamar A1" berhasil!',
            'created_at' => now(),
        ]);

        $this->assertEquals('reservasi dikonfirmasi', $log->formatted_event);
        $this->assertEquals('Reservasi "Kamar A1" berhasil!', $log->pesan_display);
        $this->assertNotEmpty($log->formatted_created_at);

        $payload = $log->toModalPayload();
        $this->assertIsArray($payload);
        $this->assertEquals('email', $payload['channel']);
        $this->assertEquals('reservasi dikonfirmasi', $payload['event']);
        $this->assertEquals('sukses', $payload['status']);
        $this->assertEquals('Reservasi "Kamar A1" berhasil!', $payload['pesan']);
    }
```
- Arti: Menginstansiasi `LogNotifikasi` langsung di memori (tanpa `create()`), memakai string pesan yang mengandung tanda kutip ganda (`"Kamar A1"`), lalu mengecek tiga accessor (`formatted_event`, `pesan_display`, `formatted_created_at`) dan array hasil `toModalPayload()`.
- Fungsi: Karena memakai `new LogNotifikasi([...])`, tidak ada query database yang dijalankan; ini berperilaku seperti unit test model di dalam folder `Feature`.
- Kegunaan: Modal detail notifikasi di UI menerima payload JSON dari `toModalPayload()`; tanda kutip ganda diuji agar tidak ikut ter-escape ganda menjadi `&quot;` sebelum masuk ke `Js::from()` atau `@json()`.
- Manfaat & Dampak: Menjaga kontrak struktur kunci array (`channel`, `event`, `status`, `pesan`) yang dibaca Alpine.js atau JavaScript modal di halaman riwayat notifikasi.

#### Baris 97-127: Empty state dan isolasi notifikasi antar penyewa (2 test)
```php
    public function test_empty_notification_logs_renders_empty_state_message(): void
    {
        [$user, $penyewa] = $this->createPenyewaUser('Penyewa Empty', 'empty@example.com', '628123456702', 'N102');

        $response = $this->actingAs($user)->get(route('penyewa.notifikasi.index'));

        $response->assertOk();
        $response->assertSee('Belum ada riwayat notifikasi yang dikirimkan untuk Anda.');
    }

    public function test_penyewa_cannot_see_other_tenants_notifications(): void
    {
        [$userA, $penyewaA] = $this->createPenyewaUser('Penyewa A', 'user.a@example.com', '628123456703', 'N103');
        [$userB, $penyewaB] = $this->createPenyewaUser('Penyewa B', 'user.b@example.com', '628123456704', 'N104');

        LogNotifikasi::create([
            'penyewa_id' => $penyewaB->id,
            'channel' => 'email',
            'event' => 'rahasia_penyewa_b',
            'status' => 'sukses',
            'pesan' => 'Pesan rahasia untuk Penyewa B',
            'created_at' => now(),
        ]);

        $response = $this->actingAs($userA)->get(route('penyewa.notifikasi.index'));

        $response->assertOk();
        $response->assertDontSee('rahasia penyewa b');
        $response->assertDontSee('Pesan rahasia untuk Penyewa B');
    }
}
```
- Arti: Test pertama membuka halaman notifikasi untuk penyewa yang belum punya log dan memastikan pesan empty state tampil. Test kedua membuat log milik `penyewaB`, lalu login sebagai `userA` dan memastikan baik nama event maupun isi pesan `penyewaB` tidak muncul di halaman `userA`.
- Fungsi: Memverifikasi cabang `@forelse ... @empty` di Blade serta filter query `where('penyewa_id', $penyewa->id)` di controller.
- Kegunaan: Log notifikasi sering memuat informasi sensitif seperti tagihan, kode transaksi, atau bahkan password awal, jadi kebocoran lintas akun harus dicegah.
- Manfaat & Dampak: Jika developer lupa menyertakan `where('penyewa_id', ...)` saat mengubah query menjadi paginasi atau filter baru, test isolasi langsung menangkapnya.

**Catatan Baris Kritis**
- Baris 39 dan 42: `rand(1000, 9999)` dipakai untuk membuat `nik` (yang panjangnya jadi 13 digit, bukan 16 digit) dan `no_wali`. Jika constraint unique di `nik` aktif dan `rand()` kebetulan menghasilkan angka sama pada test `userA`/`userB`, test bisa flaky dengan peluang 1 banding 9.000.

---

## `tests/Feature/PenyewaPeraturanTest.php` (236 baris)

**Konteks File**
File ini menguji fitur peraturan dan tata tertib kost dari dua sisi sekaligus: halaman baca milik penyewa (`penyewa.peraturan`) yang sengaja terbuka bagi penyewa aktif maupun nonaktif, serta operasi CRUD penuh milik admin (`admin.peraturan.index`, `store`, `update`, `destroy`) beserta penolakan 403 ketika penyewa mencoba mengelola peraturan.

### Bedah Per Baris / Blok Kode

#### Baris 1-87: Namespace, impor, fixture user, dan seeding `PeraturanSeeder`
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PenyewaPeraturanTest extends TestCase
{
    use RefreshDatabase;

    private User $activeTenantUser;
    private User $inactiveTenantUser;
    private User $adminUser;
    private Kamar $kamar;

    protected function setUp(): void
    {
        parent::setUp();

        $this->kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'terisi'
        ]);

        $this->activeTenantUser = User::create([
            'nama' => 'Penyewa Aktif',
            'email' => 'aktif@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        Penyewa::create([
            'user_id' => $this->activeTenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'aktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Aktif',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        $this->inactiveTenantUser = User::create([
            'nama' => 'Penyewa Tidak Aktif',
            'email' => 'tidakaktif@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        // Inactive tenant does not have a status 'aktif' Penyewa record.
        Penyewa::create([
            'user_id' => $this->inactiveTenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123457',
            'tanggal_masuk' => date('Y-m-d'),
            'status' => 'nonaktif',
            'no_wali' => '081234567890',
            'nama_wali' => 'Wali Tidak Aktif',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        $this->adminUser = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.rules@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567893',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        // Seed initial rules
        $this->seed(\Database\Seeders\PeraturanSeeder::class);
    }
```
- Arti: Membuat kamar 101, penyewa aktif, penyewa nonaktif, dan admin, lalu memanggil `$this->seed(\Database\Seeders\PeraturanSeeder::class)` untuk mengisi data awal peraturan kost.
- Fungsi: `seed()` menjalankan kelas seeder spesifik sebelum tiap method test di dalam transaksi `RefreshDatabase`.
- Kegunaan: Memastikan halaman peraturan penyewa memiliki isi standar (seperti `'1. Kebersihan'` dan `'Kerapian'`) dan sekaligus memverifikasi `PeraturanSeeder` sendiri tidak rusak.
- Manfaat & Dampak: Karena test baris 98 memeriksa string persis dari `PeraturanSeeder`, jika admin atau developer mengubah urutan atau judul item pertama di seeder, test ini akan ikut terdampak.

#### Baris 89-127: Kontrol akses halaman peraturan penyewa (4 test)
```php
    public function test_active_tenant_can_access_peraturan_page(): void
    {
        $response = $this->actingAs($this->activeTenantUser)
            ->get(route('penyewa.peraturan'));

        $response->assertStatus(200);
        $response->assertSee('Peraturan');
        $response->assertSee('Tata Tertib');
        $response->assertSee('Kost Putri Asri Boarding House');
        $response->assertSee('1. Kebersihan');
        $response->assertSee('Kerapian');
        $response->assertSee('Manajemen Asri Boarding House');
    }

    public function test_inactive_tenant_can_access_peraturan_page(): void
    {
        $response = $this->actingAs($this->inactiveTenantUser)
            ->get(route('penyewa.peraturan'));

        $response->assertStatus(200);
        $response->assertSee('Peraturan');
        $response->assertSee('Tata Tertib');
        $response->assertSee('Kost Putri Asri Boarding House');
    }

    public function test_guest_is_redirected_to_login(): void
    {
        $response = $this->get(route('penyewa.peraturan'));

        $response->assertRedirect(route('penyewa.login'));
    }

    public function test_admin_cannot_access_peraturan_page(): void
    {
        $response = $this->actingAs($this->adminUser)
            ->get(route('penyewa.peraturan'));

        $response->assertStatus(403);
    }
```
- Arti: Menguji empat jenis pengunjung pada route `penyewa.peraturan`. Penyewa aktif mendapat 200 dan melihat isi tata tertib hasil seeder. Penyewa nonaktif juga mendapat 200 (tidak dialihkan). Tamu diarahkan ke `penyewa.login`. Admin ditolak dengan 403.
- Fungsi: Membuktikan route `penyewa.peraturan` berada di bawah `auth` dan `role:penyewa`, tetapi sengaja berada di luar middleware `EnsureTenantIsActive`.
- Kegunaan: Calon penghuni atau penyewa yang masih menunggu aktivasi (maupun mantan penghuni) tetap harus bisa membaca peraturan kost.
- Manfaat & Dampak: Kalau seseorang tidak sengaja memindahkan route `penyewa.peraturan` ke dalam grup `EnsureTenantIsActive`, `test_inactive_tenant_can_access_peraturan_page` langsung gagal.

#### Baris 129-210: CRUD peraturan oleh admin (4 test)
```php
    public function test_admin_can_view_rules_list(): void
    {
        $response = $this->actingAs($this->adminUser)
            ->get(route('admin.peraturan.index'));

        $response->assertStatus(200);
        $response->assertSee('Daftar Peraturan');
        $response->assertSee('Tambah Peraturan');
    }

    public function test_admin_can_create_new_rule(): void
    {
        $ruleData = [
            'judul' => 'Aturan Ketenangan',
            'deskripsi' => 'Dilarang membuat kegaduhan setelah pukul 22:00 WIB.',
            'ikon' => 'moon',
            'urutan' => 10,
        ];

        $response = $this->actingAs($this->adminUser)
            ->post(route('admin.peraturan.store'), $ruleData);

        $response->assertRedirect(route('admin.peraturan.index'));
        $response->assertSessionHas('success', 'Peraturan baru berhasil ditambahkan!');

        $this->assertDatabaseHas('peraturan', [
            'judul' => 'Aturan Ketenangan',
            'ikon' => 'moon',
            'urutan' => 10,
        ]);
    }

    public function test_admin_can_update_existing_rule(): void
    {
        // First create a rule
        $rule = \App\Models\Peraturan::create([
            'judul' => 'Aturan Lama',
            'deskripsi' => 'Deskripsi lama.',
            'ikon' => 'bolt',
            'urutan' => 5,
        ]);

        $updatedData = [
            'judul' => 'Aturan Diperbarui',
            'deskripsi' => 'Deskripsi diperbarui.',
            'ikon' => 'sparkles',
            'urutan' => 6,
        ];

        $response = $this->actingAs($this->adminUser)
            ->put(route('admin.peraturan.update', $rule->id), $updatedData);

        $response->assertRedirect(route('admin.peraturan.index'));
        $response->assertSessionHas('success', 'Peraturan berhasil diperbarui!');

        $this->assertDatabaseHas('peraturan', [
            'id' => $rule->id,
            'judul' => 'Aturan Diperbarui',
            'ikon' => 'sparkles',
            'urutan' => 6,
        ]);
    }

    public function test_admin_can_delete_existing_rule(): void
    {
        $rule = \App\Models\Peraturan::create([
            'judul' => 'Aturan Sementara',
            'deskripsi' => 'Akan dihapus.',
            'ikon' => 'no-symbol',
            'urutan' => 8,
        ]);

        $response = $this->actingAs($this->adminUser)
            ->delete(route('admin.peraturan.destroy', $rule->id));

        $response->assertRedirect(route('admin.peraturan.index'));
        $response->assertSessionHas('success', 'Peraturan berhasil dihapus!');

        $this->assertDatabaseMissing('peraturan', [
            'id' => $rule->id,
        ]);
    }
```
- Arti: Empat test standar CRUD untuk admin pada modul `admin.peraturan`: melihat daftar (`index`), menambah aturan baru (`store`), memperbarui aturan (`update`), dan menghapus aturan (`destroy`). Setiap aksi mutasi mengecek redirect ke `admin.peraturan.index`, flash message `success`, dan perubahan baris di tabel `peraturan`.
- Fungsi: Memakai HTTP verb RESTful (`GET`, `POST`, `PUT`, `DELETE`). Perhatikan pada `destroy`, test memakai `assertDatabaseMissing` (bukan `assertSoftDeleted`), yang menandakan tabel `peraturan` dihapus permanen (hard delete).
- Kegunaan: Memastikan admin bisa mengubah isi tata tertib kost secara dinamis tanpa menyentuh file kode.
- Manfaat & Dampak: Pengujian update dan delete membuat record sendiri (`Aturan Lama` dan `Aturan Sementara`) sehingga tidak bergantung pada ID dari `PeraturanSeeder`. Catatan kecil: belum ada test validasi negatif (misalnya `judul` kosong atau `ikon` di luar daftar) dan belum mengimpor `App\Models\Peraturan` di bagian `use` atas (dipakai dengan FQCN `\App\Models\Peraturan`).

#### Baris 212-236: Penolakan penyewa saat mengakses endpoint manajemen peraturan
```php
    public function test_tenant_cannot_manage_rules(): void
    {
        // Try index
        $this->actingAs($this->activeTenantUser)
            ->get(route('admin.peraturan.index'))
            ->assertStatus(403);

        // Try store
        $this->actingAs($this->activeTenantUser)
            ->post(route('admin.peraturan.store'), [])
            ->assertStatus(403);

        // Try delete
        $rule = \App\Models\Peraturan::create([
            'judul' => 'Aturan Sementara',
            'deskripsi' => 'Akan dihapus.',
            'ikon' => 'no-symbol',
            'urutan' => 8,
        ]);

        $this->actingAs($this->activeTenantUser)
            ->delete(route('admin.peraturan.destroy', $rule->id))
            ->assertStatus(403);
    }
}
```
- Arti: Login sebagai penyewa aktif lalu mencoba mengakses `admin.peraturan.index`, `admin.peraturan.store`, dan `admin.peraturan.destroy`. Ketiganya harus ditolak dengan HTTP 403.
- Fungsi: Middleware `role:admin` pada grup route admin memblokir request sebelum masuk ke controller atau validasi Form Request (sehingga payload kosong `[]` di `store` tetap menghasilkan 403, bukan 302 error validasi).
- Kegunaan: Mencegah eskalasi hak akses agar penyewa tidak bisa menambah, mengubah, atau menghapus tata tertib kost.
- Manfaat & Dampak: Rute `admin.peraturan.update` (PUT) dan `create`/`edit` belum ikut diuji di sini, meski secara konfigurasi biasanya berada di grup `Route::resource` yang sama.

**Catatan Baris Kritis**
- Baris 86 dan 98-99: Ketergantungan pada string `'1. Kebersihan'` dan `'Kerapian'` hasil `PeraturanSeeder` membuat test sensitif jika copywriting seeder diubah.
- Baris 212-235: Rute `admin.peraturan.update` belum termasuk dalam pengecekan 403 untuk penyewa.

---

## `tests/Feature/PenyewaRegistrationValidationTest.php` (81 baris)

**Konteks File**
File ringkas ini menguji endpoint `admin.penyewa.store` (pendaftaran penyewa baru oleh admin) untuk dua skenario dasar: payload valid menghasilkan redirect dengan flash message sukses, serta payload dengan `nik` tidak 16 digit dan `no_wali` berformat huruf ditolak kembali ke `admin.penyewa.create` dengan error validasi di session.

### Bedah Per Baris / Blok Kode

#### Baris 1-38: Namespace, impor, dan persiapan admin serta kamar di `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PenyewaRegistrationValidationTest extends TestCase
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
```
- Arti: Menyiapkan satu user admin dan satu kamar standar berstatus `'tersedia'` sebelum kedua method test dijalankan.
- Fungsi: `RefreshDatabase` menjaga tabel bersih. Perhatikan tidak ada `Http::fake()` di `setUp()` ini.
- Kegunaan: Memberi data minimal yang dibutuhkan form registrasi penyewa oleh admin (`kamar_id` yang valid dan akun admin yang terautentikasi).
- Manfaat & Dampak: Jika `admin.penyewa.store` memicu pengiriman notifikasi WhatsApp secara sinkron ke Fonnte, ketiadaan `Http::fake()` bisa berisiko menembakkan request keluar (atau mengandalkan token kosong di env test).

#### Baris 40-58: Registrasi penyewa baru yang valid
```php
    public function test_admin_can_register_new_tenant(): void
    {
        $response = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), [
                'nama' => 'Tenant Baru',
                'email' => 'tenantbaru@example.com',
                'no_hp' => '081234567895',
                'nik' => '1234567890123456',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Tenant',
                'no_wali' => '081234567896',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
            ]);

        $response->assertRedirect(route('admin.penyewa.index'));
        $response->assertSessionHas('success', 'Penyewa berhasil didaftarkan.');
    }
```
- Arti: Admin mengirim POST dengan seluruh field wajib yang valid (termasuk NIK 16 digit dan durasi 1 bulan). Response harus redirect ke `admin.penyewa.index` disertai flash message `'Penyewa berhasil didaftarkan.'`.
- Fungsi: Memvalidasi payload melalui `StorePenyewaRequest` lalu menjalankan logika penyimpanan di `Admin\PenyewaController::store`.
- Kegunaan: Memastikan happy path pendaftaran penyewa offline berjalan tanpa error.
- Manfaat & Dampak: Dibanding `MarketSegmentationValidationTest`, test ini lebih tipis karena tidak mengecek `assertDatabaseHas` untuk tabel `users` dan `penyewa`, maupun apakah status kamar 101 berubah menjadi `terisi`.

#### Baris 60-81: Kegagalan validasi NIK dan nomor wali
```php
    public function test_admin_register_tenant_validation_failure(): void
    {
        // Suppress redirect to test session errors or assert redirect back
        $response = $this->from(route('admin.penyewa.create'))
            ->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), [
                'nama' => 'Tenant Baru',
                'email' => 'tenantbaru@example.com',
                'no_hp' => '081234567895',
                'nik' => '123', // invalid NIK (not 16 digits)
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Tenant',
                'no_wali' => 'invalid-no-wali', // invalid format
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
            ]);

        $response->assertRedirect(route('admin.penyewa.create'));
        $response->assertSessionHasErrors(['nik', 'no_wali']);
    }
}
```
- Arti: Mengirim POST dari halaman `admin.penyewa.create` dengan `nik => '123'` dan `no_wali => 'invalid-no-wali'`. Laravel harus mengarahkan balik ke halaman form dan menaruh error validasi untuk `nik` serta `no_wali` di session.
- Fungsi: `$this->from(...)` menyisipkan header `Referer` agar redirect `back()` dari `ValidationException` mengarah ke `admin.penyewa.create` (bukan ke `/` yang menjadi default tanpa `from()`).
- Kegunaan: Mencegah data identitas tidak valid masuk ke database dan memastikan admin dikembalikan ke formulir dengan pesan error yang tepat.
- Manfaat & Dampak: Mengonfirmasi aturan panjang NIK 16 digit dan format nomor telepon wali aktif di `StorePenyewaRequest`. Cakupan bisa diperluas dengan mengecek `assertDatabaseMissing('users', ['email' => 'tenantbaru@example.com'])` serta kasus email/NIK duplikat.

**Catatan Baris Kritis**
- Baris 17-38: Tidak memanggil `Http::fake()` maupun `Event::fake()`; jika controller mengirim notifikasi WA secara sinkron saat registrasi dan `FONNTE_TOKEN` terisi di lingkungan pengujian, request HTTP keluar dapat terjadi.
- Baris 56-57: Belum memverifikasi secara langsung bahwa record `users`, `penyewa`, dan perubahan status `kamar` benar-benar tersimpan di database (hanya memeriksa redirect dan flash message).

---

## `tests/Feature/ProfileTest.php` (154 baris)

**Konteks File**
File ini berawal dari test profil bawaan Laravel Breeze untuk endpoint `/profile` (`GET`, `PATCH`, `DELETE`), lalu disesuaikan untuk `asri-boarding-house` dengan tambahan kolom `no_hp`, pengujian rollback transaksi saat penghapusan akun gagal di tengah jalan, serta pemilihan view yang berbeda antara role `penyewa` (`penyewa.kelola-akun`) dan `admin` (`profile.edit`).

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Namespace, impor, dan tampilan halaman profil
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ProfileTest extends TestCase
{
    use RefreshDatabase;

    public function test_profile_page_is_displayed(): void
    {
        $user = User::factory()->create();

        $response = $this
            ->actingAs($user)
            ->get('/profile');

        $response->assertOk();
    }
```
- Arti: Membuat user lewat factory default, login sebagai user tersebut, lalu membuka `/profile` dan memastikan statusnya 200 OK.
- Fungsi: `User::factory()->create()` menghasilkan baris user dengan nilai default pabrik (termasuk password `'password'` dan role default).
- Kegunaan: Memastikan halaman edit profil dapat diakses oleh user yang sudah login tanpa error rendering.
- Manfaat & Dampak: Tetap sederhana sebagai sanity check; perbedaan view antar role diuji secara khusus di method terakhir (baris 136).

#### Baris 24-64: Pembaruan profil dan kasus email tidak berubah (2 test)
```php
    public function test_profile_information_can_be_updated(): void
    {
        $user = User::factory()->create();

        $response = $this
            ->actingAs($user)
            ->patch('/profile', [
                'name' => 'Test User',
                'email' => 'test@example.com',
                'no_hp' => '081234567890',
            ]);

        $response
            ->assertSessionHasNoErrors()
            ->assertRedirect('/profile');

        $user->refresh();

        $this->assertSame('Test User', $user->name);
        $this->assertSame('test@example.com', $user->email);
        $this->assertNull($user->email_verified_at);
    }

    public function test_email_verification_status_is_unchanged_when_the_email_address_is_unchanged(): void
    {
        $user = User::factory()->create();

        $response = $this
            ->actingAs($user)
            ->patch('/profile', [
                'name' => 'Test User',
                'email' => $user->email,
                'no_hp' => $user->no_hp ?? '081234567890',
            ]);

        $response
            ->assertSessionHasNoErrors()
            ->assertRedirect('/profile');

        $this->assertSame('Test User', $user->refresh()->name);
    }
```
- Arti: Test pertama mengirim `PATCH /profile` dengan `name`, `email` baru, dan `no_hp`. Setelah redirect ke `/profile` tanpa error, test mengecek `name` dan `email` berubah serta `email_verified_at` di-reset menjadi `null`. Test kedua mengirim `email` yang sama dengan sebelumnya dan hanya mengubah `name`.
- Fungsi: Model `User` di proyek ini memetakan `name` ke kolom `nama` (melalui accessor/mutator atau Form Request), sehingga `$user->name` mengembalikan `'Test User'`. Operator null-coalescing `??` di baris 56 menjaga `no_hp` tetap terisi jika factory kebetulan kosong.
- Kegunaan: Memverifikasi bahwa perubahan email membatalkan status verifikasi email sebelumnya, dan pembaruan nama dengan email tetap tidak terkena error unique validation terhadap diri sendiri.
- Manfaat & Dampak: Ada hal yang terlewat di test kedua (baris 63): meskipun nama method-nya `test_email_verification_status_is_unchanged_when_the_email_address_is_unchanged`, baris 63 hanya memeriksa `$user->refresh()->name` dan tidak lagi memiliki `$this->assertNotNull($user->refresh()->email_verified_at)` (berbeda dari bawaan Breeze). Akibatnya, jika controller selalu mengosongkan `email_verified_at` meski email tidak berubah, test ini tetap lolos.

#### Baris 66-100: Penghapusan akun dengan password benar dan salah (2 test)
```php
    public function test_user_can_delete_their_account(): void
    {
        $user = User::factory()->create();

        $response = $this
            ->actingAs($user)
            ->delete('/profile', [
                'password' => 'password',
            ]);

        $response
            ->assertSessionHasNoErrors()
            ->assertRedirect('/');

        $this->assertGuest();
        $this->assertNull(User::find($user->id));
    }

    public function test_correct_password_must_be_provided_to_delete_account(): void
    {
        $user = User::factory()->create();

        $response = $this
            ->actingAs($user)
            ->from('/profile')
            ->delete('/profile', [
                'password' => 'wrong-password',
            ]);

        $response
            ->assertSessionHasErrorsIn('userDeletion', 'password')
            ->assertRedirect('/profile');

        $this->assertNotNull($user->fresh());
    }
```
- Arti: Test pertama menghapus akun dengan password `'password'` (default factory), mengecek redirect ke `/`, sesi user logout (`assertGuest()`), dan `User::find($user->id)` mengembalikan `null`. Test kedua memakai `'wrong-password'`, mengharapkan error di named error bag `'userDeletion'` pada field `'password'`, redirect balik ke `/profile`, dan record user masih ada.
- Fungsi: Karena `User` memakai `SoftDeletes`, `User::find($user->id)` otomatis menyaring baris yang punya `deleted_at` terisi sehingga bernilai `null` meski baris fisiknya masih disimpan (sesuai audit di `SoftDeletesAuditTest`). `assertSessionHasErrorsIn('userDeletion', 'password')` cocok dengan modal konfirmasi hapus akun yang memakai `$errors->userDeletion->get('password')`.
- Kegunaan: Memastikan penghapusan akun sendiri wajib mengonfirmasi kata sandi dan langsung mengeluarkan sesi login setelah sukses.
- Manfaat & Dampak: Named error bag mencegah pesan error password salah di modal hapus akun bertabrakan dengan error password di form ganti kata sandi pada halaman yang sama.

#### Baris 102-134: Rollback transaksi saat penghapusan akun gagal
```php
    public function test_user_deletion_rolls_back_on_failure(): void
    {
        $this->withoutExceptionHandling();

        $user = User::factory()->create([
            'nama' => 'John Doe',
            'email' => 'john@example.com',
            'no_hp' => '081234567891',
        ]);

        // Register a deleting listener that throws an exception to simulate failure
        User::deleting(function ($u) use ($user) {
            if ($u->id === $user->id) {
                throw new \RuntimeException('Simulated database deletion failure');
            }
        });

        try {
            $this->actingAs($user)
                ->delete('/profile', [
                    'password' => 'password',
                ]);
            $this->fail('Expected transaction to fail and throw exception');
        } catch (\RuntimeException $e) {
            $this->assertEquals('Simulated database deletion failure', $e->getMessage());
        }

        // Refresh user and assert that fields were rolled back and not anonymized
        $user->refresh();
        $this->assertEquals('john@example.com', $user->email);
        $this->assertEquals('081234567891', $user->no_hp);
        $this->assertNull($user->deleted_at);
    }
```
- Arti: Mematikan exception handler HTTP Laravel, memasang listener Eloquent `User::deleting` yang sengaja melempar `RuntimeException` saat user target hendak dihapus, lalu mengirim `DELETE /profile`. Exception ditangkap di blok `catch`, dan setelah `$user->refresh()`, `email`, `no_hp`, dan `deleted_at` harus kembali ke kondisi semula (tidak ter-anonimisasi sebagian).
- Fungsi: `ProfileController::destroy` mengubah `email` dan `no_hp` (menambah suffix `_deleted_`) lalu memanggil `$user->delete()` di dalam `DB::transaction()`. Karena `deleting` melempar exception sebelum commit, transaksi melakukan rollback penuh sehingga mutasi `email` dan `no_hp` ikut dibatalkan.
- Kegunaan: Mencegah kondisi setengah jalan di mana email dan nomor HP user sudah diubah jadi `..._deleted_...` tetapi akunnya gagal terhapus, yang bakal mengunci user di luar akunnya sendiri.
- Manfaat & Dampak: Pola fault injection dengan `User::deleting` sangat efektif menguji atomisitas transaksi tanpa perlu mematikan database. Penjagaan `if ($u->id === $user->id)` mencegah listener statis ini mengganggu proses penghapusan user lain jika state dispatcher bertahan, dan `RefreshDatabase` mem-boot ulang aplikasi di tiap test.

#### Baris 136-154: Pemilihan view profil berdasarkan role
```php
    public function test_profile_edit_serves_correct_view_based_on_role(): void
    {
        // 1. User with role 'penyewa'
        $penyewa = User::factory()->create([
            'role' => 'penyewa',
        ]);
        $response = $this->actingAs($penyewa)->get('/profile');
        $response->assertOk();
        $response->assertViewIs('penyewa.kelola-akun');

        // 2. User with role other than 'penyewa' (e.g. 'admin' or general)
        $general = User::factory()->create([
            'role' => 'admin',
        ]);
        $response2 = $this->actingAs($general)->get('/profile');
        $response2->assertOk();
        $response2->assertViewIs('profile.edit');
    }
}
```
- Arti: Memastikan `GET /profile` mengembalikan view `penyewa.kelola-akun` untuk user ber-role `'penyewa'`, dan `profile.edit` untuk user ber-role `'admin'`.
- Fungsi: `assertViewIs()` memeriksa nama view Blade yang dikembalikan controller tanpa mencocokkan isi HTML.
- Kegunaan: Satu endpoint `/profile` melayani dua tata letak berbeda (sidebar penyewa vs layout admin/umum).
- Manfaat & Dampak: Menjaga agar penyewa tidak pernah tersasar melihat layout sidebar admin (atau sebaliknya) saat membuka tautan `/profile`.

**Catatan Baris Kritis**
- Baris 63: Assertion status `email_verified_at` tidak ada di `test_email_verification_status_is_unchanged_when_the_email_address_is_unchanged`; jika regresi menghapus `email_verified_at` saat email tidak berubah, test ini tetap hijau.
- Baris 81: `User::find($user->id)` mengembalikan `null` untuk soft delete maupun hard delete; tidak membedakan keduanya secara langsung.
- Baris 113-117: `User::deleting(...)` mendaftarkan listener ke dispatcher statis model; tetap aman karena ada guard `$u->id === $user->id` dan Laravel me-reset container tiap test, tetapi hati-hati jika pola ini disalin ke test lain tanpa guard ID.

---

## `tests/Feature/ProfileViewTest.php` (75 baris)

**Konteks File**
File ini melengkapi `ProfileTest` dengan memeriksa variabel konteks yang diteruskan `ProfileController::edit` ke kedua view (`profile.edit` dan `penyewa.kelola-akun`), serta mengecek atribut aksesibilitas WAI-ARIA (`role="alert"` dan `aria-live="polite"`) pada pesan flash setelah profil atau kata sandi diperbarui.

### Bedah Per Baris / Blok Kode

#### Baris 1-42: Variabel konteks view untuk admin dan penyewa (2 test)
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ProfileViewTest extends TestCase
{
    use RefreshDatabase;

    public function test_admin_profile_edit_passes_context_variables_and_renders_accessible_alerts(): void
    {
        $admin = User::factory()->create([
            'role' => User::ROLE_ADMIN,
        ]);

        $response = $this->actingAs($admin)->get(route('profile.edit'));

        $response->assertOk()
            ->assertViewIs('profile.edit')
            ->assertViewHas('user', $admin)
            ->assertViewHas('isDeletable', true)
            ->assertViewHas('updateRoute', route('profile.update'))
            ->assertViewHas('deleteRoute', route('profile.destroy'));
    }

    public function test_penyewa_kelola_akun_passes_context_variables(): void
    {
        $penyewa = User::factory()->create([
            'role' => User::ROLE_PENYEWA,
        ]);

        $response = $this->actingAs($penyewa)->get(route('penyewa.profile.edit'));

        $response->assertOk()
            ->assertViewIs('penyewa.kelola-akun')
            ->assertViewHas('user', $penyewa)
            ->assertViewHas('updateRoute', route('penyewa.profile.update'))
            ->assertViewHas('deleteRoute', route('penyewa.profile.destroy'));
    }
```
- Arti: Test pertama membuka `profile.edit` sebagai `User::ROLE_ADMIN` dan memastikan view `profile.edit` menerima `user`, `isDeletable => true`, `updateRoute`, dan `deleteRoute`. Test kedua membuka `penyewa.profile.edit` sebagai `User::ROLE_PENYEWA` dan memeriksa view `penyewa.kelola-akun` menerima `user`, `updateRoute`, dan `deleteRoute` yang mengarah ke prefix `penyewa.profile.*`.
- Fungsi: Pemakaian konstanta `User::ROLE_ADMIN` dan `User::ROLE_PENYEWA` (bukan string mentah) mencegah typo. `assertViewHas()` membandingkan nilai variabel Blade secara persis.
- Kegunaan: Memastikan form partial yang dipakai ulang oleh admin dan penyewa menembak endpoint update dan destroy milik masing-masing role.
- Manfaat & Dampak: Nama method baris 13 mengandung `_and_renders_accessible_alerts`, namun isi method-nya tidak menyetel session status maupun mengecek atribut alert (pengecekan alert sebenarnya ada di dua method berikutnya). Juga perhatikan `isDeletable` dicek pada admin (`true`), belum dicek pada penyewa (termasuk kasus penyewa aktif atau punya reservasi di mana `isDeletable` seharusnya `false`).

#### Baris 44-75: Alert aksesibel untuk status `profile-updated` dan `password-updated` (2 test)
```php
    public function test_profile_edit_displays_accessible_status_alert_for_profile_update(): void
    {
        $admin = User::factory()->create([
            'role' => User::ROLE_ADMIN,
        ]);

        $response = $this->actingAs($admin)
            ->withSession(['status' => 'profile-updated'])
            ->get(route('profile.edit'));

        $response->assertOk()
            ->assertSee('role="alert"', false)
            ->assertSee('aria-live="polite"', false)
            ->assertSee('Informasi profil berhasil diperbarui!');
    }

    public function test_profile_edit_displays_accessible_status_alert_for_password_update(): void
    {
        $admin = User::factory()->create([
            'role' => User::ROLE_ADMIN,
        ]);

        $response = $this->actingAs($admin)
            ->withSession(['status' => 'password-updated'])
            ->get(route('profile.edit'));

        $response->assertOk()
            ->assertSee('role="alert"', false)
            ->assertSee('aria-live="polite"', false)
            ->assertSee('Kata sandi akun berhasil diperbarui!');
    }
}
```
- Arti: Menyuntikkan session `['status' => 'profile-updated']` dan `['status' => 'password-updated']` sebelum membuka `profile.edit`. Keduanya harus menampilkan elemen dengan atribut `role="alert"` dan `aria-live="polite"` beserta pesan sukses dalam bahasa Indonesia.
- Fungsi: `withSession()` menyimulasikan flash message pasca-redirect tanpa perlu mengirim `PATCH`/`PUT` terlebih dahulu. Argumen `false` pada `assertSee()` agar tanda kutip ganda HTML tidak di-escape menjadi `&quot;`.
- Kegunaan: Membantu pengguna pembaca layar (screen reader) menerima pemberitahuan saat perubahan profil atau password tersimpan.
- Manfaat & Dampak: Cepat dan terfokus. Satu catatan teknis: `assertSee` hanya mengecek keberadaan tiga substring secara terpisah di HTML, bukan memastikan `role="alert"` dan `aria-live="polite"` benar-benar menempel pada tag elemen yang sama dengan pesan suksesnya.

**Catatan Baris Kritis**
- Baris 13: Nama method menyebut `renders_accessible_alerts`, tetapi pengecekan alert tidak ada di dalamnya (hanya di baris 44 dan 60).
- Baris 24: `assertViewHas('isDeletable', true)` teruji untuk admin, namun status `isDeletable` untuk penyewa (baik yang punya kontrak aktif maupun yang belum) belum diverifikasi di file ini.

---

## `tests/Feature/RouteAccessTest.php` (55 baris)

**Konteks File**
File ini adalah test akses singkat dengan tiga skenario keamanan rute produksi: redirect tamu dari `admin.dashboard` ke `admin.login`, penolakan 403 bagi penyewa berprofil lengkap yang mencoba membuka `admin.dashboard`, dan pengujian rate limiter HTTP 429 pada endpoint publik `guest-chat.start`.

### Bedah Per Baris / Blok Kode

#### Baris 1-35: Namespace, impor, dan blokir akses `admin.dashboard` (2 test)
```php
<?php

namespace Tests\Feature;


use PHPUnit\Framework\Attributes\Test;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class RouteAccessTest extends TestCase
{
    use RefreshDatabase;

    #[Test]
    public function guest_cannot_access_protected_admin_dashboard()
    {
        $response = $this->get(route('admin.dashboard'));
        $response->assertRedirect(route('admin.login'));
    }

    #[Test]
    public function tenant_cannot_access_admin_portal()
    {
        $tenant = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567890',
            'nik' => '1234567890123456',
            'nama_wali' => 'Wali Test',
            'no_wali' => '081234567891',
        ]);

        $response = $this->actingAs($tenant)->get(route('admin.dashboard'));
        $response->assertStatus(403);
    }
```
- Arti: Test pertama mengakses `admin.dashboard` tanpa login dan memastikan diarahkan ke `admin.login`. Test kedua membuat penyewa dengan profil lengkap lalu mengakses `admin.dashboard` dan mengharapkan 403 Forbidden.
- Fungsi: Pengisian `no_hp`, `nik`, `nama_wali`, dan `no_wali` pada `$tenant` sengaja dilakukan agar request melewati `EnsureProfileIsComplete` dan benar-benar diuji oleh `RoleMiddleware:admin` (bukan keburu redirect 302 ke `profil.complete`).
- Kegunaan: Memastikan pintu login admin terpisah dari login penyewa dan portal admin tertutup rapat dari akun penyewa.
- Manfaat & Dampak: Mengonfirmasi urutan dan pemasangan middleware langsung pada rute produksi `admin.dashboard`.

#### Baris 37-55: Pengujian rate limiter `guest-chat.start`
```php
    #[Test]
    public function guest_chat_start_rate_limiter_blocks_excessive_requests()
    {
        for ($i = 0; $i < 5; $i++) {
            $this->postJson(route('guest-chat.start'), [
                'nama' => 'Guest Unit Test',
                'no_hp' => '08123456789',
            ]);
        }

        // Request ke-6 harus ditolak oleh Rate Limiter (HTTP 429)
        $response = $this->postJson(route('guest-chat.start'), [
            'nama' => 'Guest Unit Test',
            'no_hp' => '08123456789',
        ]);

        $response->assertStatus(429);
    }
}
```
- Arti: Mengirim 5 kali `POST JSON` berturut-turut ke `guest-chat.start` dengan payload sama, lalu mengirim request ke-6 dan memastikan server membalas HTTP 429 Too Many Requests.
- Fungsi: Middleware `throttle` (rate limiter 5 request per menit per IP/key) menghitung percobaan pada cache store testing (biasanya `array` yang otomatis bersih per test) dan memblokir percobaan ke-6.
- Kegunaan: Melindungi endpoint publik obrolan tamu dari spam pembuatan thread massal yang bisa memenuhi database `guest_chat_threads`.
- Manfaat & Dampak: Jika middleware `throttle` dihapus dari route `guest-chat.start` atau batasnya dinaikkan tanpa sengaja, test ini akan langsung gagal. Catatan: 5 request pertama tidak diberi assertion (seperti `assertStatus(200)` atau `201`), sehingga bahkan jika 5 request awal error 422/500, request ke-6 tetap bisa mengembalikan 429 selama middleware `throttle` berjalan lebih dulu.

**Catatan Baris Kritis**
- Baris 40-45: Lima request awal di dalam loop tidak diperiksa status responsnya; hanya request ke-6 yang dicek 429. Jika endpoint rusak (misalnya 422 karena nama field berubah), test ini tidak menyadarinya selama throttle tetap aktif.

---

## `tests/Feature/SecurePatchesVerificationTest.php` (165 baris)

**Konteks File**
File ini mengumpulkan empat pengujian regresi untuk patch keamanan dan integritas data: sanitizer format mata uang Rupiah di `StorePengeluaranRequest`, penolakan token tidak valid pada guest chat stateless (`guest-chat.messages`), simulasi fallback race condition pada registrasi/login Google OAuth, serta pemblokiran pengiriman pesan `api.chat.send` pada reservasi berstatus `batal`.

### Bedah Per Baris / Blok Kode

#### Baris 1-55: Pengujian `sanitizeCurrency` via refleksi
```php
<?php

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use App\Models\GuestChatThread;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use App\Http\Requests\Admin\StorePengeluaranRequest;

class SecurePatchesVerificationTest extends TestCase
{
    use RefreshDatabase;

    /**
     * Test case 1: Memverifikasi sanitizer uang pada StorePengeluaranRequest.
     * Harus berhasil membersihkan format desimal gaya Indonesia, tanpa merusak desimal murni dari database.
     */
    public function test_currency_sanitizer_works_perfectly()
    {
        $requestStore = new StorePengeluaranRequest();

        // Refleksi fungsi protected/private agar bisa dites terisolasi
        $method = new \ReflectionMethod($requestStore, 'sanitizeCurrency');
        $method->setAccessible(true);

        // Uji nominal dengan koma desimal Indonesia
        $res1 = $method->invoke($requestStore, '1.500.000,50');
        $this->assertEquals(1500000.50, $res1);

        // Uji nominal ribuan tanpa desimal
        $res2 = $method->invoke($requestStore, '750.000');
        $this->assertEquals(750000.00, $res2);

        // Uji nominal decimal database murni (titik desimal tidak boleh hilang!)
        $res3 = $method->invoke($requestStore, '1400000.00');
        $this->assertEquals(1400000.00, $res3);

        // Uji nominal dengan prefix "Rp" dan spasi
        $res4 = $method->invoke($requestStore, 'Rp 1.500.000,50');
        $this->assertEquals(1500000.50, $res4);

        // Uji nominal dengan prefix "Rp." (lowercase, tanpa spasi)
        $res5 = $method->invoke($requestStore, 'rp.1.500.000');
        $this->assertEquals(1500000.00, $res5);

        // Uji dengan spasi berlebih di awal/akhir
        $res6 = $method->invoke($requestStore, '   1.500.000   ');
        $this->assertEquals(1500000.00, $res6);

        // Uji non-string
        $res7 = $method->invoke($requestStore, 125000.75);
        $this->assertEquals(125000.75, $res7);
    }
```
- Arti: Membuat instance `StorePengeluaranRequest`, membuka akses method protected/private `sanitizeCurrency` menggunakan `\ReflectionMethod`, lalu menguji tujuh variasi input: format Indonesia berkoma (`'1.500.000,50'`), ribuan bertitik (`'750.000'`), desimal database (`'1400000.00'`), prefix `'Rp '`, prefix `'rp.'`, spasi berlebih, dan float `125000.75`.
- Fungsi: `ReflectionMethod::invoke()` menjalankan method non-publik secara langsung tanpa melewati pipeline HTTP maupun `prepareForValidation()`. (Di PHP 8.1+, `$method->setAccessible(true)` tidak lagi berpengaruh karena semua method refleksi otomatis bisa diakses, tetapi tetap aman dipertahankan.)
- Kegunaan: Mencegah bug fatal saat admin menyimpan form edit pengeluaran: nilai awal dari database `'1400000.00'` kalau disanitasi secara naif (menghapus semua titik) akan membengkak 100 kali lipat menjadi `140000000`.
- Manfaat & Dampak: Ketujuh kasus penting tercakup dengan jelas. Namun perlu diingat, `assertEquals` melakukan perbandingan longgar (string `'1500000.50'` dianggap sama dengan float `1500000.50`), dan beberapa edge case seperti `'100.500'` vs `'100.50'` (3 digit vs 2 digit di belakang titik) atau input negatif/sampah tidak ikut diuji di sini.

#### Baris 57-81: Penolakan token tidak cocok pada stateless guest chat
```php
    /**
     * Test case 2: Memverifikasi penolakan token mentah (plaintext) pada stateless chat.
     * Karena token di DB bertipe SHA-256, token mentah acak tidak boleh mendapatkan akses.
     */
    public function test_stateless_chat_rejects_raw_unhashed_token_spoofing()
    {
        // Buat thread dengan token ter-hash SHA-256 di database
        $rawToken = '550e8400-e29b-41d4-a716-446655440000';
        $hashedToken = hash('sha256', $rawToken);

        GuestChatThread::create([
            'session_token' => $hashedToken,
            'name' => 'Budi Guest',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        // Simulasikan penyerang yang menebak token dengan format salah atau mencoba melacak token mentah di chat
        $response = $this->withHeaders([
            'X-Guest-Chat-Token' => 'wrong-token-value',
        ])->getJson(route('guest-chat.messages'));

        // Harus mengembalikan 404 karena token tidak cocok dengan hash di database
        $response->assertStatus(404);
    }
```
- Arti: Menyimpan `GuestChatThread` dengan `session_token` berupa hash SHA-256 dari UUID `$rawToken`, lalu memanggil `guest-chat.messages` membawa header `X-Guest-Chat-Token: wrong-token-value` dan memastikan server membalas 404.
- Fungsi: Controller meng-hash nilai header `X-Guest-Chat-Token` dengan SHA-256 dan mencarinya di kolom `session_token`. Karena tidak cocok, dikembalikan 404 (sehingga tidak membocorkan keberadaan thread).
- Kegunaan: Memverifikasi bahwa token tamu yang salah tidak bisa membaca isi obrolan tamu lain.
- Manfaat & Dampak: Ada celah cakupan di sini. Pertama, `$hashedToken` tidak dikirimkan sebagai header (yang seharusnya diuji untuk memastikan penyerang yang membocorkan isi kolom DB tidak bisa langsung memakainya sebagai token mentah, karena sistem wajib meng-hash ulang header tersebut). Kedua, `$rawToken` valid juga belum dites mengembalikan 200 di method ini, jadi secara teknis test ini baru membuktikan string acak `'wrong-token-value'` menghasilkan 404.

#### Baris 83-120: Simulasi fallback race condition login Google OAuth
```php
    /**
     * Test case 3: Penanganan QueryException ketika terjadi race condition login Google.
     * Harus secara otomatis fallback ke record user yang sudah dibuat request paralel pemenang.
     */
    public function test_google_oauth_race_condition_fallback_success()
    {
        $email = 'john.doe@gmail.com';

        // Simulasikan pemicu QueryException Integrity Constraint (1062)
        // Di mana baris user sudah berhasil dimasukkan oleh utas paralel kompetitor
        $competitorUser = User::create([
            'nama' => 'John Competitor',
            'email' => $email,
            'password' => bcrypt('password-aman-123'),
            'no_hp' => '085512345678',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        // Uji pemanggilan simulasi penanganan fallback
        try {
            $user = DB::transaction(function () use ($email) {
                // Sengaja memicu pengecekan ulang setelah competitor sukses nulis data
                $userInside = User::where('email', $email)->first();
                if ($userInside) {
                    return $userInside;
                }
                throw new \Exception('Utas gagal');
            });
        } catch (\Exception $e) {
            $user = null;
        }

        // Fallback harus berhasil mengambil record user buatan competitor
        $userFallback = User::where('email', $email)->first();
        $this->assertNotNull($userFallback);
        $this->assertEquals($competitorUser->id, $userFallback->id);
    }
```
- Arti: Membuat user `john.doe@gmail.com` (`$competitorUser`), lalu menjalankan blok `DB::transaction()` langsung di dalam method test yang memanggil `User::where('email', $email)->first()`, dan di luar blok kembali memanggil `User::where('email', $email)->first()` untuk membandingkan ID-nya.
- Fungsi: Secara harfiah, baris 103-119 hanya menguji bahwa `User::create()` diikuti `User::where(...)->first()` mengembalikan user yang baru saja dibuat. Variabel `$user` hasil transaksi (baris 104) bahkan tidak pernah dipakai di assertion.
- Kegunaan: Niatnya (sesuai docblock) adalah mendokumentasikan perilaku fallback saat dua request callback Google OAuth bersamaan memicu duplicate key error 1062.
- Manfaat & Dampak: Ini adalah tautology test (false confidence): test ini sama sekali tidak memanggil controller/service Google OAuth maupun benar-benar memicu `QueryException` kode 1062 (dengan `User::create` kedua untuk email sama). Kalau kode penanganan race condition di `GoogleController` atau service OAuth dihapus total, test ini akan tetap hijau 100%.

#### Baris 122-165: Pemblokiran pesan chat pada reservasi berstatus `batal`
```php
    /**
     * Test case 4: Memverifikasi penolakan pengiriman pesan chat jika reservasi ditutup.
     */
    public function test_reservation_chat_rejects_sending_message_on_closed_status()
    {
        $user = User::create([
            'nama' => 'John Tenant',
            'email' => 'john.tenant@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567890',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $kamar = \App\Models\Kamar::create([
            'nomor_kamar' => 'A1',
            'lantai' => 1,
            'tipe' => 'standard',
            'luas_m2' => '12',
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        $reservasi = \App\Models\Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1000000,
            'status' => 'batal', // status closed
            'order_id' => 'RSV-CLOSED-TEST',
        ]);

        $response = $this->actingAs($user)
            ->postJson(route('api.chat.send', $reservasi->id), [
                'message' => 'Halo Admin, apakah pesanan saya bisa diaktifkan lagi?',
            ]);

        $response->assertStatus(403)
            ->assertJsonFragment(['message' => 'Obrolan ini telah ditutup secara permanen oleh Admin.']);
    }
}
```
- Arti: Membuat user penyewa, kamar, dan reservasi miliknya berstatus `'batal'`, lalu mengirim `POST JSON` ke `api.chat.send` untuk reservasi tersebut. Server harus menolak dengan HTTP 403 dan pesan JSON `'Obrolan ini telah ditutup secara permanen oleh Admin.'`.
- Fungsi: Memanggil endpoint API chat sungguhan sehingga pengecekan status reservasi (`batal` / tertutup) di server diverifikasi langsung (bukan hanya menyembunyikan input teks di UI).
- Kegunaan: Mencegah penyewa terus mengirim pesan pada tiket reservasi yang sudah dibatalkan.
- Manfaat & Dampak: Berbeda dari test ke-3, test ke-4 ini benar-benar menguji kode produksi end-to-end. Perhatikan nilai `'tipe' => 'standard'` di baris 139 (pakai huruf `d` di akhir, berbeda dari `'standar'` di file lain), yang aman selama kolom `tipe` tidak memiliki constraint enum ketat yang menolak `'standard'`.

**Catatan Baris Kritis**
- Baris 61-81: Tidak mengirim `$hashedToken` sebagai header untuk benar-benar menguji anti-replay hash DB, dan tidak memverifikasi `$rawToken` valid dikembalikan 200.
- Baris 87-120: `test_google_oauth_race_condition_fallback_success` tidak memanggil kode produksi Google OAuth dan tidak memicu `QueryException`; variabel `$user` juga tidak di-assert. Test ini memberi rasa aman semu jika dianggap memverifikasi patch OAuth.
- Baris 158-163: Belum dicek `assertDatabaseCount('chat_messages', 0)` untuk memastikan tidak ada pesan yang sempat tersimpan sebelum 403 dikembalikan.

---

## `tests/Feature/SoftDeletesAuditTest.php` (313 baris)

**Konteks File**
File ini mengaudit konsekuensi praktis dari penerapan `SoftDeletes` di seluruh entitas utama: pelepasan kolom unik (`nomor_kamar`, `email`, `no_hp`) dengan akhiran `_deleted_` agar bisa dipakai ulang, resolusi relasi `withTrashed()` pada data historis (`Tagihan`, `ChatMessage`, `Penyewa`, `Reservasi`), cascade status `penyewa` menjadi `nonaktif` saat `User` di-soft delete, serta pengecualian bahwa reservasi berstatus `batal` dihapus permanen (`forceDelete`) beserta chat-nya.

### Bedah Per Baris / Blok Kode

#### Baris 1-68: Penghapusan kamar melepas `nomor_kamar` dengan suffix `_deleted_`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Models\Tagihan;
use App\Models\ChatMessage;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class SoftDeletesAuditTest extends TestCase
{
    use RefreshDatabase;

    /**
     * Test that soft-deleting a Room releases its room number,
     * allowing a new room to be created with the same number.
     */
    public function test_kamar_deletion_releases_nomor_kamar(): void
    {
        $admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567890',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => 'A101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 15,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
        ]);

        // Delete room via controller
        $response = $this->actingAs($admin)
            ->delete(route('admin.kamar.destroy', $kamar));

        $response->assertRedirect(route('admin.kamar.index'));
        $response->assertSessionHas('success');

        $this->assertSoftDeleted('kamar', ['id' => $kamar->id]);

        $deletedKamar = Kamar::withTrashed()->find($kamar->id);
        $this->assertStringContainsString('_deleted_', $deletedKamar->nomor_kamar);

        // Now we should be able to create a new Room with the same number 'A101'
        $newKamar = Kamar::create([
            'nomor_kamar' => 'A101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 15,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
        ]);

        $this->assertDatabaseHas('kamar', [
            'id' => $newKamar->id,
            'nomor_kamar' => 'A101',
        ]);
    }
```
- Arti: Admin menghapus kamar `'A101'` lewat `admin.kamar.destroy`. Test memastikan baris lama di-soft delete (`deleted_at` terisi) dan `nomor_kamar`-nya diubah mengandung `'_deleted_'`. Setelah itu, pembuatan kamar baru dengan nomor `'A101'` harus berhasil tanpa melanggar constraint `UNIQUE`.
- Fungsi: Di MySQL/SQLite, index `UNIQUE(nomor_kamar)` tetap menghitung baris yang memiliki `deleted_at != NULL`. Controller (atau event model) mengubah `nomor_kamar` menjadi `A101_deleted_<timestamp>` sebelum soft delete agar slot `'A101'` kembali bebas.
- Kegunaan: Memungkinkan admin menghapus kamar lama yang punya riwayat transaksi, lalu membuat ulang kamar bernomor sama tanpa error `Integrity constraint violation: 1062`.
- Manfaat & Dampak: Mengonfirmasi dua hal sekaligus: riwayat kamar lama tetap aman di database dan constraint unique tidak menghambat operasional.

#### Baris 70-112: Penghapusan akun sendiri melepas `email` dan `no_hp`
```php
    /**
     * Test that user self-deletion releases email and phone number.
     */
    public function test_user_self_deletion_releases_email_and_no_hp(): void
    {
        $user = User::create([
            'nama' => 'Penyewa Biasa',
            'email' => 'biasa@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081223344550',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        // Simulasikan penghapusan lewat ProfileController destroy
        $response = $this->actingAs($user)
            ->delete(route('profile.destroy'), [
                'password' => 'password',
            ]);

        $response->assertRedirect('/');

        $this->assertSoftDeleted('users', ['id' => $user->id]);

        $deletedUser = User::withTrashed()->find($user->id);
        $this->assertStringContainsString('_deleted_', $deletedUser->email);
        $this->assertStringContainsString('_deleted_', $deletedUser->no_hp);

        // Allow registering again with same email/no_hp
        $newUser = User::create([
            'nama' => 'Penyewa Baru',
            'email' => 'biasa@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081223344550',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $this->assertDatabaseHas('users', [
            'id' => $newUser->id,
            'email' => 'biasa@gmail.com',
        ]);
    }
```
- Arti: User menghapus akunnya sendiri lewat `profile.destroy` dengan password benar. Test mengecek baris lama di-soft delete, `email` dan `no_hp` mengandung `'_deleted_'`, lalu `User::create` baru dengan `email` dan `no_hp` yang persis sama berhasil disimpan.
- Fungsi: `User::withTrashed()->find()` membaca kembali baris yang sudah memiliki `deleted_at` untuk memeriksa suffix.
- Kegunaan: Memungkinkan mantan pengguna mendaftar ulang memakai email dan nomor WhatsApp pribadinya yang sama.
- Manfaat & Dampak: Melindungi integrasi antara `ProfileController::destroy` dan constraint `UNIQUE` di tabel `users`. (Perhatikan ini melengkapi `ProfileTest::test_user_deletion_rolls_back_on_failure` yang menguji rollback jika tahap suffix + delete gagal.)

#### Baris 114-207: Relasi tetap ter-resolve ke entitas yang sudah di-soft delete via `withTrashed()`
```php
    /**
     * Test that relationships with soft-deleted entities return the model using withTrashed.
     */
    public function test_relationships_include_soft_deleted_entities(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'A105',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 15,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
        ]);

        $user = User::create([
            'nama' => 'Joko',
            'email' => 'joko@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081223344559',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123459',
            'tanggal_masuk' => now()->toDateString(),
            'status' => 'aktif',
            'nama_wali' => 'Wali Joko',
            'no_wali' => '081223344557',
        ]);

        $reservasi = Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => now()->toDateString(),
            'tanggal_selesai' => now()->addMonth()->toDateString(),
            'durasi' => 1,
            'total_harga' => 1500000,
            'status' => 'pending',
            'is_dp' => false,
            'order_id' => 'RSV-JOKO',
        ]);

        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'INV-JOKO',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => now()->toDateString(),
            'tanggal_jatuh_tempo' => now()->addDays(7)->toDateString(),
            'nominal_pokok' => 1500000,
            'nominal_total' => 1500000,
            'status' => 'pending',
        ]);

        $chat = ChatMessage::create([
            'reservasi_id' => $reservasi->id,
            'sender_id' => $user->id,
            'message' => 'Halo',
        ]);

        // Soft delete user, room, tenant, and reservation
        $kamar->delete();
        $user->delete();
        $penyewa->delete();
        $reservasi->delete();

        // Verify that relationships on non-deleted records still resolve soft-deleted records via withTrashed()
        $freshTagihan = Tagihan::find($tagihan->id);
        $this->assertNotNull($freshTagihan->penyewa);
        $this->assertEquals($penyewa->id, $freshTagihan->penyewa->id);

        $freshChat = ChatMessage::find($chat->id);
        $this->assertNotNull($freshChat->reservasi);
        $this->assertEquals($reservasi->id, $freshChat->reservasi->id);
        $this->assertNotNull($freshChat->sender);
        $this->assertEquals($user->id, $freshChat->sender->id);

        // Verify relationships on soft-deleted records resolve using withTrashed
        $freshPenyewa = Penyewa::withTrashed()->find($penyewa->id);
        $this->assertNotNull($freshPenyewa->kamar);
        $this->assertEquals($kamar->id, $freshPenyewa->kamar->id);
        $this->assertNotNull($freshPenyewa->user);
        $this->assertEquals($user->id, $freshPenyewa->user->id);

        $freshReservasi = Reservasi::withTrashed()->find($reservasi->id);
        $this->assertNotNull($freshReservasi->kamar);
        $this->assertEquals($kamar->id, $freshReservasi->kamar->id);
        $this->assertNotNull($freshReservasi->user);
        $this->assertEquals($user->id, $freshReservasi->user->id);
    }
```
- Arti: Membangun rantai enam record saling terhubung (`Kamar`, `User`, `Penyewa`, `Reservasi`, `Tagihan`, `ChatMessage`), lalu memanggil `delete()` (soft delete) pada empat entitas induk (`kamar`, `user`, `penyewa`, `reservasi`). Setelah memuat ulang `Tagihan`, `ChatMessage`, `Penyewa::withTrashed()`, dan `Reservasi::withTrashed()`, test memverifikasi tujuh relasi `belongsTo` tetap mengembalikan objek (tidak `null`): `Tagihan->penyewa`, `ChatMessage->reservasi`, `ChatMessage->sender`, `Penyewa->kamar`, `Penyewa->user`, `Reservasi->kamar`, dan `Reservasi->user`.
- Fungsi: Menguji bahwa definisi method relasi di model-model tersebut sudah dirangkai dengan `->withTrashed()`. Tanpa itu, Eloquent global scope `SoftDeletingScope` akan mengembalikan `null` saat lazy-load.
- Kegunaan: Mencegah halaman laporan keuangan, riwayat tagihan, nota PDF, dan arsip chat crash atau kehilangan nama penyewa/kamar setelah akun atau kamar dihapus.
- Manfaat & Dampak: Pemanggilan `find()` ulang (`$freshTagihan`, `$freshChat`, dst.) wajib dilakukan karena instance lama di memori tidak memuat ulang relasi secara segar; satu perubahan relasi yang lupa `->withTrashed()` akan langsung gagal di sini.

#### Baris 209-251: Cascade status `penyewa` ke `nonaktif` saat `User` di-soft delete
```php
    /**
     * Test that soft deleting a User model automatically transitions their Penyewa record's status to nonaktif.
     */
    public function test_user_soft_delete_cascades_penyewa_status_to_nonaktif(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '106-AUDIT',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        $user = User::create([
            'nama' => 'Penyewa Cascade',
            'email' => 'cascade@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '089876543210',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '9876543210987654',
            'tanggal_masuk' => date('Y-m-d'),
            'nama_wali' => 'Wali Cascade',
            'no_wali' => '089876543219',
            'deposit' => 1000000,
            'status' => 'aktif',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        // Soft delete the user
        $user->delete();

        // Refresh and check status in database
        $penyewa->refresh();
        $this->assertEquals('nonaktif', $penyewa->status);
    }
```
- Arti: Membuat user dan record `Penyewa` berstatus `'aktif'`, memanggil `$user->delete()` langsung di level model (bukan lewat controller), lalu mengecek `$penyewa->refresh()->status` otomatis berubah menjadi `'nonaktif'`.
- Fungsi: Memverifikasi hook model (seperti `static::deleting(...)` atau observer di `User`) yang memperbarui status relasi `penyewa` ketika user di-soft delete.
- Kegunaan: Menjaga konsistensi agar tidak ada record `Penyewa` berstatus `'aktif'` (yang nanti ikut terhitung sebagai penghuni atau ditagih cron billing) padahal akun `User`-nya sudah dihapus.
- Manfaat & Dampak: Karena diuji lewat `$user->delete()`, kontrak berlaku di semua jalur penghapusan (controller, command, maupun tinker), bukan hanya di satu endpoint.

#### Baris 253-313: Force delete reservasi berstatus `batal` beserta cascade `chat_messages`
```php
    /**
     * Test that deleting a cancelled reservation (status = batal) performs a force delete
     * instead of a soft delete, and cascades to delete related chat messages.
     */
    public function test_cancelled_reservasi_deletion_performs_force_delete_and_cascades_chats(): void
    {
        $admin = User::create([
            'nama' => 'Admin Test',
            'email' => 'admin.cancel.test@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567990',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '107-AUDIT',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        $user = User::create([
            'nama' => 'Penyewa Batal',
            'email' => 'batal@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567991',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $reservasi = Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'order_id' => 'REV-BATAL-TEST',
            'durasi_bulan' => 1,
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'total_harga' => 1000000,
            'status' => 'batal', // Cancelled status
        ]);

        $chat = \App\Models\ChatMessage::create([
            'reservasi_id' => $reservasi->id,
            'sender_id' => $user->id,
            'message' => 'Test chat message',
        ]);

        // Send delete request
        $response = $this->actingAs($admin)
            ->delete(route('admin.reservasi.destroy', $reservasi->id));

        $response->assertRedirect(route('admin.reservasi.index'));

        // Assert it is completely missing (force deleted), not soft deleted
        $this->assertDatabaseMissing('reservasi', ['id' => $reservasi->id]);
        $this->assertDatabaseMissing('chat_messages', ['id' => $chat->id]);
    }
}
```
- Arti: Membuat reservasi berstatus `'batal'` beserta satu `ChatMessage`, lalu admin mengirim `DELETE` ke `admin.reservasi.destroy`. Keduanya harus benar-benar hilang dari database (`assertDatabaseMissing`, bukan `assertSoftDeleted`).
- Fungsi: `Admin\ReservasiController::destroy` memeriksa apakah status reservasi adalah `'batal'`; jika ya, ia menjalankan `forceDelete()` sehingga baris fisik terhapus dan constraint `ON DELETE CASCADE` (atau penghapusan eksplisit di controller) ikut menghapus `chat_messages` terkait.
- Kegunaan: Membersihkan reservasi batal yang tidak punya nilai transaksi aktif agar tabel `reservasi` dan `chat_messages` tidak menumpuk sampah.
- Manfaat & Dampak: Perhatikan baris 290 memakai key `'durasi_bulan' => 1` (berbeda dari `'durasi' => 1` di baris 153); jika `durasi_bulan` tidak ada di `$fillable`, Eloquent diam-diam membuangnya dan mengandalkan nilai default kolom di DB. Juga `ChatMessage` di baris 297 ditulis memakai FQCN `\App\Models\ChatMessage` padahal sudah diimpor di baris 10.

**Catatan Baris Kritis**
- Baris 246-250: Saat `$user->delete()` mengubah `penyewa->status` menjadi `'nonaktif'`, test tidak memeriksa apakah `$kamar->status` ikut dikembalikan ke `'tersedia'` (karena kamar fixture memang sudah `'tersedia'`). Jika kamar awal `'terisi'`, perilaku pelepasan kamar belum teruji di sini.
- Baris 290: Key `'durasi_bulan' => 1` tidak konsisten dengan `'durasi' => 1` di baris 153 (dan tanpa `'tipe_sewa'`), sehingga mengandalkan mass-assignment ignore atau default kolom migrasi.

---

## `tests/Feature/SoftDeletesTest.php` (160 baris)

**Konteks File**
File ini adalah suite pengujian dasar fitur `SoftDeletes` yang berpasangan dengan `SoftDeletesAuditTest`. Ada tiga skenario yang dicek: soft delete sekaligus `restore()` pada model `Kamar`, penghapusan penyewa beserta user-nya lewat `admin.penyewa.destroy` sambil melepas `nik`, `email`, dan `no_hp` memakai suffix `_deleted_`, serta soft delete pada model `Reservasi`.

### Bedah Per Baris / Blok Kode

#### Baris 1-37: Soft delete dan restore pada model `Kamar`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Reservasi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class SoftDeletesTest extends TestCase
{
    use RefreshDatabase;

    public function test_kamar_can_be_soft_deleted_and_restored(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'A101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 15,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
        ]);

        $kamar->delete();

        $this->assertSoftDeleted('kamar', ['id' => $kamar->id]);

        $kamar->restore();

        $this->assertDatabaseHas('kamar', [
            'id' => $kamar->id,
            'deleted_at' => null,
        ]);
    }
```
- Arti: Membuat kamar `A101`, memanggil `$kamar->delete()`, mengecek `deleted_at` terisi lewat `assertSoftDeleted`, lalu memanggil `$kamar->restore()` dan memastikan `deleted_at` kembali `null`.
- Fungsi: Menguji langsung trait `Illuminate\Database\Eloquent\SoftDeletes` pada model `Kamar` serta keberadaan kolom `deleted_at` pada tabel `kamar`.
- Kegunaan: Memastikan penghapusan kamar di level model bersifat reversibel sehingga data yang tidak sengaja dihapus masih bisa dipulihkan.
- Manfaat & Dampak: Kalau trait `SoftDeletes` tidak sengaja terlepas dari `Kamar`, `$kamar->delete()` akan melakukan hard delete dan `assertSoftDeleted()` langsung gagal.

#### Baris 39-120: Penghapusan penyewa dan user oleh admin dengan suffix release
```php
    public function test_penyewa_and_user_can_be_soft_deleted_with_suffix_release(): void
    {
        $admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567890',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => 'A102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 15,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
        ]);

        $user = User::create([
            'nama' => 'Rudi',
            'email' => 'rudi@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081223344556',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'status' => 'aktif',
            'nama_wali' => 'Wali Rudi',
            'no_wali' => '081223344557',
        ]);

        // Simulasikan penghapusan lewat PenyewaController destroy
        $response = $this->actingAs($admin)
            ->delete(route('admin.penyewa.destroy', $penyewa));

        $response->assertRedirect(route('admin.penyewa.index'));
        $response->assertSessionHas('success');

        // Pastikan keduanya ter-soft delete
        $this->assertSoftDeleted('penyewa', ['id' => $penyewa->id]);
        $this->assertSoftDeleted('users', ['id' => $user->id]);

        // Refresh model untuk mendapatkan data yang ter-update
        $deletedPenyewa = Penyewa::withTrashed()->find($penyewa->id);
        $deletedUser = User::withTrashed()->find($user->id);

        // Pastikan NIK, email, dan no_hp ditambahkan suffix _deleted_
        $this->assertStringContainsString('_deleted_', $deletedPenyewa->nik);
        $this->assertStringContainsString('_deleted_', $deletedUser->email);
        $this->assertStringContainsString('_deleted_', $deletedUser->no_hp);

        // Verifikasi bahwa data asli sekarang bebas untuk didaftarkan ulang
        $newUser = User::create([
            'nama' => 'Rudi Baru',
            'email' => 'rudi@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081223344556',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $newPenyewa = Penyewa::create([
            'user_id' => $newUser->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'status' => 'aktif',
            'nama_wali' => 'Wali Rudi',
            'no_wali' => '081223344557',
        ]);

        $this->assertDatabaseHas('penyewa', ['id' => $newPenyewa->id]);
        $this->assertDatabaseHas('users', ['id' => $newUser->id]);
    }
```
- Arti: Admin menghapus `Penyewa` (`Rudi`) lewat `admin.penyewa.destroy`. Test memastikan baik baris `penyewa` maupun `users` ikut di-soft delete, kolom unik `nik`, `email`, dan `no_hp` masing-masing diberi suffix `'_deleted_'`, lalu pendaftaran ulang `User` dan `Penyewa` baru dengan `email`, `no_hp`, dan `nik` yang persis sama berhasil masuk ke database.
- Fungsi: Melengkapi `SoftDeletesAuditTest` (yang hanya menguji self-delete `User` via `profile.destroy` dan hapus `Kamar`) dengan jalur penghapusan oleh admin via `Admin\PenyewaController::destroy` yang menyentuh kolom `nik` sekaligus `email` dan `no_hp`.
- Kegunaan: Jika seorang penghuni keluar lalu datanya dihapus admin, suatu hari ia bisa mendaftar ulang dengan KTP, email, dan nomor HP yang sama tanpa mentok error duplicate entry.
- Manfaat & Dampak: Pastikan panjang kolom `nik` di migrasi memang cukup menampung 16 digit plus suffix `_deleted_<timestamp>` (kalau suatu saat `nik` dipersempit jadi `VARCHAR(16)`, operasi delete ini bakal gagal truncation di MySQL strict mode).

#### Baris 122-160: Soft delete pada model `Reservasi` dan komentar penutup
```php
    public function test_reservasi_can_be_soft_deleted(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'A103',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 15,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
        ]);

        $user = User::create([
            'nama' => 'Budi',
            'email' => 'budi@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '081223344558',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $reservasi = Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => now()->toDateString(),
            'tanggal_selesai' => now()->addMonth()->toDateString(),
            'durasi' => 1,
            'total_harga' => 1500000,
            'status' => 'pending',
            'is_dp' => false,
        ]);

        $reservasi->delete();

        $this->assertSoftDeleted('reservasi', ['id' => $reservasi->id]);
    }
}

// Audit Integrity: Ensure soft delete cascade preserves historical transaction records.
```
- Arti: Membuat `Reservasi` berstatus `'pending'`, memanggil `$reservasi->delete()`, dan memastikan barisnya di-soft delete di tabel `reservasi`. Baris 160 adalah komentar penutup satu baris.
- Fungsi: Mengonfirmasi model `Reservasi` memakai trait `SoftDeletes` secara default ketika dihapus lewat `delete()` (berbeda dari `forceDelete()` khusus status `'batal'` di controller).
- Kegunaan: Menjaga riwayat reservasi tidak hilang permanen saat dihapus secara standar.
- Manfaat & Dampak: Tidak seperti test `Kamar`, test ini tidak memanggil `restore()`, dan belum menguji perilaku `admin.reservasi.destroy` pada status selain `'batal'`.

**Catatan Baris Kritis**
- Baris 56 dan 80: Status kamar fixture di `test_penyewa_and_user_can_be_soft_deleted_with_suffix_release` diset `'tersedia'`, jadi tidak menguji apakah `admin.penyewa.destroy` mengembalikan kamar `'terisi'` menjadi `'tersedia'`.
- Baris 94: `nik` ditambah suffix `'_deleted_'`; bila skema MySQL strict membatasi `nik` ke 16 karakter, operasi update suffix akan melempar error panjang string.

---

## `tests/Feature/TenantProfileTest.php` (229 baris)

**Konteks File**
File ini menguji pengelolaan profil khusus penyewa (`penyewa.profile.edit`, `penyewa.profile.update`, `penyewa.profile.destroy`) serta aturan keamanan penghapusan akun penyewa (termasuk lewat `profile.destroy`). Cakupannya meliputi akses halaman oleh penyewa aktif maupun belum aktif, pembaruan data (`name` ke kolom `nama`), validasi email/no_hp duplikat dan format regex nomor HP Indonesia, pemblokiran hapus akun bila masih punya record `Penyewa` aktif atau `Reservasi`, dan keberhasilan hapus akun bila belum memiliki keduanya.

### Bedah Per Baris / Blok Kode

#### Baris 1-61: Namespace, impor, mocking HTTP, dan fixture di `setUp`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Reservasi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class TenantProfileTest extends TestCase
{
    use RefreshDatabase;

    private User $tenantUser;
    private User $otherUser;
    private Kamar $kamar;

    protected function setUp(): void
    {
        parent::setUp();

        // Prevent external WhatsApp notifications
        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'WhatsApp Mock Success',
            ], 200),
        ]);

        $this->kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        // Create a tenant user (starts with no active penyewa record, just role=penyewa)
        $this->tenantUser = User::create([
            'nama' => 'Penyewa Asli',
            'email' => 'penyewa.asli@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '081234567890',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $this->otherUser = User::create([
            'nama' => 'Penyewa Lain',
            'email' => 'penyewa.lain@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '081234567899',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Memalsukan panggilan `api.fonnte.com/*`, lalu membuat satu kamar (`102`) dan dua user ber-role `'penyewa'` (`$tenantUser` dan `$otherUser`) yang keduanya sengaja belum memiliki record di tabel `penyewa`.
- Fungsi: `RefreshDatabase` mereset DB tiap method. `Http::fake()` mencegah pengiriman WA bila ada event terkait pembuatan/penghapusan akun atau profil.
- Kegunaan: Memudahkan pengujian kedua kondisi penyewa: user baru/pending (tanpa memanggil `activateTenant`) dan penyewa aktif (dengan memanggil `activateTenant`).
- Manfaat & Dampak: `$otherUser` disediakan khusus untuk menguji penolakan duplikat `email` dan `no_hp`.

#### Baris 63-79: Helper private `activateTenant`
```php
    /**
     * Create tenant details (making the user an active tenant).
     */
    private function activateTenant(User $user): Penyewa
    {
        return Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => Carbon::now()->toDateString(),
            'nama_wali' => 'Wali Asli',
            'no_wali' => '081122334455',
            'deposit' => 200000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
        ]);
    }
```
- Arti: Helper private yang membuat baris `Penyewa` berstatus `'aktif'` untuk user yang diberikan pada `$this->kamar`.
- Fungsi: Mengembalikan instance `Penyewa` yang baru disimpan sehingga method pemanggil bisa mengubah status atau memakai ID-nya bila perlu.
- Kegunaan: Mengubah `$this->tenantUser` dari status calon penyewa menjadi penghuni aktif secara eksplisit di 5 dari 8 method test.
- Manfaat & Dampak: Lebih bersih daripada menaruh `Penyewa::create()` di `setUp()` lalu menghapusnya di test yang butuh user nonaktif. (Catatan: karena `nik` hardcoded `'1234567890123456'`, helper ini tidak boleh dipanggil untuk dua user sekaligus dalam satu method test bila kolom `nik` ber-constraint `UNIQUE`.)

#### Baris 81-104: Akses halaman edit profil oleh penyewa aktif dan belum aktif (2 test)
```php
    public function test_active_tenant_can_access_profile_edit_page(): void
    {
        $this->activateTenant($this->tenantUser);

        $response = $this->actingAs($this->tenantUser)
            ->get(route('penyewa.profile.edit'));

        $response->assertStatus(200);
        $response->assertSee('Informasi Profil');
        $response->assertSee($this->tenantUser->email);
        $response->assertSee($this->tenantUser->no_hp);
    }

    public function test_inactive_or_pending_tenant_can_access_profile_edit_page(): void
    {
        // No activateTenant call - the user is pending/inactive
        $response = $this->actingAs($this->tenantUser)
            ->get(route('penyewa.profile.edit'));

        $response->assertStatus(200);
        $response->assertSee('Informasi Profil');
        $response->assertSee($this->tenantUser->email);
        $response->assertSee($this->tenantUser->no_hp);
    }
```
- Arti: Memastikan `penyewa.profile.edit` mengembalikan 200 dan menampilkan `'Informasi Profil'`, `email`, serta `no_hp` baik saat user sudah punya record `Penyewa` aktif maupun saat belum (pending/baru daftar).
- Fungsi: Membuktikan rute `penyewa.profile.edit` tidak terkunci oleh middleware `EnsureTenantIsActive` dan view `penyewa.kelola-akun` tidak error saat `$user->penyewa` bernilai `null`.
- Kegunaan: Calon penyewa yang baru mendaftar tetap harus bisa mengedit nama, email, nomor HP, atau kata sandinya sebelum resmi menjadi penghuni aktif.
- Manfaat & Dampak: Mencegah regresi jika rute profil penyewa tidak sengaja dipindahkan ke grup middleware `EnsureTenantIsActive`.

#### Baris 106-124: Pembaruan informasi profil penyewa
```php
    public function test_tenant_profile_information_can_be_updated(): void
    {
        $this->activateTenant($this->tenantUser);

        $response = $this->actingAs($this->tenantUser)
            ->patch(route('penyewa.profile.update'), [
                'name' => 'Nama Baru',
                'email' => 'baru@gmail.com',
                'no_hp' => '089876543210',
            ]);

        $response->assertSessionHasNoErrors();
        $response->assertRedirect(route('penyewa.profile.edit'));

        $this->tenantUser->refresh();
        $this->assertEquals('Nama Baru', $this->tenantUser->nama);
        $this->assertEquals('baru@gmail.com', $this->tenantUser->email);
        $this->assertEquals('089876543210', $this->tenantUser->no_hp);
    }
```
- Arti: Penyewa aktif mengirim `PATCH` ke `penyewa.profile.update` membawa field `name`, `email`, dan `no_hp`. Test mengecek tidak ada error session, redirect kembali ke `penyewa.profile.edit`, serta kolom `nama`, `email`, dan `no_hp` di database berubah.
- Fungsi: Berbeda dengan `ProfileTest` baris 42 yang mengecek `$user->name`, baris 121 mengecek langsung kolom `$this->tenantUser->nama`, membuktikan input form `'name'` benar dipetakan ke kolom DB `'nama'`.
- Kegunaan: Memastikan penyewa bisa memperbarui data kontak pribadinya sendiri.
- Manfaat & Dampak: Menjaga sinkronisasi antara nama field input Breeze (`name`) dan skema kolom bahasa Indonesia (`nama`) di tabel `users`.

#### Baris 126-169: Validasi duplikat email/no_hp dan format regex `no_hp` (2 test)
```php
    public function test_tenant_profile_update_validation_fails_on_duplicate_email_or_no_hp(): void
    {
        $this->activateTenant($this->tenantUser);

        // Try using otherUser's email
        $response = $this->actingAs($this->tenantUser)
            ->from(route('penyewa.profile.edit'))
            ->patch(route('penyewa.profile.update'), [
                'name' => 'Nama Baru',
                'email' => $this->otherUser->email,
                'no_hp' => '089876543210',
            ]);

        $response->assertRedirect(route('penyewa.profile.edit'));
        $response->assertSessionHasErrors('email');

        // Try using otherUser's no_hp
        $response = $this->actingAs($this->tenantUser)
            ->from(route('penyewa.profile.edit'))
            ->patch(route('penyewa.profile.update'), [
                'name' => 'Nama Baru',
                'email' => 'baru@gmail.com',
                'no_hp' => $this->otherUser->no_hp,
            ]);

        $response->assertRedirect(route('penyewa.profile.edit'));
        $response->assertSessionHasErrors('no_hp');
    }

    public function test_tenant_profile_update_validation_fails_on_invalid_no_hp_format(): void
    {
        $this->activateTenant($this->tenantUser);

        $response = $this->actingAs($this->tenantUser)
            ->from(route('penyewa.profile.edit'))
            ->patch(route('penyewa.profile.update'), [
                'name' => 'Nama Baru',
                'email' => 'baru@gmail.com',
                'no_hp' => '12345678', // Invalid Indonesian WhatsApp regex format
            ]);

        $response->assertRedirect(route('penyewa.profile.edit'));
        $response->assertSessionHasErrors('no_hp');
    }
```
- Arti: Test pertama mencoba memakai `email` milik `$otherUser` (harus error di `email`), lalu mencoba memakai `no_hp` milik `$otherUser` (harus error di `no_hp`). Test kedua memasukkan `'12345678'` (tidak diawali `08` atau `628` dan terlalu pendek) dan memastikan error validasi muncul di `no_hp`.
- Fungsi: `ProfileUpdateRequest` menjalankan aturan `Rule::unique(User::class)->ignore($user->id)` pada `email` dan `no_hp`, serta regex/rule nomor WhatsApp Indonesia pada `no_hp`.
- Kegunaan: Mencegah satu nomor WA atau email dipakai dua akun sekaligus (yang akan membingungkan login dan pengiriman notifikasi tagihan) serta menolak nomor HP asal-asalan.
- Manfaat & Dampak: Karena request kedua memakai `email` baru `'baru@gmail.com'` (bukan milik `$otherUser`), error `no_hp` diuji secara bersih tanpa bercampur error `email`.

#### Baris 171-229: Aturan penghapusan akun penyewa (3 test)
```php
    public function test_tenant_cannot_delete_account_if_has_active_tenant_record(): void
    {
        $this->activateTenant($this->tenantUser);

        $response = $this->actingAs($this->tenantUser)
            ->from(route('penyewa.profile.edit'))
            ->delete(route('penyewa.profile.destroy'), [
                'password' => 'password123',
            ]);

        $response->assertRedirect(route('penyewa.profile.edit'));
        $response->assertSessionHasErrorsIn('userDeletion', 'password');

        $this->assertNotNull($this->tenantUser->fresh());
    }

    public function test_tenant_cannot_delete_account_if_has_reservations(): void
    {
        // User has no active tenancy but has a reservation record
        Reservasi::create([
            'user_id' => $this->tenantUser->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => Carbon::now()->toDateString(),
            'tanggal_selesai' => Carbon::now()->addMonth()->toDateString(),
            'durasi' => 1,
            'total_harga' => 1000000,
            'status' => 'pending',
            'is_dp' => false,
        ]);

        $response = $this->actingAs($this->tenantUser)
            ->from(route('profile.edit'))
            ->delete(route('profile.destroy'), [
                'password' => 'password123',
            ]);

        $response->assertRedirect(route('profile.edit'));
        $response->assertSessionHasErrorsIn('userDeletion', 'password');

        $this->assertNotNull($this->tenantUser->fresh());
    }

    public function test_registered_user_without_rentals_or_reservations_can_delete_account(): void
    {
        // Log in without activating tenant details or reservations
        $response = $this->actingAs($this->tenantUser)
            ->from(route('profile.edit'))
            ->delete(route('profile.destroy'), [
                'password' => 'password123',
            ]);

        $response->assertSessionHasNoErrors();
        $response->assertRedirect('/');

        $this->assertGuest();
        $this->assertNull(User::find($this->tenantUser->id));
    }
}
```
- Arti: Tiga skenario penghapusan akun penyewa memakai password benar `'password123'`. Pertama, penyewa yang punya record `Penyewa` aktif ditolak (redirect balik dengan error di bag `userDeletion` pada key `password`, user tetap ada). Kedua, user tanpa record `Penyewa` tetapi punya `Reservasi` berstatus `'pending'` juga ditolak dengan cara yang sama. Ketiga, user yang tidak punya sewa maupun reservasi berhasil menghapus akun, keluar dari sesi (`assertGuest()`), dan diarahkan ke `/`.
- Fungsi: `ProfileController::destroy` mengecek ketergantungan kontrak aktif dan reservasi sebelum menghapus akun. Karena `penyewa.profile.destroy` (test 1) dan `profile.destroy` (test 2 dan 3) mengarah ke controller yang sama, kedua endpoint mematuhi penjagaan ini.
- Kegunaan: Mencegah penghuni aktif atau calon penghuni yang masih punya reservasi menghapus akunnya sendiri secara sepihak untuk menghindari tagihan atau memutus transaksi berjalan.
- Manfaat & Dampak: Pengujian memakai error bag `userDeletion` dan key `password` agar pesan penolakan tampil tepat di modal konfirmasi hapus akun. Catatan: tidak ada pengecekan teks pesan error-nya secara spesifik, sehingga secara teoritis test 1 dan 2 tidak bisa membedakan error "akun masih aktif" dari error "password salah" jika suatu saat password fixture berubah atau logika berubah (meski test 3 dengan `'password123'` membuktikan password tersebut benar).

**Catatan Baris Kritis**
- Baris 71: `activateTenant()` memakai `nik` hardcoded `'1234567890123456'`; aman selama hanya dipanggil sekali per test, tetapi akan bentrok jika dipakai untuk dua user dalam satu skenario.
- Baris 182 dan 209: `assertSessionHasErrorsIn('userDeletion', 'password')` hanya mengecek keberadaan key `'password'` di error bag tanpa memeriksa isi teks pesan error, sehingga error "password salah" dan error "masih memiliki sewa/reservasi aktif" menghasilkan sinyal assertion yang identik.
- Baris 190-200: Hanya menguji reservasi berstatus `'pending'`; belum jelas dari test ini apakah user yang hanya memiliki reservasi `'batal'` atau `'selesai'` juga diblokir atau diizinkan menghapus akun.
