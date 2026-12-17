[Kembali ke indeks master tests/](../kode-tests.md)

# Bedah kode Klaster 05: feature tests bisnis inti, reservasi, Midtrans, billing, kamar, lifecycle, dan console commands

Klaster ini memuat 18 file feature test di bawah `tests/Feature/` dengan total 5.456 baris kode PHP. Cakupannya langsung menyentuh aturan bisnis utama `asri-boarding-house`: penagihan otomatis bulanan, denda keterlambatan, webhook pembayaran Midtrans, alur reservasi berbasis event, ketersediaan kamar, transisi serta checkout penyewa, mesin notifikasi WhatsApp, hingga perintah Artisan untuk perawatan database.

## `tests/Feature/BusinessPolicyEnforcementTest.php` (876 baris)

**Konteks File**
File ini menjadi jaring pengaman paling padat untuk kebijakan bisnis harian di `asri-boarding-house`. PHPUnit menjalankannya memakai database uji yang selalu di-reset lewat `RefreshDatabase`, dan isinya berinteraksi langsung dengan perintah Artisan (`tagihan:proses-keterlambatan`, `tagihan:generate-bulanan`), controller admin serta penyewa, webhook `api.midtrans.callback`, empat listener tagihan, dan `NotifikasiService`.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Namespace dan daftar import
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Models\Reservasi;
use App\Events\ReminderPenyewa;
use App\Events\NotifikasiWali;
use App\Events\DendaDikenakan;
use App\Events\TagihanDibuat;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Config;
use Tests\TestCase;
```
- Arti: Mendeklarasikan file berada di namespace `Tests\Feature` lalu memanggil semua model, event, facade, dan kelas dasar `TestCase` yang akan dipakai sepanjang pengujian.
- Fungsi: Autoloader Composer memetakan nama kelas pendek ke file aslinya ketika PHPUnit memuat kelas ini.
- Kegunaan: Mempermudah pembuatan fixture data kost (kamar, user, penyewa, tagihan, pembayaran), pemalsuan HTTP/event, serta manipulasi tanggal simulasi memakai `Carbon`.
- Manfaat & Dampak: Daftar `use` yang rapi membuat isi test lebih mudah dibaca. Ada satu catatan kecil: `App\Models\Reservasi` di baris 10 sebenarnya tidak dipanggil langsung di dalam kelas ini, sedangkan beberapa kelas lain di bawah (seperti `Queue`, `Mail`, `UploadedFile`, dan `Pengeluaran`) justru dipanggil memakai fully-qualified name inline. Menghapus `Reservasi` tidak merusak test, tetapi menyelaraskan import akan menjaga konsistensi kode.

#### Baris 22-28: Deklarasi kelas, trait database, dan properti bersama
```php
class BusinessPolicyEnforcementTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private Kamar $kamar;
```
- Arti: Membuat kelas test `BusinessPolicyEnforcementTest` turunan `Tests\TestCase`, mengaktifkan reset database otomatis, dan menyiapkan dua properti bertipe `User` dan `Kamar`.
- Fungsi: `RefreshDatabase` menjalankan migrasi sebelum suite dimulai dan membungkus tiap method test dalam transaksi (atau me-refresh ulang tabel tergantung driver) agar data antar-test tidak saling bocor.
- Kegunaan: Menyimpan akun admin default dan satu kamar standar (`101`) yang berulang kali dipakai oleh hampir seluruh skenario kebijakan bisnis.
- Manfaat & Dampak: Jika `RefreshDatabase` dilepas, test kedua bakal langsung tumbang karena konflik kolom unik seperti email `admin@example.com` atau nomor kamar `101`. Properti bertipe (`private User $admin`) juga memberi jaminan tipe sejak awal sebelum eksekusi berlanjut jauh.

#### Baris 29-62: Isolasi API eksternal dan fixture dasar di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();

        // Prevent external HTTP requests
        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan berhasil diisolasikan oleh Anti-Gravity Guard (HP Fisik Aman)',
            ], 200),
            'app.sandbox.midtrans.com/*' => Http::response(['token' => 'fake_midtrans_snap_token_123'], 200),
            'app.midtrans.com/*' => Http::response(['token' => 'fake_midtrans_snap_token_123'], 200),
        ]);

        Config::set('midtrans.server_key', 'test_midtrans_server_key');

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
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);
    }
```
- Arti: Menyiapkan lingkungan uji bersih sebelum setiap method `test_*` dijalankan.
- Fungsi: Memanggil `parent::setUp()` untuk booting aplikasi Laravel, mencegat seluruh request HTTP ke Fonnte dan Midtrans (baik sandbox maupun production) agar mengembalikan respons JSON 200 palsu, menyetel `midtrans.server_key` menjadi string uji tetap, lalu menyisipkan satu baris `users` berperan `admin` dan satu baris `kamar` bernomor `101` seharga `1000000` per bulan.
- Kegunaan: Mencegah suite test mengirim pesan WhatsApp betulan ke nomor HP fisik atau membuat transaksi sungguhan di Midtrans saat developer menjalankan `php artisan test`.
- Manfaat & Dampak: Jika `Http::fake` dihapus dan token asli ada di `.env`, setiap test bisa memicu notifikasi WA nyasar dan membuat test lambat atau gagal saat offline. Penetapan `midtrans.server_key` di baris 43 juga mengunci input untuk perhitungan SHA-512 pada test webhook di bawah.

#### Baris 64-91: Helper privat `createTenant()`
```php
    /**
     * Helper to create a user and a tenant.
     */
    private function createTenant(string $email = 'tenant@example.com', string $noHp = '081234567892', string $nik = '1234567890123456'): Penyewa
    {
        $user = User::create([
            'nama' => 'Penyewa Dummy',
            'email' => $email,
            'password' => bcrypt('password'),
            'no_hp' => $noHp,
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        return Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $this->kamar->id,
            'nik' => $nik,
            'tanggal_masuk' => Carbon::now()->toDateString(),
            'nama_wali' => 'Wali Dummy',
            'no_wali' => '081122334455',
            'deposit' => 200000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);
    }
```
- Arti: Fungsi bantu internal untuk membuat sepasang akun `User` (role `penyewa`) dan profil `Penyewa` aktif di kamar `101`.
- Fungsi: Menjalankan dua operasi `INSERT` Eloquent berurutan, memasang relasi `user_id` dan `kamar_id`, lalu mengembalikan instance `Penyewa`. Parameter `email`, `noHp`, dan `nik` diberi nilai default tetapi bisa dioverride jika satu test butuh beberapa penyewa sekaligus.
- Kegunaan: Menghindari penulisan ulang 20 baris payload `User::create` dan `Penyewa::create` di sembilan test berbeda.
- Manfaat & Dampak: Nilai default `deposit` sebesar `200000`, `tipe_sewa` bernilai `bulanan`, dan `tanggal_billing` pada angka `1` menjadi asumsi bersama bagi banyak assertion di file ini. Mengubah `deposit` default misalnya akan langsung menggagalkan `test_deposit_recording` dan `test_tenant_checkout_with_deposit_deduction_and_expense_recording`.

#### Baris 93-123: Setup uji mesin denda keterlambatan
```php
    /**
     * Kebijakan Baru: Mesin Denda Kalender & Idempotency Guard (Anti Double-Denda Harian)
     */
    public function test_graduated_late_engine_and_delay_tracking(): void
    {
        Event::fake([
            ReminderPenyewa::class,
            NotifikasiWali::class,
            DendaDikenakan::class
        ]);

        $penyewa = $this->createTenant();

        // Set baseline date: 1 Juni 2026
        Carbon::setTestNow(Carbon::parse('2026-06-01 00:00:00'));

        // Buat tagihan pending dengan bulan_keterlambatan = 0
        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-TEST-LATE-1',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'nominal_denda' => 0,
            'bulan_keterlambatan' => 0,
            'status' => 'pending'
        ]);
```
- Arti: Memulai test mesin denda kalender dengan membungkam tiga event notifikasi dan membekukan jam sistem ke 1 Juni 2026.
- Fungsi: `Event::fake([...])` hanya memalsukan tiga event yang didaftarkan (sehingga event Eloquent internal seperti `Observer` pada `Penyewa` atau `Tagihan` tetap hidup). `Carbon::setTestNow` membuat semua pemanggilan `now()` dan `Carbon::today()` mengembalikan 1 Juni 2026, lalu menyisipkan tagihan `pending` senilai `1000000` dengan jatuh tempo 10 Juni 2026.
- Kegunaan: Menguji perilaku `tagihan:proses-keterlambatan` secara deterministik tanpa tergantung tanggal komputer saat test dijalankan.
- Manfaat & Dampak: Pemalsuan event secara selektif (memakai array) itu sengaja dilakukan; jika diganti `Event::fake()` tanpa argumen, seluruh Eloquent model event ikut mati dan efek samping seperti perubahan status kamar bisa ikut terlewati.

#### Baris 124-158: Simulasi masa keringanan (Bulan 1) dan denda 5% (Bulan 2)
```php
        // --- BULAN 1: MASA KERINGANAN (Bulan Berjalan Yang Sama) ---
        // Simulasikan melewati jatuh tempo tetapi masih di bulan Juni (11 Juni 2026)
        Carbon::setTestNow(Carbon::parse('2026-06-11 00:00:00'));

        // Jalankan Late Engine
        $this->artisan('tagihan:proses-keterlambatan');

        $tagihan->refresh();

        // Assert denda tetap 0, status berubah jadi 'terlambat', event ReminderPenyewa terpicu, bulan_keterlambatan = 1
        $this->assertEquals(0, (float)$tagihan->nominal_denda);
        $this->assertEquals('terlambat', $tagihan->status);
        $this->assertEquals(1, $tagihan->bulan_keterlambatan);
        Event::assertDispatched(ReminderPenyewa::class, function ($event) use ($tagihan) {
            return $event->tagihan->id === $tagihan->id;
        });

        // --- BULAN 2: PENEGAKAN DENDA DI BULAN BERIKUTNYA ---
        // Majukan waktu ke bulan berikutnya (1 Juli 2026)
        Carbon::setTestNow(Carbon::parse('2026-07-01 00:00:00'));

        // Jalankan Late Engine
        $this->artisan('tagihan:proses-keterlambatan');

        $tagihan->refresh();

        // Assert denda flat 5% langsung diberlakukan, nominal_total terupdate, status tetap 'terlambat', event DendaDikenakan terpicu
        $this->assertEquals(50000, (float)$tagihan->nominal_denda);
        $this->assertEquals(1050000, (float)$tagihan->nominal_total);
        $this->assertEquals('terlambat', $tagihan->status);
        $this->assertEquals(3, $tagihan->bulan_keterlambatan);
        Event::assertDispatched(DendaDikenakan::class, function ($event) use ($tagihan) {
            return $event->tagihan->id === $tagihan->id;
        });
```
- Arti: Memajukan waktu ke 11 Juni (lewat jatuh tempo sehari, masih bulan yang sama) lalu ke 1 Juli (berganti bulan kalender) sambil menjalankan perintah keterlambatan di masing-masing titik.
- Fungsi: Mengeksekusi `tagihan:proses-keterlambatan`, memuat ulang baris `$tagihan` dari database dengan `refresh()`, lalu memverifikasi nilai denda, total, status, `bulan_keterlambatan`, serta event yang ditembakkan.
- Kegunaan: Memverifikasi aturan bisnis bahwa keterlambatan di bulan berjalan masih mendapat masa keringanan (denda `0`, hanya memicu `ReminderPenyewa`), sedangkan masuk bulan berikutnya langsung kena denda flat 5% (`50000`) dan memicu `DendaDikenakan`.
- Manfaat & Dampak: Perhatikan baris 154: `bulan_keterlambatan` melompat dari `1` langsung ke `3` (level eskalasi denda) begitu melewati ganti bulan. Tanpa assertion ini, perubahan kecil pada rumus status keterlambatan bisa membuat penyewa langsung didenda di tanggal 11 atau malah tidak pernah masuk tahap denda.

#### Baris 159-184: Cek idempotency guard hari berikutnya dan reset waktu
```php
        // --- HARI BERIKUTNYA (IDEMPOTENCY GUARD CHECK) ---
        // Majukan waktu 1 hari (2 Juli 2026)
        Carbon::setTestNow(Carbon::parse('2026-07-02 00:00:00'));

        // Reset fake events untuk melacak event baru
        Event::fake([
            ReminderPenyewa::class,
            DendaDikenakan::class
        ]);

        // Jalankan Late Engine kembali
        $this->artisan('tagihan:proses-keterlambatan');

        $tagihan->refresh();

        // Assert denda tidak bertambah (tetap 50,000 / 5%), nominal_total tidak bertambah, event ReminderPenyewa terpicu untuk notifikasi berkala
        $this->assertEquals(50000, (float)$tagihan->nominal_denda);
        $this->assertEquals(1050000, (float)$tagihan->nominal_total);
        Event::assertNotDispatched(DendaDikenakan::class);
        Event::assertDispatched(ReminderPenyewa::class, function ($event) use ($tagihan) {
            return $event->tagihan->id === $tagihan->id;
        });

        // Reset time
        Carbon::setTestNow();
    }
```
- Arti: Memastikan cron harian yang berjalan lagi pada 2 Juli tidak menumpuk denda kedua kali.
- Fungsi: Memanggil ulang `Event::fake` untuk mengosongkan catatan dispatch sebelumnya, menjalankan `tagihan:proses-keterlambatan` sekali lagi, mengecek `nominal_denda` tetap `50000`, `DendaDikenakan` tidak dipicu lagi, tetapi `ReminderPenyewa` tetap terkirim. Terakhir `Carbon::setTestNow()` mengembalikan jam ke waktu nyata.
- Kegunaan: Mengawal skenario produksi saat cron job berjalan tiap hari atau terpaksa dijalankan ulang secara manual oleh admin.
- Manfaat & Dampak: Tanpa guard idempotency ini, denda penyewa bisa membengkak 50 ribu setiap hari sepanjang bulan Juli. Reset `Carbon::setTestNow()` juga wajib supaya test lain yang dijalankan setelahnya tidak ikut terjebak di tanggal 2 Juli 2026.

#### Baris 186-254: Validasi data wali wajib saat input penyewa manual
```php
    public function test_mandatory_guardian_data_for_manual_tenant(): void
    {
        // 1. Missing nama_wali
        $payloadNoNamaWali = [
            'nama' => 'Penyewa Manual A',
            'email' => 'manual.a@example.com',
            // ... field nik, kamar_id, tanggal_masuk, no_wali, deposit, tipe_sewa, durasi
            'durasi' => 3,
        ];

        $response1 = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), $payloadNoNamaWali);

        $response1->assertStatus(302); // Redirect back due to validation error
        $response1->assertSessionHasErrors(['nama_wali']);
        $this->assertDatabaseMissing('users', ['email' => 'manual.a@example.com']);

        // 2. Missing no_wali (baris 212-231): sama seperti kasus 1, tanpa key 'no_wali'
        //    assertStatus(302), assertSessionHasErrors(['no_wali']), assertDatabaseMissing('users', ...)

        // 3. Successful manual tenant creation when fields are complete (baris 233-253)
        $response3 = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), $payloadComplete);

        $response3->assertRedirect(route('admin.penyewa.index'));
        $this->assertDatabaseHas('users', ['email' => 'manual.c@example.com']);
        $this->assertDatabaseHas('penyewa', ['nik' => '1234567890123453', 'nama_wali' => 'Nama Wali C']);
    }
```
- Arti: Menguji tiga pengiriman form POST ke `admin.penyewa.store` atas nama admin: tanpa `nama_wali` (baris 191-210), tanpa `no_wali` (baris 212-231), dan lengkap dengan keduanya (baris 233-253).
- Fungsi: `actingAs($this->admin)` melogin-kan sesi admin, lalu mengirim array payload form. Pada dua kasus gagal, test mengecek redirect 302, keberadaan error validasi di session, dan bahwa tidak ada baris `users` yatim yang sempat tersimpan. Pada kasus ketiga, test mengecek redirect ke `admin.penyewa.index` serta tersimpannya record di tabel `users` dan `penyewa`.
- Kegunaan: Menjaga kebijakan bahwa setiap penghuni wajib punya kontak darurat/wali sejak hari pertama didaftarkan secara manual oleh admin.
- Manfaat & Dampak: Pengecekan `assertDatabaseMissing('users', ...)` memverifikasi validasi terjadi sebelum proses transaksi pembuatan akun dimulai, sehingga tidak meninggalkan akun `User` tanpa profil `Penyewa`.

#### Baris 256-362: Siklus tagihan serentak tanggal 1 dan jatuh tempo tanggal 10
```php
    public function test_monthly_billing_cycle_and_due_date(): void
    {
        Event::fake([TagihanDibuat::class]);

        // User A enters on June 5th (bulanan, baris 263-283)
        // User B enters on June 25th (bulanan, baris 285-305)
        // User C enters on June 28th (harian, durasi 5, baris 307-327)

        // Set cron execution date to July 1st, at 00:05
        Carbon::setTestNow(Carbon::parse('2026-07-01 00:05:00'));

        // Run auto-billing cron
        $this->artisan('tagihan:generate-bulanan');

        // Query tagihan periode 7/2026 untuk penyewa A, B, dan C (baris 335-349)
        $this->assertNotNull($tagihanA);
        $this->assertNotNull($tagihanB);
        $this->assertNull($tagihanC); // User C (harian) should not have an auto-generated monthly tagihan

        // Assert due date is locked to July 10, 2026 for both
        $this->assertEquals('2026-07-10', $tagihanA->tanggal_jatuh_tempo->toDateString());
        $this->assertEquals('2026-07-10', $tagihanB->tanggal_jatuh_tempo->toDateString());

        Event::assertDispatched(TagihanDibuat::class, 2);

        Carbon::setTestNow();
    }
```
- Arti: Membuat tiga penyewa dengan tanggal masuk berbeda di bulan Juni (User A tanggal 5 bulanan, User B tanggal 25 bulanan, User C tanggal 28 harian), lalu memutar jam ke 1 Juli 00:05 dan menjalankan `tagihan:generate-bulanan`.
- Fungsi: Mengecek hasil query tabel `tagihan` untuk periode bulan 7 tahun 2026. User A dan B harus sama-sama mendapatkan tagihan dengan `tanggal_jatuh_tempo` tepat `2026-07-10`, User C tidak boleh dibuatkan tagihan, dan `TagihanDibuat` hanya ditembak tepat 2 kali.
- Kegunaan: Mengunci kebijakan bahwa sistem memakai siklus tagihan serentak per tanggal 1 (bukan tanggal masuk masing-masing penyewa) dengan tenggat seragam tanggal 10.
- Manfaat & Dampak: Kalau suatu saat ada developer yang iseng menghitung jatuh tempo dari `tanggal_masuk + 10 hari`, test ini langsung gagal dan menangkap regresinya. Perlu diperhatikan ketiga penyewa di sini menempel pada `$this->kamar->id` yang sama, karena test menyisipkan langsung lewat `Penyewa::create()` tanpa melewati validasi ketersediaan kamar.

#### Baris 364-428: Opsi pembayaran tunai (cash) dan webhook Midtrans
```php
    public function test_payment_options_cash_and_midtrans(): void
    {
        $penyewa = $this->createTenant();

        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-PAY-OPTION-1',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'pending'
        ]);

        // Path A: Admin confirms Cash payment
        $responseCash = $this->actingAs($this->admin)
            ->post(route('admin.tagihan.konfirmasiCash', $tagihan->id), [
                'catatan' => 'Cash received.'
            ]);

        $responseCash->assertRedirect();
        $tagihan->refresh();
        $this->assertEquals('lunas', $tagihan->status);
        $this->assertEquals('cash', $tagihan->metode_pembayaran);
        $this->assertDatabaseHas('pembayaran', [
            'tagihan_id' => $tagihan->id,
            'payment_type' => 'cash',
            'nominal' => 1000000
        ]);

        // Reset tagihan to pending for Path B
        $tagihan->update(['status' => 'pending', 'metode_pembayaran' => null]);
        Pembayaran::where('tagihan_id', $tagihan->id)->delete();

        // Path B: Midtrans Webhook Callback
        $orderId = $tagihan->order_id;
        $signature = hash('sha512', $orderId . '200' . '1000000' . config('midtrans.server_key'));

        $payloadMidtrans = [
            'order_id' => $orderId,
            'status_code' => '200',
            'gross_amount' => '1000000',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'bank_transfer',
            'transaction_id' => 'tx-midtrans-test-111'
        ];

        $responseMidtrans = $this->postJson(route('api.midtrans.callback'), $payloadMidtrans);
        $responseMidtrans->assertStatus(200);

        $tagihan->refresh();
        $this->assertEquals('lunas', $tagihan->status);
        $this->assertEquals('midtrans', $tagihan->metode_pembayaran);
        $this->assertDatabaseHas('pembayaran', [
            'tagihan_id' => $tagihan->id,
            'payment_type' => 'bank_transfer',
            'nominal' => 1000000
        ]);
    }
```
- Arti: Menguji dua jalur pelunasan untuk satu tagihan yang sama: konfirmasi tunai oleh admin, lalu di-reset dan dibayar ulang via callback JSON Midtrans.
- Fungsi: Path A mengirim POST ke `admin.tagihan.konfirmasiCash` dan memeriksa status `lunas`, metode `cash`, serta entri baru di tabel `pembayaran`. Setelah mereset kolom status dan menghapus baris `pembayaran`, Path B menghitung `signature_key` memakai SHA-512 dari gabungan `order_id + status_code + gross_amount + server_key`, lalu mengirim POST JSON ke `api.midtrans.callback` dengan status `settlement`.
- Kegunaan: Memastikan kedua saluran pembayaran resmi di aplikasi benar-benar melunasi tagihan dan mencatat histori transaksi dengan label `metode_pembayaran` dan `payment_type` yang tepat.
- Manfaat & Dampak: Rumus signature di baris 405 mencerminkan spesifikasi resmi Midtrans. Jika format verifikasi signature di controller diubah (misalnya memaksa `.00` pada `gross_amount`), test ini akan langsung memperingatkan developer.

#### Baris 430-453: Status kamar tetap `terisi` saat penyewa checkout
```php
    /**
     * Kebijakan 6: Status Kamar Saat Penyewa Keluar (Kamar TETAP "terisi")
     */
    public function test_room_status_remains_occupied_on_checkout(): void
    {
        $penyewa = $this->createTenant();

        // Verify room is occupied when tenant is active
        $this->assertEquals('terisi', $this->kamar->refresh()->status);

        // Perform checkout
        $response = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.checkout.process', $penyewa->id), [
                'apakah_ada_kerusakan' => 0,
            ]);

        $response->assertRedirect();
        
        $penyewa->refresh();
        $this->assertEquals('nonaktif', $penyewa->status);

        // Assert Kamar status remains 'terisi' (requires manual admin action later)
        $this->assertEquals('terisi', $this->kamar->refresh()->status);
    }
```
- Arti: Mengonfirmasi bahwa saat penyewa checkout tanpa kerusakan, status penyewa berubah menjadi `nonaktif`, tetapi status kamar sengaja tidak otomatis kembali menjadi `tersedia`.
- Fungsi: Mengecek dulu bahwa saat penyewa baru dibuat, observer otomatis mengubah status kamar menjadi `terisi`. Setelah admin mengirim POST ke `admin.penyewa.checkout.process`, test memuat ulang kedua model dan membandingkan statusnya.
- Kegunaan: Mendukung SOP operasional kost di mana admin harus memeriksa dan membersihkan kamar dulu secara fisik sebelum membukanya kembali untuk reservasi publik.
- Manfaat & Dampak: Mencegah calon penyewa baru langsung memesan kamar yang baru saja ditinggalkan dan belum dibersihkan atau dicek kerusakannya.

#### Baris 455-462: Pencatatan deposit penyewa
```php
    /**
     * Kebijakan 7: Deposit is correctly recorded
     */
    public function test_deposit_recording(): void
    {
        $penyewa = $this->createTenant();
        $this->assertEquals(200000, (float)$penyewa->deposit);
    }
```
- Arti: Pengecekan paling singkat di file ini, sekadar memverifikasi kolom `deposit` tersimpan dengan angka `200000`.
- Fungsi: Memanggil `createTenant()` lalu membandingkan nilai casting `(float)$penyewa->deposit` terhadap `200000`.
- Kegunaan: Memastikan atribut `deposit` masuk ke `$fillable` model `Penyewa` dan tidak terpotong oleh mutator atau tipe kolom.
- Manfaat & Dampak: Karena hanya memanggil `Penyewa::create`, test ini tidak menguji alur form HTTP; jika validasi form menghilangkan field `deposit`, test ini tidak akan mendeteksinya (itu dijaga oleh test lain).

#### Baris 464-521: Batas minimum dan maksimum durasi sewa reservasi
```php
    public function test_rental_duration_limits(): void
    {
        $tenantUser = User::create([
            'nama' => 'Penyewa Reservasi',
            'email' => 'reservasi@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081299998811',
            'role' => 'penyewa',
        ]);

        // 1. Duration too short (0) -> assertStatus(302), assertSessionHasErrors(['durasi']) (baris 477-490)
        // 2. Duration too long (13 months, max is 12) -> assertStatus(302), assertSessionHasErrors(['durasi']) (baris 492-505)
        // 3. Valid duration (2 months) (baris 507-520)
        $payloadValid = [
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'durasi' => 2,
            'is_dp' => 0,
        ];

        $response3 = $this->actingAs($tenantUser)
            ->post(route('penyewa.reservasi.store'), $payloadValid);

        $response3->assertStatus(302);
        $response3->assertSessionHasNoErrors();
    }
```
- Arti: Menguji tiga nilai `durasi` pada form reservasi `penyewa.reservasi.store` untuk tipe sewa `bulanan`: `0` (ditolak), `13` (ditolak), dan `2` (diterima).
- Fungsi: Membuat user penyewa tanpa profil `Penyewa` aktif, lalu mengirim tiga request POST berturut-turut dengan `is_dp` bernilai `0` dan tanggal mulai hari ini.
- Kegunaan: Memastikan tidak ada user yang bisa membuat reservasi gratis 0 bulan atau mengunci kamar lebih dari satu tahun penuh (12 bulan).
- Manfaat & Dampak: Perhatikan baris 520 hanya mengecek `assertSessionHasNoErrors()`, bukan `assertDatabaseHas('reservasi', ...)`. Jika controller me-redirect karena `session('error')` lain tanpa error validasi field, test ini masih bisa hijau.

#### Baris 523-561: Wiring event tagihan ke queued jobs
```php
    public function test_billing_events_dispatch_queued_jobs(): void
    {
        \Illuminate\Support\Facades\Queue::fake();

        $penyewa = $this->createTenant();
        
        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-TEST-EVENTS',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'nominal_denda' => 0,
            'bulan_keterlambatan' => 0,
            'status' => 'pending'
        ]);

        // Execute listener handlers to test listener-to-job wiring
        (new \App\Listeners\HandleTagihanDibuat())->handle(new \App\Events\TagihanDibuat($tagihan));
        (new \App\Listeners\HandleReminderPenyewa())->handle(new \App\Events\ReminderPenyewa($tagihan));
        (new \App\Listeners\HandleNotifikasiWali())->handle(new \App\Events\NotifikasiWali($tagihan));
        (new \App\Listeners\HandleDendaDikenakan())->handle(new \App\Events\DendaDikenakan($tagihan));

        \Illuminate\Support\Facades\Queue::assertPushed(\App\Jobs\KirimNotifikasiTagihanJob::class, function ($job) use ($tagihan) {
            return $job->tagihan->id === $tagihan->id;
        });

        \Illuminate\Support\Facades\Queue::assertPushed(\App\Jobs\KirimReminderJatuhTempoJob::class, 2); // Dispatched by ReminderPenyewa and DendaDikenakan

        \Illuminate\Support\Facades\Queue::assertPushed(\App\Jobs\KirimNotifikasiWaliJob::class, function ($job) use ($tagihan) {
            return $job->tagihan->id === $tagihan->id;
        });
    }
```
- Arti: Memanggil method `handle()` pada empat listener penagihan secara langsung lalu mengecek apakah job antrean yang sesuai benar-benar didorong ke queue.
- Fungsi: `Queue::fake()` menahan semua job di memori agar tidak langsung dieksekusi meskipun `QUEUE_CONNECTION=sync`. Setelah keempat listener dipanggil, test memastikan `KirimNotifikasiTagihanJob` masuk untuk tagihan terkait, `KirimReminderJatuhTempoJob` masuk tepat 2 kali (dari `HandleReminderPenyewa` dan `HandleDendaDikenakan`), dan `KirimNotifikasiWaliJob` masuk untuk tagihan terkait.
- Kegunaan: Memverifikasi kontrak antara lapisan Listener dan lapisan Job pada alur notifikasi tagihan.
- Manfaat & Dampak: Karena listener diinstansiasi langsung memakai `new`, test ini tidak mengecek apakah event benar-benar terdaftar ke listener di Laravel Event Dispatcher (bagian itu diuji terpisah di `EventRegistrationTest`). Selain itu, jika konstruktor listener suatu saat membutuhkan dependency injection, baris 547-550 akan error.

#### Baris 563-634: Pengiriman notifikasi email/WA dan pencatatan `log_notifikasi`
```php
    public function test_billing_notifications_send_emails_and_logs(): void
    {
        \Illuminate\Support\Facades\Mail::fake();

        $penyewa = $this->createTenant();
        
        $tagihan = Tagihan::create([
            // ... order_id 'TGH-TEST-NOTIF', bulan_keterlambatan => 1, status => 'pending'
        ]);

        $notifikasiService = app(\App\Services\NotifikasiService::class);

        // Test Kirim Reminder (bulan_keterlambatan = 1) -> WA + Email (baris 588-605)
        $notifikasiService->kirimReminderJatuhTempo($tagihan);
        // assertDatabaseHas log_notifikasi: channel email & whatsapp, event 'reminder_penyewa', status 'sukses'

        // Test Kirim Denda (bulan_keterlambatan = 3) -> WA + Email (baris 607-633)
        $tagihan->update(['bulan_keterlambatan' => 3, 'nominal_denda' => 50000, 'nominal_total' => 1050000]);
        $notifikasiService->kirimReminderJatuhTempo($tagihan);
        // assertDatabaseHas log_notifikasi:
        // - email, event 'denda_dikenakan', status 'sukses'
        // - whatsapp, event 'denda_dikenakan', status 'sukses'
        // - whatsapp, event 'notifikasi_wali_eskalasi', status 'sukses'
    }
```
- Arti: Menguji `NotifikasiService::kirimReminderJatuhTempo()` untuk dua tingkat keterlambatan: level 1 (hanya pengingat ke penyewa) dan level 3 (pemberitahuan denda ke penyewa plus eskalasi WA ke wali).
- Fungsi: `Mail::fake()` mencegah pengiriman email sungguhan (sementara WA sudah dicegat `Http::fake()` di `setUp()`). Test mengambil service dari container lewat `app()`, memanggilnya pada `bulan_keterlambatan = 1` lalu mengecek 2 baris `log_notifikasi` berstatus `sukses`, memperbarui tagihan ke level `3`, memanggilnya lagi, dan mengecek 3 baris `log_notifikasi` baru termasuk `notifikasi_wali_eskalasi`.
- Kegunaan: Memastikan seluruh kanal notifikasi dan audit trail pencatatan log bekerja selaras dengan eskalasi denda.
- Manfaat & Dampak: Meskipun `Mail::fake()` dipasang di baris 568, test ini tidak memanggil `Mail::assertSent(...)` dan hanya mengandalkan isi tabel `log_notifikasi`. Jadi kalau service mencatat log sukses sebelum `Mail::send` benar-benar dipanggil, bug itu bisa lolos.

#### Baris 636-677: Rendering halaman dashboard, tagihan, dan profil penyewa
```php
    public function test_tenant_billing_pages_and_dashboard_render_successfully(): void
    {
        $penyewa = $this->createTenant('tenant.page.test@example.com', '081234567899', '1234567890123499');
        
        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'TGH-PAGE-TEST-1',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'nominal_denda' => 0,
            'bulan_keterlambatan' => 0,
            'status' => 'pending'
        ]);

        $this->actingAs($penyewa->user);

        // 1. Visit tenant dashboard
        $responseDashboard = $this->get(route('penyewa.dashboard'));
        $responseDashboard->assertStatus(200);
        $responseDashboard->assertSee('TGH-PAGE-TEST-1');

        // 2. Visit tenant bill index
        $responseIndex = $this->get(route('penyewa.tagihan.index'));
        $responseIndex->assertStatus(200);
        $responseIndex->assertSee('TGH-PAGE-TEST-1');

        // 3. Visit tenant bill show page
        $responseShow = $this->get(route('penyewa.tagihan.show', $tagihan->id));
        $responseShow->assertStatus(200);
        $responseShow->assertSee('TGH-PAGE-TEST-1');

        // 4. Visit tenant profile edit page
        $responseProfile = $this->get(route('penyewa.profile.edit'));
        $responseProfile->assertStatus(200);
    }
```
- Arti: Smoke test untuk empat halaman utama yang diakses penyewa aktif setelah login.
- Fungsi: Melogin-kan `$penyewa->user`, melakukan GET ke `penyewa.dashboard`, `penyewa.tagihan.index`, `penyewa.tagihan.show`, dan `penyewa.profile.edit`, lalu memastikan status HTTP `200` serta munculnya kode `TGH-PAGE-TEST-1` di tiga halaman pertama.
- Kegunaan: Menangkap cepat error Blade seperti `Undefined variable`, properti null, atau salah nama route setelah perubahan UI/controller.
- Manfaat & Dampak: Karena Blade benar-benar dikompilasi dan di-render, typo kecil pada `@foreach` atau relasi null di halaman detail tagihan akan langsung terbongkar sebelum deploy.

#### Baris 679-749: Pengecualian penyewa harian dan mingguan dari auto-billing bulanan
```php
    public function test_exclude_harian_mingguan_from_auto_billing(): void
    {
        // 1. Penyewa Harian Aktif (baris 684-704): tipe_sewa 'harian', durasi 5, keluar 2026-06-30
        // 2. Penyewa Mingguan Aktif (baris 706-726): tipe_sewa 'mingguan', durasi 1, keluar 2026-06-27

        // Simulasikan tanggal berjalan adalah tanggal 1 bulan berikutnya (1 Juli 2026)
        Carbon::setTestNow(Carbon::parse('2026-07-01 00:05:00'));

        // Jalankan scheduler generate bulanan
        $this->artisan('tagihan:generate-bulanan');

        // Pastikan tidak ada tagihan untuk periode 07-2026 untuk penyewa harian & mingguan
        $tagihanHarian = Tagihan::where('penyewa_id', $penyewaHarian->id)
            ->where('periode_bulan', 7)
            ->where('periode_tahun', 2026)
            ->first();

        $tagihanMingguan = Tagihan::where('penyewa_id', $penyewaMingguan->id)
            ->where('periode_bulan', 7)
            ->where('periode_tahun', 2026)
            ->first();

        $this->assertNull($tagihanHarian);
        $this->assertNull($tagihanMingguan);

        Carbon::setTestNow();
    }
```
- Arti: Memastikan tamu kost bertipe `harian` maupun `mingguan` tidak pernah ikut diterbitkan tagihan rutin saat cron `tagihan:generate-bulanan` jalan pada 1 Juli.
- Fungsi: Menyisipkan dua pasang `User` dan `Penyewa` aktif (satu harian, satu mingguan), menggeser waktu ke `2026-07-01 00:05:00`, menjalankan command Artisan, lalu memeriksa query `Tagihan` periode Juli 2026 mengembalikan `null` untuk keduanya.
- Kegunaan: Melindungi tamu jangka pendek agar tidak mendadak ditagih sewa sebulan penuh di awal bulan.
- Manfaat & Dampak: Sedikit melengkapi `test_monthly_billing_cycle_and_due_date` yang baru mengecek tipe `harian`; di sini tipe `mingguan` ikut dikunci.

#### Baris 751-814: Perpanjangan manual, strict unit matching, dan pembuatan tagihan
```php
    public function test_manual_extension_validations_and_invoice_creation(): void
    {
        \Illuminate\Support\Facades\Event::fake([\App\Events\TagihanDibuat::class]);

        // Buat user dan penyewa harian aktif (baris 758-777): masuk 2026-06-25, keluar 2026-06-30, durasi 5

        // 1. Test validation error when trying to extend with different unit ('mingguan')
        $response1 = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.perpanjang', $penyewaHarian->id), [
                'durasi_tambahan' => 2,
                'tipe_sewa' => 'mingguan',
            ]);
        $response1->assertSessionHas('error', 'Unit perpanjangan harus sama dengan tipe sewa awal penyewa.');

        // 2. Test successful extension with correct unit ('harian')
        $response2 = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.perpanjang', $penyewaHarian->id), [
                'durasi_tambahan' => 3,
                'tipe_sewa' => 'harian',
            ]);

        $response2->assertRedirect();
        $response2->assertSessionHas('success', 'Kontrak penyewa berhasil diperpanjang secara manual.');

        $penyewaHarian->refresh();
        $this->assertEquals(8, $penyewaHarian->durasi);
        $this->assertEquals('2026-07-03', $penyewaHarian->tanggal_keluar_seharusnya->toDateString());

        // Cek tagihan baru
        $tagihan = Tagihan::where('penyewa_id', $penyewaHarian->id)
            ->where('order_id', 'like', 'TGH-EXT-%')
            ->first();

        $this->assertNotNull($tagihan);
        $this->assertEquals('pending', $tagihan->status);
        
        // Cek nominal tagihan perpanjangan: 3 hari
        // Tarif kamar per bulan: 1000000. Tarif harian: 1000000/30 = 33333.33 -> ceil = 33334. Total 3 hari = 100000
        $this->assertEquals(100000, (float)$tagihan->nominal_total);

        \Illuminate\Support\Facades\Event::assertDispatched(\App\Events\TagihanDibuat::class);
    }
```
- Arti: Menguji fitur perpanjangan kontrak manual oleh admin, termasuk penolakan jika satuan sewa diubah dan pengecekan tagihan tambahan yang diterbitkan.
- Fungsi: Pertama, admin mencoba memperpanjang penyewa harian dengan `tipe_sewa => 'mingguan'` dan test mengecek pesan flash error persis sama. Kedua, admin memperpanjang 3 hari dengan `tipe_sewa => 'harian'`, lalu test mengecek `durasi` bertambah dari 5 ke 8, `tanggal_keluar_seharusnya` bergeser dari `2026-06-30` ke `2026-07-03`, tagihan berawalan `TGH-EXT-` terbuat berstatus `pending` senilai `100000`, dan event `TagihanDibuat` dipicu.
- Kegunaan: Menjaga konsistensi unit sewa serta memastikan perpanjangan kontrak selalu menghasilkan invoice baru yang tercatat.
- Manfaat & Dampak: Assertion pesan flash `assertSessionHas('error', ...)` dan `assertSessionHas('success', ...)` membandingkan string secara persis; kalau redaksi teks di controller diubah satu kata saja, test ini langsung gagal.

#### Baris 816-849: Checkout dengan potongan deposit dan pencatatan pengeluaran
```php
    public function test_tenant_checkout_with_deposit_deduction_and_expense_recording(): void
    {
        $penyewa = $this->createTenant();
        $this->assertEquals(200000.00, (float)$penyewa->deposit);

        // Create a fake file instead of an image to bypass GD extension requirement
        $file = \Illuminate\Http\UploadedFile::fake()->create('nota.jpg', 100, 'image/jpeg');

        // Kirim request checkout dengan potongan deposit 150.000 karena kerusakan
        $response = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.checkout.process', $penyewa->id), [
                'apakah_ada_kerusakan' => 1,
                'nominal_potongan' => 150000,
                'keterangan' => 'Kunci kamar patah.',
                'bukti_nota' => $file,
            ]);

        $response->assertRedirect(route('admin.penyewa.index'));
        $penyewa->refresh();

        // Deposit menjadi 0 karena sisa 50.000 sudah dikembalikan ke penyewa via pengeluaran
        $this->assertEquals(0, (float)$penyewa->deposit);
        $this->assertEquals('nonaktif', $penyewa->status);

        // Pengeluaran tercatat
        $pengeluaran = \App\Models\Pengeluaran::where('kategori', 'maintenance')->first();
        $this->assertNotNull($pengeluaran);
        $this->assertEquals(150000.00, (float)$pengeluaran->nominal);
        $this->assertStringContainsString('Kamar ' . $penyewa->kamar->nomor_kamar, $pengeluaran->nama_pengeluaran);
        $this->assertEquals('Kunci kamar patah.', $pengeluaran->keterangan);
    }
```
- Arti: Menguji skenario checkout ketika ada kerusakan kamar sehingga deposit `200000` dipotong `150000` disertai unggahan nota perbaikan.
- Fungsi: Membuat file palsu `nota.jpg` berukuran 100 KB bertipe MIME `image/jpeg` memakai `UploadedFile::fake()->create()` (bukan `->image()`) agar tidak bergantung pada ekstensi PHP GD. Setelah request checkout diproses, test mengecek deposit penyewa menjadi `0`, statusnya `nonaktif`, dan muncul satu catatan di tabel `pengeluaran` berkategori `maintenance` senilai `150000` dengan keterangan `Kunci kamar patah.`.
- Kegunaan: Memastikan laporan keuangan mencatat biaya perbaikan kamar dari potongan deposit secara otomatis dan saldo deposit penyewa bersih saat keluar.
- Manfaat & Dampak: File `nota.jpg` diunggah ke disk asli karena test ini tidak memanggil `Storage::fake('public')`. Jika dijalankan berulang kali, sisa file dummy bisa menumpuk di folder storage lokal kecuali disk test sudah diarahkan ke tempat sementara.

#### Baris 851-876: Pemblokiran penyewa `nonaktif` dari dashboard penyewa
```php
    /**
     * Test blocking of nonaktif tenants from login and dashboard access via RoleMiddleware.
     */
    public function test_nonaktif_tenant_middleware_login_rejection(): void
    {
        $penyewa = $this->createTenant();

        // Perform checkout
        $this->actingAs($this->admin)
            ->post(route('admin.penyewa.checkout.process', $penyewa->id), [
                'apakah_ada_kerusakan' => 0,
            ]);

        $penyewa->refresh();
        $this->assertEquals('nonaktif', $penyewa->status);

        // Attempt access to tenant dashboard
        $user = $penyewa->user;
        $response = $this->actingAs($user)
            ->get(route('penyewa.dashboard'));

        // Should be redirected to reservation dashboard with error
        $response->assertRedirect(route('penyewa.reservasi.dashboard'));
    }
}
```
- Arti: Menguji bahwa mantan penghuni yang sudah checkout tidak bisa lagi membuka halaman dashboard penyewa aktif.
- Fungsi: Admin memproses checkout tanpa kerusakan, lalu test memverifikasi status berubah ke `nonaktif`. Berikutnya, user mantan penyewa mencoba mengakses `penyewa.dashboard` dan middleware harus me-redirect-nya ke `penyewa.reservasi.dashboard`.
- Kegunaan: Membatasi akses data penghuni aktif sambil tetap mengizinkan mantan penyewa kembali ke portal reservasi kalau suatu hari mau menyewa lagi.
- Manfaat & Dampak: Menjaga batas otorisasi antar-status penyewa. Perlu diingat, test hanya mengecek arah redirect; ia belum memeriksa apakah `session('error')` benar-benar ada sesuai komentar baris 872.

**Catatan Baris Kritis**
- Baris 34-43: `Http::fake` untuk Fonnte dan Midtrans serta penetapan `midtrans.server_key` menjadi pelindung agar tidak ada pesan WA sungguhan atau panggilan API luar saat suite jalan.
- Baris 154: `bulan_keterlambatan` di-assert bernilai `3` tepat saat memasuki bulan Juli (bukan `2`), jadi kontrak numerik eskalasi denda antara command dan `NotifikasiService` sangat ketat.
- Baris 405: Formula signature `sha512($orderId . '200' . '1000000' . config('midtrans.server_key'))` menyentuh keamanan validasi webhook pembayaran; `gross_amount` di sini dikirim tanpa `.00`.
- Baris 568-633: `Mail::fake()` dipasang tetapi tidak ada `Mail::assertSent()`, sehingga keberhasilan email hanya disimpulkan dari tabel `log_notifikasi`.
- Baris 810-811: Komentar menyebut `ceil(1000000/30) = 33334` lalu menulis `Total 3 hari = 100000` (padahal `33334 * 3 = 100002`). Kode produksi tampaknya menghitung `(1000000 / 30) * 3` atau membulatkan hasil akhir; komentarnya berpotensi mengecoh pembaca.
- Baris 825: Tidak ada `Storage::fake('public')` saat mengunggah `nota.jpg`, sehingga file dummy bisa tertulis ke direktori storage sebenarnya.

## `tests/Feature/ContractExpirationReminderTest.php` (128 baris)

**Konteks File**
File ini berfokus pada fitur pengingat masa habis kontrak kost. Isinya hanya dua method test yang memverifikasi perintah Artisan `kontrak:reminder-habis` dapat selesai tanpa error dan `NotifikasiService::prosesReminderHabisKontrak()` mencatat log notifikasi tepat pada H-14 dan H-7 sebelum tanggal keluar.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, import, dan struktur kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\User;
use App\Models\LogNotifikasi;
use App\Services\NotifikasiService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Tests\TestCase;

class ContractExpirationReminderTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan kelas test dengan reset database otomatis melalui `RefreshDatabase` dan mengimpor model yang diperlukan serta `NotifikasiService`.
- Fungsi: Menyiapkan kelas test fitur standar tanpa `setUp()` khusus.
- Kegunaan: Menjaga tabel tetap bersih sebelum dua skenario pengingat kontrak dijalankan.
- Manfaat & Dampak: Import `App\Models\LogNotifikasi` di baris 8 tidak terpakai karena assertion di bawah menggunakan nama tabel string `'log_notifikasi'` lewat `assertDatabaseHas`. Yang lebih penting, tidak ada import `Http` atau `Mail` di sini untuk memalsukan gateway eksternal.

#### Baris 18-22: Smoke test command `kontrak:reminder-habis`
```php
    public function test_kontrak_reminder_habis_command_executes_without_errors(): void
    {
        $this->artisan('kontrak:reminder-habis')
            ->assertExitCode(0);
    }
```
- Arti: Menjalankan perintah Artisan `kontrak:reminder-habis` dalam kondisi database kosong dan mengecek bahwa exit code-nya `0`.
- Fungsi: Membuka console kernel Laravel, mencari signature command terkait, mengeksekusi method `handle()`, dan membandingkan status keluarnya.
- Kegunaan: Memastikan command terdaftar dengan nama yang benar, tidak lempar exception saat tidak ada penyewa, dan aman dipanggil oleh scheduler harian.
- Manfaat & Dampak: Karena database kosong, test ini tidak membuktikan command tersebut benar-benar memanggil `NotifikasiService::prosesReminderHabisKontrak()` (itu baru diuji secara langsung pada method berikutnya).

#### Baris 24-109: Menyiapkan tiga penyewa (H-14, H-7, dan H-10)
```php
    public function test_proses_reminder_habis_kontrak_sends_notification_for_h14_and_h7(): void
    {
        $user14 = User::factory()->create([
            'nama' => 'Penyewa H14',
            'email' => 'h14@example.com',
            'no_hp' => '081234567891',
            'role' => 'penyewa',
        ]);
        $kamar1 = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 1000000,
            'status' => 'terisi',
        ]);
        $penyewa14 = Penyewa::create([
            'user_id' => $user14->id,
            'kamar_id' => $kamar1->id,
            'nik' => '3201010101010001',
            'harga_sewa' => 1000000,
            'nama_wali' => 'Wali H14',
            'no_wali' => '081299998881',
            'status' => 'aktif',
            'tipe_sewa' => 'bulanan',
            'durasi' => 12,
            'tanggal_masuk' => Carbon::today()->subMonths(11)->toDateString(),
            'tanggal_keluar_seharusnya' => Carbon::today()->addDays(14)->toDateString(),
        ]);

        // Baris 54-80: struktur identik untuk $penyewa7 (kamar 102, email h7@example.com,
        //              no_hp 081234567892, nik ...0002, tanggal_keluar_seharusnya +7 hari)

        // Baris 82-108: struktur identik untuk $penyewaOther (kamar 103, email h10@example.com,
        //               no_hp 081234567893, nik ...0003, tanggal_keluar_seharusnya +10 hari)
```
- Arti: Membuat tiga set data lengkap (`User` via factory, `Kamar`, dan `Penyewa` aktif) dengan sisa masa kontrak masing-masing 14 hari, 7 hari, dan 10 hari dari hari ini.
- Fungsi: Menyisipkan sembilan baris ke tiga tabel berbeda memakai `Carbon::today()->addDays(...)` agar tanggal selalu relatif terhadap hari test dijalankan.
- Kegunaan: Memberi dua kasus positif (H-14 dan H-7) dan satu kasus negatif pembanding (H-10) yang seharusnya tidak dikirimi pengingat.
- Manfaat & Dampak: Berbeda dari `BusinessPolicyEnforcementTest`, setiap penyewa di sini diberi kamar unik (`101`, `102`, `103`), sehingga skenarionya lebih dekat ke kondisi nyata. Kelemahannya, `Carbon::today()` tidak dibekukan dengan `setTestNow`; jika test kebetulan berjalan tepat pada pergantian tengah malam (23:59:59 ke 00:00:00), hasil `addDays` bisa meleset 1 hari.

#### Baris 110-128: Menjalankan service dan memeriksa `log_notifikasi`
```php
        /** @var NotifikasiService $service */
        $service = app(NotifikasiService::class);
        $service->prosesReminderHabisKontrak();

        $this->assertDatabaseHas('log_notifikasi', [
            'penyewa_id' => $penyewa14->id,
            'event' => 'reminder_kontrak_14',
        ]);

        $this->assertDatabaseHas('log_notifikasi', [
            'penyewa_id' => $penyewa7->id,
            'event' => 'reminder_kontrak_7',
        ]);

        $this->assertDatabaseMissing('log_notifikasi', [
            'penyewa_id' => $penyewaOther->id,
        ]);
    }
}
```
- Arti: Memanggil `prosesReminderHabisKontrak()` lalu mengecek isi tabel `log_notifikasi` untuk ketiga penyewa.
- Fungsi: Memastikan `$penyewa14` tercatat dengan event `reminder_kontrak_14`, `$penyewa7` tercatat dengan event `reminder_kontrak_7`, dan `$penyewaOther` (H-10) tidak punya baris log sama sekali.
- Kegunaan: Memverifikasi filter selisih hari pada service pengingat kontrak agar penyewa tidak dispam di hari selain H-14 dan H-7.
- Manfaat & Dampak: Assertion tidak mengecek kolom `status` (`sukses` vs `gagal`) ataupun `channel`. Jadi jika pengiriman WA sebenarnya gagal karena tidak ada `Http::fake()`, test tetap bisa lolos asalkan baris log tersimpan.

**Catatan Baris Kritis**
- Baris 14-16 & 112: File ini tidak memanggil `Http::fake()` maupun `Mail::fake()`. Jika lingkungan test menyimpan API key Fonnte atau kredensial SMTP asli, memanggil `prosesReminderHabisKontrak()` bisa mencoba mengirim request jaringan sungguhan ke nomor dummy `081234567891` dan `081234567892`.
- Baris 114-122: Kolom `status` dan `channel` tidak ikut di-assert, sehingga kegagalan pengiriman tetap akan tampak hijau selama `log_notifikasi` mencatat baris event.

## `tests/Feature/EventRegistrationTest.php` (71 baris)

**Konteks File**
File ringan ini tidak menyentuh database sama sekali. Fungsinya menjaga agar peta pendaftaran event-ke-listener di aplikasi `asri-boarding-house` (khususnya fitur reservasi dan keluhan yang mengandalkan event auto-discovery Laravel) tidak putus saat ada perubahan di `AppServiceProvider`, konfigurasi discovery, atau nama method listener.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace dan import event serta listener
```php
<?php

namespace Tests\Feature;

use Tests\TestCase;
use Illuminate\Support\Facades\Event;
use App\Events\PembayaranBerhasil;
use App\Events\PembayaranCashDikonfirmasi;
use App\Events\ReservasiDibuat;
use App\Events\ReservasiDibayar;
use App\Events\ReservasiDikonfirmasi;
use App\Events\KeluhanDibuat;
use App\Events\KeluhanDitanggapi;
use App\Listeners\GeneratePdfNotaListener;
use App\Listeners\HandleReservasiDibuat;
use App\Listeners\HandleReservasiDibayar;
use App\Listeners\HandleReservasiDikonfirmasi;
use App\Listeners\KirimNotifikasiKeluhanDibuat;
use App\Listeners\KirimNotifikasiKeluhanDitanggapi;
```
- Arti: Mengimpor `TestCase`, facade `Event`, tujuh kelas event, dan enam kelas listener.
- Fungsi: Menyediakan referensi konstanta `::class` untuk pengecekan registrasi di dalam dispatcher Laravel.
- Kegunaan: Mengelompokkan pasangan event-listener reservasi dan keluhan di satu tempat.
- Manfaat & Dampak: Tiga import (`PembayaranBerhasil`, `PembayaranCashDikonfirmasi`, dan `GeneratePdfNotaListener`) sudah tidak dipakai lagi di isi kelas setelah method pertama di-skip. Membiarkannya tidak menyebabkan error runtime, tetapi sedikit mengotori header file.

#### Baris 21-29: Test listener manual yang di-skip
```php
class EventRegistrationTest extends TestCase
{
    /**
     * Memastikan GeneratePdfNotaListener terdaftar secara manual dengan benar.
     */
    public function test_manual_listeners_are_registered_correctly(): void
    {
        $this->markTestSkipped('GeneratePdfNotaListener was migrated to client-side html2pdf.js receipt rendering in commit 919470d.');
    }
```
- Arti: Method test yang sengaja dilewati dengan catatan historis bahwa pembuatan PDF nota sudah dipindahkan ke sisi klien memakai `html2pdf.js`.
- Fungsi: `markTestSkipped()` langsung menghentikan eksekusi method dan menandainya sebagai `S` (skipped) di output PHPUnit tanpa memicu kegagalan CI.
- Kegunaan: Mendokumentasikan alasan mengapa `GeneratePdfNotaListener` tidak lagi dicek di server, lengkap dengan referensi commit `919470d`.
- Manfaat & Dampak: Lebih jujur daripada menghapus diam-diam saat masa transisi. Namun kalau migrasi sudah permanen, method skipped seperti ini sebaiknya dibersihkan bersama import yatimnya agar laporan test tidak terus menampilkan warning skipped.

#### Baris 31-41: Verifikasi lima listener auto-discovery
```php
    /**
     * Memastikan listener yang mengandalkan Event Auto-Discovery terdaftar dengan benar.
     */
    public function test_auto_discovered_listeners_are_registered_correctly(): void
    {
        $this->assertHasListener(ReservasiDibuat::class, HandleReservasiDibuat::class);
        $this->assertHasListener(ReservasiDibayar::class, HandleReservasiDibayar::class);
        $this->assertHasListener(ReservasiDikonfirmasi::class, HandleReservasiDikonfirmasi::class);
        $this->assertHasListener(KeluhanDibuat::class, KirimNotifikasiKeluhanDibuat::class);
        $this->assertHasListener(KeluhanDitanggapi::class, KirimNotifikasiKeluhanDitanggapi::class);
    }
```
- Arti: Memanggil helper `assertHasListener()` untuk memastikan tiga event reservasi dan dua event keluhan masing-masing terhubung ke listener pasangannya.
- Fungsi: Menguji hasil pemindaian `app/Listeners` oleh Laravel Event Auto-Discovery saat bootstrap aplikasi.
- Kegunaan: Mencegah bug senyap di mana event reservasi atau keluhan ditembak, tetapi tidak ada satu pun listener yang bereaksi (misalnya karena type-hint parameter `handle()` salah atau file listener dipindah folder).
- Manfaat & Dampak: Event auto-discovery Laravel bisa mati mendadak kalau `shouldDiscoverEvents()` dimatikan atau cache event basi. Test ini memberi alarm instan begitu sambungan putus.

#### Baris 43-71: Helper refleksi `assertHasListener()`
```php
    /**
     * Helper asserting that an event has a specific listener class registered.
     */
    private function assertHasListener(string $eventClass, string $listenerClass): void
    {
        $listeners = Event::getListeners($eventClass);
        $found = false;

        foreach ($listeners as $listenerClosure) {
            $reflection = new \ReflectionFunction($listenerClosure);
            $staticVars = $reflection->getStaticVariables();

            if (isset($staticVars['listener'])) {
                $listener = $staticVars['listener'];

                if (is_string($listener) && str_contains($listener, $listenerClass)) {
                    $found = true;
                    break;
                }
                if (is_array($listener) && isset($listener[0]) && $listener[0] === $listenerClass) {
                    $found = true;
                    break;
                }
            }
        }

        $this->assertTrue($found, "Listener {$listenerClass} tidak terdaftar untuk event {$eventClass}");
    }
}
```
- Arti: Membongkar closure listener yang dikembalikan `Event::getListeners()` memakai `ReflectionFunction` untuk melihat nama kelas listener aslinya.
- Fungsi: Laravel membungkus setiap listener ke dalam `Closure` yang menangkap variabel lokal `$listener`. Kode ini membaca `getStaticVariables()['listener']`, lalu mencocokkan baik format string (`App\Listeners\Foo@handle`) maupun format array (`[Foo::class, 'handle']`). Jika tidak ada yang cocok sampai akhir loop, `assertTrue(false, ...)` menggagalkan test dengan pesan berbahasa Indonesia yang jelas.
- Kegunaan: Memungkinkan pemeriksaan registrasi listener tanpa perlu benar-benar menjalankan isi listener atau menembakkan event.
- Manfaat & Dampak: Karena mengintip detail internal closure Laravel (`$staticVars['listener']`), helper ini bisa rapuh jika versi mayor Laravel di masa depan mengubah nama variabel internal tersebut atau mengganti struktur pembungkusnya. Di Laravel 11/12 sendiri, `Event::fake()` + `Event::assertListening()` sebenarnya sudah tersedia sebagai API resmi yang lebih aman.

**Catatan Baris Kritis**
- Baris 52-56: Pemakaian `ReflectionFunction::getStaticVariables()['listener']` bergantung pada implementasi internal `Illuminate\Events\Dispatcher::makeListener()`. Selain itu, baris 58 memakai `str_contains()`, sehingga secara teori kelas `HandleReservasiDibuatV2` akan tetap dianggap cocok jika dicari dengan `HandleReservasiDibuat`.

## `tests/Feature/KamarDataRevenueAuditTest.php` (128 baris)

**Konteks File**
File ini mengaudit konsistensi data master kamar hasil seeding `FasilitasSeeder` dan `KamarSeeder`. Cakupannya mencakup kuota unit per lantai dan tipe, keberadaan fasilitas kunci, total potensi pendapatan bulanan, serta batas maksimal durasi sewa 12 bulan untuk pendaftaran offline oleh admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace dan daftar import
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\Fasilitas;
use App\Models\User;
use Database\Seeders\FasilitasSeeder;
use Database\Seeders\KamarSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;
```
- Arti: Memuat tiga model, dua kelas seeder, trait `RefreshDatabase`, dan `TestCase`.
- Fungsi: Menyiapkan simbol kelas agar PHPUnit bisa memanggil seeder data master secara langsung di dalam `setUp()`.
- Kegunaan: Menghubungkan pengujian ke sumber kebenaran data kamar resmi di folder `database/seeders/`.
- Manfaat & Dampak: Import `App\Models\Fasilitas` di baris 6 tidak terpakai langsung karena fasilitas hanya diakses lewat relasi `$kamar->fasilitas`. Menghapusnya tidak memengaruhi eksekusi test.

#### Baris 13-25: Kelas dan seeding otomatis di `setUp()`
```php
class KamarDataRevenueAuditTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();

        // Bersihkan properti seeder dan jalankan seeder
        unset($this->seeder);
        $this->seed(FasilitasSeeder::class);
        $this->seed(KamarSeeder::class);
    }
```
- Arti: Menyiapkan database uji bersih lalu menjalankan `FasilitasSeeder` dan `KamarSeeder` secara berurutan sebelum setiap method test.
- Fungsi: `unset($this->seeder)` menghapus properti bawaan `Tests\TestCase` (jika ada konfigurasi seeder default yang disetel di parent) supaya tidak terjadi double-seeding, lalu `seed()` mengisi tabel `fasilitas`, `kamar`, dan tabel pivot relasinya.
- Kegunaan: Memberi dataset lengkap 32 kamar beserta fasilitasnya yang identik dengan kondisi produksi awal.
- Manfaat & Dampak: Urutan seeding (`FasilitasSeeder` sebelum `KamarSeeder`) wajib dipertahankan karena `KamarSeeder` mengaitkan setiap kamar ke record fasilitas yang sudah ada.

#### Baris 27-68: Audit kuota 32 kamar, distribusi lantai/tipe, dan fasilitas
```php
    public function test_total_kuota_kamar_dan_distribusi_lantai_wajib_32(): void
    {
        // Assert hitungan total baris di tabel kamar wajib tepat 32
        $this->assertDatabaseCount('kamar', 32);

        // Assert kuota lantai 1 berjumlah 16 kamar
        $this->assertEquals(16, Kamar::where('lantai', 1)->count());

        // Assert kuota lantai 2 berjumlah 16 kamar
        $this->assertEquals(16, Kamar::where('lantai', 2)->count());

        // Assert jumlah sub-total masing-masing tipe kamar: VIP = 6, DELUXE = 3, STANDAR = 23
        $this->assertEquals(6, Kamar::where('tipe', 'vip')->count());
        $this->assertEquals(3, Kamar::where('tipe', 'deluxe')->count());
        $this->assertEquals(23, Kamar::where('tipe', 'standar')->count());

        // Assert relasi fasilitas untuk tipe VIP (6 fasilitas)
        $vipRoom = Kamar::where('tipe', 'vip')->first();
        $this->assertNotNull($vipRoom);
        $vipFasilitas = $vipRoom->fasilitas->pluck('nama')->toArray();
        $this->assertContains('Air Conditioner (AC)', $vipFasilitas);
        $this->assertContains('Kamar Mandi Dalam', $vipFasilitas);
        $this->assertContains('Free Listrik', $vipFasilitas);

        // Assert relasi fasilitas untuk tipe DELUXE (5 fasilitas, tanpa AC)
        $deluxeRoom = Kamar::where('tipe', 'deluxe')->first();
        $this->assertNotNull($deluxeRoom);
        $deluxeFasilitas = $deluxeRoom->fasilitas->pluck('nama')->toArray();
        $this->assertNotContains('Air Conditioner (AC)', $deluxeFasilitas);
        $this->assertContains('Kamar Mandi Dalam', $deluxeFasilitas);

        // Assert relasi fasilitas untuk tipe STANDAR (5 fasilitas, tanpa AC & Kamar Mandi Dalam)
        $standarRoom = Kamar::where('tipe', 'standar')->first();
        $this->assertNotNull($standarRoom);
        $standarFasilitas = $standarRoom->fasilitas->pluck('nama')->toArray();
        $this->assertNotContains('Air Conditioner (AC)', $standarFasilitas);
        $this->assertNotContains('Kamar Mandi Dalam', $standarFasilitas);
        $this->assertContains('Kamar Mandi Luar (Bersama)', $standarFasilitas);
    }
```
- Arti: Mengecek bahwa jumlah total kamar tepat 32 (16 di lantai 1, 16 di lantai 2), komposisinya 6 VIP, 3 Deluxe, dan 23 Standar, lalu memeriksa pembeda fasilitas utama untuk satu contoh kamar dari tiap tipe.
- Fungsi: Menjalankan query `COUNT` dan `first()` lewat Eloquent, mengambil array nama fasilitas dengan `pluck('nama')->toArray()`, dan memvalidasi ada atau tidaknya `Air Conditioner (AC)`, `Kamar Mandi Dalam`, `Free Listrik`, serta `Kamar Mandi Luar (Bersama)`.
- Kegunaan: Mengawal akurasi data inventaris fisik `asri-boarding-house` saat `KamarSeeder` disunting.
- Manfaat & Dampak: Karena hanya mengambil `.first()` untuk tiap tipe, jika satu kamar VIP lain kehilangan relasi AC, test ini tidak akan menangkapnya. Selain itu, komentar baris 46, 54, dan 61 menyebut jumlah `(6 fasilitas)`, `(5 fasilitas)`, dan `(5 fasilitas)`, padahal `KamarKetersediaanAntiGravityTest` baris 94-102 mengecek `7`, `6`, dan `6`; kode di sini tidak punya `assertCount`, sehingga komentar lawasnya sempat lolos.

#### Baris 70-80: Audit potensi pendapatan maksimum bulanan
```php
    public function test_audit_potensi_pendapatan_maksimum_bulanan(): void
    {
        // Lakukan kueri penjumlahan Math Sum langsung ke database
        $totalPotensi = Kamar::sum('harga_bulan');

        // Assert secara mutlak bahwa nilai $totalPotensi harus bernilai tepat 28500000
        $this->assertEquals(28500000, (float)$totalPotensi);
    }
```
- Arti: Menjumlahkan kolom `harga_bulan` seluruh kamar dan mengecek hasilnya tepat `Rp28.500.000`.
- Fungsi: Mengeksekusi `SELECT SUM(harga_bulan) FROM kamar`, mengonversinya ke `float`, lalu membandingkan dengan `28500000`.
- Kegunaan: Mengunci baseline tarif kamar agar tidak ada salah ketik angka nol pada `KamarSeeder` (misalnya `75000` bukannya `750000`).
- Manfaat & Dampak: Setiap kali pemilik kost resmi menaikkan harga sewa di seeder, angka `28500000` di sini harus ikut diperbarui secara sadar.

#### Baris 82-128: Penegakan batas durasi maksimal 12 bulan untuk input offline
```php
    public function test_penegakan_maximum_durasi_sewa_offline(): void
    {
        // Inisialisasi Admin
        $admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.audit@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '62895330031313',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        // Uji untuk setiap tipe kamar: vip, deluxe, standar
        $tipeKamars = ['vip', 'deluxe', 'standar'];
        
        foreach ($tipeKamars as $tipe) {
            $kamar = Kamar::where('tipe', $tipe)->first();
            $this->assertNotNull($kamar);

            // Kirim request manual offline dengan tipe_sewa bulanan durasi melebihi 12 bulan (misal 13 bulan)
            $payload = [
                'nama' => "Penyewa Offline {$tipe}",
                'email' => "offline.{$tipe}@example.com",
                'no_hp' => '0812345678' . rand(10, 99),
                'nik' => '12345678901234' . rand(10, 99),
                'kamar_id' => $kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Offline',
                'no_wali' => '08122334455',
                'tipe_sewa' => 'bulanan',
                'durasi' => 13, // Melanggar batas maksimum 12 bulan
            ];

            $response = $this->actingAs($admin)
                ->postJson(route('admin.penyewa.store'), $payload);

            $response->assertStatus(422);
            $response->assertJsonValidationErrors(['durasi']);
            $response->assertJsonFragment([
                'durasi' => ['Durasi sewa bulanan maksimal 12 bulan.']
            ]);
        }
    }
}
```
- Arti: Melakukan loop pada tiga tipe kamar dan mencoba mendaftarkan penyewa offline dengan durasi 13 bulan memakai request JSON.
- Fungsi: `postJson` memicu header `Accept: application/json`, sehingga Laravel membalas kegagalan validasi dengan HTTP `422 Unprocessable Entity` dan JSON berisi key `durasi`. Test juga membandingkan teks error persis `'Durasi sewa bulanan maksimal 12 bulan.'`.
- Kegunaan: Memverifikasi aturan batas 12 bulan juga berlaku di form input manual admin, termasuk untuk kamar VIP, Deluxe, dan Standar.
- Manfaat & Dampak: Pemakaian `rand(10, 99)` pada `no_hp` dan `nik` aman di sini hanya karena ketiga request seharusnya ditolak sebelum disimpan ke database. Jika nanti diubah menjadi skenario sukses, angka acak dua digit bisa memicu tabrakan nilai unik antar-iterasi.

**Catatan Baris Kritis**
- Baris 46, 54, dan 61: Komentar jumlah fasilitas `(6)`, `(5)`, `(5)` tidak sinkron dengan `KamarKetersediaanAntiGravityTest` (`7`, `6`, `6`).
- Baris 79: Nilai hardcoded `28500000` menuntut pembaruan manual setiap kali tarif di `KamarSeeder` berubah.
- Baris 92: Nomor telepon `62895330031313` ditulis langsung sebagai literal di kode test (berulang juga di beberapa file lain).

## `tests/Feature/KamarKetersediaanAntiGravityTest.php` (250 baris)

**Konteks File**
File ini menguji siklus hidup status ketersediaan kamar secara end-to-end dari awal sampai akhir: kondisi awal `tersedia` setelah seeding, tetap `tersedia` selama proses booking dan pembayaran (kebijakan non-locking), terkunci menjadi `terisi` saat admin mengonfirmasi reservasi, bertahan `terisi` setelah checkout, dan baru terbuka lagi lewat aksi manual admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Namespace, import, dan properti kelas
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
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class KamarKetersediaanAntiGravityTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $tenant;
    private string $serverKey = 'dummy_server_key';
```
- Arti: Mendeklarasikan kelas test beserta trait `RefreshDatabase`, dua properti user (`$admin` dan `$tenant`), serta `$serverKey` dummy untuk signature Midtrans.
- Fungsi: Menyiapkan dependensi kelas dan konstanta kunci uji yang dibagikan ke seluruh skenario.
- Kegunaan: Mendukung pengujian lintas-aktor antara calon penyewa, callback Midtrans, dan admin.
- Manfaat & Dampak: Import `App\Models\Fasilitas` di baris 6 tidak dipakai langsung.

#### Baris 25-70: Konfigurasi sinkron, fake Fonnte, seeding, dan user di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();

        // CONFIGURATION: QUEUE_CONNECTION=sync
        Config::set('queue.default', 'sync');
        Config::set('midtrans.server_key', $this->serverKey);
        Config::set('reservasi.admin_wa', '62895330031313');

        // Prevent network outbound calls with Mocking HTTP
        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan berhasil diisolasikan oleh Anti-Gravity Guard (HP Fisik Aman)',
            ], 200),
        ]);

        // Seed data master
        unset($this->seeder);
        $this->seed(FasilitasSeeder::class);
        $this->seed(KamarSeeder::class);

        // Baris 47-69: User::create untuk $this->admin (role 'admin', no_hp '62895330031313')
        //              dan $this->tenant (role 'penyewa', no_hp '6282219575575',
        //              nik '1234567890123456', nama_wali 'Wali Digital', require_password_change 0)
    }
```
- Arti: Menyetel driver antrean ke `sync` agar seluruh job notifikasi langsung tereksekusi dalam proses yang sama, mencegat request ke `api.fonnte.com/*`, mengisi data master kamar/fasilitas, lalu membuat akun admin dan penyewa.
- Fungsi: `Config::set('queue.default', 'sync')` membuat efek samping dari event/listener/job benar-benar teruji, tidak cuma tertahan di queue.
- Kegunaan: Memastikan jalur notifikasi pasca-booking dan pasca-approval tidak lempar error runtime sekaligus menjaga agar HP fisik tidak menerima WA spam.
- Manfaat & Dampak: `Http::fake` di sini hanya mencegat `api.fonnte.com/*`, belum menyertakan domain Midtrans (`app.sandbox.midtrans.com/*` atau `app.midtrans.com/*`). Jika saat `penyewa.reservasi.store` aplikasi memanggil Snap API memakai HTTP client Laravel (bukan `Http::fake()` fallback atau SDK), request keluar bisa terjadi.

#### Baris 72-78: Helper `generateSignature()`
```php
    private function generateSignature(string $orderId, string $statusCode, string $grossAmount): string
    {
        return hash('sha512', $orderId . $statusCode . $grossAmount . $this->serverKey);
    }
```
- Arti: Menghasilkan hash SHA-512 sesuai format `signature_key` webhook Midtrans.
- Fungsi: Menggabungkan `order_id`, `status_code`, `gross_amount`, dan `$this->serverKey`, lalu meng-hash hasilnya.
- Kegunaan: Dipakai saat menyimulasikan callback `settlement` di Skenario 2.
- Manfaat & Dampak: Menghindari duplikasi rumus hashing di dalam body test.

#### Baris 80-103: Skenario 1, state awal seeding dan jumlah pivot fasilitas
```php
    public function test_initial_seeding_state_is_available_with_correct_facility_counts(): void
    {
        // Assert: seluruh 32 kamar memiliki default status = 'tersedia'
        $this->assertDatabaseCount('kamar', 32);
        
        $kamarTersediaCount = Kamar::where('status', 'tersedia')->count();
        $this->assertEquals(32, $kamarTersediaCount);

        // TODO: Validasi linear pivot relasi fasilitas kamar VIP (7), DELUXE (6), dan STANDAR (6)
        $vipRoom = Kamar::where('tipe', 'vip')->first();
        $this->assertNotNull($vipRoom);
        $this->assertEquals(7, $vipRoom->fasilitas()->count());

        $deluxeRoom = Kamar::where('tipe', 'deluxe')->first();
        $this->assertNotNull($deluxeRoom);
        $this->assertEquals(6, $deluxeRoom->fasilitas()->count());

        $standarRoom = Kamar::where('tipe', 'standar')->first();
        $this->assertNotNull($standarRoom);
        $this->assertEquals(6, $standarRoom->fasilitas()->count());
    }
```
- Arti: Mengecek semua 32 kamar hasil seeding berstatus awal `tersedia`, serta jumlah fasilitas di tabel pivot adalah 7 (VIP), 6 (Deluxe), dan 6 (Standar).
- Fungsi: Memanggil `$room->fasilitas()->count()` (query `COUNT(*)` di level SQL, lebih hemat memori daripada memuat seluruh model).
- Kegunaan: Mengunci kontrak seeding sebelum skenario transisi status dijalankan.
- Manfaat & Dampak: Jika seseorang menambah satu fasilitas baru ke tipe kamar, test ini langsung memaksa verifikasi ulang.

#### Baris 105-157: Skenario 2, kamar tetap `tersedia` saat booking dan sudah lunas
```php
    public function test_room_remains_available_during_booking_and_payment_phase(): void
    {
        $kamar = Kamar::where('tipe', 'standar')->first();
        $this->assertNotNull($kamar);

        // 1. Simulasikan booking online
        $payload = [
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'durasi' => 1,
            'is_dp' => 0,
        ];

        $response = $this->actingAs($this->tenant)
            ->post(route('penyewa.reservasi.store'), $payload);

        $response->assertStatus(302);
        $reservasi = Reservasi::where('user_id', $this->tenant->id)->first();
        $this->assertNotNull($reservasi);

        // Assert: status kamar tetap tersedia
        $this->assertEquals('tersedia', $kamar->fresh()->status);

        // 2. Simulasikan pembayaran lunas via Midtrans Callback
        $signature = $this->generateSignature($reservasi->order_id, '200', (string)$reservasi->total_harga);

        $callbackResponse = $this->postJson(route('api.midtrans.callback-reservasi'), [
            'order_id' => $reservasi->order_id,
            'status_code' => '200',
            'gross_amount' => (string)$reservasi->total_harga,
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'qris',
            'transaction_id' => 'tx-test-locking'
        ]);

        $callbackResponse->assertStatus(200);
        $reservasi->refresh();
        $this->assertEquals('lunas', $reservasi->status);

        // Assert: Kamar tetap tersedia setelah lunas (non-locking state sebelum admin approval)
        $this->assertEquals('tersedia', $kamar->fresh()->status);

        // Landing page check
        $landingResponse = $this->get(route('landing.index'));
        $landingResponse->assertStatus(200);
        $landingResponse->assertSee('Kamar ' . $kamar->nomor_kamar);
        $landingResponse->assertSee('✓ Tersedia');
    }
```
- Arti: Menguji kebijakan non-locking: setelah penyewa membuat reservasi dan bahkan setelah callback Midtrans menandainya `lunas`, kamar tetap berstatus `tersedia` dan tampil di halaman landing sampai admin memberi persetujuan.
- Fungsi: Melakukan tiga panggilan HTTP beruntun (POST reservasi, POST JSON webhook QRIS, GET `landing.index`), disertai `$kamar->fresh()->status` untuk membaca langsung status terbaru dari database.
- Kegunaan: Memverifikasi alur bisnis bahwa hanya admin yang berhak mengunci kamar fisik, sehingga mencegah booking iseng yang belum disetujui menahan inventaris.
- Manfaat & Dampak: Di baris 155-156, `assertSee('Kamar ' . ...)` dan `assertSee('✓ Tersedia')` dicek terpisah di seluruh HTML halaman; karena masih ada 31 kamar lain yang tersedia, teks `✓ Tersedia` bisa saja berasal dari kartu kamar lain, bukan khusus kartu `$kamar` ini.

#### Baris 159-200: Skenario 3, penguncian kamar menjadi `terisi` saat admin approval
```php
    public function test_room_automatically_locks_to_occupied_on_admin_approval(): void
    {
        $kamar = Kamar::where('tipe', 'vip')->first();
        $this->assertNotNull($kamar);

        // Buat reservasi lunas
        $reservasi = Reservasi::create([
            'user_id' => $this->tenant->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => $kamar->harga_bulan,
            'is_dp' => false,
            'status' => 'lunas',
            'order_id' => 'RSV-CONF-001'
        ]);

        // Simulasikan Admin melakukan konfirmasi reservasi
        $response = $this->actingAs($this->admin)
            ->post(route('admin.reservasi.konfirmasi', $reservasi->id), [
                'nik' => '1234567890123456',
                'nama_wali' => 'Wali Digital',
                'no_wali' => '081234567890',
                'catatan_admin' => 'Approved',
            ]);

        $response->assertRedirect(route('admin.reservasi.index'));

        // Assert: Kamar berubah status menjadi 'terisi' secara instan
        $this->assertEquals('terisi', $kamar->fresh()->status);
        $this->assertDatabaseHas('penyewa', [
            'user_id' => $this->tenant->id,
            'kamar_id' => $kamar->id,
            'status' => 'aktif',
            'nik' => '1234567890123456'
        ]);
    }
```
- Arti: Membuat reservasi `lunas` untuk kamar VIP, lalu menyimulasikan admin menekan tombol konfirmasi dengan menyertakan NIK dan data wali.
- Fungsi: Mengirim POST ke `admin.reservasi.konfirmasi`, memverifikasi redirect ke `admin.reservasi.index`, status kamar berubah ke `terisi`, dan baris baru terbentuk di tabel `penyewa` berstatus `aktif`.
- Kegunaan: Mengonfirmasi titik transisi resmi dari calon penghuni menjadi penyewa aktif sekaligus penguncian kamar.
- Manfaat & Dampak: Jika observer atau service konfirmasi gagal mengubah status kamar, dua reservasi berbeda bisa disetujui ke kamar VIP yang sama.

#### Baris 202-250: Skenario 4, kebijakan manual unlock pasca-checkout
```php
    public function test_manual_unlock_policy_enforcement_post_checkout(): void
    {
        $kamar = Kamar::where('tipe', 'deluxe')->first();
        $this->assertNotNull($kamar);

        // Daftarkan penyewa aktif langsung (baris 210-221) dan set kamar 'terisi' (baris 224)

        // Aksi Uji A (Proses Checkout)
        $responseCheckout = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.checkout.process', $penyewa->id), [
                'apakah_ada_kerusakan' => 0,
            ]);

        $responseCheckout->assertRedirect(route('admin.penyewa.index'));
        $this->assertEquals('nonaktif', $penyewa->fresh()->status);

        // Assert Kritis: Kamar WAJIB TETAP 'terisi'
        $this->assertEquals('terisi', $kamar->fresh()->status);

        // Aksi Uji B (Pelepasan Status Manual)
        $responseUnlock = $this->actingAs($this->admin)
            ->patch(route('admin.kamar.updateStatus', $kamar->id), [
                'status' => 'preview', // Wait, the validation only allows 'tersedia,terisi,maintenance', let's use 'tersedia'
                'status' => 'tersedia',
            ]);

        $responseUnlock->assertRedirect(route('admin.kamar.index'));

        // Assert Akhir: Status berubah menjadi 'tersedia' setelah pelepasan manual
        $this->assertEquals('tersedia', $kamar->fresh()->status);
    }
}
```
- Arti: Melengkapi uji checkout dari `BusinessPolicyEnforcementTest` dengan menambahkan langkah pelepasan status kamar secara manual oleh admin via PATCH `admin.kamar.updateStatus`.
- Fungsi: Memastikan setelah checkout, penyewa `nonaktif` tetapi kamar tetap `terisi`, lalu setelah admin mengirim PATCH `status => 'tersedia'`, kamar benar-benar terbuka kembali.
- Kegunaan: Menguji jalur operasional penuh dari kamar dihuni, dikosongkan, sampai siap dipasarkan lagi.
- Manfaat & Dampak: Pada baris 241-242 terdapat key array duplikat `'status' => 'preview'` tepat di atas `'status' => 'tersedia'`. PHP otomatis menimpa elemen pertama dengan elemen kedua, jadi test tetap berjalan, tetapi baris 241 adalah sisa eksperimen yang sebaiknya dihapus (dan skenario validasi gagal `'preview'` dibuat sebagai request terpisah jika memang ingin diuji).

**Catatan Baris Kritis**
- Baris 35-40: `Http::fake` hanya memalsukan `api.fonnte.com/*`, belum menyertakan endpoint Midtrans Snap maupun `Mail::fake()`.
- Baris 52 & 62: Nomor telepon real-format (`62895330031313` dan `6282219575575`) hardcoded di file test.
- Baris 241-242: Duplikasi key `'status'` dalam satu array literal PHP (`'preview'` ditimpa oleh `'tersedia'`).

## `tests/Feature/KamarListRenderingTest.php` (127 baris)

**Konteks File**
File ini menguji halaman katalog kamar publik (`landing.kamar`) dari sisi tampilan HTML yang di-render Blade. Tiga method-nya mengecek akses pengunjung tamu (guest), akses penyewa yang sudah login, dan keberadaan elemen HTML filter interaktif (tombol kategori serta input pencarian) yang diikat oleh JavaScript frontend.

### Bedah Per Baris / Blok Kode

#### Baris 1-30: Namespace, import, dan `setUp()`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\Fasilitas;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class KamarListRenderingTest extends TestCase
{
    use RefreshDatabase;

    private User $tenant;

    protected function setUp(): void
    {
        parent::setUp();

        // Inisialisasi User Penyewa
        $this->tenant = User::create([
            'nama' => 'Penyewa Digital',
            'email' => 'tenant.digital@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '6282219575575',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Membuat kelas test dengan reset database otomatis dan satu user penyewa default di `setUp()`.
- Fungsi: Menyiapkan akun `$this->tenant` untuk skenario kedua.
- Kegunaan: Menguji halaman katalog tanpa harus menjalankan seluruh seeder 32 kamar.
- Manfaat & Dampak: Import `App\Models\Fasilitas` (baris 6) tidak digunakan. Pembuatan `$this->tenant` di `setUp()` membuat dua test lain yang hanya butuh guest tetap mengeksekusi satu `INSERT` user dan `bcrypt()` yang sebenarnya tidak terpakai.

#### Baris 32-86: Render halaman katalog untuk pengunjung tamu
```php
    public function test_catalog_page_renders_successfully_for_guest(): void
    {
        // Setup room data (baris 38-63):
        // $vipRoom: nomor 101, vip, 1400000, status 'tersedia'
        // $deluxeRoom: nomor 102, deluxe, 950000, status 'terisi'
        // $maintenanceRoom: nomor 103, standar, 750000, status 'maintenance'

        // Access route as guest
        $response = $this->get(route('landing.kamar'));
        $response->assertStatus(200);

        // Assert title and key text elements
        $response->assertSee('KATALOG UNIT KAMAR');
        $response->assertSee('Semua Tipe');

        // Assert room status representations
        // Available room should show "Pesan Unit"
        $response->assertSee('Kamar 101');
        $response->assertSee('✓ Tersedia');
        $response->assertSee('Pesan Unit');

        // Occupied room should show "Tanya WA" or "TERISI"
        $response->assertSee('Kamar 102');
        $response->assertSee('TERISI');
        $response->assertSee('Tanya WA');

        // Maintenance room should not be displayed
        $response->assertDontSee('Kamar 103');
    }
```
- Arti: Menyiapkan tiga kamar dengan tiga status berbeda (`tersedia`, `terisi`, `maintenance`), lalu membuka `landing.kamar` tanpa login.
- Fungsi: Mengecek HTTP 200, judul `KATALOG UNIT KAMAR`, tombol `Pesan Unit` dan badge `✓ Tersedia` untuk kamar kosong, badge `TERISI` serta tombol `Tanya WA` untuk kamar terisi, dan memastikan kamar `maintenance` (`Kamar 103`) disembunyikan memakai `assertDontSee`.
- Kegunaan: Memverifikasi aturan visibilitas katalog publik agar kamar rusak/maintenance tidak tampil dan pengunjung tahu mana unit yang bisa langsung dipesan.
- Manfaat & Dampak: Karena hanya ada satu kamar per status, pengecekan `assertSee` cukup akurat untuk membedakan badge antar-status. Jika suatu saat copy tombol `Pesan Unit` diubah di view, test ini langsung mendeteksi perubahan tersebut.

#### Baris 88-107: Render halaman katalog untuk penyewa terautentikasi
```php
    public function test_catalog_page_renders_successfully_for_authenticated_tenant(): void
    {
        $room = Kamar::create([
            'nomor_kamar' => '104',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'tersedia',
        ]);

        // Access route as logged in tenant
        $response = $this->actingAs($this->tenant)->get(route('landing.kamar'));
        $response->assertStatus(200);
        $response->assertSee('Kamar 104');
        $response->assertSee('Pesan Unit');
    }
```
- Arti: Mengecek bahwa penyewa yang sudah login tetap bisa membuka katalog kamar publik tanpa terkena redirect atau error navbar `@auth`.
- Fungsi: Memanggil `actingAs($this->tenant)->get(route('landing.kamar'))` dan memeriksa status 200 serta kemunculan `Kamar 104` dan `Pesan Unit`.
- Kegunaan: Menjaga pengalaman calon penghuni yang baru mendaftar akun lalu menjelajahi daftar unit.
- Manfaat & Dampak: Menangkap bug umum di Blade saat blok `@auth` mencoba membaca relasi `auth()->user()->penyewa->...` yang masih `null` pada akun baru.

#### Baris 109-127: Keberadaan ID elemen filter interaktif
```php
    public function test_catalog_page_contains_interactive_filter_elements(): void
    {
        $response = $this->get(route('landing.kamar'));
        $response->assertStatus(200);

        // Assert existence of category button IDs
        $response->assertSee('id="btn-cat-all"', false);
        $response->assertSee('id="btn-cat-vip"', false);
        $response->assertSee('id="btn-cat-deluxe"', false);
        $response->assertSee('id="btn-cat-standar"', false);

        // Assert search input ID
        $response->assertSee('id="kamar-search-input"', false);
        $response->assertSee('id="kamar-not-found"', false);
    }
}
```
- Arti: Mengecek enam atribut `id="..."` yang dibutuhkan oleh skrip filter dan pencarian katalog kamar.
- Fungsi: Argumen kedua `false` pada `assertSee()` menonaktifkan HTML escaping (`e()`), sehingga tanda kutip ganda `"` pada `id="btn-cat-all"` dicocokkan langsung ke markup HTML mentah.
- Kegunaan: Menjaga kontrak antara template Blade dan selector JavaScript (`document.getElementById`).
- Manfaat & Dampak: Tanpa argumen `false`, PHPUnit akan mencari `id=&quot;btn-cat-all&quot;` dan selalu gagal. Ini tidak menguji logika JS-nya sendiri (PHPUnit tidak menjalankan browser), hanya mengecek bahwa kait DOM-nya tidak sengaja terhapus saat merapikan Tailwind.

**Catatan Baris Kritis**
- File ini murni uji render tampilan katalog publik tanpa jalur keamanan, pembayaran, atau mutasi database kritis; satu-satunya catatan kecil adalah import `Fasilitas` yang tidak terpakai di baris 6 dan literal nomor HP di baris 26.

## `tests/Feature/MidtransCallbackControllerTest.php` (321 baris)

**Konteks File**
File ini menguji endpoint webhook pembayaran tagihan bulanan (`api.midtrans.callback`) yang menerima notifikasi server-to-server dari Midtrans. Lima test-nya (termasuk satu yang memakai PHPUnit `#[DataProvider]`) menguji penolakan signature palsu, pelunasan `settlement` beserta pencatatan VA BCA dan event `PembayaranBerhasil`, idempotency saat callback datang dua kali, fallback pencocokan `order_id` dengan suffix timestamp, serta ekstraksi `bank` dan `va_number` di empat kanal pembayaran.

### Bedah Per Baris / Blok Kode

#### Baris 1-63: Namespace, import, properti, dan `setUp()`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Events\PembayaranBerhasil;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Event;
use PHPUnit\Framework\Attributes\DataProvider;
use Tests\TestCase;

class MidtransCallbackControllerTest extends TestCase
{
    use RefreshDatabase;

    private User $user;
    private Kamar $kamar;
    private Penyewa $penyewa;
    private string $serverKey = 'dummy_server_key';

    protected function setUp(): void
    {
        parent::setUp();
        
        Config::set('midtrans.server_key', $this->serverKey);

        // Baris 32-62: User::create ('budi.tagihan@example.com'),
        //              Kamar::create ('201', terisi, 1000000),
        //              Penyewa::create (aktif, deposit 200000, bulanan, durasi 1)
    }
```
- Arti: Menyiapkan satu penyewa aktif lengkap dengan kamar `201` dan menyetel `midtrans.server_key` menjadi `'dummy_server_key'`.
- Fungsi: Mengonfigurasi fixture dasar agar setiap test tinggal membuat record `Tagihan` lalu menembak webhook JSON.
- Kegunaan: Mengisolasi pengujian webhook dari server key asli di `.env`.
- Manfaat & Dampak: Memakai atribut modern `PHPUnit\Framework\Attributes\DataProvider` (bukan anotasi docblock `@dataProvider` yang mulai deprecated di PHPUnit 11/12).

#### Baris 65-71: Helper `generateSignature()`
```php
    private function generateSignature(string $orderId, string $statusCode, string $grossAmount): string
    {
        return hash('sha512', $orderId . $statusCode . $grossAmount . $this->serverKey);
    }
```
- Arti: Membentuk `signature_key` SHA-512 yang valid untuk payload webhook uji.
- Fungsi: Menggabungkan tiga string payload plus `$this->serverKey` lalu menghitung digest SHA-512.
- Kegunaan: Dipakai di empat test pembayaran valid di bawahnya.
- Manfaat & Dampak: Semua test di file ini memakai format desimal dua digit `'1000000.00'` (sesuai format asli Midtrans), berbeda dari `BusinessPolicyEnforcementTest` yang memakai `'1000000'`.

#### Baris 73-102: Penolakan HTTP 403 untuk signature tidak valid
```php
    public function test_callback_tagihan_ditolak_jika_signature_tidak_valid(): void
    {
        $tagihan = Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-BUDI-201',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'pending',
        ]);

        $response = $this->postJson(route('api.midtrans.callback'), [
            'order_id' => $tagihan->order_id,
            'status_code' => '200',
            'gross_amount' => '1000000.00',
            'signature_key' => 'invalid_signature_key',
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-123'
        ]);

        $response->assertStatus(403)
            ->assertJsonFragment(['message' => 'Unauthorized']);
    }
```
- Arti: Mengirim payload `settlement` dengan `signature_key` palsu `'invalid_signature_key'` dan mengecek bahwa server menolaknya dengan status 403.
- Fungsi: Memverifikasi lapisan autentikasi HMAC/SHA-512 webhook di controller.
- Kegunaan: Mencegah pihak luar melunasi tagihan sendiri dengan mengirim POST JSON palsu ke endpoint publik webhook.
- Manfaat & Dampak: Akan lebih kuat jika ditambah `$this->assertEquals('pending', $tagihan->fresh()->status)` untuk membuktikan database tidak sempat termodifikasi sebelum respons 403 dikembalikan.

#### Baris 104-160: Callback `settlement` melunasi tagihan dan membuat `Pembayaran`
```php
    public function test_callback_tagihan_mengubah_status_menjadi_lunas_dan_membuat_pembayaran(): void
    {
        Event::fake();

        $tagihan = Tagihan::create([
            // ... order_id 'TGH-BUDI-202', nominal_pokok 1000000, nominal_total 1000000, status 'pending'
        ]);

        $signature = $this->generateSignature($tagihan->order_id, '200', '1000000.00');

        $response = $this->postJson(route('api.midtrans.callback'), [
            'order_id' => $tagihan->order_id,
            'status_code' => '200',
            'gross_amount' => '1000000.00',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'bank_transfer',
            'transaction_id' => 'tx-settle-102',
            'va_numbers' => [
                [
                    'bank' => 'bca',
                    'va_number' => '1234567890'
                ]
            ],
            'settlement_time' => '2026-06-17 18:00:00'
        ]);

        $response->assertStatus(200)
            ->assertJsonFragment(['message' => 'Callback handled successfully']);

        $tagihan->refresh();
        $this->assertEquals('lunas', $tagihan->status);
        $this->assertEquals('midtrans', $tagihan->metode_pembayaran);

        $this->assertDatabaseHas('pembayaran', [
            'tagihan_id' => $tagihan->id,
            'transaction_id' => 'tx-settle-102',
            'payment_type' => 'bank_transfer',
            'bank' => 'bca',
            'va_number' => '1234567890',
            'nominal' => 1000000.00,
            'status_midtrans' => 'settlement'
        ]);

        Event::assertDispatched(PembayaranBerhasil::class);
    }
```
- Arti: Menguji jalur sukses utama untuk pembayaran transfer VA BCA (`va_numbers[0]`).
- Fungsi: Memalsukan semua event dengan `Event::fake()`, mengirim POST callback bertanda tangan sah, lalu mengecek respons 200, perubahan `tagihan.status` ke `lunas`, `metode_pembayaran` ke `midtrans`, detail baris `pembayaran` (termasuk `bank => 'bca'` dan `va_number => '1234567890'`), serta pemicuan `PembayaranBerhasil`.
- Kegunaan: Memastikan pelunasan otomatis via VA BCA tersimpan lengkap untuk kebutuhan audit dan nota.
- Manfaat & Dampak: Pemakaian `Event::fake()` tanpa argumen mencegah listener `PembayaranBerhasil` berjalan, tetapi perhatikan bahwa event model Eloquent juga ikut mati. Karena test ini tidak bergantung pada observer `Tagihan`, hasilnya aman.

#### Baris 162-201: Idempotency ketika tagihan sudah `lunas`
```php
    public function test_callback_tagihan_idempotency_kembali_200_jika_sudah_lunas(): void
    {
        $tagihan = Tagihan::create([
            // ... order_id 'TGH-BUDI-203', status 'lunas'
        ]);

        $pembayaran = Pembayaran::create([
            'tagihan_id' => $tagihan->id,
            'transaction_id' => 'tx-dup-203',
            'payment_type' => 'credit_card',
            'nominal' => 1000000.00,
            'status_midtrans' => 'settlement'
        ]);

        $signature = $this->generateSignature($tagihan->order_id, '200', '1000000.00');

        $response = $this->postJson(route('api.midtrans.callback'), [
            'order_id' => $tagihan->order_id,
            'status_code' => '200',
            'gross_amount' => '1000000.00',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-dup-203'
        ]);

        $response->assertStatus(200)
            ->assertJsonFragment(['message' => 'Already processed']);
    }
```
- Arti: Menyimulasikan Midtrans mengirim ulang webhook untuk tagihan yang statusnya sudah `lunas`.
- Fungsi: Mengecek server mengembalikan HTTP `200` (bukan 4xx/5xx agar Midtrans berhenti melakukan retry) dengan pesan `'Already processed'`.
- Kegunaan: Mencegah pencatatan pembayaran ganda saat jaringan retry.
- Manfaat & Dampak: Akan lebih ketat jika turut memanggil `$this->assertDatabaseCount('pembayaran', 1)` untuk membuktikan tidak ada baris duplikat yang tersisip sebelum early return.

#### Baris 203-238: Pencocokan fallback `order_id` dengan suffix timestamp
```php
    public function test_callback_tagihan_berhasil_mencocokkan_order_id_menggunakan_fallback_suffix(): void
    {
        $tagihan = Tagihan::create([
            // ... order_id 'TGH-BUDI-204', status 'pending'
        ]);

        $dynamicOrderId = $tagihan->order_id . '-' . time();
        $signature = $this->generateSignature($dynamicOrderId, '200', '1000000.00');

        $response = $this->postJson(route('api.midtrans.callback'), [
            'order_id' => $dynamicOrderId,
            'status_code' => '200',
            'gross_amount' => '1000000.00',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-fallback-204'
        ]);

        $response->assertStatus(200)
            ->assertJsonFragment(['message' => 'Callback handled successfully']);

        $tagihan->refresh();
        $this->assertEquals('lunas', $tagihan->status);
    }
```
- Arti: Menguji skenario saat user menekan tombol bayar ulang dan sistem mengirim `order_id` berimbuhan `-<timestamp>` ke Midtrans agar tidak ditolak sebagai order ID duplikat.
- Fungsi: Menyusun `$dynamicOrderId = $tagihan->order_id . '-' . time()`, menghitung signature atas string dinamis tersebut, lalu mengecek controller tetap berhasil menemukan dan melunasi `TGH-BUDI-204`.
- Kegunaan: Menyelamatkan pembayaran sah dari sesi Snap yang di-refresh atau dicoba ulang.
- Manfaat & Dampak: Di method ini tidak ada `Event::fake()`, sehingga listener `PembayaranBerhasil` (jika ada) akan ikut aktif.

#### Baris 240-279: Data provider empat kanal pembayaran
```php
    public static function paymentChannelProvider(): array
    {
        return [
            'Permata Virtual Account' => [
                [
                    'payment_type' => 'bank_transfer',
                    'permata_va_number' => '87780000001',
                ],
                'permata',
                '87780000001'
            ],
            'Mandiri Bill / E-Channel' => [
                [
                    'payment_type' => 'echannel',
                    'bill_key' => '99000101',
                ],
                'mandiri',
                '99000101'
            ],
            'Convenience Store (Alfamart)' => [
                [
                    'payment_type' => 'cstore',
                    'store' => 'alfamart',
                    'payment_code' => 'ALFA98765',
                ],
                'alfamart',
                'ALFA98765'
            ],
            'GoPay / QRIS' => [
                [
                    'payment_type' => 'gopay',
                ],
                'gopay',
                null
            ]
        ];
    }
```
- Arti: Daftar empat pasangan input-output untuk menguji parsing payload Midtrans yang bentuk JSON-nya berbeda-beda per metode bayar.
- Fungsi: PHPUnit menjalankan method test terkait sekali untuk setiap entri array: Permata VA (`permata_va_number`), Mandiri E-Channel (`bill_key`), Alfamart (`store` + `payment_code`), dan GoPay (`va_number` bernilai `null`).
- Kegunaan: Memastikan semua kanal utama Midtrans mengekstrak nama `bank` dan nomor `va_number` dengan seragam.
- Manfaat & Dampak: Menambah kanal baru (misalnya Indomaret atau BRI VA) cukup menambah satu blok array di sini tanpa menyalin seluruh method test.

#### Baris 281-321: Test ekstraksi bank dan VA dengan `#[DataProvider]`
```php
    #[DataProvider('paymentChannelProvider')]
    public function test_callback_tagihan_mengekstrak_bank_dan_va_yang_tepat_untuk_berbagai_channel(array $payload, ?string $expectedBank, ?string $expectedVa): void
    {
        $tagihan = Tagihan::create([
            'penyewa_id' => $this->penyewa->id,
            'order_id' => 'TGH-CHANNEL-' . rand(1000, 9999),
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'pending',
        ]);

        $signature = $this->generateSignature($tagihan->order_id, '200', '1000000.00');

        $basePayload = [
            'order_id' => $tagihan->order_id,
            'status_code' => '200',
            'gross_amount' => '1000000.00',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'transaction_id' => 'tx-' . uniqid(),
            'settlement_time' => '2026-06-17 18:00:00'
        ];

        $fullPayload = array_merge($basePayload, $payload);

        $response = $this->postJson(route('api.midtrans.callback'), $fullPayload);

        $response->assertStatus(200);

        $this->assertDatabaseHas('pembayaran', [
            'tagihan_id' => $tagihan->id,
            'bank' => $expectedBank,
            'va_number' => $expectedVa,
            'status_midtrans' => 'settlement'
        ]);
    }
}
```
- Arti: Menggabungkan payload dasar webhook dengan potongan payload tiap channel dari data provider, lalu mengecek hasil ekstraksi `bank` dan `va_number` di tabel `pembayaran`.
- Fungsi: Berjalan 4 kali (masing-masing dengan database segar dari `RefreshDatabase`), memanggil `array_merge`, mengirim POST JSON, dan memverifikasi baris `pembayaran`.
- Kegunaan: Menjaga konsistensi laporan pembayaran lintas kanal agar tidak ada kolom `bank` yang tiba-tiba `null` pada pembayaran Mandiri atau Alfamart.
- Manfaat & Dampak: Seperti test fallback di atas, method ini tidak memanggil `Event::fake()`, sehingga efek samping event `PembayaranBerhasil` berjalan 4 kali. Juga belum ada skenario uji untuk mismatch `gross_amount` (misal tagihan `1000000.00` tetapi callback mengirim `100.00` dengan signature valid).

**Catatan Baris Kritis**
- Baris 90-101: Verifikasi 403 signature tidak valid adalah pengaman utama endpoint publik webhook tagihan; sebaiknya diperkuat dengan pengecekan `status` tagihan tetap `pending`.
- Baris 199-200: Test idempotency belum mengecek `assertDatabaseCount('pembayaran', 1)`.
- Baris 206 & 282: Tidak memanggil `Event::fake()` maupun `Http::fake()`, berbeda dengan baris 109; jika ada listener yang mengirim notifikasi WA/email, panggilan nyata bisa terjadi saat test ini berjalan.

## `tests/Feature/MidtransReservasiCallbackControllerTest.php` (301 baris)

**Konteks File**
File ini adalah pasangan dari `MidtransCallbackControllerTest`, khusus untuk endpoint webhook reservasi (`api.midtrans.callback-reservasi`). Tujuh method-nya menguji keamanan signature, percabangan status `dp` vs `lunas` (termasuk status Midtrans `capture`), respons 404 untuk order ID tak dikenal, idempotency, pembatalan saat `expire`, serta fallback regex untuk `order_id` lama.

### Bedah Per Baris / Blok Kode

#### Baris 1-51: Namespace, properti, `setUp()`, dan `generateSignature()`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Reservasi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Config;
use Tests\TestCase;

class MidtransReservasiCallbackControllerTest extends TestCase
{
    use RefreshDatabase;

    private User $user;
    private Kamar $kamar;
    private string $serverKey = 'dummy_server_key';

    protected function setUp(): void
    {
        parent::setUp();
        
        Config::set('midtrans.server_key', $this->serverKey);

        // Baris 26-42: User::create ('penyewa@dummy.com', role 'penyewa')
        //              Kamar::create ('101', standar, 12.5 m2, 1000000, 'tersedia')
    }

    private function generateSignature(string $orderId, string $statusCode, string $grossAmount): string
    {
        return hash('sha512', $orderId . $statusCode . $grossAmount . $this->serverKey);
    }
```
- Arti: Menyiapkan user calon penyewa, kamar `101` berstatus `tersedia`, server key uji, dan helper SHA-512.
- Fungsi: Tidak membutuhkan record `Penyewa` karena reservasi terjadi sebelum konfirmasi admin.
- Kegunaan: Memberi titik awal seragam bagi seluruh 7 skenario webhook reservasi.
- Manfaat & Dampak: Tidak ada `Event::fake()` ataupun `Http::fake()` di `setUp()`. Kalau controller memicu `ReservasiDibayar` dan queue berjalan secara sync, listener bisa mencoba mengirim notifikasi keluar.

#### Baris 53-83: Penolakan HTTP 403 saat signature palsu
```php
    public function test_callback_ditolak_jika_signature_tidak_valid(): void
    {
        $reservasi = Reservasi::create([
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1000000,
            'is_dp' => false,
            'status' => 'pending',
            'order_id' => 'RSV-1-1234567890'
        ]);

        $response = $this->postJson(route('api.midtrans.callback-reservasi'), [
            'order_id' => $reservasi->order_id,
            'status_code' => '200',
            'gross_amount' => '1000000',
            'signature_key' => 'invalid_signature_key',
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-123'
        ]);

        $response->assertStatus(403)
            ->assertJsonFragment(['message' => 'Unauthorized']);
    }
```
- Arti: Mengirim webhook palsu ke `api.midtrans.callback-reservasi` dan memverifikasi penolakan 403 `Unauthorized`.
- Fungsi: Menguji gerbang verifikasi signature khusus reservasi.
- Kegunaan: Mencegah peretas menandai reservasi sebagai lunas tanpa membayar.
- Manfaat & Dampak: Sama seperti file callback tagihan, belum ada assertion lanjutan bahwa `$reservasi->fresh()->status` tetap `'pending'`.

#### Baris 85-125: Perubahan status ke `dp` untuk reservasi uang muka
```php
    public function test_callback_mengubah_status_menjadi_dp_jika_reservasi_dp(): void
    {
        $reservasi = Reservasi::create([
            // ... total_harga 1000000, is_dp true, nominal_dp 300000, nominal_sisa 700000,
            //     status 'pending', order_id 'RSV-1-1234567890'
        ]);

        $signature = $this->generateSignature($reservasi->order_id, '200', '300000');

        $response = $this->postJson(route('api.midtrans.callback-reservasi'), [
            'order_id' => $reservasi->order_id,
            'status_code' => '200',
            'gross_amount' => '300000',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-123'
        ]);

        $response->assertStatus(200)
            ->assertJsonFragment(['message' => 'Callback processed successfully']);

        $reservasi->refresh();
        $this->assertEquals('dp', $reservasi->status);
        $this->assertEquals('tx-123', $reservasi->transaction_id);
        $this->assertEquals('midtrans', $reservasi->metode_pembayaran);
        $this->assertNotNull($reservasi->tanggal_konfirmasi);
    }
```
- Arti: Memverifikasi bahwa saat `is_dp` bernilai `true` dan webhook `settlement` datang sebesar `300000`, status reservasi berubah menjadi `dp` (bukan `lunas`).
- Fungsi: Mengecek empat kolom pada tabel `reservasi`: `status`, `transaction_id`, `metode_pembayaran`, dan `tanggal_konfirmasi` tidak null.
- Kegunaan: Mendukung skema pembayaran DP 30% di awal sehingga sisa `700000` masih bisa dilacak oleh admin saat konfirmasi.
- Manfaat & Dampak: Jika flag `is_dp` salah dicek di controller, penyewa yang baru bayar 300 ribu bisa langsung tercatat lunas penuh.

#### Baris 127-162: Perubahan status ke `lunas` untuk pembayaran penuh (`capture`)
```php
    public function test_callback_mengubah_status_menjadi_lunas_jika_reservasi_lunas_penuh(): void
    {
        $reservasi = Reservasi::create([
            // ... total_harga 1000000, is_dp false, status 'pending', order_id 'RSV-2-1234567890'
        ]);

        $signature = $this->generateSignature($reservasi->order_id, '200', '1000000');

        $response = $this->postJson(route('api.midtrans.callback-reservasi'), [
            'order_id' => $reservasi->order_id,
            'status_code' => '200',
            'gross_amount' => '1000000',
            'signature_key' => $signature,
            'transaction_status' => 'capture',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-456'
        ]);

        $response->assertStatus(200);

        $reservasi->refresh();
        $this->assertEquals('lunas', $reservasi->status);
        $this->assertEquals('tx-456', $reservasi->transaction_id);
    }
```
- Arti: Menguji pelunasan penuh menggunakan `transaction_status => 'capture'` (status khas pembayaran kartu kredit di Midtrans).
- Fungsi: Mengecek respons 200, status berubah ke `lunas`, dan `transaction_id` tersimpan `'tx-456'`.
- Kegunaan: Memastikan pembayaran kartu kredit ikut dikenali sebagai pembayaran berhasil selain `settlement`.
- Manfaat & Dampak: Payload tidak menyertakan field `fraud_status` (`accept` vs `challenge`). Kalau controller tidak memeriksa `fraud_status`, transaksi `capture` yang masih `challenge` bisa ikut dianggap lunas.

#### Baris 164-183: Respons 404 untuk `order_id` yang tidak ditemukan
```php
    public function test_callback_memberikan_404_jika_reservasi_tidak_ditemukan(): void
    {
        $signature = $this->generateSignature('RSV-UNKNOWN', '200', '1000000');

        $response = $this->postJson(route('api.midtrans.callback-reservasi'), [
            'order_id' => 'RSV-UNKNOWN',
            'status_code' => '200',
            'gross_amount' => '1000000',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-789'
        ]);

        $response->assertStatus(404)
            ->assertJsonFragment(['message' => 'Reservation not found']);
    }
```
- Arti: Mengirim webhook bertanda tangan valid untuk `order_id` yang tidak ada di database dan mengharapkan HTTP 404.
- Fungsi: Memastikan controller tidak crash 500 akibat `Call to a member function on null` saat `Reservasi` tidak ketemu.
- Kegunaan: Memberi sinyal jelas kepada Midtrans jika terjadi ketidakcocokan order (misal webhook sandbox nyasar ke database lain).
- Manfaat & Dampak: Menjaga kestabilan endpoint dan kebersihan log error server.

#### Baris 185-221: Idempotency saat reservasi sudah diproses
```php
    public function test_callback_idempotency_kembali_200_jika_sudah_diproses(): void
    {
        $reservasi = Reservasi::create([
            // ... is_dp false, status 'lunas', order_id 'RSV-3-1234567890' (transaction_id masih null)
        ]);

        $signature = $this->generateSignature($reservasi->order_id, '200', '1000000');

        $response = $this->postJson(route('api.midtrans.callback-reservasi'), [
            'order_id' => $reservasi->order_id,
            'status_code' => '200',
            'gross_amount' => '1000000',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-dup'
        ]);

        $response->assertStatus(200)
            ->assertJsonFragment(['message' => 'Reservation transaction already handled']);

        $reservasi->refresh();
        $this->assertEquals('lunas', $reservasi->status);
        $this->assertNull($reservasi->transaction_id); // should not be updated since we returned early
    }
```
- Arti: Mengecek bahwa webhook duplikat untuk reservasi berstatus `lunas` langsung mengembalikan 200 tanpa menimpa kolom `transaction_id`.
- Fungsi: Sengaja membiarkan `transaction_id` awal bernilai `null`, lalu memastikan setelah POST dengan `'tx-dup'`, nilainya tetap `null`.
- Kegunaan: Mencegah callback susulan mengubah data transaksi yang sudah selesai atau mengirim ulang notifikasi pembayaran berhasil.
- Manfaat & Dampak: Lebih meyakinkan daripada test idempotency di file tagihan karena langsung membuktikan tidak ada operasi `UPDATE` pada baris database.

#### Baris 223-257: Pembatalan reservasi pada status gagal pembayaran
```php
    public function test_callback_membatalkan_reservasi_jika_status_pembayaran_deny_cancel_expire(): void
    {
        $reservasi = Reservasi::create([
            // ... is_dp false, status 'pending', order_id 'RSV-4-1234567890'
        ]);

        $signature = $this->generateSignature($reservasi->order_id, '200', '1000000');

        $response = $this->postJson(route('api.midtrans.callback-reservasi'), [
            'order_id' => $reservasi->order_id,
            'status_code' => '200',
            'gross_amount' => '1000000',
            'signature_key' => $signature,
            'transaction_status' => 'expire',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-failed'
        ]);

        $response->assertStatus(200);

        $reservasi->refresh();
        $this->assertEquals('batal', $reservasi->status);
    }
```
- Arti: Menyimulasikan pembayaran yang kedaluwarsa (`expire`) sehingga status reservasi berubah dari `pending` ke `batal`.
- Fungsi: Mengirim callback `expire` dengan signature sah, lalu memeriksa HTTP 200 dan `$reservasi->status === 'batal'`.
- Kegunaan: Membersihkan reservasi yang ditinggalkan calon penyewa tanpa campur tangan admin.
- Manfaat & Dampak: Meskipun nama method-nya menyebut `deny_cancel_expire`, body test hanya menguji `'expire'` (belum memakai data provider untuk `'deny'` dan `'cancel'`). Selain itu `status_code` dikirim `'200'`, padahal Midtrans biasa mengirim `'202'` atau `'201'` untuk transaksi gagal/expired.

#### Baris 259-301: Fallback regex untuk `order_id` lama setelah refresh token
```php
    public function test_callback_berhasil_mencocokkan_order_id_lama_menggunakan_regex_fallback(): void
    {
        $reservasi = Reservasi::create([
            // ... status 'pending', order_id 'RSV-TMP-WILL-CHANGE'
        ]);

        $reservasiId = $reservasi->id;
        $oldOrderId = "RSV-{$reservasiId}-1111111111";
        $newOrderId = "RSV-{$reservasiId}-2222222222";

        $reservasi->update(['order_id' => $newOrderId]);

        $signature = $this->generateSignature($oldOrderId, '200', '1000000');

        $response = $this->postJson(route('api.midtrans.callback-reservasi'), [
            'order_id' => $oldOrderId,
            'status_code' => '200',
            'gross_amount' => '1000000',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-fallback-ok'
        ]);

        $response->assertStatus(200);

        $reservasi->refresh();
        $this->assertEquals('lunas', $reservasi->status);
        $this->assertEquals('tx-fallback-ok', $reservasi->transaction_id);
    }
}
```
- Arti: Menguji kondisi ketika user sudah terlanjur me-refresh halaman pembayaran (sehingga `order_id` di DB berganti ke `RSV-{id}-2222222222`), tetapi ternyata user membayar memakai kode VA dari `RSV-{id}-1111111111` yang sebelumnya.
- Fungsi: Controller mengekstrak ID reservasi dari pola `RSV-{id}-{timestamp}` via regex saat pencarian exact match gagal, lalu melunasi record yang dimaksud.
- Kegunaan: Mencegah uang penyewa "menggantung" akibat 404 ketika user membayar VA sesi sebelumnya.
- Manfaat & Dampak: Mengurangi tiket komplain pembayaran manual secara drastis, tetapi bergantung erat pada format prefix `RSV-{id}-` agar tidak berubah.

**Catatan Baris Kritis**
- Baris 20-43: Tidak ada `Event::fake()`, `Http::fake()`, atau `Mail::fake()`; seluruh callback sukses bisa memicu event `ReservasiDibayar` dan side effect notifikasi sungguhan jika queue bertipe `sync`.
- Baris 147-155: Payload `capture` tidak menyertakan `fraud_status` dan belum ada test untuk `fraud_status => 'challenge'` atau `gross_amount` yang tidak cocok.
- Baris 226 & 248: Nama test menyebut `deny_cancel_expire`, namun kasus `deny` dan `cancel` belum diuji.

## `tests/Feature/PenyewaTagihanTest.php` (372 baris)

**Konteks File**
File ini menguji fitur portal tagihan dari sudut pandang penyewa, terutama kontrol akses (guest, penyewa nonaktif, penyewa aktif, dan perlindungan anti-IDOR antar-penghuni), pembuatan Snap token Midtrans, tampilan nota cetak, serta satu uji regresi untuk `BillingService::prosesKeterlambatan()` agar denda tidak menghapus komponen deposit di `nominal_total`.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Namespace, import, dan properti kelas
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
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class PenyewaTagihanTest extends TestCase
{
    use RefreshDatabase;

    private User $activeTenantUser;
    private User $inactiveTenantUser;
    private User $otherTenantUser;
    private User $adminUser;
    private Kamar $kamar1;
    private Kamar $kamar2;
    private Penyewa $penyewaActive;
    private Penyewa $penyewaOther;
```
- Arti: Mendeklarasikan delapan properti untuk menampung empat user, dua kamar, dan dua profil penyewa aktif yang akan dipakai ulang di sepuluh method test.
- Fungsi: Menyiapkan tipe data kuat untuk semua aktor pengujian akses.
- Kegunaan: Mempermudah pengujian lintas-akun tanpa membuat ulang fixture di tiap method.
- Manfaat & Dampak: Import `Storage` (baris 13) dan properti `$adminUser` (baris 23) tidak pernah dipakai di body test mana pun, sehingga menyisakan sedikit kode mati di `setUp()`.

#### Baris 29-143: Isolasi HTTP dan pembuatan empat aktor di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();

        // Isolasi HTTP requests (Midtrans & Fonnte WA API)
        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan terisolasi oleh Fonnte Mock',
            ], 200),
            '*midtrans.com/*' => Http::response([
                'token' => 'mock-snap-token-xyz123',
                'redirect_url' => 'https://app.sandbox.midtrans.com/snap/v2/vtweb/mock-snap-token-xyz123',
            ], 200),
        ]);

        // Baris 45-62: Kamar 101 ($kamar1) dan 102 ($kamar2), keduanya standar, 1000000, status 'terisi'
        // Baris 64-99: 4 User (activeTenantUser, inactiveTenantUser, otherTenantUser, adminUser)
        // Baris 101-142: 3 profil Penyewa:
        //   - $penyewaActive -> kamar1, status 'aktif', deposit 200000
        //   - $penyewaOther -> kamar2, status 'aktif', deposit 200000
        //   - anonim -> kamar1, status 'nonaktif', deposit 200000
    }
```
- Arti: Memasang mock HTTP untuk Fonnte dan seluruh subdomain `*midtrans.com/*`, lalu mengisi dua kamar, empat akun user, dan tiga profil penyewa (dua aktif, satu nonaktif).
- Fungsi: Wildcard `*midtrans.com/*` sekaligus menangkap `app.sandbox.midtrans.com` dan `app.midtrans.com`, mengembalikan `token` dan `redirect_url` palsu.
- Kegunaan: Memberi lingkungan lengkap untuk menguji akses milik sendiri, milik orang lain, dan mantan penghuni nonaktif.
- Manfaat & Dampak: Karena setiap method test menjalankan `setUp()` dengan 4 kali `bcrypt('password')`, runtime file ini sedikit lebih berat, namun sangat aman dari kebocoran state antar-test.

#### Baris 145-189: Kontrol akses halaman indeks tagihan (aktif, nonaktif, dan guest)
```php
    public function test_active_tenant_can_access_billing_index(): void
    {
        $tagihan = Tagihan::create([
            'penyewa_id' => $this->penyewaActive->id,
            'order_id' => 'TGH-BUDI-101',
            'periode_bulan' => 6,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => '2026-06-01',
            'tanggal_jatuh_tempo' => '2026-06-10',
            'nominal_pokok' => 1000000,
            'nominal_total' => 1000000,
            'status' => 'pending',
        ]);

        $response = $this->actingAs($this->activeTenantUser)
            ->get(route('penyewa.tagihan.index'));

        $response->assertStatus(200);
        $response->assertSee('Riwayat Tagihan Sewa');
        $response->assertSee('TGH-BUDI-101');
    }

    /**
     * Test inactive tenant is redirected away from billing index.
     */
    public function test_inactive_tenant_can_access_billing_index(): void
    {
        $response = $this->actingAs($this->inactiveTenantUser)
            ->get(route('penyewa.tagihan.index'));

        $response->assertRedirect(route('penyewa.reservasi.dashboard'));
    }

    /**
     * Test guest is redirected to login.
     */
    public function test_guest_cannot_access_billing_index(): void
    {
        $response = $this->get(route('penyewa.tagihan.index'));

        $response->assertRedirect(route('penyewa.login'));
    }
```
- Arti: Tiga skenario akses ke `penyewa.tagihan.index`: penyewa aktif mendapat 200 dan melihat tagihannya, penyewa nonaktif dialihkan ke `penyewa.reservasi.dashboard`, dan guest dialihkan ke `penyewa.login`.
- Fungsi: Menguji middleware autentikasi (`auth`) dan middleware status penyewa aktif secara berurutan.
- Kegunaan: Memastikan hanya penghuni yang sedang aktif yang boleh melihat daftar riwayat tagihan sewa.
- Manfaat & Dampak: Nama method baris 173 (`test_inactive_tenant_can_access_billing_index`) terbalik dari perilakunya; docblock dan assertion baris 178 jelas menguji bahwa penyewa nonaktif ditolak dan dialihkan. Jika tidak membaca isinya, nama ini mudah mengecoh saat melihat output PHPUnit.

#### Baris 191-237: Akses detail tagihan sendiri dan pemblokiran IDOR
```php
    public function test_active_tenant_can_view_own_bill_detail(): void
    {
        // Buat $tagihan milik $penyewaActive (TGH-BUDI-102, pending)
        $response = $this->actingAs($this->activeTenantUser)
            ->get(route('penyewa.tagihan.show', $tagihan->id));

        $response->assertStatus(200);
        $response->assertSee('TGH-BUDI-102');
        $response->assertSee('Bayar Online Sekarang');
    }

    public function test_tenant_cannot_view_other_tenant_bill(): void
    {
        // Buat $tagihanLain milik $penyewaOther (TGH-LAIN-101, pending)
        $response = $this->actingAs($this->activeTenantUser)
            ->get(route('penyewa.tagihan.show', $tagihanLain->id));

        $response->assertStatus(403);
    }
```
- Arti: Mengecek penyewa aktif bisa membuka detail tagihan miliknya (termasuk melihat tombol `Bayar Online Sekarang`), tetapi langsung mendapat HTTP 403 saat mencoba membuka ID tagihan milik penyewa lain.
- Fungsi: Memverifikasi pengecekan kepemilikan (`penyewa_id`) di controller detail tagihan.
- Kegunaan: Menutup celah Insecure Direct Object Reference (IDOR) agar penyewa tidak bisa mengintip tagihan kamar sebelah hanya dengan mengganti angka ID di URL.
- Manfaat & Dampak: Memberi bukti terukur bahwa otorisasi tingkat baris berjalan pada endpoint `penyewa.tagihan.show`.

#### Baris 239-296: Pembuatan Snap token dan render nota cetak
```php
    public function test_active_tenant_can_generate_snap_token(): void
    {
        // Buat $tagihan milik $penyewaActive (TGH-BUDI-103, pending)
        $response = $this->actingAs($this->activeTenantUser)
            ->post(route('penyewa.pembayaran.token', $tagihan->id));

        $response->assertStatus(200);
        $this->assertEquals('mock-snap-token-xyz123', $response->json('snap_token'));
        $this->assertStringStartsWith('TGH-BUDI-103', $response->json('order_id'));
    }

    public function test_active_tenant_can_download_invoice_pdf(): void
    {
        // Buat $tagihan lunas (TGH-BUDI-104) dan $pembayaran settlement (TRX-BUDI-104)
        $response = $this->actingAs($this->activeTenantUser)
            ->get(route('penyewa.nota.cetak', $pembayaran->id));

        $response->assertStatus(200);
        $response->assertViewIs('nota.cetak');
    }
```
- Arti: Method pertama mengecek endpoint token Midtrans mengembalikan JSON berisi `snap_token` palsu dan `order_id` berawalan `TGH-BUDI-103`. Method kedua mengecek halaman nota cetak untuk tagihan lunas me-render view Blade `nota.cetak`.
- Fungsi: `assertStringStartsWith` sengaja dipakai karena endpoint token menambahkan suffix timestamp di belakang `order_id` untuk mencegah duplikasi di sisi Midtrans.
- Kegunaan: Memverifikasi dua titik akhir transaksi penyewa: memulai pembayaran online dan mencetak kuitansi setelah lunas.
- Manfaat & Dampak: Nama method baris 267 masih menggunakan istilah `download_invoice_pdf`, padahal setelah migrasi ke `html2pdf.js` endpoint mengembalikan view HTML `nota.cetak`, bukan file biner `application/pdf`. Selain itu, belum ada test anti-IDOR untuk `penyewa.nota.cetak` di file ini.

#### Baris 298-341: Anti-IDOR untuk pembuatan Snap token tagihan dan reservasi orang lain
```php
    public function test_tenant_cannot_generate_snap_token_for_other_tenant_bill(): void
    {
        // Buat $tagihanLain milik $penyewaOther (TGH-LAIN-102)
        $response = $this->actingAs($this->activeTenantUser)
            ->post(route('penyewa.pembayaran.token', $tagihanLain->id));

        $response->assertStatus(403);
    }

    public function test_tenant_cannot_generate_snap_token_for_other_user_reservation(): void
    {
        $reservasiLain = \App\Models\Reservasi::create([
            'user_id' => $this->otherTenantUser->id,
            'kamar_id' => $this->kamar2->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => Carbon::now()->addDays(5)->toDateString(),
            'tanggal_selesai' => Carbon::now()->addDays(35)->toDateString(),
            'durasi' => 1,
            'total_harga' => 1000000,
            'status' => 'pending',
        ]);

        $response = $this->actingAs($this->activeTenantUser)
            ->post(route('reservasi.pembayaran.token', $reservasiLain->id));

        $response->assertStatus(403);
    }
```
- Arti: Mengecek bahwa `$activeTenantUser` diblokir dengan HTTP 403 ketika mencoba men-generate Snap token untuk tagihan milik penyewa lain maupun reservasi milik user lain.
- Fungsi: Melakukan POST ke dua route terpisah: `penyewa.pembayaran.token` dan `reservasi.pembayaran.token`.
- Kegunaan: Mencegah penyerang memicu pembuatan transaksi Midtrans atau mengganti `order_id` / `snap_token` milik orang lain (yang bisa membatalkan VA aktif korban).
- Manfaat & Dampak: Menjaga integritas sesi pembayaran kedua jenis transaksi di aplikasi.

#### Baris 343-372: Uji regresi agar denda tidak menghapus komponen deposit
```php
    public function test_deposit_is_not_wiped_when_denda_is_applied(): void
    {
        $tagihan = Tagihan::create([
            'penyewa_id' => $this->penyewaActive->id,
            'order_id' => 'TGH-BUDI-DEPOSIT',
            'periode_bulan' => Carbon::now()->subMonth()->month,
            'periode_tahun' => Carbon::now()->subMonth()->year,
            'tanggal_tagihan' => Carbon::now()->subMonth()->startOfMonth()->toDateString(),
            'tanggal_jatuh_tempo' => Carbon::now()->subMonth()->startOfMonth()->addDays(9)->toDateString(),
            'nominal_pokok' => 1000000,
            'nominal_total' => 1200000, // Includes 200,000 deposit
            'status' => 'pending',
        ]);

        // Run the overdue fine calculation process
        app(\App\Services\BillingService::class)->prosesKeterlambatan();

        $tagihan->refresh();
        
        // Assert denda is 5% of nominal_pokok (1,000,000 * 5% = 50,000)
        $this->assertEquals(50000, $tagihan->nominal_denda);
        
        // Assert nominal_total has accumulated the denda (1,200,000 + 50,000 = 1,250,000)
        // If the bug was active, it would have reset the total to 1,050,000, losing the deposit.
        $this->assertEquals(1250000, $tagihan->nominal_total);
    }
}
```
- Arti: Membuat tagihan bulan lalu dengan `nominal_pokok` `1000000` dan `nominal_total` `1200000` (sudah memuat deposit `200000`), lalu menjalankan `BillingService::prosesKeterlambatan()` untuk mengecek bahwa denda `50000` (5% dari pokok) ditambahkan ke `1200000` menjadi `1250000`, bukan menimpa total menjadi `1050000`.
- Fungsi: Menguji perbaikan bug historis di mana rumus lama menghitung `nominal_total = nominal_pokok + nominal_denda` sehingga deposit hilang dari total tagihan.
- Kegunaan: Melindungi piutang kost pada tagihan pertama yang menggabungkan sewa pokok dan deposit.
- Manfaat & Dampak: Pemakaian `Carbon::now()->subMonth()` (bukan `subMonthNoOverflow()`) berisiko gagal secara musiman! Pada tanggal 29-31 Maret (atau 31 Mei, 31 Juli, 31 Oktober, 31 Desember), perilaku overflow Carbon membuat `2026-03-31 -> subMonth()` menjadi `2026-03-03` (masih bulan Maret), sehingga tagihan dianggap masih bulan berjalan dan dendanya tetap `0`.

**Catatan Baris Kritis**
- Baris 173: Nama method `test_inactive_tenant_can_access_billing_index` berlawanan dengan assertion-nya yang mengharapkan redirect (ditolak).
- Baris 291-295: Belum ada test anti-IDOR untuk `penyewa.nota.cetak` (apakah penyewa A bisa melihat kuitansi pembayaran milik penyewa B).
- Baris 351-354: `Carbon::now()->subMonth()` tanpa `subMonthNoOverflow()` dan tanpa `Carbon::setTestNow()` akan flaky pada akhir bulan tertentu (misalnya 29-31 Maret).
- Baris 361: Memanggil `prosesKeterlambatan()` tanpa `Mail::fake()` atau `Event::fake()`, mengandalkan hanya `Http::fake()` di `setUp()`.

## `tests/Feature/ReservasiControllerTest.php` (678 baris)

**Konteks File**
File ini mengumpulkan 14 method feature test untuk berbagai endpoint `ReservasiController` (baik sisi penyewa maupun admin): penolakan double booking, kalkulasi harga AJAX, rendering halaman detail dan pembayaran, pembatalan, soft delete dengan suffix `_deleted_`, indeks riwayat reservasi/pembayaran, halaman serta riwayat chat (termasuk status read-only), dan reuse Snap token di bawah 24 jam.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, import minimal, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Services\ReservasiService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ReservasiControllerTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` tanpa `setUp()` dan hanya mengimpor tiga kelas aplikasi.
- Fungsi: Menyiapkan basis pengujian HTTP dengan database ter-reset setiap method.
- Kegunaan: Menampung beragam test regresi yang ditambahkan bertahap sepanjang pengembangan fitur reservasi dan chat.
- Manfaat & Dampak: Karena tidak punya `setUp()` atau helper pembuat fixture, hampir setiap method mengulang 25-40 baris `User::create`, `Kamar::create`, dan `\App\Models\Reservasi::create`, yang membuat file membengkak hingga 678 baris.

#### Baris 15-60: Penolakan double booking dengan mock `ReservasiService`
```php
    public function test_submisi_booking_gagal_jika_terjadi_double_booking(): void
    {
        // TODO: Buat data dummy user ... (baris 20)
        // Buat $user (role penyewa, lengkap nik & wali) dan $kamar (101, 1000000)

        // Mocking the ReservasiService to throw collision exception
        $this->mock(ReservasiService::class, function ($mock) {
            $mock->shouldReceive('buatReservasi')
                ->once()
                ->andThrow(new \Exception('Kamar sudah ter-booking pada rentang tanggal tersebut.'));
        });

        $response = $this->actingAs($user)
            ->post(route('penyewa.reservasi.store'), [
                'kamar_id' => $kamar->id,
                'tipe_sewa' => 'bulanan',
                'tanggal_mulai' => date('Y-m-d'),
                'durasi' => 1,
            ]);

        $response->assertSessionHasErrors(['tanggal_mulai']);
    }
```
- Arti: Memalsukan `ReservasiService::buatReservasi` agar melempar `\Exception` bentrok tanggal, lalu mengecek controller menangkapnya dan menaruh error validasi di key `tanggal_mulai`.
- Fungsi: `$this->mock()` mengganti binding service di service container Laravel menggunakan Mockery dan mewajibkan method dipanggil tepat satu kali (`->once()`).
- Kegunaan: Menguji blok `try/catch` pada controller agar pesan error bentrok ditampilkan rapi di form, bukan halaman crash 500.
- Manfaat & Dampak: Ini hanya menguji penanganan exception di controller, bukan query deteksi double booking di `ReservasiService` (yang asli diuji di `ReservasiEndToEndAntiGravityTest`). Komentar `TODO:` di baris 20 juga belum dibersihkan.

#### Baris 62-92: Endpoint AJAX kalkulasi harga
```php
    public function test_endpoint_ajax_kalkulasi_harga_memberikan_respons_json_yang_akurat(): void
    {
        // TODO: Kirim POST / GET AJAX request ... (baris 67)
        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        $response = $this->postJson(route('landing.hitungHarga', $kamar->id), [
            'tipe_sewa' => 'bulanan',
            'durasi' => 2,
        ]);

        $response->assertStatus(200)
            ->assertJsonStructure([
                'success',
                'total_harga'
            ])
            ->assertJsonFragment([
                'success' => true,
                'total_harga' => 2000000
            ]);
    }
```
- Arti: Mengirim permintaan POST JSON ke `landing.hitungHarga` untuk 2 bulan sewa kamar Rp1.000.000 dan mengecek hasilnya `total_harga => 2000000`.
- Fungsi: Menguji route publik (tanpa login) yang dipanggil form booking saat user mengubah durasi atau tipe sewa.
- Kegunaan: Memastikan estimasi harga yang tampil di UI sesuai dengan tarif server.
- Manfaat & Dampak: Belum menguji tipe sewa `harian`/`mingguan` maupun perhitungan nominal minimal DP meskipun komentar baris 67 menyebutnya.

#### Baris 94-133: Render halaman detail reservasi (`test_show_page_html`)
```php
    public function test_show_page_html(): void
    {
        // Buat $user, $kamar (101), dan $reservasi (pending, RSV-DUMMY) (baris 96-125)

        $response = $this->actingAs($user)
            ->get(route('penyewa.reservasi.show', $reservasi->id));

        $response->assertStatus(200);
        $html = $response->getContent();
        file_put_contents(base_path('test_response.html'), $html);
    }
```
- Arti: Membuka halaman detail reservasi, mengecek status 200, lalu menulis seluruh isi HTML respons ke file `test_response.html` di root proyek.
- Fungsi: `base_path('test_response.html')` mengarah langsung ke `c:\xampp\htdocs\asri-boarding-house\test_response.html`.
- Kegunaan: Jelas merupakan sisa debugging developer saat ingin menginspeksi output HTML Blade secara manual.
- Manfaat & Dampak: Setiap kali suite test dijalankan, file sampah `test_response.html` akan tercipta atau tertimpa di root repositori (bisa ikut ter-commit atau membuat CI workspace kotor). Baris 131-132 seharusnya dihapus dan diganti assertion `assertSee(...)`.

#### Baris 135-222: Pembatalan reservasi oleh penyewa dan oleh admin
```php
    public function test_penyewa_bisa_membatalkan_reservasi_pending(): void
    {
        // Buat $user, $kamar, $reservasi pending (baris 137-166)
        $response = $this->actingAs($user)
            ->post(route('penyewa.reservasi.batal', $reservasi->id));

        $response->assertRedirect(route('landing.index'));
        $this->assertEquals('batal', $reservasi->fresh()->status);
    }

    public function test_admin_bisa_membatalkan_reservasi(): void
    {
        // Buat $admin ('asri-asep@gmail.com'), $user, $kamar, $reservasi pending (baris 177-215)
        $response = $this->actingAs($admin)
            ->post(route('admin.reservasi.batal', $reservasi->id));

        $response->assertRedirect(route('admin.reservasi.index'));
        $this->assertEquals('batal', $reservasi->fresh()->status);
    }
```
- Arti: Menguji pembatalan reservasi `pending` dari dua endpoint berbeda: penyewa via `penyewa.reservasi.batal` (redirect ke `landing.index`) dan admin via `admin.reservasi.batal` (redirect ke `admin.reservasi.index`).
- Fungsi: Keduanya memeriksa `$reservasi->fresh()->status === 'batal'`.
- Kegunaan: Memverifikasi pembatalan mandiri oleh calon penyewa maupun pembatalan administratif berjalan baik.
- Manfaat & Dampak: Belum ada test negatif bahwa penyewa tidak bisa membatalkan reservasi orang lain (IDOR) atau reservasi yang sudah `lunas`/`dikonfirmasi`.

#### Baris 224-274: Soft delete reservasi oleh admin dengan suffix `_deleted_`
```php
    public function test_admin_bisa_menghapus_reservasi(): void
    {
        // Buat $admin, $user, $kamar, $reservasi pending (order_id 'RSV-DUMMY') (baris 226-264)
        $response = $this->actingAs($admin)
            ->delete(route('admin.reservasi.destroy', $reservasi->id));

        $response->assertRedirect(route('admin.reservasi.index'));
        $this->assertSoftDeleted('reservasi', ['id' => $reservasi->id]);
        
        $deletedReservasi = \App\Models\Reservasi::withTrashed()->find($reservasi->id);
        $this->assertStringContainsString('_deleted_', $deletedReservasi->order_id);
    }
```
- Arti: Menguji bahwa penghapusan reservasi oleh admin tidak benar-benar membuang baris dari database, melainkan memakai `SoftDeletes` dan menyisipkan penanda `_deleted_` pada kolom `order_id`.
- Fungsi: `assertSoftDeleted` mengecek kolom `deleted_at` tidak null, lalu `withTrashed()->find(...)` memuat baris yang sudah terhapus lunak untuk memeriksa perubahan `order_id`.
- Kegunaan: Membebaskan nilai unik `order_id` asli sekaligus menjaga jejak audit agar bisa di-restore atau dibersihkan oleh command `abh:purge-trash`.
- Manfaat & Dampak: Tanpa suffix `_deleted_`, indeks unik `order_id` di MySQL bisa memicu error duplicate key jika ada regenerasi ID yang sama.

#### Baris 276-355: Akses indeks reservasi dan riwayat pembayaran penyewa
```php
    public function test_penyewa_bisa_mengakses_indeks_reservasi(): void
    {
        // Buat $user (baris 278-285)
        $response = $this->actingAs($user)
            ->get(route('penyewa.reservasi.index'));

        $response->assertStatus(200);
        $response->assertSee('Riwayat Pemesanan Kamar');
    }

    public function test_penyewa_bisa_mengakses_riwayat_pembayaran(): void
    {
        // Buat $user, $kamar, $penyewa aktif, $tagihan lunas (INV-DUMMY), $pembayaran settlement (TX-DUMMY) (baris 296-347)
        $response = $this->actingAs($user)
            ->get(route('penyewa.pembayaran'));

        $response->assertStatus(200);
        $response->assertSee('Riwayat Pembayaran');
        $response->assertSee('INV-DUMMY');
    }
```
- Arti: Dua smoke test halaman portal penyewa: daftar riwayat reservasi (bisa diakses user baru tanpa profil `Penyewa`) dan riwayat pembayaran (membutuhkan profil `Penyewa` aktif beserta tagihan dan pembayaran).
- Fungsi: Mengecek HTTP 200 dan kemunculan heading halaman serta kode `INV-DUMMY`.
- Kegunaan: Memastikan query dan Blade pada kedua halaman daftar tersebut bebas error.
- Manfaat & Dampak: `test_penyewa_bisa_mengakses_riwayat_pembayaran` juga secara tidak langsung menguji apakah relasi `User -> Penyewa -> Tagihan -> Pembayaran` ter-eager-load dengan benar.

#### Baris 357-523: Halaman chat reservasi dan riwayat chat multi-reservasi
```php
    public function test_penyewa_bisa_mengakses_halaman_chat_reservasi(): void
    {
        // Buat $user, $kamar, $reservasi (baris 359-388)
        $response = $this->actingAs($user)->get(route('penyewa.reservasi.chat', $reservasi->id));
        $response->assertStatus(200);
        $response->assertSee('Obrolan Reservasi');
    }

    public function test_penyewa_bisa_mengakses_riwayat_chat(): void
    {
        // Buat $user, $kamar, $reservasi, dan 1 ChatMessage ('Halo Admin, kamar ini masih ready?') (baris 399-436)
        $response = $this->actingAs($user)->get(route('penyewa.chat.history'));
        $response->assertStatus(200);
        $response->assertSee('Riwayat Chat');
        $response->assertSee('Halo Admin, kamar ini masih ready?');
    }

    public function test_riwayat_chat_menampilkan_pesan_terakhir_untuk_semua_reservasi(): void
    {
        // Buat $user, $kamar1, $kamar2, $reservasi1, $reservasi2,
        // masing-masing 1 ChatMessage: 'Pesan Reservasi Satu' & 'Pesan Reservasi Dua' (baris 448-515)
        $response = $this->actingAs($user)->get(route('penyewa.chat.history'));
        $response->assertStatus(200);
        $response->assertSee('Pesan Reservasi Satu');
        $response->assertSee('Pesan Reservasi Dua');
    }
```
- Arti: Tiga test untuk antarmuka chat sisi penyewa: ruang obrolan satu reservasi, daftar riwayat chat dengan satu percakapan, dan daftar riwayat chat untuk dua reservasi sekaligus.
- Fungsi: Menyisipkan record `ChatMessage` langsung lalu memeriksa HTTP 200 dan isi pesan di HTML.
- Kegunaan: Menguji bug regresi di mana `latestOfMany()` atau `limit(1)` pada eager loading chat sering kali hanya menampilkan pesan untuk satu reservasi pertama saja.
- Manfaat & Dampak: Pada method ketiga (baris 446), tiap reservasi hanya diberi 1 pesan dengan timestamp yang sama (`date('Y-m-d H:i:s')`), jadi ia belum benar-benar memverifikasi pemilihan *pesan terakhir* dari beberapa pesan dalam satu thread, hanya membuktikan pesan untuk kedua reservasi sama-sama tampil.

#### Baris 525-567: Reuse Snap token reservasi jika umur di bawah 24 jam
```php
    public function test_snap_token_reservasi_di_reuse_jika_kurang_dari_24_jam(): void
    {
        // Buat $user, $kamar, $reservasi pending dengan snap_token 'token-cached-12345' (baris 527-557)
        $reservasi->updated_at = now();
        $reservasi->save();

        $response = $this->actingAs($user)
            ->get(route('penyewa.reservasi.show', $reservasi->id));

        $response->assertStatus(200);
        $this->assertEquals('token-cached-12345', $reservasi->fresh()->snap_token);
    }
```
- Arti: Memverifikasi bahwa saat halaman detail reservasi dibuka ulang dalam 24 jam sejak `updated_at`, sistem tidak menimpa `snap_token` yang sudah tersimpan.
- Fungsi: Menyimpan `snap_token => 'token-cached-12345'`, menyegarkan `updated_at = now()`, melakukan GET ke `penyewa.reservasi.show`, lalu mengecek nilai `snap_token` di DB masih identik.
- Kegunaan: Menghemat panggilan API ke Midtrans dan menjaga kode VA user tidak berubah-ubah saat me-refresh halaman.
- Manfaat & Dampak: Cabang sebaliknya (token lebih tua dari 24 jam harus di-regenerate) belum diuji di sini, dan belum ada `Http::fake()` untuk menjaga agar tidak ada request Snap keluar jika logika cache suatu saat rusak.

#### Baris 569-678: Chat read-only pada reservasi selesai/batal dan route pembayaran
```php
    public function test_penyewa_bisa_melihat_obrolan_riwayat_meskipun_dikonfirmasi_atau_batal(): void
    {
        // Buat $user, $kamar, $reservasiConfirm ('dikonfirmasi'), $reservasiBatal ('batal') (baris 571-613)
        $response = $this->actingAs($user)->get(route('penyewa.chat.history'));
        $response->assertStatus(200);
        $response->assertSee('Lihat Obrolan');
        
        $responseChat = $this->actingAs($user)->get(route('penyewa.reservasi.chat', $reservasiConfirm->id));
        $responseChat->assertStatus(200);
        $responseChat->assertSee('Obrolan dinonaktifkan karena reservasi ini telah dikonfirmasi');

        $responseChatBatal = $this->actingAs($user)->get(route('penyewa.reservasi.chat', $reservasiBatal->id));
        $responseChatBatal->assertStatus(200);
        $responseChatBatal->assertSee('Obrolan dinonaktifkan karena reservasi ini telah dibatalkan');
    }

    public function test_pembayaran_route_renders_same_page_and_contains_sidebar_link(): void
    {
        // Buat $user, $kamar (109), $reservasi pending (RSV-DUMMY-PAY) (baris 638-667)
        $response = $this->actingAs($user)->get(route('penyewa.reservasi.pembayaran', $reservasi->id));
        $response->assertStatus(200);
        $response->assertSee('Pembayaran Reservasi');
        $response->assertSee(route('penyewa.reservasi.pembayaran', $reservasi->id));
    }
}

// Feature Verification: End-to-end customer booking flow with CSRF and validation checks.
```
- Arti: Method pertama mengecek bahwa penyewa tetap bisa membuka arsip obrolan untuk reservasi berstatus `dikonfirmasi` dan `batal`, lengkap dengan banner informasi bahwa obrolan dinonaktifkan. Method kedua mengecek route `penyewa.reservasi.pembayaran` me-render halaman pembayaran beserta tautan sidebar-nya sendiri.
- Fungsi: Melakukan empat panggilan GET terautentikasi dan memeriksa teks UI spesifik.
- Kegunaan: Memberi penyewa akses baca ke kesepakatan lama di chat sambil mengunci pengiriman pesan baru, serta memastikan alias route pembayaran tidak putus.
- Manfaat & Dampak: Untuk status read-only, test hanya mengecek pesan teks di Blade; penolakan POST pengiriman pesan baru di sisi API belum ikut diuji di file ini. Baris 678 hanyalah komentar penutup tunggal tanpa efek eksekusi (dan memakai line ending CRLF berbeda dari sebagian baris di atas).

**Catatan Baris Kritis**
- Baris 132: `file_put_contents(base_path('test_response.html'), $html)` menulis file debug HTML langsung ke root proyek setiap kali suite berjalan.
- Baris 525-567 & 636-675: Tidak ada `Http::fake()` saat mengakses halaman `show` dan `pembayaran`; jika controller memicu permintaan Snap token otomatis saat `snap_token` kosong (seperti di baris 124 dan 666), panggilan HTTP sungguhan bisa terjadi.
- Baris 135-173: Tidak ada pengujian negatif untuk memblokir pembatalan reservasi milik user lain atau reservasi yang sudah `lunas`.

## `tests/Feature/ReservasiEndToEndAntiGravityTest.php` (309 baris)

**Konteks File**
File ini adalah skenario pengujian end-to-end penuh untuk alur digital reservasi di `asri-boarding-house`. Dengan queue berjalan sinkron (`sync`) dan `Http::fake` untuk Fonnte serta Midtrans, tiga skenarionya menguji perjalanan lunas penuh dari landing page sampai pesan WA selamat datang (Skenario A), skema DP 30% yang otomatis menyuntikkan tagihan sisa 70% (Skenario B), dan isolasi endpoint `api.chat.fetch` dari penyewa lain (Skenario C).

### Bedah Per Baris / Blok Kode

#### Baris 1-30: Namespace, import, dan lima properti fixture
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Models\Reservasi;
use App\Events\ReservasiDikonfirmasi;
use App\Events\PembayaranBerhasil;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Event;
use Illuminate\Validation\ValidationException;
use Tests\TestCase;

class ReservasiEndToEndAntiGravityTest extends TestCase
{
    use RefreshDatabase;

    private User $adminUser;
    private User $tenantUser;
    private User $userB;
    private Kamar $kamarDeluxe;
    private Kamar $kamarStandard;
```
- Arti: Mendeklarasikan kelas test dengan lima properti: tiga user (admin, penyewa utama, penyewa penguji isolasi) dan dua kamar (deluxe dan standar).
- Fungsi: Menyiapkan dependensi kelas untuk alur lintas-layanan.
- Kegunaan: Menguji integrasi nyata antar controller, `ReservasiService`, `MidtransService`, `TransisiPenyewaService`, observer, dan `Http` Fonnte tanpa mocking internal.
- Manfaat & Dampak: Lima import (`Penyewa`, `Pembayaran`, `ReservasiDikonfirmasi`, `PembayaranBerhasil`, `Event`) tidak dipakai langsung di dalam file ini.

#### Baris 31-98: Setup sinkron, `Http::fake`, seeding fasilitas, kamar, dan user
```php
    protected function setUp(): void
    {
        parent::setUp();

        // 1. Konfigurasi Sinkronisasi Antrean & Konstanta Lingkungan
        Config::set('queue.default', 'sync');
        Config::set('app.url', 'http://localhost');
        Config::set('reservasi.admin_wa', '62895330031313');
        Config::set('app.wa_owner', '62895330031313');
        Config::set('midtrans.server_key', 'e2e_midtrans_server_key');

        // 2. Mencegah Network Outbound dengan Mocking HTTP Call Fonnte & Midtrans
        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan berhasil diisolasikan oleh Anti-Gravity Guard (HP Fisik Aman)',
            ], 200),
            'app.sandbox.midtrans.com/*' => Http::response(['token' => 'fake_midtrans_snap_token_123'], 200),
            'app.midtrans.com/*' => Http::response(['token' => 'fake_midtrans_snap_token_123'], 200),
        ]);

        // 3. Seeding Database Kamar & Fasilitas Awal
        (new \Database\Seeders\FasilitasSeeder())->run();

        // Baris 55-71: $kamarDeluxe (202, 950000) dan $kamarStandard (101, 750000), keduanya 'tersedia'
        // Baris 73-97: User::factory()->create() untuk $adminUser (62895330031313),
        //              $tenantUser (6282219575575, tenant.test@gmail.com), dan $userB (6289998887776)
    }
```
- Arti: Menjalankan seluruh job secara sinkron, memalsukan respons HTTP Fonnte dan Midtrans, menyemai `FasilitasSeeder`, membuat dua kamar uji, dan membentuk tiga akun via `User::factory()`.
- Fungsi: `Config::set` menimpa kedua key `reservasi.admin_wa` dan `app.wa_owner` agar notifikasi admin/owner punya nomor tujuan yang jelas saat dicegat `Http::fake`.
- Kegunaan: Memungkinkan inspeksi payload WA yang benar-benar dikirim melalui `Http::assertSent` di akhir Skenario A.
- Manfaat & Dampak: Tidak ada `Mail::fake()`, jadi jika salah satu listener mengirim email selain WA, test bergantung pada `MAIL_MAILER=array` di `phpunit.xml`.

#### Baris 100-142: Skenario A (bagian 1-2), landing page, cache, dan anti-double booking
```php
    public function test_scenario_a_flawless_digital_journey_lunas(): void
    {
        $tenantUser = $this->tenantUser;
        $adminUser = $this->adminUser;

        // 1. Fase Katalog & Cache
        $response = $this->get('/');
        $response->assertStatus(200);
        $this->assertTrue(Cache::has('fasilitas_aktif_landing'));
        $response->assertSee('Hubungi Admin via WhatsApp');
        
        // Assert komponen x-wa-float-button merender target sentuh minimum 56px (w-14 = 56px)
        $response->assertSee('w-14');
        $response->assertSee('h-14');

        // 2. Fase Booking & Anti-Double Booking
        $payloadBooking = [
            'kamar_id' => $this->kamarDeluxe->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'durasi' => 2,
            'is_dp' => 0, // Lunas penuh (is_dp = false)
        ];

        $responseBooking = $this->actingAs($tenantUser)
            ->post(route('penyewa.reservasi.store'), $payloadBooking);

        $reservasi = Reservasi::where('user_id', $tenantUser->id)->latest()->first();
        $this->assertNotNull($reservasi);
        $responseBooking->assertRedirect(route('penyewa.reservasi.pembayaran', $reservasi->id));

        // Simulasikan Race Condition (booking ganda untuk rentang tanggal yang bertabrakan)
        try {
            app(\App\Services\ReservasiService::class)->buatReservasi(array_merge($payloadBooking, [
                'user_id' => $tenantUser->id
            ]));
            $this->fail('Sistem membiarkan double booking tanpa melempar ValidationException.');
        } catch (ValidationException $e) {
            $this->assertArrayHasKey('kamar_id', $e->errors());
        }
```
- Arti: Memulai perjalanan dari halaman `/` (mengecek cache `fasilitas_aktif_landing` dan ukuran tombol WA mengambang `w-14 h-14`), membuat reservasi 2 bulan kamar deluxe, lalu langsung mencoba memanggil `ReservasiService::buatReservasi` kedua kalinya untuk memastikan double booking melempar `ValidationException`.
- Fungsi: `Cache::has('fasilitas_aktif_landing')` memverifikasi controller landing benar-benar menyimpan daftar fasilitas ke cache. Blok `try/catch` dengan `$this->fail(...)` memastikan test gagal apabila panggilan kedua malah lolos tanpa exception.
- Kegunaan: Menguji lapisan caching landing page sekaligus perlindungan double booking nyata di database (bukan mock seperti di `ReservasiControllerTest`).
- Manfaat & Dampak: Meskipun komentar baris 134 menyebut "Race Condition", eksekusi ini bersifat sekuensial dalam satu thread PHP (booking ganda biasa, bukan dua transaksi paralel `SELECT ... FOR UPDATE`).

#### Baris 144-177: Skenario A (bagian 3), Snap token dan idempotency webhook
```php
        // 3. Fase Midtrans & Webhook Idempotency
        $midtransService = app(\App\Services\MidtransService::class);
        $snapTokenResult = $midtransService->createSnapTokenReservasi($reservasi);
        $this->assertEquals('fake_midtrans_snap_token_123', $snapTokenResult['snap_token']);

        // Refresh reservasi untuk mensinkronkan order_id baru dari Midtrans Snap Token
        $reservasi->refresh();
        $this->assertEquals($snapTokenResult['order_id'], $reservasi->order_id);

        $signature = hash('sha512', $reservasi->order_id . '200' . '1900000' . config('midtrans.server_key'));

        $payloadWebhook = [
            'order_id' => $reservasi->order_id,
            'status_code' => '200',
            'gross_amount' => '1900000',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'payment_type' => 'credit_card',
            'transaction_id' => 'tx-e2e-full-123'
        ];

        // Kirim Webhook ke-1 (Normal Flow)
        $responseWebhook1 = $this->postJson(route('api.midtrans.callback-reservasi'), $payloadWebhook);
        $responseWebhook1->assertStatus(200)
            ->assertJsonFragment(['message' => 'Callback processed successfully']);

        $reservasi->refresh();
        $this->assertEquals('lunas', $reservasi->status);
        $this->assertEquals('tx-e2e-full-123', $reservasi->transaction_id);

        // Kirim Webhook ke-2 (Duplicate network / Idempotency check)
        $responseWebhook2 = $this->postJson(route('api.midtrans.callback-reservasi'), $payloadWebhook);
        $responseWebhook2->assertStatus(200)
            ->assertJsonFragment(['message' => 'Reservation transaction already handled']);
```
- Arti: Meminta Snap token via `MidtransService`, mengecek `order_id` di tabel `reservasi` ikut tersinkronisasi, lalu mengirim payload webhook `settlement` sebesar `1900000` (2 bulan x 950.000) sebanyak dua kali.
- Fungsi: Webhook pertama harus mengubah status menjadi `lunas` dengan pesan `'Callback processed successfully'`, sedangkan webhook kedua harus membalas 200 dengan `'Reservation transaction already handled'`.
- Kegunaan: Memverifikasi kesinambungan `order_id` dari tahap Snap token hingga tahap webhook beserta ketahanan terhadap pengiriman ulang.
- Manfaat & Dampak: Memastikan tidak ada ketidaksinkronan antara `MidtransService` dan `MidtransReservasiCallbackController`.

#### Baris 179-212: Skenario A (bagian 4), konfirmasi admin dan verifikasi pesan WA
```php
        // 4. Fase Orkestrasi Transisi Data (TransisiPenyewaService) via Konfirmasi Admin
        $responseConfirm = $this->actingAs($adminUser)
            ->post(route('admin.reservasi.konfirmasi', $reservasi->id), [
                'nik' => '1234567890123456',
                'nama_wali' => 'Wali Rian',
                'no_wali' => '628111111111',
            ]);

        $responseConfirm->assertRedirect(route('admin.reservasi.index'));

        // Assert: Data user bermutasi masuk ke tabel penyewa dengan status aktif
        $this->assertDatabaseHas('penyewa', [
            'user_id' => $tenantUser->id,
            'status' => 'aktif',
            'nik' => '1234567890123456',
        ]);

        $penyewa = $reservasi->refresh()->penyewa;
        $this->assertNotNull($penyewa);

        // Assert: PenyewaObserver terpicu secara natural dan mengunci status kamar dari tersedia ke terisi
        $this->kamarDeluxe->refresh();
        $this->assertEquals('terisi', $this->kamarDeluxe->status);

        // Assert: Event ReservasiDikonfirmasi terpicu dan mengirimkan notifikasi selamat datang ke no HP target
        Http::assertSent(function ($request) use ($tenantUser) {
            // TODO: Pastikan string isi pesan WhatsApp terurai dengan benar dan bebas dari token mentah
            return str_contains($request->url(), 'api.fonnte.com/send') &&
                   $request['target'] === $tenantUser->no_hp &&
                   (str_contains($request['message'], 'selamat datang') || str_contains($request['message'], 'Selamat Datang')) &&
                   !str_contains($request['message'], '{') &&
                   !str_contains($request['message'], '}');
        });
    }
```
- Arti: Admin menyetujui reservasi, lalu test mengecek tiga hasil sekaligus: record `penyewa` aktif terbuat, `PenyewaObserver` mengubah kamar deluxe menjadi `terisi`, dan request HTTP ke `api.fonnte.com/send` benar-benar berisi pesan selamat datang yang bersih dari placeholder `{...}`.
- Fungsi: `Http::assertSent()` memeriksa daftar request yang dicegat `Http::fake()`. Karena queue berjalan `sync`, seluruh rantai `Controller -> Service -> Event -> Listener -> Job -> NotifikasiService -> Http` tereksekusi tuntas.
- Kegunaan: Menjadi uji paling menyeluruh bahwa pesan WA yang sampai ke penyewa baru sudah terinterpolasi sempurna (tidak mengirim `{nama}` atau `{nomor_kamar}` mentah).
- Manfaat & Dampak: Pengecekan `!str_contains($request['message'], '{')` dan `'}'` sederhana tetapi sangat efektif menangkap typo nama variabel template.

#### Baris 214-279: Skenario B, pembayaran DP 30% dan injeksi tagihan sisa 70%
```php
    public function test_scenario_b_down_payment_dispute(): void
    {
        // 1. Booking kamar standar (750000) durasi 1 bulan, is_dp = 1 (baris 222-238)
        //    assert is_dp true, nominal_dp === 225000.0, nominal_sisa === 525000.0

        // 2. Webhook Pembayaran DP 225000 dari Midtrans (baris 240-257)
        //    assert status 200 dan reservasi->status === 'dp'

        // 3. Konfirmasi Admin untuk mengaktifkan penyewa (baris 259-268)
        $this->actingAs($adminUser)
            ->post(route('admin.reservasi.konfirmasi', $reservasi->id), [
                'nik' => '1234567890123458',
                'nama_wali' => 'Wali Rian DP',
                'no_wali' => '628111111111',
            ]);

        $penyewa = $reservasi->refresh()->penyewa;
        $this->assertNotNull($penyewa);

        // 4. Assert Tagihan yang di-inject bernilai sisa pelunasan (70% dari harga sewa)
        $this->assertDatabaseHas('tagihan', [
            'penyewa_id' => $penyewa->id,
            'status' => 'pending',
            'nominal_total' => 525000,
        ]);

        $tagihan = Tagihan::where('penyewa_id', $penyewa->id)->first();
        $this->assertStringContainsString('Rp 525.000', $tagihan->keterangan);
    }
```
- Arti: Menguji skema DP 30% pada kamar seharga `750000`: DP harus tepat `225000`, sisa `525000`, webhook mengubah status ke `dp`, dan setelah admin mengonfirmasi, sistem otomatis membuat satu tagihan `pending` sebesar `525000` dengan teks `'Rp 525.000'` di kolom `keterangan`.
- Fungsi: Memverifikasi kalkulasi persentase 30/70 di `ReservasiService` dan injeksi invoice pelunasan di `TransisiPenyewaService`.
- Kegunaan: Mencegah admin lupa menagih sisa 70% atau malah menagih ulang 100% setelah penyewa DP resmi masuk kamar.
- Manfaat & Dampak: Mengunci format mata uang `'Rp 525.000'` pada `keterangan` tagihan agar mudah dipahami penghuni.

#### Baris 281-309: Skenario C, isolasi endpoint `api.chat.fetch`
```php
    public function test_scenario_c_isolated_communication_leak(): void
    {
        $tenantUser = $this->tenantUser;

        // 1. Buat Reservasi atas nama tenant
        $reservasi = Reservasi::create([
            'user_id' => $tenantUser->id,
            'kamar_id' => $this->kamarStandard->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 750000,
            'is_dp' => false,
            'status' => 'pending',
            'order_id' => 'RSV-LEAK-TEST'
        ]);

        // 2. Coba tembak url chat_fetch milik tenant sebagai User B
        $responseLeak = $this->actingAs($this->userB)
            ->get(route('api.chat.fetch', $reservasi->id));

        // 3. Pastikan sistem memblokir dengan respons 403 Forbidden
        $responseLeak->assertStatus(403);
    }
}
```
- Arti: Mengecek bahwa `$userB` tidak bisa membaca riwayat pesan JSON milik `$tenantUser` melalui endpoint `api.chat.fetch`.
- Fungsi: Melakukan GET dengan `actingAs($this->userB)` memakai ID reservasi milik `$tenantUser`, lalu mengharapkan HTTP 403.
- Kegunaan: Menutup celah kebocoran data pribadi di percakapan reservasi (seperti nomor WA, NIK, atau negosiasi pembayaran).
- Manfaat & Dampak: Melengkapi test UI chat di `ReservasiControllerTest` dari sisi keamanan API JSON.

**Catatan Baris Kritis**
- Baris 38-39 & 75-81: Nomor WA real-format (`62895330031313`, `6282219575575`) dan email `tenant.test@gmail.com` ditulis langsung; aman hanya karena `Http::fake` aktif di baris 43.
- Baris 115-116: `assertSee('w-14')` dan `assertSee('h-14')` tidak menargetkan elemen `x-wa-float-button` secara spesifik, sehingga class Tailwind di elemen lain juga bisa membuatnya lulus.
- Baris 135-142: Pengujian double booking berjalan sekuensial (bukan konkurensi paralel nyata), jadi tidak menguji database lock di bawah beban bersamaan.

## `tests/Feature/ReservasiEventDrivenArchitectureTest.php` (280 baris)

**Konteks File**
File ini menguji arsitektur berbasis event dan layanan transisi pada domain reservasi. Dua method pertama menembakkan event `ReservasiDibuat` dan `ReservasiDibayar` langsung lewat helper `event()` untuk mengecek integrasi listener hingga permintaan HTTP ke Fonnte, sementara tiga method berikutnya memanggil `TransisiPenyewaService::transisi()` untuk skenario dasar, DP 30%, dan lunas penuh.

### Bedah Per Baris / Blok Kode

#### Baris 1-30: Namespace, import, dan properti kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Events\ReservasiDibuat;
use App\Events\ReservasiDibayar;
use App\Events\ReservasiDikonfirmasi;
use App\Events\PembayaranBerhasil;
use App\Services\TransisiPenyewaService;
use App\Services\NotifikasiService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Config;
use Tests\TestCase;

class ReservasiEventDrivenArchitectureTest extends TestCase
{
    use RefreshDatabase;

    private User $user;
    private User $admin;
    private Kamar $kamar;
```
- Arti: Mendeklarasikan kelas test dengan reset database otomatis dan tiga properti fixture: `$user`, `$admin`, dan `$kamar`.
- Fungsi: Memuat model, event, service, dan facade untuk memverifikasi alur event-listener reservasi.
- Kegunaan: Menguji komponen belakang layar secara langsung tanpa harus mengirim request HTTP form terlebih dahulu.
- Manfaat & Dampak: Lima import (`Penyewa`, `Tagihan`, `Pembayaran`, `ReservasiDikonfirmasi`, dan `NotifikasiService`) tidak digunakan langsung di isi kelas.

#### Baris 31-70: Mock Fonnte, nomor WA admin, dan fixture dasar di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();

        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan berhasil diisolasikan oleh Anti-Gravity Guard (HP Fisik Aman)',
            ], 200),
        ]);

        Config::set('reservasi.admin_wa', '6289876543210');

        // Baris 44-69: User::create untuk $this->user (no_hp '081234567890', role 'penyewa'),
        //              $this->admin (no_hp '089876543210', role 'admin'),
        //              dan $this->kamar (nomor '101', standar, 1000000, 'tersedia')
    }
```
- Arti: Mencegat seluruh panggilan ke `api.fonnte.com/*`, menyetel nomor WA admin uji `6289876543210`, lalu membuat user penyewa dengan awalan nomor `08`, user admin, dan kamar `101`.
- Fungsi: Pemakaian format lokal `'081234567890'` pada `$this->user` sekaligus menguji normalisasi nomor telepon ke format internasional `628...` pada test kedua.
- Kegunaan: Mengamankan pengujian agar tidak ada pesan WA keluar saat event ditembakkan.
- Manfaat & Dampak: Berbeda dari `ReservasiEndToEndAntiGravityTest`, file ini tidak menyetel `Config::set('queue.default', 'sync')` secara eksplisit. Jadi ia bergantung penuh pada `QUEUE_CONNECTION=sync` di `phpunit.xml`; jika driver queue diubah ke `database` atau `redis`, `Http::assertSent` akan gagal karena job hanya mengantre dan belum dieksekusi.

#### Baris 72-128: Dispatch `ReservasiDibuat` dan `ReservasiDibayar`
```php
    public function test_reservasi_dibuat_mengirimkan_notifikasi_ke_admin(): void
    {
        // Buat $reservasi pending (order_id 'RSV-DIBUAT-123') (baris 77-88)
        event(new ReservasiDibuat($reservasi));

        Http::assertSent(function ($request) {
            return str_contains($request->url(), 'api.fonnte.com/send') &&
                   $request['target'] === '6289876543210' &&
                   str_contains($request['message'], 'RESERVASI BARU MASUK');
        });
    }

    public function test_reservasi_dibayar_mengirimkan_notifikasi_ke_penyewa(): void
    {
        // Buat $reservasi pending (order_id 'RSV-DIBAYAR-123') (baris 106-117)
        event(new ReservasiDibayar($reservasi));

        Http::assertSent(function ($request) {
            return str_contains($request->url(), 'api.fonnte.com/send') &&
                   $request['target'] === '6281234567890' &&
                   str_contains($request['message'], 'Pembayaran Reservasi DITERIMA');
        });
    }
```
- Arti: Menguji bahwa menembakkan `ReservasiDibuat` mengirim WA `'RESERVASI BARU MASUK'` ke nomor admin (`6289876543210`), dan menembakkan `ReservasiDibayar` mengirim WA `'Pembayaran Reservasi DITERIMA'` ke nomor penyewa yang sudah dinormalisasi (`6281234567890`).
- Fungsi: `event(...)` memicu Laravel Event Dispatcher secara nyata (bukan `Event::fake()`), sehingga auto-discovery listener, job antrean (sync), dan layanan Fonnte semuanya ikut terverifikasi.
- Kegunaan: Memastikan dua notifikasi real-time utama dalam alur booking sampai ke penerima yang tepat dengan format nomor yang diterima Fonnte.
- Manfaat & Dampak: Karena `081234567890` di-assert menjadi `6281234567890` di baris 125, bug penghapusan helper normalisasi nomor HP akan langsung tertangkap.

#### Baris 130-181: Transisi reservasi lunas menjadi penyewa aktif
```php
    public function test_transisi_reservasi_menjadi_penyewa_aktif(): void
    {
        $this->actingAs($this->admin);

        // Buat $reservasi status 'lunas' (order_id 'RSV-TRANSISI-123') (baris 137-148)

        request()->merge([
            'nik' => '1234567890123456',
            'nama_wali' => 'Wali Dummy',
            'no_wali' => '081234567890',
            'deposit' => 200000,
        ]);

        // Call the transition service
        $service = app(TransisiPenyewaService::class);
        $service->transisi($reservasi, $this->admin->id, request()->all());

        // Verify Penyewa record was created (baris 162-170): user_id, kamar_id, nik, wali, deposit 200000, status 'aktif'
        $this->kamar->refresh();
        $this->assertEquals('terisi', $this->kamar->status);

        $reservasi->refresh();
        $this->assertEquals('dikonfirmasi', $reservasi->status);
        $this->assertEquals($this->admin->id, $reservasi->dikonfirmasi_oleh);
        $this->assertNotNull($reservasi->penyewa_id);
    }
```
- Arti: Memanggil `TransisiPenyewaService::transisi()` secara langsung untuk reservasi `lunas`, lalu mengecek pembuatan baris `penyewa`, perubahan status kamar ke `terisi` oleh `PenyewaObserver`, serta pembaruan `reservasi` ke `dikonfirmasi`.
- Fungsi: `request()->merge([...])` menyisipkan input ke object request global Laravel sebelum meneruskan `request()->all()` sebagai argumen ketiga `transisi()`.
- Kegunaan: Memverifikasi orkestrasi transaksi database saat admin menyetujui calon penghuni.
- Manfaat & Dampak: Pemakaian `request()->merge()` di sini sebenarnya bisa diganti array PHP biasa agar tidak mengubah global request, kecuali jika ada kode internal di dalam `transisi()` yang membaca `request('nik')` secara diam-diam.

#### Baris 183-280: Transisi skema DP 30% dan skema lunas penuh
```php
    public function test_transisi_dengan_dp_menginjeksi_tagihan_sisa(): void
    {
        $this->actingAs($this->admin);
        // Buat $reservasi status 'dp', is_dp true, nominal_dp 300000, nominal_sisa 700000 (baris 190-203)
        // request()->merge(['nik' => ..., 'nama_wali' => ..., 'no_wali' => ...]) (baris 205-209)
        app(TransisiPenyewaService::class)->transisi($reservasi, $this->admin->id, request()->all());

        $reservasi->refresh();
        $this->assertNotNull($reservasi->penyewa_id);
        $this->assertDatabaseHas('tagihan', [
            'penyewa_id' => $reservasi->penyewa_id,
            'nominal_total' => 700000,
            'status' => 'pending',
        ]);
    }

    public function test_transisi_dengan_lunas_penuh_menginjeksi_tagihan_lunas_dan_pembayaran(): void
    {
        Event::fake([PembayaranBerhasil::class]);
        $this->actingAs($this->admin);
        // Buat $reservasi status 'lunas', is_dp false, total_harga 1000000, transaction_id 'tx-999' (baris 234-247)
        // request()->merge(['nik' => ..., 'nama_wali' => ..., 'no_wali' => ...]) (baris 249-253)
        app(TransisiPenyewaService::class)->transisi($reservasi, $this->admin->id, request()->all());

        $reservasi->refresh();
        $this->assertNotNull($reservasi->penyewa_id);
        $this->assertDatabaseHas('tagihan', [
            'penyewa_id' => $reservasi->penyewa_id,
            'nominal_total' => 1000000,
            'status' => 'lunas',
            'metode_pembayaran' => 'midtrans',
        ]);
        $this->assertDatabaseHas('pembayaran', [
            'nominal' => 1000000,
            'payment_type' => 'midtrans',
            'status_midtrans' => 'settlement',
            'transaction_id' => 'tx-999',
        ]);
        Event::assertDispatched(PembayaranBerhasil::class);
    }
}
```
- Arti: Dua method terakhir menguji dampak finansial dari `transisi()`: reservasi DP menyuntikkan tagihan `pending` sebesar `700000`, sedangkan reservasi lunas penuh menyuntikkan tagihan `lunas` sebesar `1000000`, baris `pembayaran` berstatus `settlement`, dan menembakkan `PembayaranBerhasil`.
- Fungsi: `Event::fake([PembayaranBerhasil::class])` pada baris 230 hanya memalsukan satu event saja agar `PenyewaObserver` tetap berjalan.
- Kegunaan: Memastikan pencatatan keuangan awal antara penghuni DP dan penghuni lunas tidak tertukar.
- Manfaat & Dampak: Logika dua method ini sangat mirip (hampir tumpang tindih) dengan `TransisiPenyewaFlowTest`. Saat mengubah signature `TransisiPenyewaService::transisi()`, kedua file harus ikut diperbarui bersamaan.

**Catatan Baris Kritis**
- Baris 31-42: Tidak memanggil `Config::set('queue.default', 'sync')` dan `Mail::fake()`, sehingga keandalan `Http::assertSent` di baris 94 dan 123 bergantung pada konfigurasi `phpunit.xml`.
- Baris 133, 186, dan 228: `Event::fake` tidak memalsukan `ReservasiDikonfirmasi`, sehingga listener-nya ikut berjalan di balik layar (aman hanya karena `Http::fake` aktif untuk Fonnte).

## `tests/Feature/TenantLifecycleFixesTest.php` (575 baris)

**Konteks File**
File ini mengumpulkan 10 uji regresi untuk perbaikan bug kritis sepanjang siklus hidup penyewa dan penagihan di `asri-boarding-house`. Cakupannya mulai dari pencegahan tagihan sebelum tanggal masuk, pendaftaran ulang penyewa lama (returning tenant), pemblokiran checkout jika masih ada tunggakan, pencatatan pengeluaran refund deposit, penutupan celah exploit webhook lintas-bulan, hingga pencegahan double-billing bagi kontrak multi-bulan (full payment maupun DP 30%) dan pengecekan boundary tanggal 1.

### Bedah Per Baris / Blok Kode

#### Baris 1-64: Namespace, import, properti, dan `setUp()`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Models\Pengeluaran;
use App\Models\Reservasi;
use App\Services\BillingService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\DB;
use Tests\TestCase;

class TenantLifecycleFixesTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;
    private Kamar $kamar;
    private string $serverKey = 'dummy_server_key';

    protected function setUp(): void
    {
        parent::setUp();
        Config::set('midtrans.server_key', $this->serverKey);

        // Baris 33-63: $admin ('admin@asrikost.com'), $user ('andi@example.com', lengkap nik & wali),
        //              dan $kamar ('101', standar, 1000000, 'tersedia')
    }
```
- Arti: Menyiapkan satu admin, satu penyewa, satu kamar `101`, dan server key Midtrans dummy sebelum setiap uji regresi berjalan.
- Fungsi: Menjaga kondisi awal seragam bagi kesepuluh skenario bugfix.
- Kegunaan: Memberi pondasi cepat untuk menguji `BillingService`, controller checkout, middleware, dan webhook Midtrans.
- Manfaat & Dampak: Import `Pembayaran` (baris 9) dan `DB` (baris 16) tidak terpakai. Yang lebih penting, `Http::fake()` dan `Mail::fake()` tidak dipasang di `setUp()`, padahal Test 1, 7, 8, dan 9 memanggil `BillingService::generateTagihanBulanan()` yang bisa memicu event `TagihanDibuat`.

#### Baris 66-95: Test 1, pencegahan tagihan bagi penyewa yang baru masuk bulan depan
```php
    public function test_future_tenant_billing_prevention(): void
    {
        // Setup a future tenant entering next month
        $futurePenyewa = Penyewa::create([
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->addMonth()->startOfMonth()->toDateString(),
            'nama_wali' => 'Wali Andi',
            'no_wali' => '081122334455',
            'deposit' => 2000000,
            'status' => 'aktif',
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        $billingService = new BillingService();
        $billingService->generateTagihanBulanan();

        // There should be no bills created for this tenant for this current month
        $billsCount = Tagihan::where('penyewa_id', $futurePenyewa->id)
            ->where('periode_bulan', now()->month)
            ->where('periode_tahun', now()->year)
            ->count();

        $this->assertEquals(0, $billsCount);
    }
```
- Arti: Membuat penyewa berstatus `aktif` dengan `tanggal_masuk` awal bulan depan, menjalankan `generateTagihanBulanan()`, lalu memastikan ia tidak ikut ditagih untuk bulan berjalan.
- Fungsi: Menguji filter `tanggal_masuk <= tanggal_penagihan` di dalam `BillingService`.
- Kegunaan: Mencegah calon penghuni yang sudah dikonfirmasi lebih awal untuk masuk bulan depan langsung dikirimi tagihan bulan ini.
- Manfaat & Dampak: Perhatikan `new BillingService()` dipakai di sini (berbeda dari `app(BillingService::class)` di baris 393). Jika konstruktor `BillingService` kelak diberi dependency injection, baris 85 akan error.

#### Baris 97-137: Test 2, pendaftaran ulang penyewa lama (returning tenant)
```php
    public function test_returning_tenant_registration_succeeds(): void
    {
        // 1. First tenancy (status 'nonaktif', 6 bulan lalu) (baris 102-114)

        // 2. Returning tenancy using the same user_id and NIK
        $penyewa2 = null;
        try {
            $penyewa2 = Penyewa::create([
                'user_id' => $this->user->id,
                'kamar_id' => $this->kamar->id,
                'nik' => '1234567890123456',
                'tanggal_masuk' => now()->toDateString(),
                'nama_wali' => 'Wali Andi',
                'no_wali' => '081122334455',
                'deposit' => 1000000,
                'status' => 'aktif',
                'tipe_sewa' => 'bulanan',
                'durasi' => 3,
            ]);
        } catch (\Exception $e) {
            $this->fail('Failed to register returning tenant due to constraint exception: ' . $e->getMessage());
        }

        $this->assertNotNull($penyewa2);
        $this->assertEquals('aktif', $penyewa2->status);
    }
```
- Arti: Mengecek bahwa user yang pernah checkout (`nonaktif`) dapat dibuatkan record `Penyewa` baru dengan `user_id` dan `nik` yang sama tanpa terkena error `Integrity constraint violation`.
- Fungsi: Membungkus `Penyewa::create()` dalam `try/catch` agar jika unique index lama muncul kembali di migrasi, pesan kegagalannya menjelaskan alasan persisnya.
- Kegunaan: Mendukung mantan penghuni yang ingin kembali menyewa kamar di periode berikutnya tanpa harus membuat akun baru.
- Manfaat & Dampak: Mengawal skema database hasil migrasi pelepasan unique constraint pada tabel `penyewa`.

#### Baris 139-219: Test 3 dan 4, validasi checkout dan pencatatan pengeluaran refund deposit
```php
    public function test_checkout_validation_blocked_by_unpaid_bills(): void
    {
        // Buat $penyewa aktif + 1 Tagihan 'pending' (TGH-ANDI-101) (baris 144-168)
        $response = $this->actingAs($this->admin)
            ->post("/admin/penyewa/{$penyewa->id}/checkout", [
                'apakah_ada_kerusakan' => 0,
            ]);

        $response->assertRedirect();
        $response->assertSessionHas('error');
        $this->assertEquals('aktif', $penyewa->fresh()->status);
    }

    public function test_checkout_validation_succeeds_when_bills_paid(): void
    {
        // Buat $penyewa aktif dengan deposit 1000000, tanpa tagihan belum bayar (baris 187-198)
        $response = $this->actingAs($this->admin)
            ->post("/admin/penyewa/{$penyewa->id}/checkout", [
                'apakah_ada_kerusakan' => 0,
            ]);

        $response->assertRedirect();
        $response->assertSessionHas('success');
        
        $this->assertEquals('nonaktif', $penyewa->fresh()->status);
        $this->assertEquals(0, $penyewa->fresh()->deposit);

        $expense = Pengeluaran::where('kategori', 'operasional')
            ->where('nominal', 1000000)
            ->first();

        $this->assertNotNull($expense);
        $this->assertStringContainsString('Pengembalian Jaminan Deposit Penyewa', $expense->nama_pengeluaran);
    }
```
- Arti: Test 3 memastikan checkout ditolak (`session('error')` dan status tetap `aktif`) jika masih ada tagihan `pending`. Test 4 memastikan saat tidak ada tunggakan dan tidak ada kerusakan, checkout mengubah status ke `nonaktif`, mengosongkan `deposit` menjadi `0`, dan mencatat `Pengeluaran` kategori `operasional` sebesar `1000000` atas pengembalian deposit.
- Fungsi: Memakai URL literal `"/admin/penyewa/{$penyewa->id}/checkout"` (bukan helper `route()`).
- Kegunaan: Mencegah penyewa kabur/checkout sambil meninggalkan utang sewa, sekaligus memastikan arus kas keluar dari pengembalian jaminan tercatat otomatis.
- Manfaat & Dampak: Pada Test 4, tidak ada baris `Tagihan` berstatus `lunas` yang dibuat (hanya tidak ada tagihan sama sekali). Itu tetap menguji kondisi "tidak ada tunggakan", walau belum menguji skenario saat ada tagihan `lunas` + `pending` bersamaan.

#### Baris 221-273: Test 5, pencegahan exploit webhook Midtrans lintas-bulan
```php
    public function test_midtrans_callback_exploit_prevention_different_month(): void
    {
        // Buat $penyewa aktif dan $tagihan status 'terlambat' (pokok 1000000, denda 50000, total 1050000) (baris 226-250)

        // Exploit token timestamp is from last month
        $lastMonthTimestamp = now()->subMonth()->timestamp;
        $orderId = "TGH-EXPLOIT-101-{$lastMonthTimestamp}";

        // Webhook request payload
        $signature = hash('sha512', $orderId . '200' . '1000000.00' . $this->serverKey);
        
        $response = $this->postJson('/api/midtrans/callback', [
            'order_id' => $orderId,
            'status_code' => '200',
            'gross_amount' => '1000000.00',
            'signature_key' => $signature,
            'transaction_status' => 'settlement',
            'transaction_id' => 'tr-123456',
            'payment_type' => 'credit_card',
            'transaction_time' => now()->toDateTimeString(),
        ]);

        // Exploit should fail because token timestamp month is different from database billing denda month
        $response->assertStatus(400);
        $this->assertEquals('terlambat', $tagihan->fresh()->status);
    }
```
- Arti: Menyimulasikan celah di mana penyewa yang sudah kena denda Rp50.000 (total Rp1.050.000) mencoba membayar memakai VA/token lama dari bulan sebelumnya yang nominalnya masih Rp1.000.000.
- Fungsi: Membuat `order_id` dengan suffix timestamp `now()->subMonth()->timestamp` dan `gross_amount` `'1000000.00'`, lalu memastikan server menolaknya dengan HTTP `400` dan status tagihan tetap `'terlambat'`.
- Kegunaan: Menutup celah penghindaran denda keterlambatan lewat VA Snap lama yang masih tersimpan di HP penyewa.
- Manfaat & Dampak: Hati-hati dengan `now()->subMonth()` di baris 253! Pada tanggal 29-31 Maret (atau 31 Mei, 31 Juli, 31 Oktober, 31 Desember), overflow Carbon membuat `subMonth()` jatuh di bulan yang sama, sehingga test ini berpotensi flaky pada tanggal-tanggal akhir bulan tersebut.

#### Baris 275-298: Test 6, pengalihan penyewa nonaktif dari halaman tagihan
```php
    public function test_tenant_history_access_read_only(): void
    {
        // Buat $penyewa status 'nonaktif' (baris 280-291)
        // Non-active tenant is redirected to reservation dashboard by EnsureTenantIsActive
        $response = $this->actingAs($this->user)
            ->get('/penyewa/tagihan');

        $response->assertRedirect(route('penyewa.reservasi.dashboard'));
    }
```
- Arti: Memastikan penyewa berstatus `nonaktif` yang mengakses `/penyewa/tagihan` langsung dialihkan oleh middleware `EnsureTenantIsActive` ke `penyewa.reservasi.dashboard`.
- Fungsi: Mengecek perilaku redirect HTTP 302.
- Kegunaan: Menjaga isolasi portal penghuni aktif dari mantan penghuni.
- Manfaat & Dampak: Nama method-nya masih `read_only` (peninggalan desain lama sebelum kebijakan diganti menjadi redirect penuh); komentar baris 293 menjelaskan kondisi terbarunya.

#### Baris 300-417: Test 7, scheduler melewati penyewa full payment 12 bulan aktif
```php
    public function test_generate_tagihan_bulanan_skips_active_full_payment_tenant(): void
    {
        // 1. $regularTenant: kontrak 1 bulan (2026-09-01 s.d. 2026-10-01), tanpa Reservasi (baris 305-333)
        // 2. $fullPaymentTenant ('Nur Haliza'): kamar VIP 102, kontrak 12 bulan (2026-09-26 s.d. 2027-09-26),
        //    harga_sewa 1283380, Reservasi total_harga 15400560, status 'dikonfirmasi', is_dp false (baris 335-389)

        // Run auto-billing cron on 2026-10-01
        \Illuminate\Support\Carbon::setTestNow('2026-10-01 00:05:00');
        $billingService = app(BillingService::class);
        $billingService->generateTagihanBulanan();

        // Assert model relationship and helper methods
        $this->assertCount(1, $fullPaymentTenant->reservasi);
        $this->assertTrue($fullPaymentTenant->hasActiveFullPayment('2026-10-01'));
        $this->assertFalse($regularTenant->hasActiveFullPayment('2026-10-01'));

        // Assert regular tenant RECEIVED bill for October 2026 (baris 401-407)
        // Assert Full Payment tenant DID NOT receive bill for October 2026 (baris 409-414)

        \Illuminate\Support\Carbon::setTestNow();
    }
```
- Arti: Membandingkan dua penyewa aktif saat `generateTagihanBulanan()` berjalan pada `2026-10-01`: penyewa reguler harus mendapat tagihan Oktober 2026 berstatus `pending`, sedangkan penyewa yang sudah membayar lunas 12 bulan di muka (sampai `2027-09-26`) harus dilewati.
- Fungsi: Turut menguji relasi `$fullPaymentTenant->reservasi` dan helper `Penyewa::hasActiveFullPayment('2026-10-01')`.
- Kegunaan: Mencegah bug double-billing yang sempat menagih ulang penyewa tahunan/multi-bulan di setiap tanggal 1.
- Manfaat & Dampak: Data fixture baris 337-346 sangat menyerupai data pribadi nyata (nama `Nur Haliza`, NIK 16 digit `3374115212030001`, nomor HP `089524569335`, dan nomor wali `082219575575`). Sebaiknya segera diganti nilai anonim/dummy agar repositori bebas dari potensi kebocoran PII.

#### Baris 419-523: Test 8 (boundary tanggal 1) dan Test 9 (multi-bulan DP 30%)
```php
    public function test_full_payment_ending_on_billing_date_is_billed_for_renewal(): void
    {
        // $tenant + Reservasi full payment 1 bulan: 2026-09-01 s.d. 2026-10-01 (baris 425-456)
        \Illuminate\Support\Carbon::setTestNow('2026-10-01 00:05:00');
        $this->assertFalse($tenant->hasActiveFullPayment('2026-10-01'));
        $this->assertFalse($tenant->hasActiveCoveredContract('2026-10-01'));

        app(BillingService::class)->generateTagihanBulanan();

        $tagihan = Tagihan::where('penyewa_id', $tenant->id)
            ->where('periode_bulan', 10)->where('periode_tahun', 2026)->first();
        $this->assertNotNull($tagihan, 'Tenant whose 1-month lease ended on 2026-10-01 must be billed for October.');
        \Illuminate\Support\Carbon::setTestNow();
    }

    public function test_multi_month_dp_tenant_is_not_double_billed_during_active_contract(): void
    {
        // $tenant + Reservasi DP 30% 12 bulan: 2026-09-26 s.d. 2027-09-26, total 15400560, dp 4620168, sisa 10780392 (baris 478-509)
        \Illuminate\Support\Carbon::setTestNow('2026-10-01 00:05:00');
        $this->assertFalse($tenant->hasActiveFullPayment('2026-10-01'));
        $this->assertTrue($tenant->hasActiveCoveredContract('2026-10-01'));

        app(BillingService::class)->generateTagihanBulanan();

        $tagihanOct = Tagihan::where('penyewa_id', $tenant->id)
            ->where('periode_bulan', 10)->where('periode_tahun', 2026)->first();
        $this->assertNull($tagihanOct, 'Multi-month DP tenant must not be double-billed during covered lease period.');
        \Illuminate\Support\Carbon::setTestNow();
    }
```
- Arti: Test 8 menjaga kondisi batas (off-by-one): kontrak lunas yang berakhir tepat pada `2026-10-01` harus sudah ditagih lagi untuk bulan Oktober (tidak mendapat 1 bulan gratis karena salah memakai `>=` bukannya `>`). Test 9 menjaga bahwa kontrak multi-bulan DP 30% tetap dianggap `hasActiveCoveredContract` sehingga tidak ditagih bulanan lagi di atas tagihan sisa DP 70%.
- Fungsi: Menguji perbedaan semantik antara `hasActiveFullPayment()` dan `hasActiveCoveredContract()` pada model `Penyewa`.
- Kegunaan: Mengunci dua edge case terbesar pada sistem kontrak multi-bulan: kebocoran pendapatan (1 bulan gratis) dan penagihan ganda (double-bill).
- Manfaat & Dampak: Keduanya membekukan `Carbon::setTestNow()` dan membersihkannya kembali di akhir method, sehingga hasilnya deterministik di tanggal berapa pun.

#### Baris 525-575: Test 10, `injectLunasPenuh` untuk reservasi multi-bulan
```php
    public function test_inject_lunas_penuh_multi_month_sets_accurate_pokok_and_zero_deposit(): void
    {
        \Illuminate\Support\Facades\Event::fake([\App\Events\PembayaranBerhasil::class]);

        // $tenant + $reservasi 3 bulan (2026-12-10 s.d. 2027-03-10), harga_sewa 712500, total_harga 2137500 (baris 532-563)

        app(BillingService::class)->injectLunasPenuh($tenant, $reservasi, $this->admin->id);

        $tagihan = Tagihan::where('penyewa_id', $tenant->id)->first();
        $this->assertNotNull($tagihan);
        $this->assertEquals(2137500, (int) $tagihan->nominal_pokok);
        $this->assertEquals(2137500, (int) $tagihan->nominal_total);
        $this->assertEquals(0, $tagihan->nominal_deposit);
        $this->assertStringContainsString('3 bulan', $tagihan->keterangan);
        $this->assertStringContainsString('Full Payment', $tagihan->keterangan);
    }
}
```
- Arti: Menguji bahwa ketika reservasi 3 bulan penuh (`2137500`) dikonversi lewat `BillingService::injectLunasPenuh()`, sistem mencatat seluruh `2137500` ke `nominal_pokok` dan `nominal_total` (bukan cuma 1 bulan `712500` lalu menganggap sisanya deposit `1425000`).
- Fungsi: Memeriksa `nominal_pokok`, `nominal_total`, `nominal_deposit === 0`, serta teks `'3 bulan'` dan `'Full Payment'` di `keterangan`.
- Kegunaan: Mencegah laporan keuangan salah mengklasifikasikan sewa di muka multi-bulan sebagai uang deposit jaminan.
- Manfaat & Dampak: Menjaga akurasi pembukuan sewa jangka menengah/tahunan.

**Catatan Baris Kritis**
- Baris 28-31: Tidak memasang `Http::fake()` maupun `Mail::fake()`, padahal Test 7 dan 8 memicu `generateTagihanBulanan()` yang membuat tagihan baru (dan bisa menembakkan `TagihanDibuat`).
- Baris 253: `now()->subMonth()->timestamp` rawan overflow pada tanggal 29-31 Maret (serta 31 Mei/Juli/Oktober/Desember), sehingga Test 5 bisa gagal musiman.
- Baris 337-346 & 361-365: Data `Nur Haliza`, NIK `3374115212030001`, `089524569335`, dan `082219575575` menyerupai PII asli (serta pola NIK serupa di baris 428, 481, 535); sebaiknya dianonimkan.
- Baris 259-272: Mengunci perlindungan celah pembayaran token lama lintas-bulan untuk menghindari denda keterlambatan.

## `tests/Feature/TransisiPenyewaFlowTest.php` (194 baris)

**Konteks File**
File ini berfokus pada pengujian terisolasi `TransisiPenyewaService::transisi()` untuk dua skema pembayaran reservasi: DP 30% dan lunas penuh 100%. Berbeda dengan `ReservasiEventDrivenArchitectureTest`, kedua method di sini secara eksplisit memalsukan `ReservasiDikonfirmasi` dan `PembayaranBerhasil` memakai `Event::fake([...])` agar fokus hanya pada mutasi database dan dispatch event.

### Bedah Per Baris / Blok Kode

#### Baris 1-56: Namespace, import, properti, dan `setUp()`
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Events\ReservasiDikonfirmasi;
use App\Events\PembayaranBerhasil;
use App\Services\TransisiPenyewaService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class TransisiPenyewaFlowTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;
    private Kamar $kamar;

    protected function setUp(): void
    {
        parent::setUp();

        // Baris 30-55: $admin ('admin@example.com'), $user ('penyewa@dummy.com'),
        //              dan $kamar ('101', standar, 1000000, 'tersedia')
    }
```
- Arti: Menyiapkan tiga fixture dasar (`admin`, `user`, `kamar`) tanpa perlu `Http::fake` karena event notifikasi dibungkam dengan `Event::fake` di tiap method.
- Fungsi: Memberi baseline bersih untuk kedua skema transisi.
- Kegunaan: Menjaga kecepatan test dan isolasi dari layanan HTTP eksternal.
- Manfaat & Dampak: Import `Penyewa` (baris 8) dan `Pembayaran` (baris 10) tidak dipakai langsung di dalam method.

#### Baris 58-123: Skema transisi pembayaran DP 30%
```php
    public function test_skema_transisi_pembayaran_dp_30(): void
    {
        Event::fake([ReservasiDikonfirmasi::class]);

        // Buat $reservasi: total_harga 1000000, is_dp true, nominal_dp 300000, nominal_sisa 700000, status 'dp' (baris 65-78)
        request()->merge([
            'nik' => '1234567890123456',
            'nama_wali' => 'Wali Dummy',
            'no_wali' => '081234567890',
            'deposit' => 200000,
        ]);

        $service = app(TransisiPenyewaService::class);
        $penyewa = $service->transisi($reservasi, $this->admin->id, request()->all());

        // 1. Assert Penyewa terbuat dengan harga_sewa 1000000, deposit 200000, status 'aktif' (baris 92-102)
        // 2. Assert Kamar berubah menjadi 'terisi' via PenyewaObserver (baris 105-106)
        // 3. Assert Tagihan sisa 700000 status 'pending' terbuat (baris 109-113)
        // 4. Assert Reservasi menjadi 'dikonfirmasi', dikonfirmasi_oleh = admin->id, penyewa_id = penyewa->id (baris 116-119)

        Event::assertDispatched(ReservasiDikonfirmasi::class);
    }
```
- Arti: Memverifikasi empat efek simultan dari `transisi()` pada reservasi DP 30% plus pemicuan event `ReservasiDikonfirmasi`.
- Fungsi: Mengecek juga kolom `harga_sewa => 1000000` dan `deposit => 200000` pada record `Penyewa` yang baru dibuat (detail yang tidak dicek di `ReservasiEventDrivenArchitectureTest`).
- Kegunaan: Memastikan penyewa baru terekam dengan tarif kontrak penuh dan sisa tagihan 70% siap dibayar.
- Manfaat & Dampak: Karena memakai `Event::fake([ReservasiDikonfirmasi::class])`, event model Eloquent tetap aktif sehingga `PenyewaObserver` masih terverifikasi.

#### Baris 125-194: Skema transisi pembayaran lunas penuh 100%
```php
    public function test_skema_transisi_pembayaran_lunas_penuh(): void
    {
        Event::fake([ReservasiDikonfirmasi::class, PembayaranBerhasil::class]);

        // Buat $reservasi: total_harga 1000000, is_dp false, status 'lunas', metode 'midtrans', transaction_id 'tx-999-full' (baris 132-145)
        request()->merge([
            'nik' => '1234567890123456',
            'nama_wali' => 'Wali Dummy',
            'no_wali' => '081234567890',
            'deposit' => 0,
        ]);

        $service = app(TransisiPenyewaService::class);
        $penyewa = $service->transisi($reservasi, $this->admin->id, request()->all());

        // Assert Penyewa 'aktif' (harga_sewa 1000000) & Kamar 'terisi' (baris 159-169)
        // TODO: ... (baris 171, sudah selesai diimplementasi di baris 173-188)

        $this->assertDatabaseHas('tagihan', [
            'penyewa_id' => $penyewa->id,
            'nominal_total' => 1000000,
            'status' => 'lunas',
            'metode_pembayaran' => 'midtrans',
        ]);

        $tagihan = Tagihan::where('penyewa_id', $penyewa->id)->first();

        $this->assertDatabaseHas('pembayaran', [
            'tagihan_id' => $tagihan->id,
            'nominal' => 1000000,
            'payment_type' => 'midtrans',
            'status_midtrans' => 'settlement',
            'transaction_id' => 'tx-999-full',
        ]);

        Event::assertDispatched(ReservasiDikonfirmasi::class);
        Event::assertDispatched(PembayaranBerhasil::class);
    }
}
```
- Arti: Memverifikasi transisi untuk reservasi lunas penuh: `penyewa` terbuat dengan `deposit => 0`, kamar menjadi `terisi`, `tagihan` terbuat langsung `lunas`, `pembayaran` terikat langsung pada `$tagihan->id` dengan `status_midtrans => 'settlement'`, dan kedua event (`ReservasiDikonfirmasi` serta `PembayaranBerhasil`) dipicu.
- Fungsi: Mengecek foreign key `tagihan_id => $tagihan->id` pada tabel `pembayaran` (lebih ketat daripada test serupa di `ReservasiEventDrivenArchitectureTest`).
- Kegunaan: Mengonfirmasi catatan kuitansi pembayaran pertama otomatis terbentuk ketika penyewa sudah membayar penuh saat reservasi.
- Manfaat & Dampak: Komentar `TODO:` di baris 171 masih menyebut "pencetakan kwitansi otomatis" yang sudah dipindah ke sisi klien, dan assertion-nya sendiri sudah tertulis tepat di bawahnya.

**Catatan Baris Kritis**
- Baris 63 & 130: Pemalsuan event selektif (array kelas) adalah kunci agar `PenyewaObserver` tetap berjalan; jika diganti `Event::fake()` kosong, assertion kamar `'terisi'` di baris 106 dan 169 akan gagal.
- Baris 80 & 147: Menggunakan `request()->merge(...)` lalu `request()->all()` untuk merakit parameter input service; juga belum ada test untuk kasus gagal (misal reservasi masih `pending` atau `batal` dipaksa masuk `transisi()`).

## `tests/Feature/WhatsAppNotificationEngineTest.php` (382 baris)

**Konteks File**
File ini menguji mesin notifikasi WhatsApp di `FonnteService` dan `NotifikasiService`. Tujuh method-nya mengecek normalisasi nomor telepon, interpolasi sembilan template pesan WA (bebas token mentah `{...}`), ketahanan terhadap karakter khusus dan nama panjang, pemformatan mata uang Rupiah, pencegahan double slash pada URL, pengiriman `KirimWelcomeMessageJob` ke antrean saat admin menambah penyewa manual, serta propagasi `ConnectionException` saat API Fonnte gagal merespons.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Namespace, import, dan properti kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Models\Reservasi;
use App\Services\FonnteService;
use App\Services\NotifikasiService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class WhatsAppNotificationEngineTest extends TestCase
{
    use RefreshDatabase;

    private User $user;
    private Penyewa $penyewa;
    private Kamar $kamar;
    private NotifikasiService $notifikasiService;
    private FonnteService $fonnteService;
```
- Arti: Mendeklarasikan lima properti bersama yang menyimpan tiga model fixture dan dua instance service (`NotifikasiService` serta `FonnteService`).
- Fungsi: Menyiapkan tipe data kuat untuk kedua service inti yang diuji.
- Kegunaan: Menghemat pemanggilan ulang `app(...)` di setiap method test.
- Manfaat & Dampak: Semua import di header dipakai langsung; hanya `Queue`, `KirimWelcomeMessageJob`, `LogNotifikasi`, dan `ConnectionException` di bawah yang ditulis memakai fully-qualified name inline.

#### Baris 28-77: Resolusi service, fixture, dan urutan `Http::fake` di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();

        $this->fonnteService = app(FonnteService::class);
        $this->notifikasiService = app(NotifikasiService::class);

        // Baris 35-66: Kamar::create ('202', deluxe, 950000),
        //              User::create ('Rian Hidayat', 'rian@example.com', no_hp '6282219575575'),
        //              Penyewa::create (user_id, kamar_id, nik '3201234567890001', deposit 500000, wali 'Budi Hidayat')

        Config::set('app.url', 'http://localhost');
        Config::set('reservasi.admin_wa', '62895330031313');

        Http::fake([
            'api.fonnte.com/*' => Http::response([
                'status' => true,
                'message' => 'Pesan berhasil diisolasikan oleh Anti-Gravity Guard (HP Fisik Aman)',
            ], 200),
        ]);
    }
```
- Arti: Membuat instance `FonnteService` dan `NotifikasiService`, menyisipkan kamar, user, dan penyewa aktif, menyetel konfigurasi URL serta nomor WA admin, lalu memasang `Http::fake` untuk `api.fonnte.com/*`.
- Fungsi: Mempersiapkan seluruh data awal sebelum tiap test berjalan.
- Kegunaan: Mengunci nilai `app.url` ke `http://localhost` agar assertion URL pada template pesan konsisten di setiap mesin developer.
- Manfaat & Dampak: Ada celah urutan inisialisasi yang cukup berbahaya di sini. `Penyewa::create()` dijalankan pada baris 56, sedangkan `Http::fake()` baru dipasang pada baris 71. Sesuai komentar di baris 365, observer penyewa memicu pengiriman welcome message saat `Penyewa::create()` (sehingga baris `log_notifikasi` sempat tertulis). Jika queue berjalan `sync` dan token Fonnte aktif di `.env`, request WA saat `setUp()` akan lepas sebelum `Http::fake()` aktif.

#### Baris 79-96: Normalisasi lima format nomor telepon di `FonnteService`
```php
    public function test_normalisasi_nomor_telepon_fonnte(): void
    {
        $inputs = [
            '082219575575',
            '0822 1957 5575',
            '0822-1957-5575',
            '+6282219575575',
            '6282219575575',
        ];

        foreach ($inputs as $input) {
            $formatted = $this->fonnteService->formatNomor($input);
            $this->assertEquals('6282219575575', $formatted);
        }
    }
```
- Arti: Menguji lima variasi penulisan nomor HP Indonesia (awalan `08`, spasi, tanda hubung `-`, awalan `+62`, dan sudah `62`) agar semuanya diseragamkan menjadi `'6282219575575'`.
- Fungsi: Memanggil `$this->fonnteService->formatNomor($input)` dalam loop.
- Kegunaan: Menjaga kompatibilitas dengan API Fonnte yang mengharuskan format angka internasional tanpa simbol `+`, spasi, atau strip.
- Manfaat & Dampak: Jika regex pembersih di `formatNomor()` rusak, pesan WA ke penyewa yang mengetik nomor pakai spasi atau `+62` bisa gagal terkirim.

#### Baris 98-232: Verifikasi interpolasi sembilan template WhatsApp
```php
    public function test_semua_template_whatsapp_terurai_tanpa_ada_token_mentah(): void
    {
        // Baris 103-141: Setup 3 fixture:
        //   $tagihan: pokok 950000, denda 50000, total 1000000, periode 6/2026, jatuh tempo 2026-06-10
        //   $pembayaran: payment_type 'midtrans', nominal 1000000, status_midtrans 'settlement'
        //   $reservasi: total_harga 950000, is_dp true, nominal_dp 285000, nominal_sisa 665000, status 'dp'

        // 1. templateTagihanBaru (baris 145-156): cek Rian Hidayat, 6/2026, 202, Rp 1.000.000, 2026-06-10, http://localhost/penyewa/tagihan
        // 2. templatePembayaranBerhasil (baris 158-167): cek midtrans, Rp 1.000.000, http://localhost/penyewa/nota/{id}/download
        // 3. templateReminderJatuhTempo (baris 169-176): cek 202, Rp 950.000 (nominal pokok)
        // 4. templateNotifikasiWali (baris 178-185): cek Budi Hidayat, Rian Hidayat, format no_wali
        // 5. templateDenda (baris 187-196): cek Rp 950.000, Rp 50.000, Rp 1.000.000
        // 6. templateWelcomePenyewa (baris 198-204): cek rian@example.com, 6282219575575
        // 7. templateReservasiDibuat (baris 206-218): cek Rian Hidayat, 202, bulanan, 1, http://localhost/admin/reservasi/{id}, admin_wa
        // 8. templateReservasiDibayar (baris 220-225): cek 'Pembayaran Reservasi DITERIMA!', Rp 285.000
        // 9. templateReservasiDikonfirmasi (baris 227-231): cek tanpa {APP_URL}, http://localhost/penyewa/dashboard
    }
```
- Arti: Menguji seluruh sembilan method builder template pada `NotifikasiService` dalam satu skenario besar untuk memastikan tidak ada placeholder `{...}` mentah yang tersisa dan semua angka, nama, serta tautan muncul dengan format benar.
- Fungsi: Memakai pasangan `assertStringNotContainsString('{token}', ...)` dan `assertStringContainsString('nilai', ...)`. Pada template ke-2, ke-3, ke-5, dan ke-8, test juga mengecek keberadaan ikon status unicode (`✅` / `⚠️`) yang tercantum di dalam template pesan WA.
- Kegunaan: Menjaga kualitas copywriting pesan otomatis yang diterima penyewa, wali, dan admin agar tidak pernah berisi placeholder rusak.
- Manfaat & Dampak: Ada dua detail menarik yang patut dicermati. Pertama, baris 167 mengecek tautan `/penyewa/nota/{id}/download`, padahal pada `PenyewaTagihanTest` baris 292 fitur nota memakai route `penyewa.nota.cetak` (HTML cetak). Kedua, baris 176 pada `templateReminderJatuhTempo` mengecek `'Rp 950.000'` (`nominal_pokok`), bukan `'Rp 1.000.000'` (`nominal_total`), meskipun baris 173 mengecek `'{nominal_total}'` tidak muncul. Seluruh 9 bagian juga masih menyisakan komentar `TODO:` lama yang sebenarnya sudah selesai dikerjakan.

#### Baris 234-309: Karakter khusus, format Rupiah, dan pencegahan double slash URL
```php
    public function test_null_safety_dan_karakter_khusus(): void
    {
        $this->user->update([
            'nama' => "D'Artagnan-O'Reilly bin Syarifuddin & Co. yang memiliki nama sangat panjang melebihi batas rata-rata database",
        ]);
        // Buat $tagihan (TGH-MOCK-SPECIAL) (baris 243-253)
        $text = $this->notifikasiService->templateTagihanBaru($tagihan, $this->penyewa);

        $this->assertStringContainsString("D'Artagnan-O'Reilly", $text);
        $this->assertStringNotContainsString('{nama}', $text);
    }

    public function test_currency_formatting(): void
    {
        // Buat $tagihan: pokok 1500000, denda 50000, total 1550000 (baris 266-277)
        $text = $this->notifikasiService->templateDenda($tagihan, $this->penyewa);

        $this->assertStringContainsString('Rp 1.500.000', $text);
        $this->assertStringContainsString('Rp 50.000', $text);
        $this->assertStringContainsString('Rp 1.550.000', $text);
    }

    public function test_url_formatting_anti_double_slash(): void
    {
        Config::set('app.url', 'http://localhost/');
        // Buat $tagihan (TGH-MOCK-URL) (baris 293-303)
        $text = $this->notifikasiService->templateTagihanBaru($tagihan, $this->penyewa);

        $this->assertStringContainsString('http://localhost/penyewa/tagihan', $text);
        $this->assertStringNotContainsString('http://localhost//penyewa', $text);
    }
```
- Arti: Tiga pengujian ketahanan string: nama panjang berisi tanda petik tunggal, strip, dan ampersand; pemformatan ribuan Rupiah dengan titik; serta penghapusan trailing slash pada `app.url` agar tidak menghasilkan `http://localhost//penyewa`.
- Fungsi: Mengecek langsung string keluaran `templateTagihanBaru` dan `templateDenda`.
- Kegunaan: Mencegah link rusak di WhatsApp (karena beberapa klien memotong klik URL yang punya `//` ganda di path) dan mencegah HTML entity escape (`&#039;` atau `&amp;`) muncul di teks polos WA.
- Manfaat & Dampak: Meskipun method baris 237 bernama `test_null_safety_dan_karakter_khusus`, tidak ada satu pun field `null` (misalnya `nama_wali => null` atau `user => null`) yang benar-benar diuji.

#### Baris 311-382: Dispatch `KirimWelcomeMessageJob` dan error handling saat API gagal
```php
    public function test_welcome_notification_dispatches_queue_job(): void
    {
        \Illuminate\Support\Facades\Queue::fake();

        // Buat $kamarBaru ('303') dan $admin ('admin_test@example.com') (baris 318-336)
        // Payload penyewa manual baru ('async@example.com') (baris 338-350)

        $this->actingAs($admin)
            ->post(route('admin.penyewa.store'), $payload);

        \Illuminate\Support\Facades\Queue::assertPushed(\App\Jobs\KirimWelcomeMessageJob::class, function ($job) {
            return $job->penyewa->user->email === 'async@example.com';
        });
    }

    public function test_welcome_notification_job_throws_exception_on_api_failure(): void
    {
        // Clear log table to bypass idempotency check since it ran during setUp
        \App\Models\LogNotifikasi::query()->delete();

        // Force Http::post to throw an exception
        Http::fake([
            'api.fonnte.com/*' => function () {
                throw new \Illuminate\Http\Client\ConnectionException('Connection timed out');
            },
        ]);

        $job = new \App\Jobs\KirimWelcomeMessageJob($this->penyewa);

        $this->expectException(\Illuminate\Http\Client\ConnectionException::class);
        $this->expectExceptionMessage('Connection timed out');

        $job->handle($this->notifikasiService);
    }
}
```
- Arti: Method pertama mengecek bahwa menyimpan penyewa baru melalui `admin.penyewa.store` mendorong `KirimWelcomeMessageJob` ke antrean. Method kedua mengecek bahwa ketika API Fonnte timeout (`ConnectionException`), job tidak menelan exception secara diam-diam melainkan melemparnya ulang.
- Fungsi: `LogNotifikasi::query()->delete()` di baris 366 membersihkan log yang terbentuk saat `setUp()` agar guard idempotency di dalam `KirimWelcomeMessageJob` tidak langsung skip.
- Kegunaan: Melempar ulang `ConnectionException` sangat diperlukan supaya Laravel queue worker menandai job sebagai gagal dan melakukan retry otomatis sesuai konfigurasi `$tries`/`$backoff`.
- Manfaat & Dampak: Jika seseorang pernah membungkus `Http::post` dalam `try/catch` yang hanya mencatat log tanpa `throw`, test baris 363 akan langsung menangkapnya.

**Catatan Baris Kritis**
- Baris 56 vs 71: `Http::fake()` dipasang sesudah `Penyewa::create()`. Memindahkannya ke atas `Penyewa::create()` (sekaligus `Queue::fake()` atau `Config::set`) akan mencegah kebocoran request WA saat `setUp()`.
- Baris 50 & 69: Nomor `6282219575575` dan `62895330031313` tertulis langsung sebagai literal.
- Baris 167: URL nota di template masih `/penyewa/nota/{id}/download`; pastikan route ini memang masih ada atau sejalan dengan `penyewa.nota.cetak`.
- Baris 366: Menghapus `LogNotifikasi` menjadi bukti langsung bahwa `setUp()` memang memicu pengiriman notifikasi welcome.

## `tests/Feature/AbhPurgeTrashTest.php` (170 baris)

**Konteks File**
File ini menguji perintah Artisan `abh:purge-trash` yang bertugas menghapus permanen (`forceDelete`) data soft-deleted yang sudah berusia lebih dari 90 hari. Tiga method-nya mengecek pembersihan pada `kamar`, `users`, dan `reservasi` (sambil mempertahankan data sampah baru), perlindungan agar penyewa yang masih punya riwayat tagihan tidak ikut dihapus permanen, serta pendaftaran cron job di Laravel `Schedule`.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, import, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Tests\TestCase;

class AbhPurgeTrashTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Memuat lima model, `RefreshDatabase`, `Carbon`, dan facade `DB` untuk memanipulasi timestamp `deleted_at` secara langsung.
- Fungsi: Menyiapkan kelas test fitur tanpa `setUp()` khusus.
- Kegunaan: Menguji perilaku pembersihan data sampah lintas tabel dalam database yang bersih.
- Manfaat & Dampak: Semua import di header digunakan di dalam file.

#### Baris 19-102: Penghapusan permanen data sampah lebih dari 90 hari
```php
    public function test_it_purges_trash_older_than_90_days(): void
    {
        // 1. Setup Rooms (baris 21-43):
        //    $kamarOld ('101A'): soft delete, lalu DB::table('kamar')->update(['deleted_at' => now()->subDays(95)])
        //    $kamarNew ('102A'): soft delete, lalu deleted_at = now()->subDays(5)

        // 2. Setup Users (baris 45-55):
        //    $userOld ('user.old@gmail.com'): soft delete, lalu deleted_at = now()->subDays(95)

        // 3. Setup Reservasi (baris 57-85):
        //    $kamarRes ('103A'), $userRes ('user.res@gmail.com'), $reservasiOld ('batal'):
        //    soft delete, lalu deleted_at = now()->subDays(95)

        // Verify initial counts in trash
        $this->assertEquals(1, Kamar::onlyTrashed()->where('deleted_at', '<', Carbon::now()->subDays(90))->count());
        $this->assertEquals(1, User::onlyTrashed()->where('deleted_at', '<', Carbon::now()->subDays(90))->count());
        $this->assertEquals(1, Reservasi::onlyTrashed()->where('deleted_at', '<', Carbon::now()->subDays(90))->count());

        // 4. Run Artisan Command
        $this->artisan('abh:purge-trash')
            ->expectsOutput('Memulai pembersihan data sampah yang berusia lebih dari 90 hari...')
            ->assertExitCode(0);

        // 5. Verify old trash is permanently gone, but new trash is preserved
        $this->assertDatabaseMissing('kamar', ['id' => $kamarOld->id]);
        $this->assertDatabaseHas('kamar', ['id' => $kamarNew->id]);
        $this->assertDatabaseMissing('users', ['id' => $userOld->id]);
        $this->assertDatabaseMissing('reservasi', ['id' => $reservasiOld->id]);
    }
```
- Arti: Membuat tiga data sampah berusia 95 hari (`kamarOld`, `userOld`, `reservasiOld`) dan satu data sampah baru berusia 5 hari (`kamarNew`), menjalankan `abh:purge-trash`, lalu mengecek hanya tiga data lama yang benar-benar lenyap dari tabel.
- Fungsi: `DB::table(...)->update(['deleted_at' => ...])` melewati Eloquent model events dan mutator agar kolom `deleted_at` bisa dimundurkan dengan tepat.
- Kegunaan: Memastikan retensi sampah 90 hari berjalan di ketiga entitas utama tanpa membuang data yang baru terhapus beberapa hari lalu (sehingga admin masih sempat melakukan restore).
- Manfaat & Dampak: Belum menguji kasus batas tepat 90 hari (90 vs 91 hari) maupun `userNew` / `reservasiNew` yang berusia di bawah 90 hari.

#### Baris 104-155: Perlindungan penyewa yang masih memiliki record tagihan
```php
    public function test_it_skips_tenants_with_billing_records(): void
    {
        // Buat $kamar ('104A'), $user, $penyewa aktif, dan 1 Tagihan 'pending' ('BILL-TEST-001') (baris 106-145)

        $penyewa->delete();
        DB::table('penyewa')->where('id', $penyewa->id)->update(['deleted_at' => Carbon::now()->subDays(95)]);

        // Run Purge
        $this->artisan('abh:purge-trash')->assertExitCode(0);

        // Renter must still exist (soft-deleted but not force-deleted) because they have billing records
        $this->assertDatabaseHas('penyewa', ['id' => $penyewa->id]);
    }
```
- Arti: Menghapus lunak penyewa yang masih punya catatan tagihan dan memundurkan `deleted_at` ke 95 hari lalu, lalu memastikan `abh:purge-trash` tetap melewatinya dan tidak menghapus permanen.
- Fungsi: Mengecek `assertDatabaseHas('penyewa', ['id' => $penyewa->id])` pasca-command agar integritas data keuangan dan foreign key terjaga.
- Kegunaan: Melindungi jejak audit laporan keuangan agar penghapusan data lama tidak menghapus riwayat tagihan secara cascade atau memicu error FK.
- Manfaat & Dampak: Akan lebih lengkap jika ditambah satu assertion `assertSoftDeleted` (memastikan `deleted_at` tetap terisi) serta satu kasus `penyewa` tanpa tagihan yang berusia 95 hari untuk membuktikan ia benar-benar terhapus permanen.

#### Baris 157-170: Verifikasi pendaftaran scheduler `abh:purge-trash`
```php
    public function test_abh_purge_trash_scheduler_is_registered(): void
    {
        $schedule = app(\Illuminate\Console\Scheduling\Schedule::class);
        $events = collect($schedule->events());

        $purgeTrashEvent = $events->first(fn($event) => str_contains($event->command, 'abh:purge-trash'));
        $this->assertNotNull($purgeTrashEvent, 'Scheduler abh:purge-trash belum terdaftar.');
        
        // monthly() expression in cron is '0 0 1 * *'
        $this->assertEquals('0 0 1 * *', $purgeTrashEvent->expression);
        $this->assertTrue($purgeTrashEvent->runInBackground);
        $this->assertTrue($purgeTrashEvent->withoutOverlapping);
    }
}
```
- Arti: Menginspeksi daftar jadwal `Schedule` Laravel untuk memastikan `abh:purge-trash` dijadwalkan bulanan (`0 0 1 * *`) dengan opsi `runInBackground` dan `withoutOverlapping`.
- Fungsi: Mengambil singleton `Schedule` dari container dan memfilter array `$schedule->events()` memakai `Collection::first()`.
- Kegunaan: Mencegah command sudah dibuat tetapi lupa didaftarkan di `routes/console.php`, atau terlepas dari `withoutOverlapping` yang mencegah dua proses purge berjalan berbarengan.
- Manfaat & Dampak: Memberi verifikasi otomatis terhadap konfigurasi cron tanpa harus menunggu tanggal 1 tengah malam.

**Catatan Baris Kritis**
- Baris 122: `Penyewa::create()` dipanggil tanpa `Queue::fake()` maupun `Http::fake()`, sehingga observer welcome notification bisa terpicu jika queue bertipe `sync`.
- Baris 151-154: Menjaga integritas data keuangan dengan memverifikasi command `forceDelete` tidak membuang penyewa yang terikat pada tabel `tagihan`.

## `tests/Feature/ClearOldNotificationLogsTest.php` (134 baris)

**Konteks File**
File ini menguji perintah pembersihan tabel `log_notifikasi` (`log-notifikasi:clear`) dengan retensi 90 hari, sekaligus menjadi tempat audit terpusat untuk memastikan lima jadwal cron utama aplikasi terdaftar dengan ekspresi cron dan flag eksekusi yang tepat.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Namespace, import, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Tests\TestCase;

class ClearOldNotificationLogsTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan mengimpor model yang dibutuhkan untuk memenuhi foreign key `penyewa_id` pada tabel `log_notifikasi`.
- Fungsi: Menyiapkan kelas test standar.
- Kegunaan: Mendukung penyisipan data log uji secara langsung lewat `DB::table()`.
- Manfaat & Dampak: Sederhana dan tidak membawa import mati.

#### Baris 17-93: Penghapusan log notifikasi lebih dari 90 hari
```php
    public function test_it_clears_notification_logs_older_than_90_days(): void
    {
        \Illuminate\Support\Facades\Queue::fake();
        // 1. Setup Kamar ('102'), User, & Penyewa aktif (baris 20-49)

        // 2. Buat data log lama (> 90 hari) dan log baru (< 90 hari)
        DB::table('log_notifikasi')->insert([
            [
                'penyewa_id' => $penyewa->id,
                'channel' => 'whatsapp',
                'event' => 'tagihan_bulanan',
                'status' => 'sukses',
                'pesan' => 'Log lama (95 Hari Lalu)',
                'created_at' => Carbon::now()->subDays(95),
            ],
            [
                'penyewa_id' => $penyewa->id,
                'channel' => 'whatsapp',
                'event' => 'tagihan_bulanan',
                'status' => 'sukses',
                'pesan' => 'Log baru (5 Hari Lalu)',
                'created_at' => Carbon::now()->subDays(5),
            ]
        ]);

        // Pastikan jumlah awal data adalah 2
        $this->assertEquals(2, DB::table('log_notifikasi')->count());

        // 3. Jalankan Artisan Command
        $this->artisan('log-notifikasi:clear')
            ->expectsOutput('Memulai pembersihan log_notifikasi yang lebih tua dari 90 hari...')
            ->expectsOutput('Pembersihan selesai! 1 log notifikasi berhasil dihapus.')
            ->assertExitCode(0);

        // 4. Verifikasi sisa data di database
        $this->assertDatabaseMissing('log_notifikasi', [
            'pesan' => 'Log lama (95 Hari Lalu)'
        ]);
        $this->assertDatabaseHas('log_notifikasi', [
            'pesan' => 'Log baru (5 Hari Lalu)'
        ]);
        $this->assertEquals(1, DB::table('log_notifikasi')->count());
    }
```
- Arti: Memasang `Queue::fake()` sebelum membuat penyewa, memasukkan dua baris `log_notifikasi` (95 hari lalu dan 5 hari lalu), menjalankan `log-notifikasi:clear`, mengecek dua baris output terminal secara persis, lalu memastikan hanya log 5 hari lalu yang tersisa.
- Fungsi: `Queue::fake()` di baris 19 mencegah observer `Penyewa` menjalankan `KirimWelcomeMessageJob` yang akan menambah baris ke-3 ke `log_notifikasi` (yang bisa menggagalkan assertion `count() === 2` di baris 72).
- Kegunaan: Menjaga ukuran tabel `log_notifikasi` agar tidak membengkak tanpa batas di produksi.
- Manfaat & Dampak: Penempatan `Queue::fake()` tepat di baris pertama method ini adalah praktik yang rapi dan patut ditiru di `AbhPurgeTrashTest` dan `WhatsAppNotificationEngineTest`.

#### Baris 95-134: Audit pendaftaran lima scheduler utama aplikasi
```php
    public function test_scheduler_commands_are_registered(): void
    {
        $schedule = app(\Illuminate\Console\Scheduling\Schedule::class);
        $events = collect($schedule->events());

        // 1. tagihan:generate-bulanan -> '5 0 1 * *', runInBackground, withoutOverlapping (baris 100-105)
        // 2. tagihan:proses-keterlambatan -> '0 1 * * *', runInBackground, withoutOverlapping (baris 107-112)
        // 3. reservasi:cancel-expired -> '0 * * * *', runInBackground, withoutOverlapping (baris 114-119)
        // 4. log-notifikasi:clear -> '0 2 * * *', runInBackground, withoutOverlapping (baris 121-126)

        // 5. session-cleanup callback (Harian jam 01:30)
        $sessionCleanup = $events->first(fn($event) => $event->description === 'session-cleanup');
        $this->assertNotNull($sessionCleanup, 'Scheduler session-cleanup belum terdaftar.');
        $this->assertEquals('30 1 * * *', $sessionCleanup->expression);
        $this->assertTrue($sessionCleanup->withoutOverlapping);
    }
}
```
- Arti: Memeriksa lima jadwal cron yang terdaftar di aplikasi: penagihan bulanan (tanggal 1 jam 00:05), proses keterlambatan (harian jam 01:00), pembatalan reservasi kedaluwarsa (setiap jam), pembersihan log notifikasi (harian jam 02:00), dan callback `session-cleanup` (harian jam 01:30).
- Fungsi: Empat command Artisan dicari berdasarkan `str_contains($event->command, ...)`, sedangkan `session-cleanup` dicari lewat `$event->description` karena ia berupa closure/callback `Schedule::call(...)` yang tidak memiliki string `$event->command` (dan juga tidak mendukung `runInBackground`).
- Kegunaan: Mengunci seluruh jadwal otomatisasi billing dan pemeliharaan agar tidak bergeser jam, tertimpa, atau kehilangan `withoutOverlapping`.
- Manfaat & Dampak: Perhatikan jika `$event->command` bernilai `null` pada `CallbackEvent` di posisi pertama array `$events`, di PHP 8.1+ `str_contains(null, ...)` dapat memunculkan deprecation warning. Untungnya selama urutan registrasi menempatkan command sebelum callback, loop `first()` berhenti sebelum menyentuh callback; memakai `(string) $event->command` akan membuatnya kebal dari perubahan urutan.

**Catatan Baris Kritis**
- Baris 19: `Queue::fake()` sebelum `Penyewa::create()` menjaga agar data log uji tidak terkontaminasi oleh job welcome notification.
- Baris 101-122: Memanggil `str_contains($event->command, ...)` pada koleksi yang juga berisi `CallbackEvent` (`$event->command` bisa `null`); aman jika di-cast ke string `(string) $event->command`.
- Baris 100-132: Menjadi catatan resmi jadwal produksi untuk billing dan pemeliharaan otomatis (`00:05`, `01:00`, `01:30`, `02:00`, dan setiap jam). (Jadwal `kontrak:reminder-habis` belum masuk ke daftar audit ini.)

## `tests/Feature/ConsoleCommandsAuditTest.php` (130 baris)

**Konteks File**
File ini mengaudit keamanan dan perilaku enam perintah Artisan yang berisiko atau dipakai rutin dalam operasional `asri-boarding-house`: pencegahan path traversal dan pengosongan file pada `log:truncate`, pembatalan reservasi kedaluwarsa pada `reservasi:cancel-expired`, opsi `--days` pada `abh:purge-trash`, smoke test `abh:check-status`, serta penolakan `tagihan:generate-bulanan` jika dijalankan selain tanggal 1 tanpa flag `--force`.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, import, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\DB;
use App\Models\Reservasi;
use App\Models\User;
use App\Models\Kamar;
use PHPUnit\Framework\Attributes\Test;

class ConsoleCommandsAuditTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan atribut PHPUnit 10/11 `#[Test]` sehingga nama method tidak perlu diawali prefiks `test_`.
- Fungsi: Mengimpor facade `File`, `Hash`, `DB`, serta tiga model.
- Kegunaan: Mempermudah pengujian perintah CLI yang menyentuh sistem file (`storage/logs`) maupun tabel database.
- Manfaat & Dampak: Semua import dipakai dan gaya atribut `#[Test]` mengikuti konvensi PHPUnit modern.

#### Baris 19-46: Keamanan path traversal dan pengosongan file pada `log:truncate`
```php
    #[Test]
    public function it_prevents_path_traversal_when_truncating_logs(): void
    {
        $invalidFilename = '../../.env';

        $this->artisan('log:truncate', ['filename' => $invalidFilename])
            ->expectsOutputToContain('tidak valid atau tidak ditemukan')
            ->assertExitCode(1);
    }

    #[Test]
    public function it_truncates_valid_log_file_successfully(): void
    {
        $testLogFile = storage_path('logs/test_dummy.log');
        File::put($testLogFile, 'Sample log content to be cleared.');

        $this->assertTrue(File::exists($testLogFile));

        $this->artisan('log:truncate', ['filename' => 'test_dummy.log'])
            ->expectsOutputToContain('berhasil dikosongkan')
            ->assertExitCode(0);

        $this->assertEquals('', File::get($testLogFile));

        if (File::exists($testLogFile)) {
            File::delete($testLogFile);
        }
    }
```
- Arti: Test pertama mencoba menyusupkan `../../.env` ke argumen `filename` perintah `log:truncate` dan memastikan perintah menolaknya dengan exit code `1`. Test kedua membuat file dummy `storage/logs/test_dummy.log`, mengosongkannya lewat `log:truncate`, mengecek isinya menjadi string kosong `''`, lalu menghapus file dummy tersebut.
- Fungsi: Memverifikasi validasi nama file (seperti `basename()` atau `realpath()` yang dikunci ke direktori `storage/logs`) di command `log:truncate`.
- Kegunaan: Mencegah admin atau skrip yang salah input tanpa sengaja mengosongkan file `.env` yang berisi kredensial produksi.
- Manfaat & Dampak: Pembersihan `File::delete($testLogFile)` di baris 43-45 tidak berada dalam blok `try/finally`. Jika assertion di baris 39 atau 41 gagal, file `test_dummy.log` akan tertinggal di folder `storage/logs/`.

#### Baris 48-104: Pembatalan reservasi kedaluwarsa lewat `reservasi:cancel-expired`
```php
    #[Test]
    public function it_cancels_expired_reservations_in_chunks(): void
    {
        // Buat $user dan $kamar ('201B', vip, 1500000) (baris 51-66)

        $expiredReservasi = Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'kode_reservasi' => 'RES-EXP-001',
            'tanggal_mulai' => now()->addDays(1),
            'tanggal_selesai' => now()->addDays(30),
            'durasi_sewa' => 1,
            'total_harga' => 1500000,
            'status' => 'pending',
        ]);
        // Force created_at to 30 hours ago via DB update
        DB::table('reservasi')->where('id', $expiredReservasi->id)->update(['created_at' => now()->subHours(30)]);

        $activeReservasi = Reservasi::create([
            // ... kode_reservasi 'RES-ACT-002', durasi_sewa 1, status 'pending' (baru dibuat) (baris 81-90)
        ]);

        $this->artisan('reservasi:cancel-expired')
            ->assertExitCode(0);

        $this->assertDatabaseHas('reservasi', [
            'id' => $expiredReservasi->id,
            'status' => 'batal',
        ]);

        $this->assertDatabaseHas('reservasi', [
            'id' => $activeReservasi->id,
            'status' => 'pending',
        ]);
    }
```
- Arti: Membuat dua reservasi `pending`: satu dimundurkan `created_at`-nya 30 jam ke belakang dan satu lagi baru dibuat. Setelah `reservasi:cancel-expired` berjalan, reservasi 30 jam harus berubah menjadi `batal`, sedangkan yang baru tetap `pending`.
- Fungsi: Menguji filter batas waktu kedaluwarsa (24 jam) di command pembatalan reservasi otomatis.
- Kegunaan: Membebaskan slot tanggal yang tertahan oleh reservasi tak kunjung dibayar selama lebih dari sehari.
- Manfaat & Dampak: Perhatikan nama key pada `Reservasi::create()` di baris 71/74 dan 84/87: `'kode_reservasi'` dan `'durasi_sewa'` berbeda dengan konvensi file test lain (`'order_id'`, `'tipe_sewa'`, `'durasi'`). Jika kedua key itu tidak ada di `$fillable`, Eloquent diam-diam mengabaikannya dan bergantung pada nilai default kolom di migrasi. Selain itu, dengan hanya 2 baris data, test belum benar-benar melampaui batas ukuran chunk (misalnya 100 baris).

#### Baris 106-130: Opsi `--days`, `abh:check-status`, dan guard tanggal 1 auto-billing
```php
    #[Test]
    public function it_purges_trash_with_custom_days_option(): void
    {
        $this->artisan('abh:purge-trash', ['--days' => 30])
            ->expectsOutputToContain('Memulai pembersihan data sampah yang berusia lebih dari 30 hari')
            ->assertExitCode(0);
    }

    #[Test]
    public function it_runs_check_status_command_successfully(): void
    {
        $this->artisan('abh:check-status')
            ->assertExitCode(0);
    }

    #[Test]
    public function it_fails_generate_monthly_billing_if_not_first_day_without_force(): void
    {
        $this->travelTo(now()->setDay(15));

        $this->artisan('tagihan:generate-bulanan')
            ->expectsOutputToContain('hanya dapat berjalan pada tanggal 1')
            ->assertExitCode(1);
    }
}
```
- Arti: Tiga pengujian ringkas untuk tiga perintah berbeda: memastikan `--days=30` terbaca oleh `abh:purge-trash`, memastikan `abh:check-status` keluar dengan kode `0`, dan memastikan `tagihan:generate-bulanan` menolak berjalan pada tanggal 15 (exit code `1`) tanpa flag `--force`.
- Fungsi: `$this->travelTo(now()->setDay(15))` adalah helper bawaan Laravel `TestCase` yang membungkus `Carbon::setTestNow` dan otomatis di-reset oleh Laravel setelah method test selesai.
- Kegunaan: Guard tanggal 1 melindungi sistem agar operator yang tidak sengaja mengetik `php artisan tagihan:generate-bulanan` di tengah bulan tidak menerbitkan tagihan massal sebelum waktunya.
- Manfaat & Dampak: Untuk `it_purges_trash_with_custom_days_option`, test hanya mengecek teks output `'30 hari'`, belum memverifikasi dengan data sampah berumur 35 hari bahwa opsi tersebut benar-benar mengubah query penghapusan.

**Catatan Baris Kritis**
- Baris 20-27: Uji keamanan path traversal (`../../.env`) menjaga agar `log:truncate` tidak bisa menghapus isi file konfigurasi sensitif di luar `storage/logs/`.
- Baris 43-45: Penghapusan `test_dummy.log` belum berada di `try/finally`, sehingga berisiko menyisakan file sampah jika test gagal.
- Baris 71, 74, 84, 87: Menggunakan nama atribut `'kode_reservasi'` dan `'durasi_sewa'` yang berbeda dari file test lain (`'order_id'`, `'durasi'`, `'tipe_sewa'`), kemungkinan terabaikan oleh `$fillable` dan bergantung pada default kolom DB.
- Baris 122-129: Guard tanggal 1 pada `tagihan:generate-bulanan` mencegah penerbitan tagihan massal di luar jadwal.
