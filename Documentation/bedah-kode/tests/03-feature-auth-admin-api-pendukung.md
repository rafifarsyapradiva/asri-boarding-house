[Kembali ke indeks master tests/](../kode-tests.md)

# Bedah kode tests/ klaster 03: Feature tests admin, API, auth, dan pendukung

Dokumen ini membedah tuntas 18 file feature test yang tersebar di enam subfolder `tests/Feature/` (`Admin`, `Api`, `Auth`, `Components`, `Mail`, dan `Providers`). Cakupannya dimulai dari pengelolaan fasilitas dan konfirmasi tagihan tunai di sisi admin, verifikasi signature webhook Midtrans, seluruh alur autentikasi tiga portal (admin, penyewa, reservasi) termasuk reset password dan Google OAuth, sampai rendering komponen Blade, template email, dan binding service container di `AppServiceProvider`.

---

## `tests/Feature/Admin/FasilitasTest.php` (180 baris)

**Konteks File**
File ini menguji alur CRUD master data fasilitas kamar di panel admin lewat suite PHPUnit Laravel. Setiap request disimulasikan memakai sesi akun admin ke route `admin.fasilitas.*`, lalu hasilnya dicek terhadap response HTML maupun JSON AJAX, model `Fasilitas`, dan relasi pivot ke `Kamar` agar fasilitas yang sedang dipakai kamar tidak bisa dihapus.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace dan impor kelas
```php
<?php

namespace Tests\Feature\Admin;


use PHPUnit\Framework\Attributes\Test;
use App\Models\Fasilitas;
use App\Models\Kamar;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;
```
- Arti: Mendeklarasikan file PHP berada di namespace `Tests\Feature\Admin` lalu mengimpor atribut `Test`, tiga model Eloquent, trait `RefreshDatabase`, dan base class `TestCase`.
- Fungsi: Memberi tahu autoloader Composer dan PHPUnit lokasi kelas test ini serta mendaftarkan dependensi agar bisa ditulis dengan nama pendek.
- Kegunaan: Menyiapkan perlengkapan dasar untuk menguji fitur manajemen fasilitas admin, termasuk memakai atribut `#[Test]` bergaya PHPUnit 10+ alih-alih awalan nama method `test_`.
- Manfaat & Dampak: Penempatan namespace sesuai struktur folder mencegah error autoload saat `php artisan test` dijalankan. Jika `RefreshDatabase` atau salah satu `use` dihapus, data antar test bakal saling mencemari atau PHP langsung melempar fatal class not found.

#### Baris 13-25: Deklarasi kelas, trait database, dan helper setUp
```php
class FasilitasTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;

    protected function setUp(): void
    {
        parent::setUp();
        $this->admin = User::factory()->create([
            'role' => 'admin',
        ]);
    }
```
- Arti: Membuka kelas `FasilitasTest` turunan `TestCase`, mengaktifkan reset database tiap test, menyimpan properti `$admin` bertipe `User`, dan menyiapkan akun admin sebelum setiap skenario jalan.
- Fungsi: Sebelum satu method test dieksekusi, PHPUnit memanggil `setUp()`. Baris `parent::setUp()` mem-boot aplikasi Laravel dan menjalankan migrasi/transaksi database testing, lalu `User::factory()->create()` memasukkan satu user ber-role `admin`.
- Kegunaan: Memastikan semua test fasilitas punya aktor admin siap pakai tanpa harus mengulang kode pembuatan user di setiap method.
- Manfaat & Dampak: Properti bertipe `private User` menjaga kode lebih ringkas dan jelas kontraknya. Kalau `parent::setUp()` terlewat, container Laravel dan `RefreshDatabase` tidak terinisialisasi sehingga pemanggilan factory langsung gagal.

#### Baris 27-42: Test halaman daftar fasilitas dan accessor ikon
```php
    #[Test]
    public function admin_can_view_facilities_index_page()
    {
        $facility = Fasilitas::create([
            'nama' => 'WiFi High Speed',
            'ikon' => 'wifi',
            'deskripsi' => 'Koneksi internet cepat 100 Mbps',
            'is_active' => true,
        ]);

        $response = $this->actingAs($this->admin)->get(route('admin.fasilitas.index'));

        $response->assertStatus(200);
        $response->assertSee('WiFi High Speed');
        $response->assertSee('📶'); // Emoji from Model Accessor
    }
```
- Arti: Menguji bahwa admin bisa membuka halaman index fasilitas dan melihat nama fasilitas beserta emoji hasil terjemahan accessor model.
- Fungsi: Menyimpan satu record `Fasilitas` ke database testing, melakukan HTTP GET sebagai `$this->admin` ke route `admin.fasilitas.index`, lalu memeriksa status HTTP `200` dan kemunculan string `WiFi High Speed` serta emoji dari ikon `wifi` di HTML response.
- Kegunaan: Memverifikasi tampilan utama CRUD fasilitas admin dan memastikan mapping ikon di model `Fasilitas` benar-benar tampil di Blade.
- Manfaat & Dampak: Cek emoji menangkap regresi jika suatu saat accessor ikon di model berubah atau rusak. Jika route `admin.fasilitas.index` gagal render atau middleware admin menolak sesi ini, test langsung merah.

#### Baris 44-67: Test tambah fasilitas lewat AJAX JSON
```php
    #[Test]
    public function admin_can_create_facility_via_ajax()
    {
        $payload = [
            'nama' => 'Air Conditioner',
            'ikon' => 'snowflake',
            'deskripsi' => 'Pendingin ruangan 1 PK hemat listrik',
            'is_active' => 1,
        ];

        $response = $this->actingAs($this->admin)
            ->postJson(route('admin.fasilitas.store'), $payload);

        $response->assertStatus(200);
        $response->assertJson([
            'success' => true,
            'message' => 'Fasilitas berhasil ditambahkan!',
        ]);

        $this->assertDatabaseHas('fasilitas', [
            'nama' => 'Air Conditioner',
            'ikon' => 'snowflake',
        ]);
    }
```
- Arti: Menguji pembuatan fasilitas baru lewat request AJAX `POST` berformat JSON.
- Fungsi: Mengirim `$payload` dengan header `Accept: application/json` dan `Content-Type: application/json` memakai `postJson()` ke `admin.fasilitas.store`. Setelah itu test mengecek status `200`, struktur JSON `success` dan `message`, serta keberadaan baris baru di tabel `fasilitas`.
- Kegunaan: Menjaga kontrak API internal yang dipakai modal form tambah fasilitas di halaman admin.
- Manfaat & Dampak: Karena frontend admin mengirim form via AJAX, `postJson()` meniru perilaku browser secara akurat. Perubahan status code ke `201` atau perubahan teks pesan sukses di controller akan langsung ketahuan lewat test ini.

#### Baris 69-89: Test validasi gagal untuk nama fasilitas duplikat
```php
    #[Test]
    public function store_facility_fails_validation_with_missing_or_duplicate_data()
    {
        Fasilitas::create([
            'nama' => 'Water Heater',
            'ikon' => 'bath',
            'deskripsi' => 'Pemanas air otomatis',
            'is_active' => true,
        ]);

        // Duplicate name
        $response = $this->actingAs($this->admin)
            ->postJson(route('admin.fasilitas.store'), [
                'nama' => 'Water Heater',
                'ikon' => 'shower',
                'deskripsi' => 'Deskripsi baru',
            ]);

        $response->assertStatus(422);
        $response->assertJsonValidationErrors(['nama']);
    }
```
- Arti: Menguji penolakan saat admin mencoba menambahkan fasilitas dengan nama yang sudah terdaftar di database.
- Fungsi: Membuat satu data awal `Water Heater`, lalu mengirim `postJson()` dengan nama yang sama persis. Test memverifikasi response HTTP `422` (Unprocessable Entity) dan adanya error validasi pada field `nama`.
- Kegunaan: Mencegah data master fasilitas kembar yang bisa membingungkan saat admin mencentang fasilitas untuk tiap kamar.
- Manfaat & Dampak: Kalau rule `unique` di controller atau FormRequest tidak sengaja terhapus, test ini gagal dan memperingatkan kita. Sebagai catatan jujur dari kodenya, nama method menyebut `missing_or_duplicate_data`, tetapi isi testnya hanya menjalankan kasus nama duplikat dan tidak mengirim kasus field wajib yang kosong.

#### Baris 91-121: Test ubah fasilitas lewat AJAX JSON
```php
    #[Test]
    public function admin_can_update_facility_via_ajax()
    {
        $facility = Fasilitas::create([
            'nama' => 'Lemari Lama',
            'ikon' => 'door-closed',
            'deskripsi' => 'Deskripsi lama',
            'is_active' => false,
        ]);

        $payload = [
            'nama' => 'Lemari Pakaian Kayu Jati',
            'ikon' => 'door-closed',
            'deskripsi' => 'Deskripsi diperbarui',
            'is_active' => 1,
        ];

        $response = $this->actingAs($this->admin)
            ->putJson(route('admin.fasilitas.update', $facility->id), $payload);

        $response->assertStatus(200);
        $response->assertJson([
            'success' => true,
            'message' => 'Fasilitas berhasil diperbarui!',
        ]);

        $this->assertDatabaseHas('fasilitas', [
            'id' => $facility->id,
            'nama' => 'Lemari Pakaian Kayu Jati',
        ]);
    }
```
- Arti: Menguji pembaruan data fasilitas yang sudah ada melalui HTTP `PUT` JSON.
- Fungsi: Membuat fasilitas `Lemari Lama`, mengirimkan `$payload` baru ke `admin.fasilitas.update` dengan ID fasilitas tersebut, lalu mengecek status `200`, pesan JSON sukses, dan perubahan kolom `nama` di tabel `fasilitas`.
- Kegunaan: Memastikan fitur edit fasilitas di panel admin tersimpan dengan benar ke database.
- Manfaat & Dampak: Assertion `assertDatabaseHas` menyertakan `id` supaya kita yakin baris lama yang diperbarui, bukan terbuat baris baru. Namun perubahan kolom `deskripsi` dan `is_active` dari `false` ke `1` belum ikut diverifikasi di assertion ini.

#### Baris 123-145: Test hapus fasilitas yang belum terpasang di kamar
```php
    #[Test]
    public function admin_can_delete_unattached_facility()
    {
        $facility = Fasilitas::create([
            'nama' => 'Meja Lipat',
            'ikon' => 'desktop',
            'deskripsi' => 'Meja belajar lipat',
            'is_active' => true,
        ]);

        $response = $this->actingAs($this->admin)
            ->deleteJson(route('admin.fasilitas.destroy', $facility->id));

        $response->assertStatus(200);
        $response->assertJson([
            'success' => true,
            'message' => 'Fasilitas berhasil dihapus!',
        ]);

        $this->assertDatabaseMissing('fasilitas', [
            'id' => $facility->id,
        ]);
    }
```
- Arti: Menguji penghapusan fasilitas yang tidak terhubung dengan kamar mana pun.
- Fungsi: Menyimpan `Meja Lipat` tanpa relasi kamar, memanggil `deleteJson()` ke `admin.fasilitas.destroy`, lalu memastikan status `200`, pesan sukses, dan hilangnya record dari tabel `fasilitas` lewat `assertDatabaseMissing`.
- Kegunaan: Memvalidasi bahwa admin tetap bisa membersihkan data fasilitas yang sudah tidak dipakai.
- Manfaat & Dampak: Memberi pasangan skenario positif terhadap test proteksi hapus di method berikutnya. Jika logika pengecekan relasi di controller keliru (misalnya selalu menganggap terpasang), test ini langsung gagal.

#### Baris 147-180: Test blokir hapus fasilitas yang sedang terpasang di kamar
```php
    #[Test]
    public function cannot_delete_facility_attached_to_a_room()
    {
        $facility = Fasilitas::create([
            'nama' => 'Kasur Busa',
            'ikon' => 'bed',
            'deskripsi' => 'Kasur empuk',
            'is_active' => true,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);
        $kamar->fasilitas()->attach($facility->id);

        $response = $this->actingAs($this->admin)
            ->deleteJson(route('admin.fasilitas.destroy', $facility->id));

        $response->assertStatus(422);
        $response->assertJson([
            'success' => false,
            'message' => 'Fasilitas tidak dapat dihapus karena sedang terpasang pada satu atau lebih kamar.',
        ]);

        $this->assertDatabaseHas('fasilitas', [
            'id' => $facility->id,
        ]);
    }
}
```
- Arti: Menguji aturan bisnis yang melarang penghapusan fasilitas jika masih menempel pada minimal satu kamar.
- Fungsi: Membuat fasilitas `Kasur Busa` dan kamar `101`, menautkan keduanya di tabel pivot lewat `$kamar->fasilitas()->attach($facility->id)`, lalu mengirim `deleteJson()`. Test memastikan server menolak dengan status `422`, `success: false`, pesan penjelasan yang spesifik, dan baris fasilitas masih ada di database.
- Kegunaan: Menjaga integritas data listing kamar agar informasi fasilitas yang tampil ke calon penyewa tidak tiba-tiba hilang.
- Manfaat & Dampak: Mengandalkan validasi aplikasi plus pesan `422` jauh lebih ramah ketimbang membiarkan database melempar error foreign key constraint `500`. Tanpa test ini, refactor controller bisa tanpa sengaja mengizinkan hapus paksa fasilitas yang masih dipakai kamar.

**Catatan Baris Kritis**
- Baris 70-89: Nama method menjanjikan uji data kosong dan duplikat, tetapi hanya menguji duplikat `nama`. Risiko validasi field kosong atau otorisasi user non-admin belum tercakup di file ini.
- Baris 165-178: Penjagaan relasi pivot `kamar`-`fasilitas` saat hapus adalah titik rawan integritas data; jika dihapus dari controller, fasilitas bisa terhapus diam-diam dan merusak daftar fasilitas kamar.

---

## `tests/Feature/Admin/TagihanControllerTest.php` (89 baris)

**Konteks File**
File ini menguji fitur konfirmasi pembayaran tagihan secara tunai (cash) dari panel admin. Karena satu tagihan bergantung pada rantai relasi user, kamar, dan penyewa, test menyusun keempat entitas tersebut secara lengkap sebelum mengirim HTTP POST ke route `admin.tagihan.konfirmasiCash`.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Admin;

use Tests\TestCase;
use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;
use PHPUnit\Framework\Attributes\Test;

class TagihanControllerTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Menaruh kelas `TagihanControllerTest` di namespace `Tests\Feature\Admin`, mengimpor model yang terlibat dalam tagihan sewa, trait `RefreshDatabase`, dan atribut `#[Test]`.
- Fungsi: Menyiapkan kelas test fitur dengan database bersih setiap kali method dijalankan.
- Kegunaan: Menjadi wadah pengujian controller tagihan admin, khususnya alur pelunasan tunai di kasir kost.
- Manfaat & Dampak: `RefreshDatabase` memastikan data `order_id`, `email`, dan `nik` tidak bentrok jika test dijalankan berulang kali. Menghapus `RefreshDatabase` berisiko menimbulkan error unique constraint pada run kedua.

#### Baris 17-43: Pembuatan akun admin, akun penyewa, dan data kamar
```php
    #[Test]
    public function admin_can_confirm_cash_payment_successfully()
    {
        $admin = User::create([
            'nama' => 'Admin Controller Test',
            'email' => 'adminctrl@example.com',
            'no_hp' => '081234567890',
            'password' => bcrypt('password'),
            'role' => 'admin',
        ]);

        $penyewaUser = User::create([
            'nama' => 'Penyewa Controller Test',
            'email' => 'penyewactrl@example.com',
            'no_hp' => '089876543210',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '201',
            'lantai' => 2,
            'tipe' => 'deluxe',
            'luas_m2' => 15.0,
            'harga_bulan' => 1200000,
            'status' => 'terisi',
        ]);
```
- Arti: Membuka test konfirmasi cash lalu membuat dua akun `User` (satu admin, satu penyewa) dan satu `Kamar` bernomor `201` yang berstatus `terisi`.
- Fungsi: Menyisipkan tiga baris data induk secara manual lewat `Model::create()` tanpa factory, lengkap dengan password hasil `bcrypt('password')`.
- Kegunaan: Memenuhi syarat foreign key dan otorisasi agar ada admin yang menekan tombol konfirmasi serta kamar terisi yang disewa oleh penyewa.
- Manfaat & Dampak: Pembuatan manual membuat semua nilai eksplisit dan gampang dibaca saat debugging. Sisi lemahnya, kalau nanti ada kolom baru di `users` atau `kamar` yang wajib diisi tanpa default, blok ini ikut harus diperbarui.

#### Baris 45-73: Pembuatan data penyewa aktif dan tagihan pending
```php
        $penyewa = Penyewa::create([
            'user_id' => $penyewaUser->id,
            'kamar_id' => $kamar->id,
            'harga_sewa' => 1200000,
            'nik' => '1234567890123499',
            'tanggal_masuk' => now()->toDateString(),
            'tanggal_keluar_seharusnya' => now()->addMonth()->toDateString(),
            'nama_wali' => 'Wali Controller',
            'no_wali' => '081288887777',
            'deposit' => 1200000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'INV-CTRL-100',
            'periode_bulan' => now()->month,
            'periode_tahun' => now()->year,
            'tanggal_tagihan' => now()->toDateString(),
            'tanggal_jatuh_tempo' => now()->addDays(5)->toDateString(),
            'nominal_pokok' => 1200000,
            'nominal_denda' => 0,
            'nominal_total' => 1200000,
            'bulan_keterlambatan' => 0,
            'status' => 'pending',
        ]);
```
- Arti: Menghubungkan `$penyewaUser` dan `$kamar` ke record `Penyewa` aktif, lalu membuat satu `Tagihan` senilai Rp 1.200.000 berstatus `pending`.
- Fungsi: Menyimpan kontrak sewa bulanan berdurasi 1 bulan dan tagihan periode bulan berjalan dengan tanggal jatuh tempo 5 hari ke depan memakai helper Carbon `now()`.
- Kegunaan: Meniru kondisi nyata ketika penyewa belum bayar dan masih punya tagihan aktif yang akan dilunasi tunai di kasir.
- Manfaat & Dampak: Menggunakan `now()` menjaga test tetap relevan kapan pun dijalankan tanpa bergantung pada tanggal hardcode. Pastikan `nominal_pokok + nominal_denda` sama dengan `nominal_total` agar tidak menimbulkan keanehan jika controller memvalidasi total tagihan.

#### Baris 75-89: Eksekusi request konfirmasi cash dan assertion hasil
```php
        $response = $this->actingAs($admin)
            ->post(route('admin.tagihan.konfirmasiCash', $tagihan), [
                'catatan' => 'Lunas via kasir kost',
            ]);

        $response->assertRedirect(route('admin.tagihan.show', $tagihan));
        $response->assertSessionHas('success');

        $this->assertDatabaseHas('tagihan', [
            'id' => $tagihan->id,
            'status' => 'lunas',
            'metode_pembayaran' => 'cash',
        ]);
    }
}
```
- Arti: Menjalankan POST sebagai admin untuk mengonfirmasi pembayaran tunai dengan catatan, lalu memverifikasi redirect, flash message, dan perubahan status tagihan di database.
- Fungsi: Mengirim form data `catatan` ke route `admin.tagihan.konfirmasiCash` dengan route model binding `$tagihan`. Test memastikan admin diarahkan kembali ke halaman detail tagihan `admin.tagihan.show`, session memiliki key `success`, dan tabel `tagihan` berubah menjadi `status = 'lunas'` serta `metode_pembayaran = 'cash'`.
- Kegunaan: Menguji jalur inti penerimaan pembayaran offline (non-Midtrans) di aplikasi Asri Boarding House.
- Manfaat & Dampak: Assertion langsung ke database membuktikan transaksi tidak cuma mengembalikan redirect kosong. Namun perlu disadari, test ini belum memeriksa apakah `catatan` ikut tersimpan, apakah `tanggal_bayar` terisi, atau apakah tagihan yang sudah lunas ditolak saat dikonfirmasi ulang.

**Catatan Baris Kritis**
- Baris 75-87: Menyentuh alur finansial yang mengubah status tagihan menjadi `lunas`. Jika proteksi role admin, validasi double-confirm, atau efek samping seperti pencatatan `tanggal_bayar` / notifikasi email bermasalah, satu test happy-path ini belum menangkap kasus negatif tersebut.

---

## `tests/Feature/Api/MidtransCallbackSecurityTest.php` (45 baris)

**Konteks File**
File ini menjadi pagar pengujian keamanan untuk dua endpoint webhook publik Midtrans: callback tagihan bulanan (`/api/midtrans/callback`) dan callback reservasi kamar (`/api/midtrans/callback-reservasi`). Keduanya dipanggil langsung oleh server payment gateway dari luar tanpa sesi login, jadi verifikasi `signature_key` SHA-512 wajib menolak request palsu.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Api;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class MidtransCallbackSecurityTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan kelas test `MidtransCallbackSecurityTest` di namespace `Tests\Feature\Api` dengan trait `RefreshDatabase`.
- Fungsi: Menyiapkan lingkungan feature test API yang bersih sebelum masing-masing test webhook dijalankan.
- Kegunaan: Mengelompokkan pengujian keamanan endpoint webhook API terpisah dari fitur web berbasis session.
- Manfaat & Dampak: Meski dua test di sini seharusnya ditolak sebelum menyentuh tabel, `RefreshDatabase` tetap aman dipakai jika controller melakukan query atau logging audit ke database.

#### Baris 12-27: Test penolakan signature palsu di callback tagihan
```php
    public function test_midtrans_callback_rejects_invalid_signature()
    {
        $payload = [
            'order_id' => 'TGH-999-202607-1721445700',
            'status_code' => '200',
            'gross_amount' => '500000',
            'transaction_status' => 'settlement',
            'transaction_id' => 'TRX-INVALID-SIG',
            'signature_key' => 'fake_invalid_sha512_hash',
        ];

        $response = $this->postJson('/api/midtrans/callback', $payload);

        $response->assertStatus(403);
        $response->assertJson(['message' => 'Unauthorized']);
    }
```
- Arti: Mengirim payload notifikasi Midtrans palsu berstatus `settlement` dengan `signature_key` ngawur ke endpoint callback tagihan, lalu memastikan server menolaknya.
- Fungsi: Memanggil `POST /api/midtrans/callback` dalam format JSON dengan enam field standar Midtrans. Controller diharapkan menghitung hash SHA-512 dari `order_id + status_code + gross_amount + server_key`, mendeteksi ketidakcocokan, lalu membalas HTTP `403` dan JSON `{"message": "Unauthorized"}`.
- Kegunaan: Melindungi aplikasi dari serangan spoofing webhook di mana orang iseng mengirim JSON `settlement` palsu untuk melunasi tagihan tanpa transfer uang.
- Manfaat & Dampak: Penolakan dilakukan dengan status `403` tanpa membocorkan signature yang benar atau detail internal server. Kalau pengecekan signature di controller tidak sengaja dimatikan saat debugging, test ini langsung gagal.

#### Baris 29-45: Test penolakan signature palsu di callback reservasi
```php
    public function test_midtrans_reservasi_callback_rejects_invalid_signature()
    {
        $payload = [
            'order_id' => 'RSV-999-1721445700',
            'status_code' => '200',
            'gross_amount' => '300000',
            'transaction_status' => 'settlement',
            'transaction_id' => 'TRX-RSV-INVALID-SIG',
            'signature_key' => 'fake_invalid_sha512_hash',
        ];

        $response = $this->postJson('/api/midtrans/callback-reservasi', $payload);

        $response->assertStatus(403);
        $response->assertJson(['message' => 'Unauthorized']);
    }
}
```
- Arti: Menguji skenario penolakan signature palsu yang sama, tetapi diarahkan ke endpoint callback reservasi kamar.
- Fungsi: Mengirim payload dengan `order_id` berawalan `RSV-` dan `signature_key` palsu ke `POST /api/midtrans/callback-reservasi`, lalu mengecek response HTTP `403` dengan payload `['message' => 'Unauthorized']`.
- Kegunaan: Memastikan endpoint pembayaran reservasi tidak kalah aman dibanding endpoint tagihan, sehingga penyerang tidak bisa mengonfirmasi booking kamar secara gratis.
- Manfaat & Dampak: Karena dua endpoint punya handler sendiri-sendiri, menguji keduanya mencegah situasi klasik di mana satu endpoint sudah diamankan sementara endpoint sebelahnya lupa dipasangi verifikasi signature.

**Catatan Baris Kritis**
- Baris 23-26 dan 40-43: Dua endpoint pembayaran publik ini sangat sensitif terhadap pemalsuan request. Test ini hanya memeriksa `signature_key` palsu saat record tagihan/reservasi tidak ada; untuk cakupan lebih ketat, idealnya ada juga test saat `signature_key` kosong, payload tidak lengkap, dan memastikan record `Tagihan`/`Reservasi` asli di DB tetap `pending` setelah request `403`.

---

## `tests/Feature/Auth/AdminPasswordResetTest.php` (102 baris)

**Konteks File**
File ini menguji keseluruhan alur lupa kata sandi khusus portal admin (`/admin/forgot-password` dan `/admin/reset-password`). Di `asri-boarding-house`, jalur reset password admin dipisahkan dari penyewa, termasuk class notifikasi khusus `AdminResetPasswordNotification` dan reset flag `require_password_change` setelah password baru berhasil disimpan.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use App\Notifications\AdminResetPasswordNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Tests\TestCase;

class AdminPasswordResetTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendefinisikan kelas test `AdminPasswordResetTest` di namespace `Tests\Feature\Auth` dan mengimpor model `User`, notifikasi `AdminResetPasswordNotification`, facade `Notification`, serta trait `RefreshDatabase`.
- Fungsi: Menyiapkan lingkungan test autentikasi agar notifikasi bisa dicegat (fake) tanpa mengirim email sungguhan ke SMTP, dan tabel `password_reset_tokens` selalu kosong di awal tiap test.
- Kegunaan: Menguji siklus reset password admin secara terisolasi.
- Manfaat & Dampak: Memakai `Notification` facade palsu membuat test jalan cepat, deterministik, dan memungkinkan kita membaca nilai `$notification->token` langsung dari objek notifikasi yang ditangkap.

#### Baris 15-21: Test halaman lupa kata sandi admin
```php
    public function test_admin_forgot_password_screen_can_be_rendered(): void
    {
        $response = $this->get('/admin/forgot-password');

        $response->assertStatus(200);
        $response->assertSee('Lupa Kata Sandi Admin');
    }
```
- Arti: Memastikan halaman form permintaan reset password admin bisa dibuka oleh tamu (guest).
- Fungsi: Mengirim GET ke `/admin/forgot-password`, memeriksa status `200`, dan mengecek teks judul `Lupa Kata Sandi Admin` muncul di halaman.
- Kegunaan: Memverifikasi route dan view khusus admin benar-benar terpasang, bukan malah merender halaman lupa password umum milik penyewa.
- Manfaat & Dampak: Pengecekan teks spesifik mencegah false positive seandainya route mengarah ke view yang salah.

#### Baris 23-35: Test permintaan link reset password oleh admin
```php
    public function test_admin_forgot_password_link_can_be_requested(): void
    {
        Notification::fake();

        $admin = User::factory()->create([
            'role' => 'admin',
        ]);

        $response = $this->post('/admin/forgot-password', ['email' => $admin->email]);

        $response->assertSessionHasNoErrors();
        Notification::assertSentTo($admin, AdminResetPasswordNotification::class);
    }
```
- Arti: Menguji bahwa email milik akun admin yang sah bisa memicu pengiriman notifikasi reset password admin.
- Fungsi: Mengaktifkan `Notification::fake()`, membuat user `admin`, mengirim POST email admin ke `/admin/forgot-password`, lalu memverifikasi tidak ada error validasi di session dan `AdminResetPasswordNotification` benar dikirim ke `$admin`.
- Kegunaan: Memastikan admin yang lupa password bisa menerima token pemulihan memakai template/URL khusus admin.
- Manfaat & Dampak: Kalau controller keliru mengirim notifikasi bawaan Laravel (`ResetPassword`) atau milik penyewa, assertion `AdminResetPasswordNotification::class` akan langsung gagal.

#### Baris 37-50: Test penolakan permintaan reset admin oleh akun penyewa
```php
    public function test_non_admin_cannot_request_admin_password_reset(): void
    {
        Notification::fake();

        // Create a regular user (role is penyewa)
        $user = User::factory()->create([
            'role' => 'penyewa',
        ]);

        $response = $this->post('/admin/forgot-password', ['email' => $user->email]);

        $response->assertSessionHasErrors(['email']);
        Notification::assertNotSentTo($user, AdminResetPasswordNotification::class);
    }
```
- Arti: Menguji bahwa akun ber-role `penyewa` tidak diizinkan meminta link reset password melalui portal admin.
- Fungsi: Membuat user dengan `role => 'penyewa'`, mengirim emailnya ke `/admin/forgot-password`, lalu memastikan session berisi error pada field `email` dan tidak ada notifikasi `AdminResetPasswordNotification` yang dikirim ke user tersebut.
- Kegunaan: Menjaga isolasi antar portal sehingga penyewa tidak mendapatkan tautan reset dengan branding/redirect admin.
- Manfaat & Dampak: Mencegah kebocoran alur reset lintas peran. Catatan kecil, karena error dikembalikan pada `email`, behavior ini memang didesain menolak secara eksplisit (perhatikan trade-off dengan user enumeration di sisi keamanan).

#### Baris 52-70: Test halaman input password baru admin memakai token valid
```php
    public function test_admin_reset_password_screen_can_be_rendered(): void
    {
        Notification::fake();

        $admin = User::factory()->create([
            'role' => 'admin',
        ]);

        $this->post('/admin/forgot-password', ['email' => $admin->email]);

        Notification::assertSentTo($admin, AdminResetPasswordNotification::class, function ($notification) use ($admin) {
            $response = $this->get('/admin/reset-password/'.$notification->token.'?email='.$admin->email);

            $response->assertStatus(200);
            $response->assertSee('Atur Ulang Kata Sandi Admin');

            return true;
        });
    }
```
- Arti: Menguji pembukaan form atur ulang password admin memakai token yang baru saja dikirim lewat notifikasi.
- Fungsi: Memicu request forgot password, lalu menggunakan callback pada `Notification::assertSentTo()` untuk mengambil `$notification->token` dan menembak GET `/admin/reset-password/{token}?email=...`. Callback mengecek status `200`, teks `Atur Ulang Kata Sandi Admin`, dan mengembalikan `true` agar assertion dianggap cocok.
- Kegunaan: Memastikan link yang diklik admin dari email mengarah ke form reset yang tepat dengan query string email.
- Manfaat & Dampak: Nilai `return true` di akhir closure wajib ada karena `assertSentTo` memakai return boolean sebagai penentu apakah notifikasi memenuhi syarat. Jika properti `$notification->token` diubah menjadi private atau diganti namanya, test ini langsung mendeteksi.

#### Baris 72-102: Test eksekusi reset password admin dan reset flag wajib ganti
```php
    public function test_admin_password_can_be_reset_with_valid_token(): void
    {
        Notification::fake();

        $admin = User::factory()->create([
            'role' => 'admin',
            'require_password_change' => true,
        ]);

        $this->post('/admin/forgot-password', ['email' => $admin->email]);

        Notification::assertSentTo($admin, AdminResetPasswordNotification::class, function ($notification) use ($admin) {
            $response = $this->post('/admin/reset-password', [
                'token' => $notification->token,
                'email' => $admin->email,
                'password' => 'new-password123',
                'password_confirmation' => 'new-password123',
            ]);

            $response
                ->assertSessionHasNoErrors()
                ->assertRedirect(route('admin.login'));

            // Verify the require_password_change flag is reset to false
            $admin->refresh();
            $this->assertFalse($admin->require_password_change);

            return true;
        });
    }
}
```
- Arti: Menguji proses simpan password baru admin dengan token valid sekaligus memastikan flag `require_password_change` turun menjadi `false`.
- Fungsi: Membuat admin dengan `require_password_change => true`, meminta link reset, lalu mengirim POST ke `/admin/reset-password` berisi token, email, password baru, dan konfirmasinya. Test mengecek tidak ada error, redirect ke `admin.login`, memanggil `$admin->refresh()` untuk mengambil data terbaru dari DB, dan memastikan `require_password_change` bernilai `false`.
- Kegunaan: Admin yang baru dibuat (atau kena paksa ganti password) lalu lupa password awalnya tidak akan dipaksa ganti password dua kali setelah menyelesaikan reset lewat email.
- Manfaat & Dampak: Mengandalkan `$admin->refresh()` penting karena instance `$admin` di memori sebelum POST masih menyimpan nilai lama `true`. Sayangnya test ini tidak memanggil `Hash::check('new-password123', $admin->password)` untuk benar-benar memastikan hash password di database ikut berubah.

**Catatan Baris Kritis**
- Baris 37-50: Pembatasan role pada endpoint `/admin/forgot-password` penting agar akun penyewa tidak bisa memakai jalur pemulihan admin; jika cek role di controller dihapus, isolasi portal jebol.
- Baris 95-97: Flag `require_password_change` menjadi `false` setelah reset; pastikan test juga tetap sinkron dengan aturan keamanan password bila suatu saat complexity rule dinaikkan, dan idealnya lengkapi dengan pengecekan `Hash::check`.

---

## `tests/Feature/Auth/AuthenticationTest.php` (509 baris)

**Konteks File**
Ini adalah file feature test autentikasi paling besar di proyek `asri-boarding-house`, berisi 26 method test yang mengawal tiga portal login sekaligus: reservasi (`/reservasi/login`), admin (`/admin/login`), dan penyewa (`/penyewa/login`). Selain login-logout dasar, file ini menguji normalisasi nomor HP penyewa, auto-logout lintas portal, paksa ganti password admin saat login pertama, validasi profil admin (khusus Gmail dan panjang password), pelestarian `url.intended` beserta query sewa, sampai hardening input email berbentuk array dan huruf kapital/spasi.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use App\Models\Penyewa;
use App\Models\Kamar;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AuthenticationTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan kelas `AuthenticationTest` di namespace `Tests\Feature\Auth`, mengimpor `User`, `Penyewa`, `Kamar`, dan mengaktifkan `RefreshDatabase`.
- Fungsi: Menyiapkan basis pengujian autentikasi di mana setiap test mendapat kondisi database kosong serta sesi tamu (guest) bersih.
- Kegunaan: Memungkinkan pengujian berbagai kombinasi akun, termasuk penyewa aktif yang membutuhkan relasi `Kamar` dan `Penyewa`.
- Manfaat & Dampak: Isolasi database membuat nomor kamar dan email contoh bisa dibuat ulang tanpa saling mengganggu. Jika `RefreshDatabase` dilepas, test yang memakai NIK `1234567890123456` di baris 100 dan 323 akan langsung bertabrakan.

#### Baris 15-31: Test render halaman login ketiga portal
```php
    public function test_reservasi_login_screen_can_be_rendered(): void
    {
        $response = $this->get('/reservasi/login');
        $response->assertStatus(200);
    }

    public function test_admin_login_screen_can_be_rendered(): void
    {
        $response = $this->get('/admin/login');
        $response->assertStatus(200);
    }

    public function test_penyewa_login_screen_can_be_rendered(): void
    {
        $response = $this->get('/penyewa/login');
        $response->assertStatus(200);
    }
```
- Arti: Tiga method terpisah (`test_reservasi_login_screen_can_be_rendered`, `test_admin_login_screen_can_be_rendered`, dan `test_penyewa_login_screen_can_be_rendered`) yang memastikan halaman login masing-masing portal merespons HTTP `200`.
- Fungsi: Mengirim GET ke `/reservasi/login`, `/admin/login`, dan `/penyewa/login` tanpa sesi login, lalu memeriksa status response `200`.
- Kegunaan: Smoke test cepat bahwa seluruh pintu masuk utama aplikasi bisa dibuka tanpa error Blade atau middleware `guest` yang salah arah.
- Manfaat & Dampak: Kalau salah satu route terhapus atau komponen Blade di form login melempar exception, test ini langsung menangkapnya di awal.

#### Baris 33-47: Test login user di portal reservasi
```php
    public function test_reservasi_users_can_authenticate(): void
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567890',
        ]);

        $response = $this->post('/reservasi/login', [
            'email' => $user->email,
            'password' => 'password',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect(route('landing.index'));
    }
```
- Arti: Menguji bahwa user ber-role `penyewa` (yang belum tentu menghuni kamar) bisa login di portal reservasi memakai email dan password default factory.
- Fungsi: Membuat user via factory, mengirim POST ke `/reservasi/login`, lalu memverifikasi sesi terautentikasi lewat `assertAuthenticated()` dan redirect default mengarah ke `landing.index`.
- Kegunaan: Mengawal alur login calon penyewa yang ingin melihat kamar dan melakukan reservasi.
- Manfaat & Dampak: Membuktikan user tanpa record `Penyewa` aktif tetap boleh masuk melalui portal reservasi, beda dengan portal penyewa yang lebih ketat.

#### Baris 49-63: Test login admin di portal admin
```php
    public function test_admin_can_authenticate_at_admin_portal(): void
    {
        $admin = User::factory()->create([
            'role' => 'admin',
            'no_hp' => '081234567891',
        ]);

        $response = $this->post('/admin/login', [
            'email' => $admin->email,
            'password' => 'password',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect(route('admin.dashboard'));
    }
```
- Arti: Menguji login akun admin di portal `/admin/login` dan arah redirect ke dashboard admin.
- Fungsi: Membuat user `role => 'admin'`, melakukan POST kredensial ke `/admin/login`, lalu memastikan sesi aktif dan response redirect ke `admin.dashboard`.
- Kegunaan: Memastikan jalur masuk pengelola kost berfungsi normal.
- Manfaat & Dampak: Menjaga agar perubahan `AuthenticatedSessionController` atau middleware auth tidak memutus akses admin ke dashboardnya.

#### Baris 65-79: Test penolakan non-admin di portal admin
```php
    public function test_non_admin_cannot_authenticate_at_admin_portal(): void
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567890',
        ]);

        $response = $this->post('/admin/login', [
            'email' => $user->email,
            'password' => 'password',
        ]);

        $this->assertGuest();
        $response->assertSessionHasErrors('email');
    }
```
- Arti: Menguji bahwa user ber-role `penyewa` tetap ditolak di portal admin walaupun email dan password-nya benar.
- Fungsi: Mengirim POST kredensial milik akun `penyewa` ke `/admin/login`, lalu mengecek user tetap menjadi guest (`assertGuest()`) dan session memiliki error validasi pada `email`.
- Kegunaan: Mencegah penyewa atau calon penyewa masuk ke sesi login lewat pintu admin.
- Manfaat & Dampak: Apabila pengecekan role pada handler login admin terhapus, user biasa bisa login dan langsung memicu eskalasi akses kalau middleware route admin ikut longgar.

#### Baris 81-114: Test login penyewa aktif memakai email
```php
    public function test_active_tenant_can_authenticate_at_penyewa_portal(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'terisi',
        ]);

        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567892',
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Rian',
            'no_wali' => '081111111111',
            'status' => 'aktif',
        ]);

        $response = $this->post('/penyewa/login', [
            'login' => $user->email,
            'password' => 'password',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect(route('penyewa.dashboard'));
    }
```
- Arti: Menguji login penghuni kost berstatus `aktif` di `/penyewa/login` menggunakan alamat email pada field `login`.
- Fungsi: Membuat `Kamar`, `User`, dan record `Penyewa` dengan `status => 'aktif'`. Selanjutnya test mengirim POST ke `/penyewa/login` (perhatikan nama field-nya `login`, bukan `email`), lalu mengecek autentikasi berhasil dan redirect ke `penyewa.dashboard`.
- Kegunaan: Memverifikasi login portal penghuni menggunakan identifier email.
- Manfaat & Dampak: Field `login` dipakai karena portal penyewa menerima dua jenis input (email atau nomor HP). Kalau nama input di FormRequest berubah kembali menjadi `email`, test ini langsung memberi sinyal.

#### Baris 116-149: Test login penyewa aktif memakai nomor HP persis sama
```php
    public function test_active_tenant_can_authenticate_with_exact_phone_number_at_penyewa_portal(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '102b',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'terisi',
        ]);

        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567895',
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123457',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Rian',
            'no_wali' => '081111111111',
            'status' => 'aktif',
        ]);

        $response = $this->post('/penyewa/login', [
            'login' => '081234567895',
            'password' => 'password',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect(route('penyewa.dashboard'));
    }
```
- Arti: Menguji login penyewa aktif dengan mengetikkan nomor HP yang formatnya persis sama seperti yang tersimpan di database (`081234567895`).
- Fungsi: Menyiapkan penyewa aktif lalu mengirim `login => '081234567895'` ke `/penyewa/login` dan memeriksa autentikasi serta redirect ke `penyewa.dashboard`.
- Kegunaan: Memudahkan penghuni kost yang lebih hafal nomor HP dibanding email saat login.
- Manfaat & Dampak: Menjadi baseline pengujian login via nomor HP sebelum masuk ke kasus variasi format awalan `62` dan tanda baca.

#### Baris 151-186: Test login penyewa aktif dengan perbedaan awalan +62 dan 08
```php
    public function test_active_tenant_can_authenticate_with_different_formatted_phone_number_at_penyewa_portal(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '102c',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'terisi',
        ]);

        // Stored as +628...
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '+6281234567896',
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123458',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Rian',
            'no_wali' => '081111111111',
            'status' => 'aktif',
        ]);

        // Try logging in with 08...
        $response = $this->post('/penyewa/login', [
            'login' => '081234567896',
            'password' => 'password',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect(route('penyewa.dashboard'));
    }
```
- Arti: Menguji kecocokan nomor HP ketika di database tersimpan berawalan `+628...`, sementara penyewa mengetik `08...` di form login.
- Fungsi: Menyimpan `no_hp => '+6281234567896'`, mengirim `login => '081234567896'`, lalu memastikan backend menormalisasi/mencocokkan kedua format sehingga user tetap terautentikasi ke `penyewa.dashboard`.
- Kegunaan: Menghindari keluhan penghuni gagal login hanya karena admin menyimpan nomor dalam format internasional sedangkan user mengetik format lokal.
- Manfaat & Dampak: Menjaga logika normalisasi nomor Indonesia di `LoginRequest` atau helper tetap bekerja konsisten setiap kali ada perubahan query user.

#### Baris 188-223: Test login penyewa aktif dengan format nomor HP berantakan
```php
    public function test_active_tenant_can_authenticate_with_messy_formatted_phone_number_at_penyewa_portal(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '102d',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'terisi',
        ]);

        // Stored as 6281234567897
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '6281234567897',
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123459',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Messy',
            'no_wali' => '081111111112',
            'status' => 'aktif',
        ]);

        // Try logging in with spaces, hyphens, and brackets: "+62 (812) 3456-7897"
        $response = $this->post('/penyewa/login', [
            'login' => '+62 (812) 3456-7897',
            'password' => 'password',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect(route('penyewa.dashboard'));
    }
```
- Arti: Menguji skenario penyewa menempelkan nomor HP dari kontak HP atau WhatsApp yang penuh spasi, tanda kurung, tanda plus, dan strip.
- Fungsi: Menyimpan `no_hp => '6281234567897'`, mengirim `login => '+62 (812) 3456-7897'`, lalu memastikan backend membersihkan karakter non-digit sebelum mencocokkan akun sehingga login berhasil ke `penyewa.dashboard`.
- Kegunaan: Mengurangi kegagalan login akibat copy-paste nomor telepon dari aplikasi chat.
- Manfaat & Dampak: Kalau regex pembersih non-digit (seperti `preg_replace('/\D+/', '', ...)`) dihilangkan, test ini langsung gagal dan mengingatkan kita sebelum fitur naik ke produksi.

#### Baris 225-240: Test penolakan user non-aktif di portal penyewa
```php
    public function test_non_active_tenant_cannot_authenticate_at_penyewa_portal(): void
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567892',
        ]);

        // No penyewa record, or status !== 'aktif'
        $response = $this->post('/penyewa/login', [
            'login' => $user->email,
            'password' => 'password',
        ]);

        $this->assertGuest();
        $response->assertSessionHasErrors('login');
    }
```
- Arti: Menguji bahwa user ber-role `penyewa` yang belum punya record `Penyewa` aktif (misalnya baru daftar akun reservasi) ditolak login di portal penyewa.
- Fungsi: Membuat `User` tanpa baris `Penyewa`, mengirim POST ke `/penyewa/login`, lalu memastikan tetap `assertGuest()` dan session menyimpan error pada field `login`.
- Kegunaan: Memisahkan calon penyewa (portal reservasi) dari penghuni aktif (portal penyewa) meskipun keduanya sama-sama memakai `role = 'penyewa'`.
- Manfaat & Dampak: Mencegah akun yang belum check-in membuka dashboard penghuni yang mengharapkan relasi kamar dan tagihan aktif.

#### Baris 242-250: Test logout user umum/reservasi
```php
    public function test_users_can_logout(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->post('/logout');

        $this->assertGuest();
        $response->assertRedirect(route('reservasi.login'));
    }
```
- Arti: Menguji proses logout akun standar (bukan admin dan bukan penyewa aktif).
- Fungsi: Mengirim `POST /logout` sebagai `$user`, lalu mengecek sesi sudah terhapus (`assertGuest()`) dan user diarahkan ke `reservasi.login`.
- Kegunaan: Memastikan tombol keluar benar-benar memutus sesi dan mengembalikan pengguna ke halaman login yang sesuai konteksnya.
- Manfaat & Dampak: Mengonfirmasi redirect default pasca-logout jatuh ke `reservasi.login`, bukan ke `/login` mentah atau `/`.

#### Baris 252-276: Test auto-logout saat masuk ke portal login lain
```php
    public function test_admin_gets_logged_out_when_accessing_reservation_login_portal(): void
    {
        $admin = User::factory()->create([
            'role' => 'admin',
            'no_hp' => '081234567891',
        ]);

        $response = $this->actingAs($admin)->get('/reservasi/login');
        
        $this->assertGuest();
        $response->assertRedirect(route('reservasi.login'));
    }

    public function test_reservation_user_gets_logged_out_when_accessing_admin_login_portal(): void
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567890',
        ]);

        $response = $this->actingAs($user)->get('/admin/login');
        
        $this->assertGuest();
        $response->assertRedirect(route('admin.login'));
    }
```
- Arti: Dua method (`test_admin_gets_logged_out_when_accessing_reservation_login_portal` dan `test_reservation_user_gets_logged_out_when_accessing_admin_login_portal`) yang menguji perilaku ketika user sudah login di satu portal lalu membuka URL login portal lain.
- Fungsi: Saat admin aktif mengakses GET `/reservasi/login`, aplikasi melogout sesi admin dan me-redirect kembali ke `reservasi.login` dalam keadaan guest. Sebaliknya, saat user `penyewa` mengakses GET `/admin/login`, sesi user juga di-logout dan diarahkan ulang ke `admin.login`.
- Kegunaan: Memudahkan perpindahan akun di komputer yang sama tanpa terjebak redirect loop atau terlempar balik ke dashboard portal lama.
- Manfaat & Dampak: Menjaga perilaku middleware `RedirectIfAuthenticated` kustom. Kalau tidak sengaja dikembalikan ke perilaku bawaan Laravel, user yang membuka halaman login portal lain malah terus dilempar ke dashboard portal asalnya.

#### Baris 278-289: Test redirect penyewa non-aktif dari dashboard penyewa
```php
    public function test_inactive_tenant_cannot_access_tenant_dashboard(): void
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567890',
        ]);

        $response = $this->actingAs($user)->get('/penyewa/dashboard');
        
        $response->assertRedirect(route('penyewa.reservasi.dashboard'));
        $response->assertSessionHas('error');
    }
```
- Arti: Menguji bahwa user `penyewa` yang sudah login (lewat portal reservasi) tapi belum menjadi penghuni aktif tidak bisa membuka `/penyewa/dashboard`.
- Fungsi: Memanggil GET `/penyewa/dashboard` sebagai user tanpa record `Penyewa`, lalu memverifikasi redirect ke `penyewa.reservasi.dashboard` dengan flash message `error`.
- Kegunaan: Melindungi seluruh area dashboard penghuni dari akses langsung lewat URL oleh calon penyewa.
- Manfaat & Dampak: Pengguna tetap mendapatkan pengalaman ramah karena diarahkan ke dashboard reservasi miliknya beserta pesan error, bukan dihantam error `500` akibat relasi `penyewa` bernilai `null`.

#### Baris 291-334: Test redirect logout khusus admin dan penyewa aktif
```php
    public function test_admin_logout_redirects_to_admin_login(): void
    {
        $admin = User::factory()->create([
            'role' => 'admin',
            'no_hp' => '081234567891',
        ]);

        $response = $this->actingAs($admin)->post('/logout');

        $this->assertGuest();
        $response->assertRedirect(route('admin.login'));
    }

    public function test_active_tenant_logout_redirects_to_penyewa_login(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '103',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'terisi',
        ]);

        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567892',
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Rian',
            'no_wali' => '081111111111',
            'status' => 'aktif',
        ]);

        $response = $this->actingAs($user)->post('/logout');

        $this->assertGuest();
        $response->assertRedirect(route('penyewa.login'));
    }
```
- Arti: Dua method (`test_admin_logout_redirects_to_admin_login` dan `test_active_tenant_logout_redirects_to_penyewa_login`) yang memverifikasi tujuan redirect setelah `POST /logout` bergantung pada tipe akun.
- Fungsi: Admin yang logout harus menjadi guest dan diarahkan ke `admin.login`, sedangkan penyewa aktif yang logout diarahkan ke `penyewa.login`.
- Kegunaan: Controller logout harus membaca role/status user sebelum `Auth::logout()` dipanggil agar setiap peran pulang ke halaman login masing-masing.
- Manfaat & Dampak: Jika developer tidak sengaja memanggil `Auth::logout()` dulu baru mengecek `$request->user()`, nilainya jadi `null` dan semua orang bakal terlempar ke `reservasi.login`. Dua test ini langsung menangkap bug urutan eksekusi tersebut.

#### Baris 336-358: Test paksa ganti password admin saat login pertama
```php
    public function test_admin_must_change_password_on_first_login(): void
    {
        $admin = User::factory()->create([
            'role' => 'admin',
            'require_password_change' => true,
        ]);

        $response = $this->actingAs($admin)->get(route('admin.dashboard'));

        $response->assertRedirect(route('admin.force-change-password'));
    }

    public function test_admin_cannot_access_other_admin_pages_if_password_change_required(): void
    {
        $admin = User::factory()->create([
            'role' => 'admin',
            'require_password_change' => true,
        ]);

        $response = $this->actingAs($admin)->get(route('admin.kamar.index'));

        $response->assertRedirect(route('admin.force-change-password'));
    }
```
- Arti: Dua method (`test_admin_must_change_password_on_first_login` dan `test_admin_cannot_access_other_admin_pages_if_password_change_required`) yang menguji middleware paksa ganti password admin.
- Fungsi: Membuat admin dengan `require_password_change => true`, lalu mencoba membuka `admin.dashboard` dan `admin.kamar.index`. Keduanya harus dicegat dan diarahkan ke `admin.force-change-password`.
- Kegunaan: Memaksa admin yang memakai password bawaan seeder atau password sementara mengganti kata sandinya sebelum bisa mengelola kost.
- Manfaat & Dampak: Mengetes dua route berbeda membuktikan middleware dipasang di grup route admin secara menyeluruh, bukan cuma ditempel di `admin.dashboard`.

#### Baris 360-375: Test simpan password baru admin pada layar force-change-password
```php
    public function test_admin_can_successfully_change_password_on_first_login(): void
    {
        $admin = User::factory()->create([
            'role' => 'admin',
            'require_password_change' => true,
        ]);

        $response = $this->actingAs($admin)->post(route('admin.force-change-password.update'), [
            'password' => 'NewPassword123',
            'password_confirmation' => 'NewPassword123',
        ]);

        $response->assertRedirect(route('admin.dashboard'));
        $this->assertFalse($admin->fresh()->require_password_change);
        $this->assertTrue(\Illuminate\Support\Facades\Hash::check('NewPassword123', $admin->fresh()->password));
    }
```
- Arti: Menguji keberhasilan submit form ganti password wajib milik admin.
- Fungsi: Mengirim POST `password` dan `password_confirmation` ke `admin.force-change-password.update`. Test memeriksa redirect ke `admin.dashboard`, flag `require_password_change` di database menjadi `false`, dan hash password baru cocok lewat `Hash::check()`.
- Kegunaan: Menyelesaikan proses onboarding keamanan akun admin agar admin bisa kembali memakai panel secara penuh.
- Manfaat & Dampak: Pemanggilan `$admin->fresh()` membaca ulang record dari database, dan pengecekan `Hash::check()` memastikan password tidak tersimpan sebagai plaintext. Catatan gaya kode kecil: `Hash` ditulis memakai FQCN lengkap alih-alih di-import di atas file.

#### Baris 377-400: Test validasi update email profil admin harus Gmail
```php
    public function test_admin_profile_email_update_validation(): void
    {
        $admin = User::factory()->create([
            'role' => 'admin',
            'require_password_change' => false,
        ]);

        // Non-Gmail email should fail
        $response = $this->actingAs($admin)->patch(route('admin.profile.update'), [
            'nama' => $admin->nama,
            'no_hp' => $admin->no_hp,
            'email' => 'admin@yahoo.com',
        ]);
        $response->assertSessionHasErrors('email');

        // Valid Gmail should succeed
        $response = $this->actingAs($admin)->patch(route('admin.profile.update'), [
            'nama' => $admin->nama,
            'no_hp' => $admin->no_hp,
            'email' => 'admin.new@gmail.com',
        ]);
        $response->assertRedirect(route('admin.profile.edit'));
        $this->assertEquals('admin.new@gmail.com', $admin->fresh()->email);
    }
```
- Arti: Menguji aturan bisnis bahwa perubahan email profil admin hanya menerima domain `@gmail.com`.
- Fungsi: Menjalankan dua PATCH ke `admin.profile.update`. Request pertama mengirim `admin@yahoo.com` dan harus menghasilkan error validasi pada `email`. Request kedua mengirim `admin.new@gmail.com`, lalu harus redirect ke `admin.profile.edit` dan memperbarui kolom `email` di database.
- Kegunaan: Menjaga kebijakan operasional email admin agar konsisten memakai alamat Gmail (misalnya untuk pengiriman notifikasi/reset password yang teruji).
- Manfaat & Dampak: Menguji pasangan gagal dan sukses dalam satu method memperjelas batas aturan validasi domain.

#### Baris 402-429: Test validasi update password profil admin
```php
    public function test_admin_profile_password_update_validation(): void
    {
        $admin = User::factory()->create([
            'role' => 'admin',
            'require_password_change' => false,
        ]);

        // Weak password (no numbers/letters check) - if min 8 is enforced, less than 8 should fail
        $response = $this->actingAs($admin)->patch(route('admin.profile.update'), [
            'nama' => $admin->nama,
            'no_hp' => $admin->no_hp,
            'email' => 'admin@gmail.com',
            'password' => 'short',
            'password_confirmation' => 'short',
        ]);
        $response->assertSessionHasErrors('password');

        // Strong password should succeed
        $response = $this->actingAs($admin)->patch(route('admin.profile.update'), [
            'nama' => $admin->nama,
            'no_hp' => $admin->no_hp,
            'email' => 'admin@gmail.com',
            'password' => 'NewStrongPassword123',
            'password_confirmation' => 'NewStrongPassword123',
        ]);
        $response->assertRedirect(route('admin.profile.edit'));
        $this->assertTrue(\Illuminate\Support\Facades\Hash::check('NewStrongPassword123', $admin->fresh()->password));
    }
```
- Arti: Menguji validasi panjang minimal password saat admin memperbarui profilnya.
- Fungsi: PATCH pertama mengirim password `'short'` (5 karakter) dan harus memicu error session pada `password`. PATCH kedua mengirim `'NewStrongPassword123'`, lalu harus redirect ke `admin.profile.edit` dan memperbarui hash password di database.
- Kegunaan: Mencegah admin mengganti kata sandi ke password terlalu pendek yang mudah ditebak.
- Manfaat & Dampak: Email di kedua payload diisi `admin@gmail.com` supaya lolos validasi domain Gmail dan kegagalan pada request pertama murni berasal dari rule `password`.

#### Baris 431-448: Test intended redirect ke halaman pembayaran setelah login
```php
    public function test_intended_redirect_to_reservasi_pembayaran_works_after_login(): void
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567890',
        ]);

        $targetUrl = route('penyewa.pembayaran');
        
        $response = $this->withSession(['url.intended' => $targetUrl])
            ->post('/reservasi/login', [
                'email' => $user->email,
                'password' => 'password',
            ]);

        $this->assertAuthenticated();
        $response->assertRedirect($targetUrl);
    }
```
- Arti: Menguji bahwa ketika session menyimpan `url.intended` menuju halaman pembayaran, user yang baru login di `/reservasi/login` diarahkan langsung ke sana alih-alih ke `landing.index`.
- Fungsi: Menyuntikkan `['url.intended' => route('penyewa.pembayaran')]` ke session lewat `withSession()`, lalu mengirim POST login dan memastikan redirect mengarah tepat ke `$targetUrl`.
- Kegunaan: Menjaga alur checkout reservasi tidak terputus ketika sesi calon penyewa habis di tengah jalan.
- Manfaat & Dampak: Mengonfirmasi controller login memakai `redirect()->intended(...)` dan tidak menimpa `url.intended` dengan redirect statis.

#### Baris 450-480: Test pelestarian query parameter tipe_sewa dan durasi saat login
```php
    public function test_login_preserves_sewa_query_params_and_redirects_to_intended_room_page(): void
    {
        // Set up a mock kamar for the route to resolve if necessary, or just mock route param
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567890',
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '109T',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'tersedia',
        ]);

        $roomPageUrl = route('landing.show', $kamar->id);

        $response = $this->withHeaders(['Referer' => $roomPageUrl])
            ->get('/reservasi/login?tipe_sewa=mingguan&durasi=3');
        $response->assertStatus(200);

        $response = $this->post('/reservasi/login', [
            'email' => $user->email,
            'password' => 'password',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect($roomPageUrl . '?tipe_sewa=mingguan&durasi=3');
    }
```
- Arti: Menguji bahwa pilihan `tipe_sewa` dan `durasi` dari halaman detail kamar tidak hilang ketika calon penyewa diminta login dulu.
- Fungsi: Membuat kamar `109T`, mengambil URL detailnya (`landing.show`), lalu mengirim GET `/reservasi/login?tipe_sewa=mingguan&durasi=3` dengan header `Referer` menunjuk ke halaman kamar tersebut. Setelah user mengirim POST login, test mengecek redirect kembali ke `$roomPageUrl . '?tipe_sewa=mingguan&durasi=3'`.
- Kegunaan: Memberi kenyamanan saat calon penyewa memilih durasi sewa 3 minggu lalu klik tombol pesan sebelum login; begitu selesai login, form sudah terisi pilihan sebelumnya.
- Manfaat & Dampak: Fitur redirect berbasis `Referer` dan query param sangat rawan patah (atau jadi celah open redirect). Test ini menjaga perilakunya untuk URL internal `landing.show`.

#### Baris 482-491: Test input email berbentuk array ditolak 422 bukan 500
```php
    public function test_login_with_array_email_returns_validation_error_instead_of_500(): void
    {
        $response = $this->postJson('/reservasi/login', [
            'email' => ['invalid-array-payload'],
            'password' => 'password',
        ]);

        $response->assertStatus(422);
        $response->assertJsonValidationErrors(['email']);
    }
```
- Arti: Menguji bahwa payload JSON iseng yang mengirim `email` sebagai array menghasilkan error validasi `422`, bukan crash PHP `TypeError` (`500`).
- Fungsi: Mengirim `postJson` ke `/reservasi/login` dengan `email => ['invalid-array-payload']`, lalu mengecek status `422` dan adanya error validasi pada `email`.
- Kegunaan: Melindungi proses normalisasi email di `prepareForValidation()` atau `throttleKey()` agar tidak memanggil `strtolower()` atau `trim()` pada nilai array.
- Manfaat & Dampak: Ini kasus regresi nyata yang sering ditemukan scanner keamanan atau fuzzing API. Test ini memastikan guard `is_string()` sebelum sanitasi tetap terpasang.

#### Baris 493-509: Test normalisasi spasi dan huruf kapital pada email login
```php
    public function test_login_email_is_automatically_trimmed_and_lowercased(): void
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'email' => 'testuser@example.com',
            'password' => bcrypt('password123'),
            'no_hp' => '081234567899',
        ]);

        $response = $this->post('/reservasi/login', [
            'email' => '  TESTUSER@EXAMPLE.COM  ',
            'password' => 'password123',
        ]);

        $this->assertAuthenticatedAs($user);
    }
}
```
- Arti: Menguji bahwa spasi di awal/akhir dan huruf kapital pada email login otomatis dibersihkan dan diubah ke huruf kecil.
- Fungsi: Membuat user dengan email lowercase `testuser@example.com`, mengirim POST login dengan `'  TESTUSER@EXAMPLE.COM  '`, lalu memverifikasi user berhasil login sebagai instance `$user` yang sama lewat `assertAuthenticatedAs()`.
- Kegunaan: Keyboard HP sering otomatis mengapitalisasi huruf pertama atau menambah spasi di akhir kata saat autocomplete; normalisasi ini mencegah login gagal gara-gara hal sepele.
- Manfaat & Dampak: Selain memperbaiki UX, ini menjaga konsistensi pada database yang memakai collation case-sensitive seperti SQLite yang biasa dipakai di environment testing.

**Catatan Baris Kritis**
- Baris 65-79 dan 225-240: Gerbang isolasi peran pada `/admin/login` dan status penghuni aktif pada `/penyewa/login`. Kesalahan di sini membuka pintu akses lintas portal.
- Baris 336-375: Mekanisme `require_password_change` mencegah admin memakai password default berlama-lama. Pastikan rute baru di grup admin tidak berada di luar middleware ini.
- Baris 450-480: Redirect berbasis header `Referer` sensitif terhadap kerentanan open redirect; test di sini baru menguji URL internal yang sah, belum menguji penolakan `Referer` eksternal seperti `https://evil.com`.
- Baris 482-491: Mencegah exception `500` akibat payload array saat sanitasi input autentikasi.

---

## `tests/Feature/Auth/AuthenticationViewsTest.php` (77 baris)

**Konteks File**
File ini berfokus pada tampilan (view) dan alias route halaman autentikasi serta kelengkapan profil. Selain mengecek bahwa route generik `login` dan `register` bawaan Laravel otomatis dialihkan ke portal reservasi, test memastikan teks identitas tiap portal muncul dengan benar dan prefix `temp_` pada nomor HP hasil login Google disamarkan di halaman lengkapi profil.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Auth;


use PHPUnit\Framework\Attributes\Test;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AuthenticationViewsTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendefinisikan `AuthenticationViewsTest` di namespace `Tests\Feature\Auth`, mengimpor atribut `#[Test]`, model `User`, dan trait `RefreshDatabase`.
- Fungsi: Menyiapkan basis pengujian HTTP view dengan database bersih setiap kali method dijalankan.
- Kegunaan: Mendukung test halaman login/register dan test `profil.complete` yang memerlukan satu user sementara di database.
- Manfaat & Dampak: Pemakaian atribut `#[Test]` membolehkan nama method ditulis tanpa prefix `test_`.

#### Baris 15-29: Test redirect route default login dan register ke portal reservasi
```php
    #[Test]
    public function login_route_redirects_to_reservasi_login()
    {
        $response = $this->get(route('login'));
        $response->assertStatus(302);
        $response->assertRedirect(route('reservasi.login'));
    }

    #[Test]
    public function register_route_redirects_to_reservasi_register()
    {
        $response = $this->get(route('register'));
        $response->assertStatus(302);
        $response->assertRedirect(route('reservasi.register'));
    }
```
- Arti: Dua method (`login_route_redirects_to_reservasi_login` dan `register_route_redirects_to_reservasi_register`) yang memeriksa bahwa nama route standar `login` dan `register` membalas redirect `302` ke `reservasi.login` dan `reservasi.register`.
- Fungsi: Melakukan GET ke URL yang dihasilkan helper `route('login')` dan `route('register')`, lalu mengecek kode status `302` dan header `Location`.
- Kegunaan: Middleware `auth` bawaan Laravel secara default mengarahkan tamu yang belum login ke `route('login')`. Dengan redirect ini, tamu otomatis mendarat di portal reservasi yang ramah calon penyewa.
- Manfaat & Dampak: Menjaga kompatibilitas dengan internal Laravel dan tautan lama. Jika salah satu named route dihapus, redirect middleware `auth` akan melempar `RouteNotFoundException`.

#### Baris 31-61: Test judul halaman keempat view autentikasi
```php
    #[Test]
    public function admin_login_screen_can_be_rendered()
    {
        $response = $this->get(route('admin.login'));
        $response->assertStatus(200);
        $response->assertSee('Admin Login');
    }

    #[Test]
    public function penyewa_login_screen_can_be_rendered()
    {
        $response = $this->get(route('penyewa.login'));
        $response->assertStatus(200);
        $response->assertSee('Portal Penyewa');
    }

    #[Test]
    public function reservasi_login_screen_can_be_rendered()
    {
        $response = $this->get(route('reservasi.login'));
        $response->assertStatus(200);
        $response->assertSee('Sistem Reservasi');
    }

    #[Test]
    public function reservasi_register_screen_can_be_rendered()
    {
        $response = $this->get(route('reservasi.register'));
        $response->assertStatus(200);
        $response->assertSee('Registrasi Akun');
    }
```
- Arti: Empat method (`admin_login_screen_can_be_rendered`, `penyewa_login_screen_can_be_rendered`, `reservasi_login_screen_can_be_rendered`, dan `reservasi_register_screen_can_be_rendered`) yang memastikan masing-masing halaman bisa dirender (`200`) sekaligus menampilkan heading identitasnya.
- Fungsi: Mengirim GET ke empat named route auth dan memeriksa kemunculan string `Admin Login`, `Portal Penyewa`, `Sistem Reservasi`, dan `Registrasi Akun`.
- Kegunaan: Melengkapi test di `AuthenticationTest` yang sebelumnya hanya mengecek status `200` tanpa memverifikasi isi HTML-nya.
- Manfaat & Dampak: Jika controller atau file route keliru menukar nama view antar portal (misalnya `/admin/login` malah merender view penyewa), test ini langsung menangkapnya.

#### Baris 63-77: Test sanitasi prefix temp_ nomor HP di halaman lengkapi profil
```php
    #[Test]
    public function complete_profile_sanitizes_temporary_phone_prefix()
    {
        $user = User::factory()->create([
            'no_hp' => 'temp_08123456789',
            'nik' => null,
        ]);

        $this->assertEquals('', $user->display_no_hp);

        $response = $this->actingAs($user)->get(route('profil.complete'));
        $response->assertStatus(200);
        $response->assertDontSee('temp_08123456789');
    }
}
```
- Arti: Menguji bahwa nomor HP placeholder berawalan `temp_` tidak pernah bocor ke layar saat user membuka halaman lengkapi profil (`profil.complete`).
- Fungsi: Membuat user dengan `no_hp => 'temp_08123456789'` dan `nik => null`. Test pertama mengecek accessor `$user->display_no_hp` mengembalikan string kosong `''`, lalu membuka `route('profil.complete')` sebagai user tersebut dan memastikan status `200` serta string `temp_08123456789` tidak muncul di HTML lewat `assertDontSee()`.
- Kegunaan: Saat pengguna mendaftar lewat Google OAuth, kolom `no_hp` diisi nilai unik sementara berawalan `temp_` untuk memenuhi constraint database. User harus melihat kolom input kosong, bukan teks aneh `temp_...`.
- Manfaat & Dampak: Mencegah user kebingungan atau secara tidak sengaja men-submit ulang placeholder `temp_` sebagai nomor WhatsApp aslinya.

**Catatan Baris Kritis**
- Baris 64-76: Mengawal tampilan data placeholder `temp_` hasil registrasi Google OAuth; jika accessor `display_no_hp` rusak atau view memakai `$user->no_hp` langsung, nilai internal tersebut tampil di form publik.

---

## `tests/Feature/Auth/EmailVerificationTest.php` (20 baris)

**Konteks File**
File ini adalah sisa scaffold Laravel Breeze yang isinya sudah dinonaktifkan karena proyek `asri-boarding-house` tidak mewajibkan verifikasi email. Tidak ada request HTTP atau route yang benar-benar diuji di sini, hanya satu assertion dummy agar file tetap lewat tanpa gagal.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace dan impor sisa Breeze
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use Illuminate\Auth\Events\Verified;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\URL;
use Tests\TestCase;
```
- Arti: Menaruh kelas di namespace `Tests\Feature\Auth` dan mengimpor beberapa kelas terkait verifikasi email (`User`, `Verified`, `Event`, `URL`).
- Fungsi: Mendaftarkan alias kelas ke PHP. Empat dari enam `use` (`User`, `Verified`, `Event`, `URL`) sebenarnya tidak dipakai lagi di dalam isi kelas.
- Kegunaan: Peninggalan boilerplate Laravel Breeze sebelum fitur email verification dimatikan.
- Manfaat & Dampak: Import yang tidak terpakai tidak merusak runtime PHP, tetapi membuat linter atau pembaca kode mengira file ini masih menguji verifikasi email.

#### Baris 12-20: Kelas stub dengan satu test dummy
```php
class EmailVerificationTest extends TestCase
{
    use RefreshDatabase;

    public function test_email_verification_is_disabled(): void
    {
        $this->assertTrue(true);
    }
}
```
- Arti: Mendeklarasikan kelas test dengan satu method `test_email_verification_is_disabled()` yang hanya memanggil `$this->assertTrue(true)`.
- Fungsi: PHPUnit menjalankan `RefreshDatabase` (membuka dan rollback transaksi/migrasi) lalu langsung menandai test lulus karena `true === true`.
- Kegunaan: Menjadi penanda eksplisit bagi developer bahwa fitur verifikasi email memang sengaja dimatikan, bukan lupa dibuatkan test.
- Manfaat & Dampak: Sebenarnya `use RefreshDatabase` di sini membuang sedikit waktu eksekusi karena tidak ada operasi DB sama sekali, dan `assertTrue(true)` tidak benar-benar memverifikasi bahwa route `/verify-email` mengembalikan `404` atau `User` tidak mengimplementasikan `MustVerifyEmail`.

**Catatan Baris Kritis**
- Baris 16-19: Tidak ada logika keamanan yang diverifikasi di sini; jika suatu saat fitur verifikasi email tidak sengaja aktif kembali di route, `assertTrue(true)` akan tetap hijau.

---

## `tests/Feature/Auth/PasswordConfirmationTest.php` (44 baris)

**Konteks File**
File ini menguji fitur konfirmasi kata sandi (`/confirm-password`) bawaan Laravel Breeze yang dipakai sebelum pengguna mengakses halaman sensitif yang dilindungi middleware `password.confirm`. Ada tiga skenario: membuka form, mengirim password benar, dan mengirim password salah.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PasswordConfirmationTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `PasswordConfirmationTest` di namespace `Tests\Feature\Auth` dengan model `User` dan trait `RefreshDatabase`.
- Fungsi: Menyiapkan kelas feature test dengan database bersih untuk tiap method.
- Kegunaan: Wadah pengujian alur konfirmasi ulang password pengguna yang sudah login.
- Manfaat & Dampak: Menjaga data user factory terisolasi di tiap skenario.

#### Baris 13-20: Test render halaman konfirmasi password
```php
    public function test_confirm_password_screen_can_be_rendered(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->get('/confirm-password');

        $response->assertStatus(200);
    }
```
- Arti: Menguji bahwa user yang sudah login bisa membuka halaman `/confirm-password`.
- Fungsi: Membuat user via factory, melakukan GET `/confirm-password` memakai `actingAs($user)`, dan memastikan response berstatus `200`.
- Kegunaan: Memastikan view konfirmasi password tersedia dan tidak error saat user diarahkan ke sana oleh middleware `password.confirm`.
- Manfaat & Dampak: Karena route ini butuh sesi login, tanpa `actingAs($user)` request akan dialihkan ke halaman login.

#### Baris 22-32: Test konfirmasi password dengan kata sandi benar
```php
    public function test_password_can_be_confirmed(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->post('/confirm-password', [
            'password' => 'password',
        ]);

        $response->assertRedirect();
        $response->assertSessionHasNoErrors();
    }
```
- Arti: Menguji pengiriman password yang cocok dengan password default factory (`'password'`) ke `/confirm-password`.
- Fungsi: Mengirim POST sebagai `$user`, lalu mengecek aplikasi me-redirect (ke `url.intended` atau default) tanpa error di session.
- Kegunaan: Menandai timestamp `auth.password_confirmed_at` di session sehingga user boleh melanjutkan aksi sensitif.
- Manfaat & Dampak: Memastikan validasi `Auth::guard('web')->validate(...)` di `ConfirmablePasswordController` bekerja.

#### Baris 34-44: Test penolakan konfirmasi password yang salah
```php
    public function test_password_is_not_confirmed_with_invalid_password(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->post('/confirm-password', [
            'password' => 'wrong-password',
        ]);

        $response->assertSessionHasErrors();
    }
}
```
- Arti: Menguji bahwa password yang keliru ditolak oleh endpoint `/confirm-password`.
- Fungsi: Mengirim `'wrong-password'` via POST dan memverifikasi adanya error validasi pada session melalui `assertSessionHasErrors()`.
- Kegunaan: Mencegah orang lain yang kebetulan memakai browser yang masih login melewati gerbang konfirmasi tanpa tahu password asli.
- Manfaat & Dampak: Melengkapi kasus negatif konfirmasi password. Lebih presisi lagi jika dicek `assertSessionHasErrors('password')` dan memastikan session `auth.password_confirmed_at` tidak diset.

**Catatan Baris Kritis**
- Baris 34-43: Pengujian penolakan password salah ini menjaga pagar re-autentikasi; jika logika validasi password di controller rusak, aksi sensitif tidak terlindungi.

---

## `tests/Feature/Auth/PasswordResetTest.php` (73 baris)

**Konteks File**
File ini menguji alur reset kata sandi pada route generik `/forgot-password` dan `/reset-password` (yang dipakai portal reservasi dan penyewa). Berbeda dengan bawaan Breeze, test ini sudah disesuaikan agar mengharapkan notifikasi kustom `PenyewaResetPasswordNotification` dan redirect akhir ke `reservasi.login`.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use App\Notifications\PenyewaResetPasswordNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Tests\TestCase;

class PasswordResetTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `PasswordResetTest` di namespace `Tests\Feature\Auth`, mengimpor `User`, `PenyewaResetPasswordNotification`, facade `Notification`, dan `RefreshDatabase`.
- Fungsi: Menyiapkan lingkungan feature test reset password dengan pencegat notifikasi dan reset database otomatis.
- Kegunaan: Menguji route reset password standar aplikasi tanpa mengirim email keluar.
- Manfaat & Dampak: Memisahkan verifikasi notifikasi kustom dari `Illuminate\Auth\Notifications\ResetPassword` bawaan Laravel.

#### Baris 15-20: Test render halaman forgot password
```php
    public function test_reset_password_link_screen_can_be_rendered(): void
    {
        $response = $this->get('/forgot-password');

        $response->assertStatus(200);
    }
```
- Arti: Memastikan halaman `/forgot-password` dapat diakses dan membalas status `200`.
- Fungsi: Mengirim GET ke `/forgot-password` sebagai tamu dan mengecek kode `200`.
- Kegunaan: Menjamin pengguna di portal reservasi yang lupa password bisa membuka form permintaan link reset.
- Manfaat & Dampak: Mendeteksi cepat jika route atau template Blade lupa password rusak.

#### Baris 22-31: Test pengiriman link reset password
```php
    public function test_reset_password_link_can_be_requested(): void
    {
        Notification::fake();

        $user = User::factory()->create();

        $this->post('/forgot-password', ['email' => $user->email]);

        Notification::assertSentTo($user, PenyewaResetPasswordNotification::class);
    }
```
- Arti: Menguji bahwa submit email user yang terdaftar memicu pengiriman `PenyewaResetPasswordNotification`.
- Fungsi: Memanggil `Notification::fake()`, membuat user baru, mengirim POST ke `/forgot-password`, lalu memverifikasi notifikasi dikirim ke `$user`.
- Kegunaan: Memastikan override `sendPasswordResetNotification()` pada model `User` benar-benar mengirim class notifikasi milik Asri Boarding House.
- Manfaat & Dampak: Jika override di `User` terhapus, test gagal karena Laravel akan mengirim `ResetPassword` default.

#### Baris 33-48: Test render halaman form reset password dengan token
```php
    public function test_reset_password_screen_can_be_rendered(): void
    {
        Notification::fake();

        $user = User::factory()->create();

        $this->post('/forgot-password', ['email' => $user->email]);

        Notification::assertSentTo($user, PenyewaResetPasswordNotification::class, function ($notification) {
            $response = $this->get('/reset-password/'.$notification->token);

            $response->assertStatus(200);

            return true;
        });
    }
```
- Arti: Menguji bahwa halaman form `/reset-password/{token}` dapat dibuka memakai token dari notifikasi yang baru dibuat.
- Fungsi: Mengambil `$notification->token` dari closure `assertSentTo()`, mengirim GET ke `/reset-password/{token}`, mengecek status `200`, lalu mengembalikan `true`.
- Kegunaan: Memastikan tautan yang diterima pengguna via email berhasil memuat form input password baru.
- Manfaat & Dampak: Berbeda dengan `AdminPasswordResetTest`, GET di sini tidak menyertakan query `?email=...`, sehingga juga memastikan view tidak crash ketika parameter email absen dari URL.

#### Baris 50-73: Test proses reset password dengan token valid
```php
    public function test_password_can_be_reset_with_valid_token(): void
    {
        Notification::fake();

        $user = User::factory()->create();

        $this->post('/forgot-password', ['email' => $user->email]);

        Notification::assertSentTo($user, PenyewaResetPasswordNotification::class, function ($notification) use ($user) {
            $response = $this->post('/reset-password', [
                'token' => $notification->token,
                'email' => $user->email,
                'password' => 'password',
                'password_confirmation' => 'password',
            ]);

            $response
                ->assertSessionHasNoErrors()
                ->assertRedirect(route('reservasi.login'));

            return true;
        });
    }
}
```
- Arti: Menguji penyimpanan password baru menggunakan token valid dan arah redirect setelahnya ke `reservasi.login`.
- Fungsi: Menembak POST `/reset-password` dengan `token`, `email`, `password`, dan `password_confirmation`. Jika berhasil, session tidak punya error dan user dialihkan ke `route('reservasi.login')`.
- Kegunaan: Memastikan calon penyewa yang mereset password dari `/forgot-password` langsung diarahkan ke portal login reservasi.
- Manfaat & Dampak: Perhatikan nilai password baru yang dipakai masih `'password'` (sama dengan default factory), sehingga test ini tidak ikut memverifikasi bahwa hash password berubah dari nilai lama ke nilai baru.

**Catatan Baris Kritis**
- Baris 59-68: Memverifikasi penerimaan token reset dan arah redirect; kasus token invalid, token kedaluwarsa, serta pengecekan `Hash::check` untuk password baru belum diuji di file ini.

---

## `tests/Feature/Auth/PasswordUpdateTest.php` (51 baris)

**Konteks File**
File ini menguji endpoint `PUT /password` yang dipakai pengguna login untuk mengubah kata sandinya sendiri dari halaman profil (`/profile`). Dua skenario diuji: pembaruan sukses dengan `current_password` benar, dan penolakan saat `current_password` salah dengan error bag bernama `updatePassword`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Hash;
use Tests\TestCase;

class PasswordUpdateTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `PasswordUpdateTest` di namespace `Tests\Feature\Auth` dan mengimpor `User`, `Hash`, serta `RefreshDatabase`.
- Fungsi: Menyiapkan basis pengujian HTTP untuk fitur ganti password mandiri, lengkap dengan facade `Hash` untuk memverifikasi hash bcrypt hasil simpan.
- Kegunaan: Menguji `PasswordController::update` secara terisolasi.
- Manfaat & Dampak: Menggunakan `Hash::check` memastikan password baru benar-benar di-hash dan tersimpan di database.

#### Baris 14-32: Test ganti password berhasil
```php
    public function test_password_can_be_updated(): void
    {
        $user = User::factory()->create();

        $response = $this
            ->actingAs($user)
            ->from('/profile')
            ->put('/password', [
                'current_password' => 'password',
                'password' => 'new-password',
                'password_confirmation' => 'new-password',
            ]);

        $response
            ->assertSessionHasNoErrors()
            ->assertRedirect('/profile');

        $this->assertTrue(Hash::check('new-password', $user->refresh()->password));
    }
```
- Arti: Menguji perubahan password dari `'password'` menjadi `'new-password'` oleh user yang sedang login.
- Fungsi: Memakai `from('/profile')` untuk menyetel header `Referer` (agar `back()` kembali ke `/profile`), mengirim `PUT /password` berisi `current_password`, `password`, dan `password_confirmation`. Setelah itu test mengecek tidak ada error session, redirect kembali ke `/profile`, dan `Hash::check('new-password', $user->refresh()->password)` bernilai `true`.
- Kegunaan: Memastikan fitur ganti password di menu profil user berfungsi utuh dari HTTP sampai hash database.
- Manfaat & Dampak: Tanpa `$user->refresh()`, `Hash::check` akan membandingkan terhadap hash lama di memori dan selalu gagal.

#### Baris 34-51: Test penolakan ganti password jika password lama salah
```php
    public function test_correct_password_must_be_provided_to_update_password(): void
    {
        $user = User::factory()->create();

        $response = $this
            ->actingAs($user)
            ->from('/profile')
            ->put('/password', [
                'current_password' => 'wrong-password',
                'password' => 'new-password',
                'password_confirmation' => 'new-password',
            ]);

        $response
            ->assertSessionHasErrorsIn('updatePassword', 'current_password')
            ->assertRedirect('/profile');
    }
}
```
- Arti: Menguji bahwa user wajib memasukkan password lama yang benar sebelum bisa mengganti password.
- Fungsi: Mengirim `current_password => 'wrong-password'` ke `PUT /password`, lalu memastikan error masuk ke named error bag `updatePassword` pada key `current_password` dan response redirect kembali ke `/profile`.
- Kegunaan: Mencegah pihak yang menyentuh perangkat milik user yang belum logout mengganti password akun tanpa tahu password lamanya.
- Manfaat & Dampak: Assertion `assertSessionHasErrorsIn('updatePassword', ...)` cocok dengan pola Blade Breeze di mana satu halaman `/profile` menampung beberapa form sekaligus (update profil, update password, hapus akun) supaya pesan error tidak saling bertabrakan.

**Catatan Baris Kritis**
- Baris 34-50: Validasi `current_password` adalah lapisan proteksi utama agar pengambilalihan akun dari sesi aktif tidak mudah terjadi.

---

## `tests/Feature/Auth/PenyewaInitialLoginTest.php` (146 baris)

**Konteks File**
File ini menguji fitur login pertama bagi penyewa offline yang didaftarkan langsung oleh admin lewat `admin.penyewa.store`. Password awal penyewa offline adalah nomor HP-nya sendiri, sehingga backend memberi fallback toleransi format `08...` maupun `62...` selama flag `require_password_change` masih aktif, lalu mematikan fallback tersebut setelah penyewa mengganti kata sandinya.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Namespace, impor, dan properti kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Auth;

use Tests\TestCase;

class PenyewaInitialLoginTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private Kamar $kamar;
```
- Arti: Mendeklarasikan `PenyewaInitialLoginTest` dengan impor `Kamar`, `Penyewa`, `User`, facade `Auth`, dan trait `RefreshDatabase`, plus dua properti private `$admin` dan `$kamar`.
- Fungsi: Menyiapkan wadah pengujian dan fixture bersama berupa akun admin dan satu kamar kosong.
- Kegunaan: Mendukung skenario end-to-end mulai dari admin mendaftarkan penyewa baru, admin logout, sampai penyewa mencoba login.
- Manfaat & Dampak: Menyimpan `$admin` dan `$kamar` sebagai properti menghindari duplikasi pembuatan data di tiga test method.

#### Baris 20-41: Helper setUp untuk membuat admin dan kamar tersedia
```php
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
            'status' => 'tersedia',
        ]);
    }
```
- Arti: Menyiapkan satu akun admin aktif dan satu kamar standar `101` berstatus `tersedia` sebelum tiap test dijalankan.
- Fungsi: Memanggil `parent::setUp()` lalu menyisipkan record `User` dan `Kamar` ke database testing.
- Kegunaan: Form pendaftaran penyewa offline (`admin.penyewa.store`) mensyaratkan kamar yang dipilih berstatus `tersedia`.
- Manfaat & Dampak: Karena status kamar berubah menjadi `terisi` setelah didaftarkan, `RefreshDatabase` bersama `setUp()` otomatis mengembalikannya ke `tersedia` pada method test berikutnya.

#### Baris 43-73: Test login awal penyewa offline memakai password format 08...
```php
    public function test_offline_tenant_can_login_with_08_phone_format_password(): void
    {
        // 1. Admin registers offline tenant with no_hp = 085155356177
        $response = $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), [
                'nama' => 'Rafif Test',
                'email' => 'rafif.test@example.com',
                'no_hp' => '085155356177',
                'nik' => '1234567890123456',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Rafif',
                'no_wali' => '085155356178',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
            ]);

        $response->assertRedirect(route('admin.penyewa.index'));

        // Logout admin
        Auth::logout();

        // 2. Tenant logs in using email and raw "08..." password format
        $loginResponse = $this->post('/penyewa/login', [
            'login' => 'rafif.test@example.com',
            'password' => '085155356177',
        ]);

        $loginResponse->assertRedirect(route('penyewa.dashboard'));
        $this->assertAuthenticatedAs(User::where('email', 'rafif.test@example.com')->first());
    }
```
- Arti: Menguji alur lengkap admin mendaftarkan penyewa offline dengan nomor HP `085155356177`, lalu penyewa tersebut login perdana memakai email dan password `085155356177`.
- Fungsi: Mengirim POST ke `admin.penyewa.store` sebagai admin, memeriksa redirect ke `admin.penyewa.index`, lalu memanggil `Auth::logout()` untuk menghapus sesi admin. Setelah itu mengirim POST ke `/penyewa/login` dengan password `085155356177`, memeriksa redirect ke `penyewa.dashboard` dan `assertAuthenticatedAs()`.
- Kegunaan: Memastikan integrasi antara controller pembuatan penyewa offline dan handler login portal penyewa berjalan selaras tanpa membuat akun manual di test.
- Manfaat & Dampak: Karena `actingAs()` mengubah guard menjadi login admin, pemanggilan `Auth::logout()` di baris 63 wajib ada supaya request berikutnya tidak dicegat middleware `guest` pada `/penyewa/login`.

#### Baris 75-102: Test login awal penyewa offline memakai password format 62...
```php
    public function test_offline_tenant_can_login_with_62_phone_format_password(): void
    {
        // 1. Admin registers offline tenant
        $this->actingAs($this->admin)
            ->post(route('admin.penyewa.store'), [
                'nama' => 'Rafif Test 2',
                'email' => 'rafif2.test@example.com',
                'no_hp' => '085155356177',
                'nik' => '1234567890123457',
                'kamar_id' => $this->kamar->id,
                'tanggal_masuk' => date('Y-m-d'),
                'nama_wali' => 'Wali Rafif',
                'no_wali' => '085155356178',
                'tipe_sewa' => 'bulanan',
                'durasi' => 1,
            ]);

        Auth::logout();

        // 2. Tenant logs in using "62..." password format
        $loginResponse = $this->post('/penyewa/login', [
            'login' => 'rafif2.test@example.com',
            'password' => '6285155356177',
        ]);

        $loginResponse->assertRedirect(route('penyewa.dashboard'));
        $this->assertAuthenticatedAs(User::where('email', 'rafif2.test@example.com')->first());
    }
```
- Arti: Menguji bahwa penyewa offline yang didaftarkan dengan `no_hp => '085155356177'` juga bisa login perdana dengan mengetikkan password format internasional `6285155356177`.
- Fungsi: Menjalankan POST pendaftaran penyewa seperti sebelumnya, logout admin, lalu mengirim POST `/penyewa/login` dengan `password => '6285155356177'`. Backend diharapkan menerima format `62...` selama belum pernah ganti password, lalu mengarahkan ke `penyewa.dashboard`.
- Kegunaan: Mengatasi kebingungan penyewa ketika menerima nomor HP default dalam format `628...` (misalnya hasil normalisasi penyimpanan WhatsApp) atau `08...`.
- Manfaat & Dampak: Menjaga konsistensi fallback format nomor HP pada login perdana.

#### Baris 104-146: Test fallback password awal mati setelah password diganti
```php
    public function test_initial_password_fallback_disabled_after_password_change(): void
    {
        $tenantUser = User::create([
            'nama' => 'Tenant Changed',
            'email' => 'changed@example.com',
            'no_hp' => '6285155356177',
            'password' => bcrypt('NewSecurePassword123!'),
            'role' => 'penyewa',
            'is_active' => 1,
            'require_password_change' => false, // Password already changed
        ]);

        Penyewa::create([
            'user_id' => $tenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123458',
            'tanggal_masuk' => date('Y-m-d'),
            'nama_wali' => 'Wali',
            'no_wali' => '628123456789',
            'deposit' => 1000000,
            'harga_sewa' => 1000000,
            'status' => 'aktif',
        ]);

        // Attempt login with old default 08... format -> Should fail
        $failedResponse = $this->post('/penyewa/login', [
            'login' => 'changed@example.com',
            'password' => '085155356177',
        ]);

        $failedResponse->assertSessionHasErrors('login');
        $this->assertGuest();

        // Attempt login with new password -> Should succeed
        $successResponse = $this->post('/penyewa/login', [
            'login' => 'changed@example.com',
            'password' => 'NewSecurePassword123!',
        ]);

        $successResponse->assertRedirect(route('penyewa.dashboard'));
        $this->assertAuthenticatedAs($tenantUser);
    }
}
```
- Arti: Menguji bahwa setelah penyewa mengganti kata sandinya (`require_password_change => false`), nomor HP lamanya (`085155356177`) tidak lagi bisa dipakai sebagai password, dan hanya password barunya yang diterima.
- Fungsi: Membuat user dengan `password => bcrypt('NewSecurePassword123!')` dan `require_password_change => false` beserta record `Penyewa` aktif. POST pertama dengan `'085155356177'` harus ditolak (`assertSessionHasErrors('login')` dan `assertGuest()`). POST kedua dengan `'NewSecurePassword123!'` harus berhasil dan redirect ke `penyewa.dashboard`.
- Kegunaan: Menutup celah backdoor agar siapa pun yang tahu nomor HP penyewa tidak bisa masuk ke akun setelah penyewa mengubah passwordnya.
- Manfaat & Dampak: Ini adalah test keamanan paling berharga di file ini. Jika syarat `if ($user->require_password_change)` di mekanisme fallback login penyewa tidak sengaja terhapus, setiap akun penyewa bisa dibobol hanya memakai nomor HP-nya.

**Catatan Baris Kritis**
- Baris 104-135: Menguji penutupan fallback password nomor HP setelah `require_password_change` menjadi `false`. Kegagalan pada logika ini di kode produksi menjadi celah account takeover serius bagi seluruh penghuni kost.

---

## `tests/Feature/Auth/PenyewaPasswordResetTest.php` (174 baris)

**Konteks File**
File ini menguji alur lupa kata sandi khusus portal penyewa (`/penyewa/forgot-password` dan `/penyewa/reset-password`). Berbeda dengan `PasswordResetTest` yang memakai route umum `/forgot-password`, test di sini memastikan baik penyewa aktif maupun nonaktif (selama `role` adalah `penyewa`) tetap boleh meminta reset password, akun `admin` ditolak di portal ini, dan setelah reset selesai pengguna diarahkan ke `penyewa.login`.

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Namespace, impor, dan properti fixture kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\User;
use App\Notifications\PenyewaResetPasswordNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Notification;
use Tests\TestCase;

class PenyewaPasswordResetTest extends TestCase
{
    use RefreshDatabase;

    private User $activeTenantUser;
    private User $inactiveTenantUser;
    private User $adminUser;
    private Kamar $kamar;
```
- Arti: Mendeklarasikan `PenyewaPasswordResetTest` di namespace `Tests\Feature\Auth`, mengimpor model, `PenyewaResetPasswordNotification`, `Carbon`, `Notification`, dan `RefreshDatabase`, lalu menyiapkan empat properti private untuk tiga tipe aktor dan satu kamar.
- Fungsi: Menyimpan referensi akun yang dipakai berulang di enam test method agar tidak perlu membuat ulang user di setiap test.
- Kegunaan: Membandingkan perilaku endpoint reset password penyewa terhadap tiga jenis user sekaligus: penyewa aktif, penyewa nonaktif, dan admin.
- Manfaat & Dampak: Deklarasi tipe properti (`User`, `Kamar`) mempermudah pembacaan dan membantu IDE/static analyzer menangkap typo properti.

#### Baris 23-57: Bagian pertama setUp (kamar dan penyewa aktif)
```php
    protected function setUp(): void
    {
        parent::setUp();

        $this->kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        // 1. Active Tenant
        $this->activeTenantUser = User::create([
            'nama' => 'Penyewa Aktif',
            'email' => 'aktif@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '081234567890',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        Penyewa::create([
            'user_id' => $this->activeTenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => Carbon::now()->toDateString(),
            'nama_wali' => 'Wali Aktif',
            'no_wali' => '081122334455',
            'deposit' => 200000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
        ]);
```
- Arti: Mem-boot environment test, membuat kamar `102`, membuat akun `$activeTenantUser` (`aktif@gmail.com`), dan menautkannya ke record `Penyewa` berstatus `aktif`.
- Fungsi: Mengisi database dengan data dasar penghuni aktif sebelum tiap method berjalan.
- Kegunaan: Menjadi aktor utama untuk menguji permintaan reset, render halaman form reset, dan submit password baru.
- Manfaat & Dampak: Pemakaian `User::create` dengan email eksplisit `aktif@gmail.com` membuat pesan error PHPUnit gampang ditelusuri bila test gagal.

#### Baris 58-89: Bagian kedua setUp (penyewa nonaktif dan admin)
```php
        // 2. Inactive Tenant
        $this->inactiveTenantUser = User::create([
            'nama' => 'Penyewa Nonaktif',
            'email' => 'nonaktif@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '081234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        Penyewa::create([
            'user_id' => $this->inactiveTenantUser->id,
            'kamar_id' => $this->kamar->id,
            'nik' => '1234567890123457',
            'tanggal_masuk' => Carbon::now()->toDateString(),
            'nama_wali' => 'Wali Nonaktif',
            'no_wali' => '081122334456',
            'deposit' => 200000,
            'status' => 'nonaktif',
            'tanggal_billing' => 1,
        ]);

        // 3. Admin User
        $this->adminUser = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@gmail.com',
            'password' => bcrypt('password123'),
            'no_hp' => '081234567892',
            'role' => 'admin',
            'is_active' => 1,
        ]);
    }
```
- Arti: Melengkapi `setUp()` dengan satu akun penyewa nonaktif (akun `users.is_active` tetap `1`, tetapi `penyewa.status` bernilai `'nonaktif'`) dan satu akun `admin`.
- Fungsi: Menyisipkan kedua aktor pembanding ke database testing. Perhatikan `$inactiveTenantUser` juga memakai `kamar_id` yang sama (`$this->kamar->id`) karena hanya dipakai sebagai relasi historis tanpa unique constraint kamar.
- Kegunaan: Memungkinkan pengujian perbedaan aturan antara status kontrak `nonaktif` dan perbedaan `role` (`admin` vs `penyewa`).
- Manfaat & Dampak: Jika nanti skema tabel `penyewa` menambah unique constraint pada `kamar_id`, blok ini akan perlu kamar terpisah.

#### Baris 91-98: Test render halaman lupa kata sandi portal penyewa
```php
    public function test_penyewa_reset_password_link_screen_can_be_rendered(): void
    {
        $response = $this->get('/penyewa/forgot-password');

        $response->assertStatus(200);
        $response->assertSee('Lupa Kata Sandi');
        $response->assertSee('Portal Penyewa');
    }
```
- Arti: Memastikan halaman `/penyewa/forgot-password` bisa dibuka dan memuat identitas `Lupa Kata Sandi` serta `Portal Penyewa`.
- Fungsi: Mengirim GET ke `/penyewa/forgot-password`, memeriksa status `200`, dan mengecek kedua teks pada HTML.
- Kegunaan: Memastikan view lupa password penyewa tidak tertukar dengan halaman lupa password admin atau reservasi.
- Manfaat & Dampak: Mendeteksi regresi routing atau view template lebih awal.

#### Baris 100-112: Test permintaan link reset oleh penyewa aktif
```php
    public function test_active_penyewa_can_request_reset_password_link(): void
    {
        Notification::fake();

        $response = $this->post('/penyewa/forgot-password', [
            'email' => $this->activeTenantUser->email
        ]);

        $response->assertSessionHasNoErrors();
        $response->assertStatus(302); // Redirect back

        Notification::assertSentTo($this->activeTenantUser, PenyewaResetPasswordNotification::class);
    }
```
- Arti: Menguji bahwa penyewa aktif bisa meminta tautan reset password di `/penyewa/forgot-password`.
- Fungsi: Mengaktifkan `Notification::fake()`, mengirim POST email penyewa aktif, mengecek tidak ada error, status redirect `302`, dan `PenyewaResetPasswordNotification` terkirim ke `$activeTenantUser`.
- Kegunaan: Jalur normal pemulihan akun penghuni aktif yang lupa password.
- Manfaat & Dampak: Memastikan controller memakai class notifikasi penyewa dan tidak gagal validasi.

#### Baris 114-124: Test permintaan link reset oleh penyewa nonaktif
```php
    public function test_inactive_penyewa_can_request_reset_password_link(): void
    {
        Notification::fake();

        $response = $this->post('/penyewa/forgot-password', [
            'email' => $this->inactiveTenantUser->email
        ]);

        $response->assertSessionHasNoErrors();
        Notification::assertSentTo($this->inactiveTenantUser, PenyewaResetPasswordNotification::class);
    }
```
- Arti: Menguji bahwa penyewa yang status kontraknya `nonaktif` tetap diizinkan meminta link reset password.
- Fungsi: Mengirim POST email `$inactiveTenantUser` ke `/penyewa/forgot-password`, lalu memeriksa tidak ada error dan `PenyewaResetPasswordNotification` tetap terkirim.
- Kegunaan: Mantan penghuni (atau akun reservasi yang belum aktif lagi) tetap punya hak memulihkan akunnya misalnya untuk melihat riwayat atau melakukan reservasi ulang di kemudian hari.
- Manfaat & Dampak: Menjaga keputusan bisnis agar controller hanya memfilter `role === 'penyewa'`, bukan memblokir berdasarkan `penyewa.status === 'aktif'`.

#### Baris 126-136: Test penolakan permintaan reset penyewa oleh akun admin
```php
    public function test_non_penyewa_role_cannot_request_reset_password_link(): void
    {
        Notification::fake();

        $response = $this->post('/penyewa/forgot-password', [
            'email' => $this->adminUser->email
        ]);

        $response->assertSessionHasErrors('email');
        Notification::assertNotSentTo($this->adminUser, PenyewaResetPasswordNotification::class);
    }
```
- Arti: Menguji bahwa akun ber-role `admin` ditolak saat mencoba meminta reset password lewat `/penyewa/forgot-password`.
- Fungsi: Mengirim email `$adminUser`, mengecek adanya error session pada `email`, dan memastikan tidak ada notifikasi yang dikirim ke `$adminUser`.
- Kegunaan: Cerminan dari test di `AdminPasswordResetTest` agar kedua portal saling terisolasi secara penuh.
- Manfaat & Dampak: Mencegah admin salah memakai link reset penyewa (atau orang luar memicu email bertemplate penyewa ke kotak masuk admin).

#### Baris 138-152: Test render halaman form reset password penyewa dengan token
```php
    public function test_penyewa_reset_password_screen_can_be_rendered(): void
    {
        Notification::fake();

        $this->post('/penyewa/forgot-password', ['email' => $this->activeTenantUser->email]);

        Notification::assertSentTo($this->activeTenantUser, PenyewaResetPasswordNotification::class, function ($notification) {
            $response = $this->get('/penyewa/reset-password/'.$notification->token.'?email='.$this->activeTenantUser->email);

            $response->assertStatus(200);
            $response->assertSee('Atur Ulang Kata Sandi');

            return true;
        });
    }
```
- Arti: Menguji pembukaan form `/penyewa/reset-password/{token}?email=...` memakai token dari notifikasi yang ditangkap.
- Fungsi: Menembak forgot password, menangkap `$notification->token`, melakukan GET ke URL reset khusus penyewa, lalu memeriksa status `200` dan kemunculan teks `Atur Ulang Kata Sandi`.
- Kegunaan: Memastikan link pemulihan di email mengarah ke form reset yang tepat untuk penghuni.
- Manfaat & Dampak: Memastikan URL reset penyewa (`GET /penyewa/reset-password/{token}`) aktif dan bisa dirender bersama query string email.

#### Baris 154-174: Test simpan password baru penyewa dengan token valid
```php
    public function test_penyewa_password_can_be_reset_with_valid_token(): void
    {
        Notification::fake();

        $this->post('/penyewa/forgot-password', ['email' => $this->activeTenantUser->email]);

        Notification::assertSentTo($this->activeTenantUser, PenyewaResetPasswordNotification::class, function ($notification) {
            $response = $this->post('/penyewa/reset-password', [
                'token' => $notification->token,
                'email' => $this->activeTenantUser->email,
                'password' => 'new-password123',
                'password_confirmation' => 'new-password123',
            ]);

            $response->assertSessionHasNoErrors();
            $response->assertRedirect(route('penyewa.login'));

            return true;
        });
    }
}
```
- Arti: Menguji pengiriman form password baru penyewa ke `/penyewa/reset-password` dan memastikan redirect akhirnya ke `penyewa.login`.
- Fungsi: Mengirim POST berisi token, email, password baru `'new-password123'`, dan konfirmasinya. Test mengecek tidak ada error dan redirect ke `route('penyewa.login')`.
- Kegunaan: Melengkapi seluruh perjalanan reset password portal penyewa hingga kembali ke halaman login penghuni.
- Manfaat & Dampak: Sama seperti `AdminPasswordResetTest`, file ini belum memanggil `Hash::check` untuk memverifikasi hash `'new-password123'` benar tersimpan di database, maupun memeriksa apakah `require_password_change` ikut di-reset bila sebelumnya `true`.

**Catatan Baris Kritis**
- Baris 126-136: Pengecekan isolasi role agar akun `admin` tidak bisa dipicu lewat jalur reset password penyewa.
- Baris 161-169: Titik pengubahan kredensial; penambahan `Hash::check` dan kasus token tidak valid akan membuat jaminan keamanan test ini jauh lebih kuat.

---

## `tests/Feature/Auth/RegistrationTest.php` (39 baris)

**Konteks File**
File ini menguji alur pendaftaran akun mandiri calon penyewa melalui portal reservasi (`/reservasi/register`). Hanya dua skenario dasar yang dicek: halaman form bisa dirender, dan submit data registrasi valid langsung membuat akun ber-role `penyewa` yang aktif lalu login otomatis.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class RegistrationTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `RegistrationTest` di namespace `Tests\Feature\Auth` dengan model `User` dan trait `RefreshDatabase`.
- Fungsi: Menyiapkan basis feature test dengan database kosong sebelum tiap skenario.
- Kegunaan: Menguji `RegisteredUserController` pada alur daftar akun reservasi.
- Manfaat & Dampak: Memastikan email `test@example.com` tidak bentrok antar eksekusi test.

#### Baris 13-18: Test render halaman registrasi
```php
    public function test_registration_screen_can_be_rendered(): void
    {
        $response = $this->get('/reservasi/register');

        $response->assertStatus(200);
    }
```
- Arti: Memastikan halaman `/reservasi/register` terbuka dengan status HTTP `200`.
- Fungsi: Mengirim GET ke `/reservasi/register` sebagai tamu dan memeriksa kode status `200`.
- Kegunaan: Memverifikasi pintu pendaftaran calon penyewa tersedia.
- Manfaat & Dampak: Mendeteksi error route atau Blade pada halaman registrasi.

#### Baris 20-39: Test registrasi akun baru dan atribut default user
```php
    public function test_new_users_can_register(): void
    {
        $response = $this->post('/reservasi/register', [
            'name' => 'Test User',
            'email' => 'test@example.com',
            'password' => 'password',
            'password_confirmation' => 'password',
            'no_hp' => '081234567890',
        ]);

        $this->assertAuthenticated();
        $response->assertRedirect(route('landing.index'));

        $user = User::where('email', 'test@example.com')->first();
        $this->assertNotNull($user);
        $this->assertEquals('penyewa', $user->role);
        $this->assertEquals(1, $user->is_active);
        $this->assertEquals('081234567890', $user->no_hp);
    }
}
```
- Arti: Menguji pendaftaran user baru dengan `name`, `email`, `password`, `password_confirmation`, dan `no_hp`, lalu memastikan akun langsung login, diarahkan ke `landing.index`, dan tersimpan dengan nilai default yang benar.
- Fungsi: Mengirim POST ke `/reservasi/register`. Test mengecek `assertAuthenticated()` dan redirect ke `landing.index`, lalu mengambil record `User` dari database untuk memverifikasi `role === 'penyewa'`, `is_active == 1`, dan `no_hp === '081234567890'`.
- Kegunaan: Menjaga agar input `name` dari form (sesuai nama field Breeze) terpetakan benar ke tabel `users` dan akun publik baru selalu mendapat role terendah `penyewa`.
- Manfaat & Dampak: Pengecekan `$user->role === 'penyewa'` mencegah kesalahan default role saat registrasi. Perhatikan bahwa test ini belum menguji serangan mass assignment seperti mengirim `'role' => 'admin'` di payload, maupun kasus email duplikat atau nomor HP tidak valid.

**Catatan Baris Kritis**
- Baris 22-36: Endpoint pendaftaran publik yang membuat akun baru dan langsung meloginkannya. Jika suatu saat `role` dimasukkan ke `$fillable` lalu controller memakai `$request->all()`, test ini tidak akan menangkap celah privilege escalation karena tidak mencoba menyuntikkan `'role' => 'admin'`.

---

## `tests/Feature/Auth/SocialiteControllerTest.php` (58 baris)

**Konteks File**
File ini menguji dua aturan bisnis inti pada callback Google OAuth (`auth.google.callback`) yang ditangani `SocialiteController`, memakai `Mockery` untuk memalsukan respons `Laravel\Socialite\Facades\Socialite` tanpa memanggil server Google asli. Dua skenarionya adalah pemblokiran admin yang mencoba login lewat Google dan pengalihan pendaftar baru Google ke halaman lengkapi profil.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Socialite\Facades\Socialite;
use Mockery;
use Tests\TestCase;

class SocialiteControllerTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `SocialiteControllerTest` di namespace `Tests\Feature\Auth`, mengimpor `User`, `RefreshDatabase`, facade `Socialite`, dan library `Mockery`.
- Fungsi: Menyiapkan lingkungan feature test yang bisa memalsukan panggilan HTTP OAuth keluar ke Google.
- Kegunaan: Membuat test login Google berjalan cepat dan offline tanpa butuh `GOOGLE_CLIENT_ID` atau token OAuth asli.
- Manfaat & Dampak: Berbeda dengan `SocialiteLoginTest`, kelas ini mengandalkan `tearDown()` bawaan `TestCase` Laravel untuk menutup `Mockery` (yang di Laravel modern memang sudah otomatis memanggil `Mockery::close()`).

#### Baris 15-35: Test penolakan login admin lewat Google OAuth
```php
    /**
     * Test admin user cannot login via Google OAuth.
     */
    public function test_admin_user_cannot_login_via_google_oauth(): void
    {
        User::factory()->create([
            'email' => 'admin@asrikost.com',
            'role' => 'admin',
        ]);

        $abstractUser = Mockery::mock('Laravel\Socialite\Two\User');
        $abstractUser->shouldReceive('getEmail')->andReturn('admin@asrikost.com');

        Socialite::shouldReceive('driver->stateless->user')->andReturn($abstractUser);

        $response = $this->get(route('auth.google.callback'));

        $response->assertRedirect(route('reservasi.login'));
        $response->assertSessionHasErrors(['email']);
        $this->assertGuest();
    }
```
- Arti: Menguji bahwa ketika seseorang masuk lewat Google memakai email yang terdaftar sebagai `admin`, controller menolaknya dan melempar balik ke `reservasi.login` dalam keadaan guest.
- Fungsi: Membuat user admin `admin@asrikost.com`, lalu membuat mock `Laravel\Socialite\Two\User` yang mengembalikan email tersebut pada `getEmail()`. Baris 28 memakai Law-of-Demeter chain stubbing milik Mockery (`driver->stateless->user`) pada facade `Socialite`. Setelah memanggil `GET auth.google.callback`, test mengecek redirect ke `reservasi.login`, error pada `email`, dan `assertGuest()`.
- Kegunaan: Memaksa akun admin hanya login menggunakan email dan kata sandi (plus mekanisme keamanan internal), bukan OAuth pihak ketiga.
- Manfaat & Dampak: Chain `driver->stateless->user` di baris 28 lebih ringkas daripada membuat mock provider terpisah, meskipun tidak memverifikasi argumen `'google'` pada `driver()`. Jika controller menghapus pemanggilan `stateless()`, mock ini akan gagal karena ekspektasi method chain tidak cocok.

#### Baris 37-58: Test user baru Google diarahkan ke halaman lengkapi profil
```php
    /**
     * Test new user registering via Google OAuth is redirected to profile completion when phone is temp.
     */
    public function test_new_google_user_redirected_to_profile_completion(): void
    {
        $abstractUser = Mockery::mock('Laravel\Socialite\Two\User');
        $abstractUser->shouldReceive('getEmail')->andReturn('newpenyewa@gmail.com');
        $abstractUser->shouldReceive('getName')->andReturn('Budi Santoso');

        Socialite::shouldReceive('driver->stateless->user')->andReturn($abstractUser);

        $response = $this->get(route('auth.google.callback'));

        $this->assertDatabaseHas('users', [
            'email' => 'newpenyewa@gmail.com',
            'role' => 'penyewa',
        ]);

        $response->assertRedirect(route('profil.complete'));
        $this->assertAuthenticated();
    }
}
```
- Arti: Menguji pendaftaran otomatis user baru yang baru pertama kali login menggunakan Google OAuth, lalu memastikan mereka langsung login dan diarahkan ke `profil.complete`.
- Fungsi: Memalsukan profil Google `newpenyewa@gmail.com` / `Budi Santoso`, memanggil `GET auth.google.callback` (tanpa session `socialite_login_from`, sehingga dianggap dari alur reservasi default), lalu mengecek record baru muncul di tabel `users` dengan `role => 'penyewa'`, redirect ke `profil.complete`, dan `assertAuthenticated()`.
- Kegunaan: Memastikan calon penyewa yang daftar lewat Google langsung diminta melengkapi nomor HP karena Google OAuth tidak menyediakan nomor HP.
- Manfaat & Dampak: Skenario di file ini tumpang tindih sebagian dengan `SocialiteLoginTest` yang lebih rinci; perhatikan apakah keduanya tetap perlu dipisah atau nanti disatukan agar tidak ganda saat refactor `SocialiteController`.

**Catatan Baris Kritis**
- Baris 18-35: Aturan larangan login OAuth untuk akun admin menutup jalur bypass autentikasi password admin.

---

## `tests/Feature/Auth/SocialiteLoginTest.php` (363 baris)

**Konteks File**
File ini adalah suite pengujian penuh untuk seluruh cabang alur login Google OAuth (`auth.google`, `auth.google.callback`) serta submit lengkapi profil (`profil.complete.store`). Berisi 10 method test plus `tearDown()`, file ini membedakan asal login lewat session `socialite_login_from` (`penyewa` vs `reservasi`), memvalidasi whitelist email di portal penyewa, auto-register di portal reservasi, prioritas `url.intended`, sampai redirect khusus penyewa yang punya reservasi `pending`.

### Bedah Per Baris / Blok Kode

#### Baris 1-23: Namespace, impor, deklarasi kelas, dan tearDown Mockery
```php
<?php

namespace Tests\Feature\Auth;

use App\Models\User;
use App\Models\Penyewa;
use App\Models\Kamar;
use App\Models\Reservasi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Socialite\Facades\Socialite;
use Laravel\Socialite\Two\User as SocialiteUser;
use Mockery;
use Tests\TestCase;

class SocialiteLoginTest extends TestCase
{
    use RefreshDatabase;

    protected function tearDown(): void
    {
        Mockery::close();
        parent::tearDown();
    }
```
- Arti: Mendeklarasikan `SocialiteLoginTest`, mengimpor empat model (`User`, `Penyewa`, `Kamar`, `Reservasi`), `RefreshDatabase`, facade `Socialite`, alias `SocialiteUser` untuk `Laravel\Socialite\Two\User`, dan `Mockery`. Method `tearDown()` menutup semua ekspektasi `Mockery` lalu memanggil `parent::tearDown()`.
- Fungsi: Menyiapkan kelas test dan memastikan setiap mock facade/objek dibersihkan setelah satu method selesai agar tidak bocor ke method berikutnya.
- Kegunaan: Menjaga isolasi pengujian OAuth yang memakai mock `GoogleProvider` dan `SocialiteUser` di hampir semua method.
- Manfaat & Dampak: Alias `SocialiteUser` mencegah bentrok nama dengan `App\Models\User`. Catatan kecil: di Laravel 11/12 `Mockery::close()` sebenarnya sudah dipanggil oleh `parent::tearDown()`, namun memanggilnya eksplisit di awal aman dan langsung memverifikasi ekspektasi `shouldReceive()`.

#### Baris 25-32: Test redirect awal ke halaman OAuth Google
```php
    public function test_google_redirect_returns_redirect(): void
    {
        $response = $this->get(route('auth.google'));
        
        // Ensure it attempts to redirect to Google
        $response->assertStatus(302);
        $this->assertStringContainsString('accounts.google.com', $response->headers->get('Location'));
    }
```
- Arti: Menguji bahwa klik tombol login Google (`route('auth.google')`) me-redirect browser ke domain `accounts.google.com`.
- Fungsi: Mengirim GET ke `auth.google` tanpa memalsukan `Socialite`, lalu mengecek status `302` dan header `Location` mengandung `accounts.google.com`.
- Kegunaan: Memverifikasi driver `google` di Laravel Socialite benar-benar terdaftar dan membentuk URL authorize Google.
- Manfaat & Dampak: Test ini tidak menghubungi server Google karena Socialite hanya merangkai URL string. Jika konfigurasi `services.google` rusak parah atau route `auth.google` hilang, test langsung gagal.

#### Baris 34-61: Setup penyewa aktif pada test login Google penyewa aktif
```php
    public function test_active_tenant_can_login_via_google_and_redirects_to_dashboard(): void
    {
        // 1. Create a user who is an active tenant
        $kamar = Kamar::create([
            'nomor_kamar' => '104',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'terisi',
        ]);

        $user = User::factory()->create([
            'email' => 'active.tenant@gmail.com',
            'role' => 'penyewa',
            'no_hp' => '081234567892',
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Rian',
            'no_wali' => '081111111111',
            'status' => 'aktif',
        ]);
```
- Arti: Bagian persiapan method `test_active_tenant_can_login_via_google_and_redirects_to_dashboard` yang membuat kamar `104`, user `active.tenant@gmail.com` dengan nomor HP asli (bukan `temp_`), dan record `Penyewa` aktif.
- Fungsi: Mengisi database dengan profil penghuni kost aktif yang datanya sudah lengkap.
- Kegunaan: Menyiapkan kondisi agar setelah login Google berhasil, user tidak dicegat ke halaman `profil.complete`, melainkan langsung menuju dashboard penyewa.
- Manfaat & Dampak: Jika `no_hp` dibiarkan berawalan `temp_`, skenario akan berbelok ke form lengkapi profil.

#### Baris 62-79: Mock GoogleProvider dan assertion login Google penyewa aktif
```php
        // 2. Mock Socialite response
        $googleUser = Mockery::mock(SocialiteUser::class);
        $googleUser->shouldReceive('getEmail')->andReturn('active.tenant@gmail.com');
        $googleUser->shouldReceive('getName')->andReturn('Active Tenant');

        $provider = Mockery::mock(\Laravel\Socialite\Two\GoogleProvider::class);
        $provider->shouldReceive('stateless')->andReturnSelf();
        $provider->shouldReceive('user')->andReturn($googleUser);

        Socialite::shouldReceive('driver')->with('google')->andReturn($provider);

        // 3. Call callback route
        $response = $this->get(route('auth.google.callback'));

        // 4. Verify assertion
        $this->assertAuthenticatedAs($user);
        $response->assertRedirect(route('penyewa.dashboard'));
    }
```
- Arti: Memalsukan objek `SocialiteUser` dan `GoogleProvider` secara eksplisit (termasuk memastikan argumen `driver('google')` dan pemanggilan `stateless()`), lalu memanggil callback dan mengecek hasil login.
- Fungsi: `Socialite::driver('google')->stateless()->user()` diarahkan mengembalikan `$googleUser`. GET ke `auth.google.callback` harus meloginkan `$user` dan mengarahkan ke `penyewa.dashboard`.
- Kegunaan: Memastikan penghuni aktif yang emailnya sudah terdaftar bisa langsung masuk ke dashboardnya lewat Google tanpa perlu isi ulang nomor HP.
- Manfaat & Dampak: Mocking eksplisit memakai `with('google')` lebih ketat dibanding `driver->stateless->user` di `SocialiteControllerTest`. Pola mock yang sama ini diulang di delapan method test berikutnya (peluang bagus untuk diekstrak ke helper private suatu saat).

#### Baris 81-109: Setup user dengan reservasi pending pada test login Google
```php
    public function test_pending_reservasi_user_can_login_via_google_and_redirects_to_reservation_dashboard(): void
    {
        // 1. Create a user who has a pending reservation
        $kamar = Kamar::create([
            'nomor_kamar' => '105',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'tersedia',
        ]);

        $user = User::factory()->create([
            'email' => 'pending.user@gmail.com',
            'role' => 'penyewa',
            'no_hp' => '081234567892',
        ]);

        Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => now()->toDateString(),
            'tanggal_selesai' => now()->addMonth()->toDateString(),
            'durasi' => 1,
            'total_harga' => 750000,
            'status' => 'pending',
        ]);
```
- Arti: Bagian persiapan method `test_pending_reservasi_user_can_login_via_google_and_redirects_to_reservation_dashboard` yang membuat user dengan nomor HP lengkap dan satu record `Reservasi` berstatus `pending`.
- Fungsi: Menyiapkan skenario calon penyewa yang sudah memesan kamar tetapi belum menjadi penghuni aktif.
- Kegunaan: Menguji cabang redirect cerdas di `SocialiteController` untuk pengguna yang masih punya transaksi reservasi menunggu pembayaran/verifikasi.
- Manfaat & Dampak: Status kamar dibuat `tersedia` dan durasi 1 bulan senilai Rp 750.000 mengikuti alur reservasi nyata sebelum dibayar.

#### Baris 110-127: Mock dan assertion redirect user reservasi pending
```php
        // 2. Mock Socialite response
        $googleUser = Mockery::mock(SocialiteUser::class);
        $googleUser->shouldReceive('getEmail')->andReturn('pending.user@gmail.com');
        $googleUser->shouldReceive('getName')->andReturn('Pending User');

        $provider = Mockery::mock(\Laravel\Socialite\Two\GoogleProvider::class);
        $provider->shouldReceive('stateless')->andReturnSelf();
        $provider->shouldReceive('user')->andReturn($googleUser);

        Socialite::shouldReceive('driver')->with('google')->andReturn($provider);

        // 3. Call callback route
        $response = $this->get(route('auth.google.callback'));

        // 4. Verify assertion
        $this->assertAuthenticatedAs($user);
        $response->assertRedirect(route('penyewa.reservasi.dashboard'));
    }
```
- Arti: Menjalankan callback Google untuk `pending.user@gmail.com` dan memastikan redirect menuju `penyewa.reservasi.dashboard`.
- Fungsi: Memalsukan `SocialiteUser` dan `GoogleProvider`, menembak `GET auth.google.callback`, lalu mengecek `assertAuthenticatedAs($user)` dan `assertRedirect(route('penyewa.reservasi.dashboard'))`.
- Kegunaan: Calon penyewa yang baru saja login lagi bisa langsung melihat status pembayaran reservasinya tanpa mencari-cari dari halaman landing.
- Manfaat & Dampak: Memastikan controller memeriksa keberadaan `Reservasi` pending sebelum jatuh ke redirect default `landing.index`.

#### Baris 129-154: Test admin ditolak login Google (asal default)
```php
    public function test_admin_cannot_login_via_google(): void
    {
        // 1. Create an admin user
        $admin = User::factory()->create([
            'email' => 'admin.house@gmail.com',
            'role' => 'admin',
        ]);

        // 2. Mock Socialite response
        $googleUser = Mockery::mock(SocialiteUser::class);
        $googleUser->shouldReceive('getEmail')->andReturn('admin.house@gmail.com');

        $provider = Mockery::mock(\Laravel\Socialite\Two\GoogleProvider::class);
        $provider->shouldReceive('stateless')->andReturnSelf();
        $provider->shouldReceive('user')->andReturn($googleUser);

        Socialite::shouldReceive('driver')->with('google')->andReturn($provider);

        // 3. Call callback route
        $response = $this->get(route('auth.google.callback'));

        // 4. Verify assertion
        $this->assertGuest();
        $response->assertRedirect(route('reservasi.login'));
        $response->assertSessionHasErrors('email');
    }
```
- Arti: Menguji penolakan login Google untuk akun `admin` ketika tidak ada penanda session `socialite_login_from`.
- Fungsi: Membuat user `admin`, memalsukan callback Google (perhatikan `getName()` tidak perlu di-stub karena controller menolak tepat setelah cek `getEmail()` dan menemukan role `admin`), lalu mengecek tetap `assertGuest()`, redirect ke `reservasi.login`, dan error session pada `email`.
- Kegunaan: Menjaga kebijakan keamanan bahwa akun admin tidak boleh login via OAuth Google.
- Manfaat & Dampak: Jika controller malah memanggil `getName()` sebelum mengecek role, Mockery akan langsung gagal dan memberi tahu bahwa urutan eksekusi berubah.

#### Baris 156-184: Test admin ditolak login Google dengan asal portal penyewa
```php
    public function test_admin_cannot_login_via_google_and_redirects_to_penyewa_login_if_origin_is_penyewa(): void
    {
        // 1. Create an admin user
        $admin = User::factory()->create([
            'email' => 'admin.house2@gmail.com',
            'role' => 'admin',
        ]);

        // Set session origin
        $this->withSession(['socialite_login_from' => 'penyewa']);

        // 2. Mock Socialite response
        $googleUser = Mockery::mock(SocialiteUser::class);
        $googleUser->shouldReceive('getEmail')->andReturn('admin.house2@gmail.com');

        $provider = Mockery::mock(\Laravel\Socialite\Two\GoogleProvider::class);
        $provider->shouldReceive('stateless')->andReturnSelf();
        $provider->shouldReceive('user')->andReturn($googleUser);

        Socialite::shouldReceive('driver')->with('google')->andReturn($provider);

        // 3. Call callback route
        $response = $this->get(route('auth.google.callback'));

        // 4. Verify redirection is to penyewa.login
        $this->assertGuest();
        $response->assertRedirect(route('penyewa.login'));
        $response->assertSessionHasErrors('email');
    }
```
- Arti: Menguji penolakan admin yang menekan tombol Google dari halaman login penyewa (`socialite_login_from => 'penyewa'`), sehingga diarahkan balik ke `penyewa.login` (bukan `reservasi.login`).
- Fungsi: Menyuntikkan session `['socialite_login_from' => 'penyewa']`, memanggil `GET auth.google.callback` dengan email admin, lalu memverifikasi `assertGuest()`, redirect ke `penyewa.login`, dan error pada `email`.
- Kegunaan: Mengembalikan pesan error ke halaman asal yang benar supaya user tidak bingung tiba-tiba pindah portal.
- Manfaat & Dampak: Memastikan flag session `socialite_login_from` benar-benar dibaca oleh helper redirect error di `SocialiteController`.

#### Baris 186-215: Test penyewa non-aktif ditolak login Google dari portal penyewa
```php
    public function test_non_active_tenant_cannot_login_via_google_at_penyewa_portal(): void
    {
        // 1. Create a user but NOT as an active tenant
        $user = User::factory()->create([
            'email' => 'inactive.tenant@gmail.com',
            'role' => 'penyewa',
        ]);

        // Set session origin
        $this->withSession(['socialite_login_from' => 'penyewa']);

        // 2. Mock Socialite response
        $googleUser = Mockery::mock(SocialiteUser::class);
        $googleUser->shouldReceive('getEmail')->andReturn('inactive.tenant@gmail.com');
        $googleUser->shouldReceive('getName')->andReturn('Inactive Tenant');

        $provider = Mockery::mock(\Laravel\Socialite\Two\GoogleProvider::class);
        $provider->shouldReceive('stateless')->andReturnSelf();
        $provider->shouldReceive('user')->andReturn($googleUser);

        Socialite::shouldReceive('driver')->with('google')->andReturn($provider);

        // 3. Call callback route
        $response = $this->get(route('auth.google.callback'));

        // 4. Verify redirection is to penyewa.login with error
        $this->assertGuest();
        $response->assertRedirect(route('penyewa.login'));
        $response->assertSessionHasErrors('email');
    }
```
- Arti: Menguji bahwa akun `penyewa` yang sudah terdaftar di tabel `users` tetapi tidak memiliki record `Penyewa` berstatus `aktif` tetap ditolak jika login Google dari portal penyewa.
- Fungsi: Menyetel `socialite_login_from => 'penyewa'`, memanggil callback dengan email `inactive.tenant@gmail.com`, lalu memastikan `assertGuest()`, redirect ke `penyewa.login`, dan ada error `email`.
- Kegunaan: Menjaga konsistensi aturan portal penyewa antara login form biasa (`AuthenticationTest`) dan login Google OAuth.
- Manfaat & Dampak: Mencegah calon penyewa memakai tombol Google sebagai jalan pintas untuk masuk ke portal penyewa sebelum check-in.

#### Baris 218-267: Test login Google penyewa aktif menghormati url.intended
```php
    public function test_active_tenant_can_login_via_google_and_respects_intended_url(): void
    {
        // 1. Create active tenant
        $kamar = Kamar::create([
            'nomor_kamar' => '106',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'terisi',
        ]);

        $user = User::factory()->create([
            'email' => 'active.intended@gmail.com',
            'role' => 'penyewa',
            'no_hp' => '081234567892',
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123457',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Rian',
            'no_wali' => '081111111111',
            'status' => 'aktif',
        ]);

        // Set intended url
        $targetUrl = route('penyewa.tagihan.index');
        $this->withSession(['url.intended' => $targetUrl]);

        // 2. Mock Socialite response
        $googleUser = Mockery::mock(SocialiteUser::class);
        $googleUser->shouldReceive('getEmail')->andReturn('active.intended@gmail.com');
        $googleUser->shouldReceive('getName')->andReturn('Active Intended');

        $provider = Mockery::mock(\Laravel\Socialite\Two\GoogleProvider::class);
        $provider->shouldReceive('stateless')->andReturnSelf();
        $provider->shouldReceive('user')->andReturn($googleUser);

        Socialite::shouldReceive('driver')->with('google')->andReturn($provider);

        // 3. Call callback route
        $response = $this->get(route('auth.google.callback'));

        // 4. Verify redirect goes to the intended tenant route
        $this->assertAuthenticatedAs($user);
        $response->assertRedirect($targetUrl);
    }
```
- Arti: Menguji bahwa ketika session menyimpan `url.intended` menuju halaman daftar tagihan penyewa, login Google penyewa aktif mengarahkan langsung ke halaman tagihan tersebut, bukan ke `penyewa.dashboard`.
- Fungsi: Menyiapkan penyewa aktif, menyetel `url.intended` ke `route('penyewa.tagihan.index')`, menjalankan callback Google, lalu memastikan user login dan diarahkan ke `$targetUrl`.
- Kegunaan: Sangat berguna ketika penyewa mengklik tombol "Bayar Tagihan" dari email notifikasi saat sesi browsernya sudah habis lalu login memakai Google.
- Manfaat & Dampak: Membuktikan `SocialiteController` menggunakan `redirect()->intended(...)` dengan benar setelah autentikasi penyewa aktif.

#### Baris 269-305: Test submit form lengkapi profil penyewa aktif redirect ke dashboard penyewa
```php
    public function test_active_tenant_profile_complete_redirects_to_tenant_dashboard(): void
    {
        // 1. Create user who is active tenant but has temporary/missing phone number
        $kamar = Kamar::create([
            'nomor_kamar' => '107',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'terisi',
        ]);

        $user = User::factory()->create([
            'email' => 'temp.profile@gmail.com',
            'role' => 'penyewa',
            'no_hp' => 'temp_123',
        ]);

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '1234567890123459',
            'tanggal_masuk' => now()->toDateString(),
            'nama_wali' => 'Wali Rian',
            'no_wali' => '081111111111',
            'status' => 'aktif',
        ]);

        // 2. Submit form to complete profile
        $response = $this->actingAs($user)->post(route('profil.complete.store'), [
            'no_hp' => '089999999999',
        ]);

        // 3. Verify it redirects to penyewa.dashboard
        $response->assertRedirect(route('penyewa.dashboard'));
        $this->assertEquals('089999999999', $user->fresh()->no_hp);
    }
```
- Arti: Menguji tahap lanjutan setelah login Google, yaitu saat penyewa aktif yang masih punya `no_hp => 'temp_123'` mengisi nomor HP asli di form `profil.complete.store`.
- Fungsi: Mengirim POST `no_hp => '089999999999'` sebagai `$user`, lalu mengecek redirect ke `penyewa.dashboard` dan kolom `no_hp` di database berubah menjadi `'089999999999'`.
- Kegunaan: Memastikan penghuni aktif yang baru melengkapi nomor HP langsung masuk ke dashboard penghuni, bukan terlempar ke landing page calon penyewa.
- Manfaat & Dampak: Melengkapi cakupan end-to-end antara `SocialiteController` dan handler kelengkapan profil.

#### Baris 309-332: Test email Google tidak terdaftar diblokir di portal penyewa (whitelist)
```php
    public function test_non_whitelisted_google_email_is_blocked_at_penyewa_portal_and_redirects_with_error(): void
    {
        // Set session origin
        $this->withSession(['socialite_login_from' => 'penyewa']);

        // Mock Socialite response with an email not in the DB
        $googleUser = Mockery::mock(SocialiteUser::class);
        $googleUser->shouldReceive('getEmail')->andReturn('unregistered.stranger@gmail.com');
        $googleUser->shouldReceive('getName')->andReturn('Stranger');

        $provider = Mockery::mock(\Laravel\Socialite\Two\GoogleProvider::class);
        $provider->shouldReceive('stateless')->andReturnSelf();
        $provider->shouldReceive('user')->andReturn($googleUser);

        Socialite::shouldReceive('driver')->with('google')->andReturn($provider);

        // Call callback route
        $response = $this->get(route('auth.google.callback'));

        // Verify redirection and check that guest remains unauthenticated (whitelist block)
        $this->assertGuest();
        $response->assertRedirect(route('penyewa.login'));
        $response->assertSessionHasErrors('email');
    }
```
- Arti: Menguji aturan whitelist di portal penyewa: email Google yang belum ada sama sekali di database (`unregistered.stranger@gmail.com`) tidak boleh otomatis dibuatkan akun dan harus ditolak.
- Fungsi: Menyetel `socialite_login_from => 'penyewa'`, menjalankan callback Google dengan email asing, lalu mengecek `assertGuest()`, redirect ke `penyewa.login`, dan error session pada `email`.
- Kegunaan: Portal penyewa khusus bagi penghuni yang memang sudah punya akun; mencegah orang luar membuat akun spam lewat tombol Google di `/penyewa/login`.
- Manfaat & Dampak: Akan lebih ketat lagi jika ditambah `$this->assertDatabaseMissing('users', ['email' => 'unregistered.stranger@gmail.com'])` untuk memastikan tidak ada baris yatim yang sempat tersimpan sebelum di-redirect.

#### Baris 334-363: Test email Google tidak terdaftar otomatis terdaftar di portal reservasi
```php
    public function test_non_registered_google_email_is_automatically_registered_and_redirects_to_profile_complete(): void
    {
        // Set session origin to guest/reservasi
        $this->withSession(['socialite_login_from' => 'reservasi']);

        // Mock Socialite response with an email not in the DB
        $googleUser = Mockery::mock(SocialiteUser::class);
        $googleUser->shouldReceive('getEmail')->andReturn('unregistered.newbie@gmail.com');
        $googleUser->shouldReceive('getName')->andReturn('Newbie Guest');

        $provider = Mockery::mock(\Laravel\Socialite\Two\GoogleProvider::class);
        $provider->shouldReceive('stateless')->andReturnSelf();
        $provider->shouldReceive('user')->andReturn($googleUser);

        Socialite::shouldReceive('driver')->with('google')->andReturn($provider);

        // Call callback route
        $response = $this->get(route('auth.google.callback'));

        // Verify that a new user was created
        $user = User::where('email', 'unregistered.newbie@gmail.com')->first();
        $this->assertNotNull($user);
        $this->assertEquals('penyewa', $user->role);
        $this->assertTrue(str_starts_with($user->no_hp, 'temp_'));

        // Verify redirection and authentication
        $this->assertAuthenticatedAs($user);
        $response->assertRedirect(route('profil.complete'));
    }
}
```
- Arti: Kebalikan dari method sebelumnya: ketika email Google baru masuk dari portal reservasi (`socialite_login_from => 'reservasi'`), sistem otomatis mendaftarkan user baru dengan `no_hp` berawalan `temp_`, meloginkannya, lalu mengarahkan ke `profil.complete`.
- Fungsi: Menjalankan callback Google untuk `unregistered.newbie@gmail.com`, lalu mengecek di database bahwa `$user` tercipta, `role === 'penyewa'`, `str_starts_with($user->no_hp, 'temp_')` bernilai `true`, user terautentikasi, dan redirect mengarah ke `profil.complete`.
- Kegunaan: Mempermudah onboarding calon penyewa baru di halaman reservasi cukup satu klik dengan akun Google.
- Manfaat & Dampak: Assertion `str_starts_with($user->no_hp, 'temp_')` menjaga kontrak konvensi placeholder nomor HP yang juga dipakai oleh `User::getDisplayNoHpAttribute()` dan middleware pengarah ke `profil.complete`.

**Catatan Baris Kritis**
- Baris 68 (dan semua stub `stateless()`): Menandakan controller memakai `Socialite::driver('google')->stateless()`. Perlu disadari bahwa mode `stateless()` menonaktifkan pengecekan parameter `state` OAuth CSRF bawaan Socialite.
- Baris 129-215 dan 309-332: Seluruh gerbang keamanan OAuth (blokir admin, blokir penyewa non-aktif, blokir email asing di portal penyewa) sangat bergantung pada nilai session `socialite_login_from` dan cek role/status.
- Baris 309-332: Belum ada `assertDatabaseMissing('users', ...)` untuk memastikan controller tidak telanjur menyisipkan user baru sebelum memblokirnya.

---

## `tests/Feature/Components/AuthComponentsTest.php` (55 baris)

**Konteks File**
File ini menguji dua komponen Blade autentikasi yang dipakai ulang di halaman login dan registrasi (`<x-auth.google-button />` dan `<x-auth.password-input />`). Pengujian dilakukan langsung menggunakan helper `$this->blade(...)` milik Laravel tanpa perlu menyentuh database atau melakukan full HTTP request.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Components;

use Tests\TestCase;
use PHPUnit\Framework\Attributes\Test;
use Illuminate\Support\ViewErrorBag;
use Illuminate\Support\MessageBag;

class AuthComponentsTest extends TestCase
{
```
- Arti: Mendeklarasikan `AuthComponentsTest` di namespace `Tests\Feature\Components`, mengimpor `TestCase`, atribut `#[Test]`, serta `ViewErrorBag` dan `MessageBag` untuk menyimulasikan error validasi di view.
- Fungsi: Menyiapkan kelas test komponen Blade tanpa trait `RefreshDatabase` karena tidak ada query database yang dijalankan.
- Kegunaan: Mempercepat eksekusi suite test saat memverifikasi tampilan dan pewarisan atribut komponen UI auth.
- Manfaat & Dampak: Tidak memakai `RefreshDatabase` menghindarkan overhead migrasi yang tidak perlu.

#### Baris 12-19: Test render default tombol Google OAuth
```php
    #[Test]
    public function google_button_renders_with_route_or_fallback_without_error(): void
    {
        $view = $this->blade('<x-auth.google-button />');

        $view->assertSee('Masuk dengan Google');
        $view->assertSee('data-testid="btn-google-oauth"', false);
    }
```
- Arti: Menguji bahwa `<x-auth.google-button />` bisa dirender tanpa prop tambahan, menampilkan teks `Masuk dengan Google` dan atribut `data-testid="btn-google-oauth"`.
- Fungsi: `$this->blade(...)` mengompilasi dan merender potongan Blade menjadi objek `TestView`. Argumen kedua `false` pada `assertSee('data-testid="btn-google-oauth"', false)` mematikan HTML escaping (`e()`) agar tanda kutip ganda `"` dicocokkan apa adanya terhadap markup HTML.
- Kegunaan: Memastikan tombol Google siap dipakai dengan konfigurasi default di halaman login mana pun sekaligus menjaga selector `data-testid` yang biasa dipakai test E2E.
- Manfaat & Dampak: Tanpa argumen `false`, Laravel akan mencari `&quot;` sehingga assertion atribut HTML selalu gagal meski markup-nya benar.

#### Baris 21-29: Test tombol Google dengan custom route dan atribut tambahan
```php
    #[Test]
    public function google_button_accepts_custom_route_and_attributes(): void
    {
        $view = $this->blade('<x-auth.google-button route="https://example.com/oauth/google" target="_blank" rel="noopener" />');

        $view->assertSee('href="https://example.com/oauth/google"', false);
        $view->assertSee('target="_blank"', false);
        $view->assertSee('rel="noopener"', false);
    }
```
- Arti: Menguji bahwa prop `route` masuk ke atribut `href`, sedangkan atribut HTML ekstra (`target` dan `rel`) ikut diteruskan lewat `{{ $attributes }}`.
- Fungsi: Merender tombol dengan `route`, `target="_blank"`, dan `rel="noopener"`, lalu memverifikasi ketiga atribut muncul di HTML hasil render dengan escaping dimatikan (`false`).
- Kegunaan: Memberi fleksibilitas saat tombol Google perlu mengarah ke URL kustom (misalnya membawa query `from=penyewa`) atau atribut keamanan tab baru `rel="noopener"`.
- Manfaat & Dampak: Menjamin komponen tidak membuang atribut tambahan secara diam-diam saat di-refactor.

#### Baris 31-41: Test render input password dengan forwarding atribut
```php
    #[Test]
    public function password_input_renders_correctly_with_attributes_forwarding(): void
    {
        $view = $this->blade('<x-auth.password-input name="password_confirmation" label="Konfirmasi Kata Sandi" wire:model="confirmPassword" autofocus />');

        $view->assertSee('Konfirmasi Kata Sandi');
        $view->assertSee('name="password_confirmation"', false);
        $view->assertSee('wire:model="confirmPassword"', false);
        $view->assertSee('autofocus', false);
        $view->assertSee('type="password"', false);
    }
```
- Arti: Menguji bahwa `<x-auth.password-input>` merender label, `name`, `type="password"`, serta meneruskan atribut kustom seperti `wire:model` dan `autofocus`.
- Fungsi: Mengompilasi komponen dengan empat atribut, lalu memeriksa lima bagian output HTML-nya (teks label dengan escaping aktif, empat atribut dengan escaping dimatikan).
- Kegunaan: Dipakai di semua form login, registrasi, ganti password, dan reset password agar input sandi (biasanya lengkap dengan toggle show/hide) tetap seragam.
- Manfaat & Dampak: Pengecekan `type="password"` memastikan teks sandi default tersembunyi, dan pengecekan `wire:model` / `autofocus` memastikan `$attributes->merge(...)` pada komponen Blade tetap terpasang.

#### Baris 43-55: Test input password menampilkan pesan error validasi
```php
    #[Test]
    public function password_input_displays_validation_errors_when_present(): void
    {
        $errors = new ViewErrorBag();
        $messages = new MessageBag(['password' => ['Kata sandi wajib diisi.']]);
        $errors->put('default', $messages);
        view()->share('errors', $errors);

        $view = $this->blade('<x-auth.password-input name="password" />');

        $view->assertSee('Kata sandi wajib diisi.');
    }
}
```
- Arti: Menguji bahwa komponen `<x-auth.password-input name="password" />` otomatis menampilkan pesan error validasi ketika `ViewErrorBag` memuat error untuk key `password`.
- Fungsi: Karena `$this->blade()` tidak melewati middleware `ShareErrorsFromSession`, test membangun `ViewErrorBag` berisi `MessageBag` pada bag `'default'` lalu membagikannya ke view factory lewat `view()->share('errors', $errors)`. Setelah itu komponen dirender dan pesan `'Kata sandi wajib diisi.'` dicek kemunculannya.
- Kegunaan: Memastikan direktif `@error($name)` di dalam komponen input password menampilkan feedback validasi ke pengguna.
- Manfaat & Dampak: Catatan kecil, karena `view()->share()` mengubah state global view factory pada instance aplikasi, di test berikutnya aman karena Laravel me-refresh container tiap test method. Namun pastikan jika nanti komponen ini dipakai di dalam form dengan error bag khusus seperti `updatePassword`, ada test tambahan untuk bag tersebut.

**Catatan Baris Kritis**
- File ini murni pengujian rendering komponen Blade (tidak menyentuh database, autentikasi, atau pembayaran) tanpa jalur keamanan kritis, selain memastikan `type="password"` dan `rel="noopener"` tidak hilang saat refactor UI.

---

## `tests/Feature/Mail/EmailTemplateTest.php` (135 baris)

**Konteks File**
File ini menguji rendering mailable (`TagihanBulanMail` dan `NotificationMail`) serta lima template email Blade di folder `resources/views/emails/`. Fokusnya ada tiga: memastikan data tagihan lengkap terformat rapi di email tagihan baru, memverifikasi mode `reminder` (fallback default) vs `denda` di template pengingat tagihan, dan memastikan seluruh template email aman dirender meski datanya kosong (tidak memicu `Undefined variable`).

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Mail;

use App\Mail\NotificationMail;
use App\Mail\TagihanBulanMail;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;

class EmailTemplateTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `EmailTemplateTest` di namespace `Tests\Feature\Mail`, mengimpor dua mailable (`NotificationMail`, `TagihanBulanMail`), empat model (`Kamar`, `Penyewa`, `Tagihan`, `User`), trait `RefreshDatabase`, dan atribut `#[Test]`.
- Fungsi: Menyiapkan lingkungan feature test dengan database bersih untuk membuat objek `Tagihan` beserta relasinya pada test pertama.
- Kegunaan: Menguji tampilan HTML email yang dikirim ke penyewa tanpa mengirim paket SMTP sungguhan.
- Manfaat & Dampak: Mencegah error template Blade yang sering baru ketahuan saat cron job tagihan jalan di tengah malam di produksi.

#### Baris 19-50: Setup user, kamar, dan penyewa pada test email tagihan baru
```php
    #[Test]
    public function tagihan_baru_mail_renders_correctly_with_full_data(): void
    {
        $user = User::create([
            'nama' => 'Budi Santoso',
            'email' => 'budi@example.com',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'tipe' => 'Standard',
            'harga_bulan' => 1500000,
            'status' => 'terisi',
            'luas_m2' => 16,
            'lantai' => 1,
            'deskripsi' => 'Kamar nyaman',
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '3301234567890001',
            'no_hp' => '08123456789',
            'no_wali' => '08987654321',
            'nama_wali' => 'Wali Budi',
            'pekerjaan' => 'Swasta',
            'tanggal_masuk' => now(),
            'status' => 'aktif',
        ]);
```
- Arti: Bagian persiapan method `tagihan_baru_mail_renders_correctly_with_full_data` yang menyusun data `User` (`Budi Santoso`), `Kamar` (`102`), dan `Penyewa`.
- Fungsi: Menyisipkan tiga baris induk ke database testing agar relasi `$tagihan->penyewa->user` dan `$tagihan->penyewa->kamar` bisa diakses oleh template email.
- Kegunaan: Menyuplai nama penyewa dan nomor kamar yang akan dicetak di dalam isi email tagihan.
- Manfaat & Dampak: Menjaga data realistis lengkap; jika salah satu relasi di-lazy load atau di-eager load oleh `TagihanBulanMail`, semuanya tersedia di DB.

#### Baris 51-70: Pembuatan tagihan dan assertion render TagihanBulanMail
```php
        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'INV-2026-001',
            'nominal_pokok' => 1500000,
            'nominal_denda' => 0,
            'nominal_total' => 1500000,
            'periode_bulan' => 8,
            'periode_tahun' => 2026,
            'tanggal_tagihan' => now(),
            'tanggal_jatuh_tempo' => now()->addDays(5),
            'status' => 'pending',
        ]);

        $mailable = new TagihanBulanMail($tagihan);

        $mailable->assertSeeInHtml('Halo, Budi Santoso');
        $mailable->assertSeeInHtml('No. 102');
        $mailable->assertSeeInHtml('#INV-2026-001');
        $mailable->assertSeeInHtml('Rp 1.500.000');
    }
```
- Arti: Membuat record `Tagihan` periode Agustus 2026 senilai Rp 1.500.000, membungkusnya ke `new TagihanBulanMail($tagihan)`, lalu memverifikasi isi HTML-nya.
- Fungsi: Method bawaan `Mailable::assertSeeInHtml()` merender HTML email dan mengecek kemunculan sapaan `Halo, Budi Santoso`, nomor kamar `No. 102`, nomor invoice `#INV-2026-001`, dan nominal terformat `Rp 1.500.000`.
- Kegunaan: Memastikan template email tagihan bulanan tidak salah format mata uang atau salah baca relasi Eloquent.
- Manfaat & Dampak: Jika `number_format()` di Blade berubah pemisah ribuannya atau properti `$tagihan` lupa di-public-kan di `TagihanBulanMail`, test ini langsung gagal.

#### Baris 72-92: Test mode fallback default pada email pengingat tagihan
```php
    #[Test]
    public function tagihan_reminder_mail_defaults_safely_to_reminder_mode(): void
    {
        $mailable = new NotificationMail(
            mailSubject: 'Pengingat Tagihan',
            viewName: 'emails.tagihan-reminder',
            viewData: [
                'namaPenyewa' => 'Siti',
                'nomorKamar' => 'A-01',
                'periodeSewa' => '08/2026',
                'nominalPokokFormatted' => 'Rp 1.000.000',
                'urlTagihan' => 'https://example.com/pay',
                // type disengaja tidak diisi untuk menguji fallback
            ]
        );

        $html = $mailable->render();

        $this->assertStringContainsString('PENGINGAT MASA KERINGANAN', $html);
        $this->assertStringNotContainsString('DENDA KETERLAMBATAN DIBERLAKUKAN', $html);
    }
```
- Arti: Menguji bahwa ketika `NotificationMail` dipanggil dengan view `emails.tagihan-reminder` tanpa mengirim key `type`, template otomatis jatuh ke mode pengingat biasa, bukan mode denda.
- Fungsi: Menginstansiasi `NotificationMail` memakai named arguments PHP 8 (`mailSubject`, `viewName`, `viewData`), memanggil `$mailable->render()`, lalu memeriksa string `PENGINGAT MASA KERINGANAN` ada dan `DENDA KETERLAMBATAN DIBERLAKUKAN` tidak ada.
- Kegunaan: Melindungi penyewa agar tidak kaget menerima email bernada ancaman denda bila pemanggil mailable lupa menyertakan parameter `type`.
- Manfaat & Dampak: Ini menguji fail-safe default (`($type ?? 'reminder') === 'denda'`). Jika kondisi di Blade terbalik (misalnya `if ($type !== 'reminder')` sehingga `null` dianggap denda), test langsung menangkapnya.

#### Baris 94-116: Test mode denda pada email pengingat tagihan
```php
    #[Test]
    public function tagihan_reminder_mail_renders_denda_mode_when_type_is_denda(): void
    {
        $mailable = new NotificationMail(
            mailSubject: 'Penegakan Denda',
            viewName: 'emails.tagihan-reminder',
            viewData: [
                'type' => 'denda',
                'namaPenyewa' => 'Siti',
                'nomorKamar' => 'A-01',
                'periodeSewa' => '08/2026',
                'nominalPokokFormatted' => 'Rp 1.000.000',
                'nominalDendaFormatted' => 'Rp 50.000',
                'nominalTotalFormatted' => 'Rp 1.050.000',
                'urlTagihan' => 'https://example.com/pay',
            ]
        );

        $html = $mailable->render();

        $this->assertStringContainsString('DENDA KETERLAMBATAN DIBERLAKUKAN', $html);
        $this->assertStringContainsString('Denda Keterlambatan (5%)', $html);
    }
```
- Arti: Menguji cabang `type => 'denda'` pada view `emails.tagihan-reminder` agar menampilkan banner denda dan baris label `Denda Keterlambatan (5%)`.
- Fungsi: Merender `NotificationMail` dengan `type => 'denda'` serta nominal pokok, denda, dan total yang sudah diformat, lalu memeriksa kedua teks penegakan denda muncul di HTML.
- Kegunaan: Memastikan email penagihan bagi penyewa yang melewati masa tenggang benar-benar menampilkan pemberitahuan denda 5%.
- Manfaat & Dampak: Pasangan langsung dari test sebelumnya; kedua cabang tampilan template `emails.tagihan-reminder` sama-sama teruji.

#### Baris 118-135: Test seluruh view email aman dirender tanpa data
```php
    #[Test]
    public function email_views_render_safely_with_empty_data(): void
    {
        $views = [
            'emails.broadcast-kustom',
            'emails.pembayaran-sukses',
            'emails.reset-password',
            'emails.tagihan-baru',
            'emails.tagihan-reminder',
        ];

        foreach ($views as $view) {
            $html = view($view)->render();
            $this->assertNotEmpty($html);
        }
    }
}
```
- Arti: Melakukan loop pada lima view email (`broadcast-kustom`, `pembayaran-sukses`, `reset-password`, `tagihan-baru`, `tagihan-reminder`), merendernya tanpa variabel apa pun, dan memastikan hasilnya bukan string kosong (serta tidak melempar exception PHP).
- Fungsi: `view($view)->render()` mengeksekusi template Blade dengan array data kosong `[]`. Jika ada satu saja variabel tanpa null coalescing (`{{ $nama }}` tanpa `?? ''`), PHP/Laravel akan melempar `ErrorException: Undefined variable` dan menggagalkan test.
- Kegunaan: Menjaga defensiveness semua template email agar preview route, fitur broadcast kustom, atau antrean queue dengan payload parsial tidak meledak.
- Manfaat & Dampak: Satu loop pendek yang melindungi lima file Blade sekaligus dari crash variabel kosong.

**Catatan Baris Kritis**
- Baris 73-116: Membedakan mode pengingat masa keringanan dan penegakan denda 5%. Kesalahan logika di template ini tidak mengubah nominal di database, tetapi bisa memicu komplain penyewa jika email denda terkirim padahal belum jatuh denda.

---

## `tests/Feature/Providers/AppServiceProviderTest.php` (47 baris)

**Konteks File**
File ini menguji dua konfigurasi infrastruktur yang didaftarkan di `App\Providers\AppServiceProvider`: binding dependency injection `PdfGeneratorInterface` ke `DompdfGenerator`, serta konfigurasi rate limiter `GUEST_CHAT_LIMITER` untuk fitur chat tamu (`/api/chat`) yang membedakan admin (tanpa batas) dan tamu (30 request per jendela waktu berdasarkan hash SHA-256 cookie `guest_chat_token`).

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature\Providers;

use Tests\TestCase;
use App\Services\PdfGeneratorInterface;
use App\Services\DompdfGenerator;
use App\Providers\AppServiceProvider;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;
use App\Models\User;

class AppServiceProviderTest extends TestCase
{
```
- Arti: Mendeklarasikan `AppServiceProviderTest` di namespace `Tests\Feature\Providers`, mengimpor kontrak dan implementasi PDF generator, `AppServiceProvider`, kelas `Limit`, `Request`, facade `RateLimiter`, dan model `User`.
- Fungsi: Menyiapkan pengujian container binding dan rate limiter tanpa `RefreshDatabase` karena tidak ada operasi tulis database (baris 25 nanti memakai `factory()->make()`, bukan `create()`).
- Kegunaan: Memverifikasi kontrak registrasi layanan inti saat aplikasi boot.
- Manfaat & Dampak: Eksekusi sangat cepat karena semua pengecekan berjalan di memori.

#### Baris 16-21: Test binding PdfGeneratorInterface ke DompdfGenerator
```php
    public function test_pdf_generator_interface_is_bound_to_dompdf_generator(): void
    {
        $instance = $this->app->make(PdfGeneratorInterface::class);

        $this->assertInstanceOf(DompdfGenerator::class, $instance);
    }
```
- Arti: Menguji bahwa ketika kode aplikasi meminta `PdfGeneratorInterface` dari service container Laravel, container mengembalikan instance `DompdfGenerator`.
- Fungsi: Memanggil `$this->app->make(PdfGeneratorInterface::class)` lalu mengecek tipe objek hasil resolve memakai `assertInstanceOf(DompdfGenerator::class, $instance)`.
- Kegunaan: Fitur cetak kuitansi/invoice atau laporan PDF bergantung pada interface ini agar implementasi PDF mudah ditukar atau di-mock saat testing.
- Manfaat & Dampak: Jika baris `$this->app->bind(...)` di `AppServiceProvider::register()` tidak sengaja terhapus, setiap controller yang menginjeksi `PdfGeneratorInterface` akan langsung melempar `BindingResolutionException` (`Target interface is not instantiable`). Test ini mencegahnya sebelum deploy.

#### Baris 23-34: Test rate limiter chat tamu memberi akses tanpa batas ke admin
```php
    public function test_guest_chat_rate_limiter_allows_unlimited_for_admin(): void
    {
        $admin = User::factory()->make(['role' => 'admin']);
        $request = Request::create('/api/chat', 'POST');
        $request->setUserResolver(fn () => $admin);

        $limiterCallback = RateLimiter::limiter(AppServiceProvider::GUEST_CHAT_LIMITER);
        $result = $limiterCallback($request);

        $this->assertInstanceOf(Limit::class, $result);
        $this->assertEquals(PHP_INT_MAX, $result->maxAttempts);
    }
```
- Arti: Menguji bahwa rate limiter `GUEST_CHAT_LIMITER` mengembalikan `Limit::none()` (yang di Laravel memiliki `maxAttempts === PHP_INT_MAX`) ketika request berasal dari user `admin`.
- Fungsi: Membuat objek `User` admin di memori lewat `make()`, membuat objek `Request::create('/api/chat', 'POST')`, dan memasang user resolver `fn () => $admin` agar `$request->user()` mengembalikan admin tersebut. Lalu test mengambil closure limiter dari `RateLimiter::limiter(AppServiceProvider::GUEST_CHAT_LIMITER)`, mengeksekusinya dengan `$request`, dan memeriksa hasilnya instance `Limit` dengan `maxAttempts === PHP_INT_MAX`.
- Kegunaan: Admin yang sedang membalas banyak pesan chat penghuni/tamu secara cepat tidak boleh terkena blokir `429 Too Many Requests`.
- Manfaat & Dampak: Memanggil closure limiter secara langsung memverifikasi konfigurasi throttle tanpa perlu mengirim ribuan request sungguhan. Pemakaian `PHP_INT_MAX` sedikit bergantung pada detail internal `Limit::none()` milik Laravel, yang saat ini memang memakai `PHP_INT_MAX`.

#### Baris 36-47: Test rate limiter chat tamu membatasi guest 30 request per token
```php
    public function test_guest_chat_rate_limiter_limits_guest_user(): void
    {
        $request = Request::create('/api/chat', 'POST', [], ['guest_chat_token' => 'sample-token-123']);

        $limiterCallback = RateLimiter::limiter(AppServiceProvider::GUEST_CHAT_LIMITER);
        $result = $limiterCallback($request);

        $this->assertInstanceOf(Limit::class, $result);
        $this->assertEquals(30, $result->maxAttempts);
        $this->assertEquals(hash('sha256', 'sample-token-123'), $result->key);
    }
}
```
- Arti: Menguji bahwa pengunjung tamu (tanpa user login) dibatasi maksimal `30` request per jendela waktu, dengan kunci bucket rate limiter berupa hash SHA-256 dari cookie `guest_chat_token`.
- Fungsi: Argumen keempat `Request::create($uri, $method, $parameters, $cookies)` diisi `['guest_chat_token' => 'sample-token-123']` (bukan query/body, melainkan cookie). Setelah closure limiter dipanggil, test memeriksa `$result->maxAttempts === 30` dan `$result->key === hash('sha256', 'sample-token-123')`.
- Kegunaan: Mencegah spam pesan di widget live chat landing page sekaligus menjaga agar token cookie mentah tidak disimpan sebagai key cache plaintext di Redis/database/file cache.
- Manfaat & Dampak: Hashing token dengan SHA-256 juga melindungi panjang dan karakter key cache dari manipulasi cookie aneh oleh klien. Catatan kecil: test ini belum menguji fallback key (misalnya ke `$request->ip()`) ketika tamu mengirim request tanpa cookie `guest_chat_token` sama sekali.

**Catatan Baris Kritis**
- Baris 23-46: Mengawal batas anti-spam endpoint `/api/chat`. Jika kondisi cek admin terlalu longgar (misalnya mengecek `if ($request->user())` tanpa `role === 'admin'`), atau jika fallback ketika cookie `guest_chat_token` kosong menghasilkan key kosong/konstan, fitur rate limiting bisa dibypass atau malah membuat semua tamu berbagi satu kuota 30 request.
