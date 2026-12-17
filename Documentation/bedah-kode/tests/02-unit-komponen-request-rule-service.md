[Kembali ke indeks master tests/](../kode-tests.md)

# Bedah kode `tests/` klaster 02: unit test komponen, request, rule, dan service

Klaster ini memuat 20 file unit test di bawah subfolder `tests/Unit/` milik proyek `asri-boarding-house`. Cakupannya meluas ke sembilan lapisan aplikasi: Blade view component, view composer, event, listener, mailable, notifikasi reset password, form request, custom validation rule, hingga service domain. Hampir semua test di sini menguji kontrak kelas secara terisolasi lewat objek in-memory, Mockery, atau `RefreshDatabase`, sehingga bug di satu unit bisa ketahuan lebih cepat sebelum menyentuh alur HTTP end-to-end.

## `tests/Unit/Components/LayoutComponentsTest.php` (140 baris)

**Konteks File**
File ini menguji dua komponen layout Blade utama aplikasi, yaitu `App\View\Components\AppLayout` dan `App\View\Components\GuestLayout`, yang dipakai sebagai pembungkus halaman admin, penyewa, autentikasi, serta landing publik. PHPUnit menjalankan kelas ini secara mandiri tanpa menyentuh database karena seluruh instance `User`, `Penyewa`, `Request`, dan `Route` dirakit langsung di memori.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, daftar import, dan deklarasi kelas
```php
<?php

namespace Tests\Unit\Components;

use App\Models\Penyewa;
use App\Models\User;
use App\View\Components\AppLayout;
use App\View\Components\GuestLayout;
use Illuminate\Http\Request;
use Illuminate\Routing\Route;
use Illuminate\Support\Facades\Auth;
use Tests\TestCase;

class LayoutComponentsTest extends TestCase
{
```
- Arti: Mendefinisikan kelas test `LayoutComponentsTest` di dalam namespace `Tests\Unit\Components` yang mewarisi `Tests\TestCase`, lengkap dengan impor model, kelas komponen layout, objek HTTP Laravel, dan facade `Auth`.
- Fungsi: PHPUnit mengenali kelas ini sebagai suite pengujian Laravel yang sudah membawa container aplikasi (`$this->app`) dan helper autentikasi seperti `actingAs()`.
- Kegunaan: Memberi akses ke `AppLayout` dan `GuestLayout` plus bahan simulasi user serta request untuk seluruh method test di file ini.
- Manfaat & Dampak: Karena tidak memakai trait `RefreshDatabase`, eksekusi file ini jauh lebih cepat dibandingkan test yang migrasi ulang tabel. Jika salah satu impor dihapus atau kelasnya tidak mewarisi `Tests\TestCase`, PHP akan melempar error class not found atau helper Laravel gagal jalan.

#### Baris 16-25: Helper penyetel nama route aktif
```php
    /**
     * Set the current route name for the request helper.
     */
    protected function setCurrentRouteName(string $name): void
    {
        $request = Request::create('/test-url', 'GET');
        $route = new Route('GET', 'test-url', ['as' => $name]);
        $request->setRouteResolver(fn () => $route);
        $this->app->instance('request', $request);
    }
```
- Arti: Membuat helper internal yang memasang request GET palsu dengan nama route tertentu ke dalam service container Laravel.
- Fungsi: `Request::create` membuat objek request baru ke `/test-url`, lalu `new Route` diberi alias `'as' => $name` dan ditempelkan lewat `setRouteResolver`. Baris 24 mengganti binding `'request'` di `$this->app` agar helper global `request()->routeIs(...)` membaca route tiruan ini.
- Kegunaan: Memancing cabang pengecekan nama route di dalam `AppLayout::shouldUseBrutalistHeader()` tanpa perlu mengirim request HTTP beneran atau mendaftarkan controller dummy.
- Manfaat & Dampak: Pengujian logika header jadi jauh lebih ringan dan bebas efek samping middleware. Kalau baris `setRouteResolver` dilewatkan, `request()->route()` mengembalikan `null` dan semua test deteksi nama route akan gagal.

#### Baris 27-46: Pengujian nilai default dan override properti brutalist pada `AppLayout`
```php
    /**
     * Test that AppLayout defaults to null override.
     */
    public function test_app_layout_can_be_instantiated_with_default_override(): void
    {
        $component = new AppLayout;
        $this->assertNull($component->brutalist);
    }

    /**
     * Test that AppLayout respects explicit brutalist override.
     */
    public function test_app_layout_respects_explicit_brutalist_override(): void
    {
        $component = new AppLayout(true);
        $this->assertTrue($component->shouldUseBrutalistHeader());

        $component = new AppLayout(false);
        $this->assertFalse($component->shouldUseBrutalistHeader());
    }
```
- Arti: Dua method test ini memastikan argumen konstruktor `AppLayout` bernilai `null` saat tidak dikirim, serta memeriksa bahwa nilai boolean eksplisit (`true` atau `false`) langsung diikuti oleh `shouldUseBrutalistHeader()`.
- Fungsi: Method pertama memanggil `assertNull` pada properti publik `$component->brutalist`. Method kedua membuat dua instance terpisah dengan `true` dan `false`, lalu mengecek hasil boolean `shouldUseBrutalistHeader()`.
- Kegunaan: Menjaga kontrak saat developer menulis `<x-app-layout :brutalist="true">` atau `<x-app-layout :brutalist="false">` di template Blade agar pilihan manual tetap menang dari deteksi otomatis.
- Manfaat & Dampak: Jika seseorang mengubah urutan pengecekan di `AppLayout` sehingga deteksi route menimpa override manual, test kedua langsung merah. Pengecekan default `null` di test pertama juga mencegah nilai bawaan berubah diam-diam menjadi `false`.

#### Baris 48-79: Deteksi header brutalist berdasarkan nama route
```php
    /**
     * Test that AppLayout detects brutalist header for admin routes.
     */
    public function test_app_layout_uses_brutalist_header_for_admin_routes(): void
    {
        $this->setCurrentRouteName('admin.dashboard');

        $component = new AppLayout;
        $this->assertTrue($component->shouldUseBrutalistHeader());
    }

    /**
     * Test that AppLayout detects brutalist header for penyewa routes.
     */
    public function test_app_layout_uses_brutalist_header_for_penyewa_routes(): void
    {
        $this->setCurrentRouteName('penyewa.dashboard');

        $component = new AppLayout;
        $this->assertTrue($component->shouldUseBrutalistHeader());
    }

    /**
     * Test that AppLayout detects brutalist header for non-brutalist routes under normal conditions.
     */
    public function test_app_layout_does_not_use_brutalist_header_for_general_public_routes(): void
    {
        $this->setCurrentRouteName('landing.index');

        $component = new AppLayout;
        $this->assertFalse($component->shouldUseBrutalistHeader());
    }
```
- Arti: Memeriksa tiga kelompok nama route saat tidak ada override: route admin dan penyewa harus memakai header brutalist, sedangkan `landing.index` tidak.
- Fungsi: Tiap test memanggil `setCurrentRouteName`, membuat instance `AppLayout` tanpa argumen, lalu memverifikasi `shouldUseBrutalistHeader()` bernilai `true` untuk `admin.dashboard` dan `penyewa.dashboard`, serta `false` untuk `landing.index`.
- Kegunaan: Memastikan gaya navigasi portal internal (admin dan penyewa) konsisten terpisah dari tampilan halaman publik `asri-boarding-house`.
- Manfaat & Dampak: Kalau prefiks wildcard route di `AppLayout` salah ketik (misalnya lupa `penyewa.*`), tampilan portal penyewa bakal merender navbar publik. Perhatikan komentar docblock di baris 71 yang sedikit keliru menyebut "detects brutalist header", padahal kode di baris 78 justru menguji nilai `false`.

#### Baris 81-102: Pemaksaan header brutalist untuk penyewa yang belum aktif
```php
    /**
     * Test that AppLayout enforces brutalist header when the current user is a tenant (penyewa)
     * and their status is not active, even on general routes.
     */
    public function test_app_layout_enforces_brutalist_header_for_inactive_tenants(): void
    {
        $this->setCurrentRouteName('landing.index');

        // Create tenant user
        $user = new User([
            'role' => 'penyewa',
        ]);

        // Status is null/inactive
        $penyewa = new Penyewa(['status' => 'pending']);
        $user->setRelation('penyewa', $penyewa);

        $this->actingAs($user);

        $component = new AppLayout;
        $this->assertTrue($component->shouldUseBrutalistHeader());
    }
```
- Arti: Menguji kasus khusus ketika user dengan role `penyewa` dan status profil `pending` membuka halaman publik `landing.index`; komponen tetap harus menyalakan header brutalist.
- Fungsi: Membuat objek `User` dan `Penyewa` di memori, menautkan relasinya lewat `setRelation('penyewa', $penyewa)` agar Eloquent tidak menembak query SQL, meloginkan user tersebut dengan `$this->actingAs($user)`, lalu mengecek `shouldUseBrutalistHeader()` mengembalikan `true`.
- Kegunaan: Menjaga konsistensi antarmuka ketika penyewa yang statusnya belum aktif (misalnya masih menunggu konfirmasi atau nonaktif) mengakses halaman umum.
- Manfaat & Dampak: Penggunaan `setRelation` menyelamatkan test ini dari kebutuhan tabel database. Jika baris `setRelation` dihapus, Eloquent akan mencoba mengakses relasi ke DB kosong dan berujung `null`, sehingga kondisi uji tidak lagi akurat mencerminkan status `pending`.

#### Baris 104-114: Pengamanan bagi pengunjung guest di route publik
```php
    /**
     * Test that AppLayout handles unauthenticated guest users safely on public routes.
     */
    public function test_app_layout_handles_unauthenticated_guests_on_public_routes(): void
    {
        $this->setCurrentRouteName('landing.index');
        Auth::logout();

        $component = new AppLayout;
        $this->assertFalse($component->shouldUseBrutalistHeader());
    }
```
- Arti: Memastikan `AppLayout` tidak crash ketika `Auth::user()` bernilai `null` pada route publik.
- Fungsi: Menyetel route `landing.index`, memanggil `Auth::logout()` secara eksplisit untuk memastikan tidak ada sesi aktif, lalu memeriksa `shouldUseBrutalistHeader()` menghasilkan `false`.
- Kegunaan: Melindungi halaman depan agar pengunjung yang belum login tidak kena error "Attempt to read property role on null".
- Manfaat & Dampak: Bila logika di `AppLayout` lupa memakai null-safe operator (`?->`) atau cek `Auth::check()`, test ini langsung menangkap bug-nya.

#### Baris 116-140: Validasi parameter ukuran pada `GuestLayout`
```php
    /**
     * Test that GuestLayout can receive size parameters.
     */
    public function test_guest_layout_parameter_handling(): void
    {
        $component = new GuestLayout('lg');
        $this->assertEquals('lg', $component->size);

        $component = new GuestLayout;
        $this->assertEquals('md', $component->size);
    }

    /**
     * Test that GuestLayout falls back to default size 'md' when provided invalid input.
     */
    public function test_guest_layout_falls_back_to_default_for_invalid_size(): void
    {
        $component = new GuestLayout('invalid-size-variant');
        $this->assertEquals('md', $component->size);

        $componentEmpty = new GuestLayout('');
        $this->assertEquals('md', $componentEmpty->size);
    }
}
```
- Arti: Dua method terakhir ini mengecek pengelolaan argumen `$size` di `GuestLayout`: menerima nilai valid seperti `'lg'`, memakai `'md'` sebagai bawaan, dan otomatis kembali ke `'md'` jika diberi nilai ngawur atau string kosong.
- Fungsi: Membuat empat instance `GuestLayout` dengan input `'lg'`, tanpa argumen, `'invalid-size-variant'`, dan `''`, lalu membandingkan `$component->size` memakai `assertEquals`.
- Kegunaan: Menjaga lebar kartu formulir pada halaman login, register, atau reset password agar tetap rapi walau ada template yang salah menuliskan atribut `size`.
- Manfaat & Dampak: Whitelist ukuran di `GuestLayout` mencegah kelas Tailwind tidak dikenal masuk ke markup HTML. Tanpa fallback ini, form auth bisa melebar aneh atau rusak tata letaknya.

**Catatan Baris Kritis**
- Baris 24: `$this->app->instance('request', $request)` menimpa objek request di container aplikasi; karena `Tests\TestCase` membuat ulang aplikasi tiap method test, perubahan ini aman tidak bocor ke test lain, asalkan tidak ada kode teardown yang mengandalkan request awal.
- Baris 95-96: Status yang diuji adalah `'pending'` pada objek in-memory via `setRelation`. Jika `User` di masa depan memproteksi kolom `role` atau `Penyewa` memproteksi `status` dari mass assignment (`$fillable`), pembuatan objek dengan `new User(['role' => 'penyewa'])` bisa diam-diam mengosongkan atributnya dan membuat test lolos atau gagal karena alasan yang keliru.

## `tests/Unit/Composers/LayoutSettingComposerTest.php` (45 baris)

**Konteks File**
File ini menguji `App\Http\View\Composers\LayoutSettingComposer`, view composer yang didaftarkan di `AppServiceProvider` untuk menyuntikkan pengaturan global (nomor WhatsApp, teks logo, ikon logo) ke seluruh layout Blade. Tidak seperti file sebelumnya, file ini memakai database sungguhan lewat `RefreshDatabase` untuk membaca tabel `settings`, sementara objek `Illuminate\View\View` diganti dengan mock dari Mockery.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Import, trait database, dan reset cache statis di `setUp`
```php
<?php

namespace Tests\Unit\Composers;

use Tests\TestCase;
use App\Http\View\Composers\LayoutSettingComposer;
use App\Models\Setting;
use Illuminate\View\View;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Mockery;

class LayoutSettingComposerTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();
        LayoutSettingComposer::resetCache();
    }
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan mengosongkan cache internal `LayoutSettingComposer` sebelum tiap method test berjalan.
- Fungsi: `parent::setUp()` menyiapkan container dan migrasi database pengujian. Pemanggilan `LayoutSettingComposer::resetCache()` menghapus nilai cache statis/memori yang mungkin tersisa dari test sebelumnya dalam satu proses PHPUnit.
- Kegunaan: Menjamin data dari tabel `settings` yang baru saja dimasukkan di dalam test benar-benar dibaca ulang oleh composer, bukan diambil dari sisa cache test lain.
- Manfaat & Dampak: Cache statis di view composer adalah sumber bug test flaky yang paling sering kejadian saat seluruh suite dijalankan bersamaan. Tanpa baris 19, test ini bisa gagal acak bergantung pada urutan eksekusi PHPUnit.

#### Baris 22-45: Verifikasi injeksi data pengaturan ke dalam view
```php
    public function test_it_injects_setting_data_into_view(): void
    {
        // Arrange
        Setting::create(['key' => 'contact_whatsapp', 'value' => '08123456789']);
        Setting::create(['key' => 'logo_text', 'value' => 'Kost Asri Test']);

        $viewMock = Mockery::mock(View::class);
        $viewMock->shouldReceive('with')
            ->once()
            ->with(Mockery::on(function ($data) {
                return isset($data['waNumber']) && $data['waNumber'] === '628123456789'
                    && isset($data['logoText']) && $data['logoText'] === 'Kost Asri Test'
                    && isset($data['logoIcon']);
            }));

        $composer = new LayoutSettingComposer();

        // Act
        $composer->compose($viewMock);

        // Assert
        $this->assertTrue(true);
    }
}
```
- Arti: Mengisi dua baris pengaturan ke database, membuat tiruan objek `View` yang mengharapkan pemanggilan `with()` tepat sekali dengan format array tertentu, lalu menjalankan `$composer->compose($viewMock)`.
- Fungsi: Baris 25-26 menyimpan `contact_whatsapp` berawalan `08` dan `logo_text`. Baris 28-35 mengatur ekspektasi Mockery memakai `Mockery::on` untuk memastikan `waNumber` sudah dinormalisasi menjadi `'628123456789'`, `logoText` cocok `'Kost Asri Test'`, dan key `logoIcon` tersedia (mengandalkan nilai bawaan karena tidak diset di DB). Baris 40 mengeksekusi composer, sedangkan baris 43 memberi satu assertion dummy agar PHPUnit tidak menandai test ini sebagai risky karena tidak punya assertion PHPUnit eksplisit.
- Kegunaan: Menguji integrasi pembacaan tabel `settings`, normalisasi nomor WhatsApp Indonesia (`08` ke `62`), serta penyediaan fallback `logoIcon` untuk komponen header/footer.
- Manfaat & Dampak: Menggunakan `Mockery::mock(View::class)` membuat test tidak perlu merender file Blade sungguhan. Jika composer gagal mengubah `08` jadi `62`, tautan `wa.me` di situs akan rusak, dan penutupan ekspektasi Mockery saat `tearDown` bakal menggagalkan test ini.

**Catatan Baris Kritis**
- Baris 19: `LayoutSettingComposer::resetCache()` hanya dipanggil di `setUp()`, belum di `tearDown()`. Kalau setelah file ini ada feature test yang langsung memanggil layout tanpa `resetCache()`, nilai cache dari test ini bisa ikut terbawa jika tidak ter-reset oleh cara cache-nya disimpan.
- Baris 31-35: `Mockery::on` hanya mengembalikan `true` atau `false`, sehingga ketika salah satu key tidak cocok, pesan error Mockery kurang spesifik menunjuk field mana yang meleset dibandingkan assertion PHPUnit terpisah. Selain itu, `$this->assertTrue(true)` di baris 43 bergantung penuh pada `Mockery::close()` milik `Tests\TestCase` agar ekspektasi `shouldReceive` benar-benar diverifikasi.

## `tests/Unit/Events/EventsTest.php` (102 baris)

**Konteks File**
File ini menjadi satu-satunya suite di klaster 02 yang mengaktifkan `declare(strict_types=1);`. Tugasnya memverifikasi 11 kelas event domain di folder `app/Events/`, mulai dari inisialisasi payload di konstruktor, sifat properti `readonly`, sampai logika fallback method `getPenyewa()` pada `ReservasiDikonfirmasi`. Semua event diuji sepenuhnya di memori tanpa database maupun `Event::fake()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Strict typing, impor 11 event, dan deklarasi kelas
```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Events;

use App\Events\DendaDikenakan;
use App\Events\KeluhanDibuat;
use App\Events\KeluhanDitanggapi;
use App\Events\NotifikasiWali;
use App\Events\PembayaranBerhasil;
use App\Events\PembayaranCashDikonfirmasi;
use App\Events\ReminderPenyewa;
use App\Events\ReservasiDibayar;
use App\Events\ReservasiDibuat;
use App\Events\ReservasiDikonfirmasi;
use App\Events\TagihanDibuat;
use App\Models\Keluhan;
use App\Models\Pembayaran;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Models\Tagihan;
use Error;
use Tests\TestCase;

class EventsTest extends TestCase
{
```
- Arti: Mengaktifkan mode tipe data ketat PHP dan mengimpor seluruh 11 kelas event domain beserta 5 model payload-nya dan kelas exception internal `Error`.
- Fungsi: `declare(strict_types=1)` melarang PHP melakukan konversi tipe implisit saat memanggil fungsi/konstruktor dari file ini. `Error` diimpor karena pelanggaran properti `readonly` di PHP 8.1+ melempar `Error`, bukan `Exception`.
- Kegunaan: Menyiapkan seluruh kelas yang dibutuhkan untuk memverifikasi kontrak event di `asri-boarding-house`, mencakup siklus tagihan, denda, keluhan, pembayaran, notifikasi wali, reminder, dan reservasi.
- Manfaat & Dampak: Dengan `strict_types=1`, jika signature konstruktor salah satu event berubah tipe datanya, test akan langsung gagal tanpa tersamarkan oleh type juggling PHP.

#### Baris 28-69: Instansiasi seluruh 11 event dan pencocokan referensi payload
```php
    public function test_all_events_instantiate_correctly_with_payload(): void
    {
        $tagihan = new Tagihan();
        $keluhan = new Keluhan();
        $pembayaran = new Pembayaran();
        $reservasi = new Reservasi();
        $penyewa = new Penyewa();

        $dendaDikenakan = new DendaDikenakan($tagihan);
        $this->assertSame($tagihan, $dendaDikenakan->tagihan);

        $keluhanDibuat = new KeluhanDibuat($keluhan);
        $this->assertSame($keluhan, $keluhanDibuat->keluhan);

        $keluhanDitanggapi = new KeluhanDitanggapi($keluhan);
        $this->assertSame($keluhan, $keluhanDitanggapi->keluhan);

        $notifikasiWali = new NotifikasiWali($tagihan);
        $this->assertSame($tagihan, $notifikasiWali->tagihan);

        $pembayaranBerhasil = new PembayaranBerhasil($pembayaran);
        $this->assertSame($pembayaran, $pembayaranBerhasil->pembayaran);

        $pembayaranCash = new PembayaranCashDikonfirmasi($pembayaran);
        $this->assertSame($pembayaran, $pembayaranCash->pembayaran);

        $reminderPenyewa = new ReminderPenyewa($tagihan);
        $this->assertSame($tagihan, $reminderPenyewa->tagihan);

        $reservasiDibayar = new ReservasiDibayar($reservasi);
        $this->assertSame($reservasi, $reservasiDibayar->reservasi);

        $reservasiDibuat = new ReservasiDibuat($reservasi);
        $this->assertSame($reservasi, $reservasiDibuat->reservasi);

        $reservasiDikonfirmasi = new ReservasiDikonfirmasi($reservasi, $penyewa);
        $this->assertSame($reservasi, $reservasiDikonfirmasi->reservasi);
        $this->assertSame($penyewa, $reservasiDikonfirmasi->penyewa);

        $tagihanDibuat = new TagihanDibuat($tagihan);
        $this->assertSame($tagihan, $tagihanDibuat->tagihan);
    }
```
- Arti: Membuat lima objek model kosong lalu memasukkannya ke konstruktor masing-masing dari 11 event, kemudian memastikan properti publik event menyimpan persis instance objek yang dikirim.
- Fungsi: `assertSame` membandingkan identitas objek (`===`), jadi PHPUnit memastikan tidak ada kloning atau penggantian objek di tengah jalan. Dari 11 event, hanya `ReservasiDikonfirmasi` yang menerima dua argumen (`$reservasi` dan `$penyewa`).
- Kegunaan: Menjadi jaring pengaman ringan apabila ada refactor yang mengganti nama properti publik event (misalnya `$event->tagihan`) yang selama ini diakses oleh listener dan subscriber notifikasi.
- Manfaat & Dampak: Semua 11 event tercek dalam sekali jalan yang sangat cepat. Kekurangannya, karena disatukan dalam satu method, jika event pertama (`DendaDikenakan`) gagal, 10 event sisanya berhenti diperiksa sampai kegagalan pertama dibereskan.

#### Baris 71-80: Pengecekan sifat `readonly` pada properti event
```php
    public function test_event_properties_are_readonly_and_cannot_be_mutated(): void
    {
        $tagihan = new Tagihan();
        $event = new DendaDikenakan($tagihan);

        $this->expectException(Error::class);

        /** @phpstan-ignore-next-line */
        $event->tagihan = new Tagihan();
    }
```
- Arti: Membuktikan bahwa properti `$tagihan` pada event `DendaDikenakan` tidak bisa ditimpa ulang setelah objek selesai dibuat.
- Fungsi: `expectException(Error::class)` memberi tahu PHPUnit bahwa baris berikutnya wajib melempar `Error` (di PHP 8.1+, pesan bakunya "Cannot modify readonly property"). Komentar `@phpstan-ignore-next-line` membungkam analisis statis PHPStan yang memang akan protes melihat penulisan ke properti readonly.
- Kegunaan: Melindungi integritas data event agar satu listener tidak bisa diam-diam mengubah objek payload dan merusak pembacaan listener lain yang berjalan belakangan.
- Manfaat & Dampak: Menjaga pola immutability pada event domain. Namun, test ini hanya memeriksa `DendaDikenakan` sebagai sampel, sehingga jika modifier `readonly` terhapus di 10 event lain, test ini tetap hijau.

#### Baris 82-102: Logika pengambilan penyewa eksplisit dan fallback relasi pada `ReservasiDikonfirmasi`
```php
    public function test_reservasi_dikonfirmasi_get_penyewa_returns_explicit_penyewa(): void
    {
        $reservasi = new Reservasi();
        $penyewaEksplisit = new Penyewa(['nama' => 'Budi']);

        $event = new ReservasiDikonfirmasi($reservasi, $penyewaEksplisit);

        $this->assertSame($penyewaEksplisit, $event->getPenyewa());
    }

    public function test_reservasi_dikonfirmasi_get_penyewa_falls_back_to_relation(): void
    {
        $penyewaRelasi = new Penyewa(['nama' => 'Andi']);
        $reservasi = new Reservasi();
        $reservasi->setRelation('penyewa', $penyewaRelasi);

        $event = new ReservasiDikonfirmasi($reservasi, null);

        $this->assertSame($penyewaRelasi, $event->getPenyewa());
    }
}
```
- Arti: Menguji dua jalur method `getPenyewa()` milik `ReservasiDikonfirmasi`: kalau argumen kedua dikirim langsung, kembalikan objek itu; kalau argumen kedua `null`, ambil dari relasi `penyewa` milik `$reservasi`.
- Fungsi: Test pertama mengirim `$penyewaEksplisit` dan mengecek `assertSame`. Test kedua menempelkan `$penyewaRelasi` ke `$reservasi` lewat `setRelation`, mengirim `null` ke parameter kedua konstruktor, lalu mengecek apakah `getPenyewa()` mengembalikan `$penyewaRelasi`.
- Kegunaan: Memberi fleksibilitas saat event `ReservasiDikonfirmasi` dipicu, baik ketika pemanggil sudah memegang objek `Penyewa` yang baru dibuat maupun ketika pemanggil hanya mengirim `Reservasi` (termasuk setelah serialisasi antrean).
- Manfaat & Dampak: Tanpa test fallback ini, listener bisa menerima `null` jika kode pemanggil di masa depan hanya melempar `$reservasi` tanpa argumen kedua.

**Catatan Baris Kritis**
- Baris 76: `expectException(Error::class)` cukup lebar karena `Error` mencakup banyak error PHP lain (seperti `TypeError` atau `Undefined property` fatal). Lebih aman lagi jika dilengkapi `expectExceptionMessage('Cannot modify readonly property')` atau diuji dengan loop ke seluruh 11 event, tidak terbatas pada `DendaDikenakan` saja.
- Baris 85 dan 94: `new Penyewa(['nama' => 'Budi'])` memasukkan key `'nama'` yang sebenarnya tidak dipakai oleh `assertSame` (karena pembandingnya identitas objek), sehingga test tetap aman meskipun tabel `penyewa` menyimpan nama di relasi `users` bukan di kolom `nama`.

## `tests/Unit/Listeners/GeneratePdfNotaListenerTest.php` (76 baris)

**Konteks File**
File ini dulunya dipakai untuk menguji `App\Listeners\GeneratePdfNotaListener` yang memanggil `App\Services\PdfNotaService` setiap kali event `PembayaranBerhasil` terjadi. Saat ini, kedua kelas target tersebut sudah tidak ada lagi di direktori `app/` karena pembuatan nota PDF telah dipindahkan ke sisi klien memakai `html2pdf.js` (tercatat pada commit `919470d`). Akibatnya, seluruh test di file ini sengaja dilewati lewat `markTestSkipped()` di dalam `setUp()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Import kelas lama (legacy) dan deklarasi suite
```php
<?php

namespace Tests\Unit\Listeners;

use App\Events\PembayaranBerhasil;
use App\Listeners\GeneratePdfNotaListener;
use App\Models\Pembayaran;
use App\Services\PdfNotaService;
use Illuminate\Support\Facades\Log;
use Mockery;
use Tests\TestCase;
use Exception;

class GeneratePdfNotaListenerTest extends TestCase
{
```
- Arti: Mendeklarasikan kelas test dan mengimpor event, model, facade `Log`, Mockery, `Exception`, serta dua kelas yang sudah dihapus dari codebase (`GeneratePdfNotaListener` dan `PdfNotaService`).
- Fungsi: Di PHP, pernyataan `use` hanya mendaftarkan alias nama saat kompilasi dan belum memicu autoloader selama kelas tersebut tidak diinstansiasi atau direferensikan. Itu sebabnya file ini tetap bisa dibaca PHPUnit tanpa crash fatal saat startup.
- Kegunaan: Menjaga riwayat kontrak listener pembuatan PDF server-side yang dulu terhubung ke event `PembayaranBerhasil`.
- Manfaat & Dampak: Karena `GeneratePdfNotaListener` dan `PdfNotaService` sudah tidak ada di `app/`, baris `use` ini adalah referensi yatim. Jika `markTestSkipped()` dihapus sebelum kelasnya ada, PHP langsung melempar `Error: Class not found`.

#### Baris 16-26: Bypass permanen di `setUp` dan pembersihan Mockery di `tearDown`
```php
    protected function setUp(): void
    {
        parent::setUp();
        $this->markTestSkipped('PdfNotaService and GeneratePdfNotaListener were migrated to client-side html2pdf.js receipt rendering architecture (commit 919470d).');
    }

    protected function tearDown(): void
    {
        Mockery::close();
        parent::tearDown();
    }
```
- Arti: Setiap kali satu test hendak dijalankan, `setUp()` langsung melompatinya sambil mencetak alasan migrasi ke `html2pdf.js`, lalu `tearDown()` menutup Mockery dan memanggil `parent::tearDown()`.
- Fungsi: `markTestSkipped()` melempar exception internal PHPUnit `SkippedWithMessageException` sehingga body method `test_*` tidak pernah dieksekusi. Di `tearDown()`, `Mockery::close()` membersihkan container mock secara eksplisit sebelum `parent::tearDown()` berjalan.
- Kegunaan: Mencegah kegagalan merah di pipeline CI/PHPUnit setelah penghapusan fitur generate PDF server-side, sambil tetap mendokumentasikan alasan perubahan arsitekturnya beserta hash commit `919470d`.
- Manfaat & Dampak: Membuat laporan test tetap jelas menampilkan status `S` (skipped) daripada error palsu. Di sisi lain, memanggil `parent::setUp()` sebelum `markTestSkipped()` membuat container Laravel tetap di-booting sia-sia tiga kali (sekali per method test) padahal test-nya tidak pernah jalan.

#### Baris 28-42: Skenario sukses memanggil `PdfNotaService::generate`
```php
    public function test_handle_berhasil_memanggil_pdf_service(): void
    {
        $pembayaran = new Pembayaran(['id' => 10]);
        $event = new PembayaranBerhasil($pembayaran);

        $pdfService = Mockery::mock(PdfNotaService::class);
        $pdfService->shouldReceive('generate')
            ->once()
            ->with($pembayaran);

        $listener = new GeneratePdfNotaListener($pdfService);
        $listener->handle($event);

        $this->assertTrue(true);
    }
```
- Arti: Test lama yang menyiapkan objek `Pembayaran` ber-ID 10 dalam event `PembayaranBerhasil`, lalu mengharapkan `PdfNotaService::generate()` dipanggil tepat satu kali dengan objek tersebut.
- Fungsi: Saat aktif dulu, Mockery memverifikasi delegasi dari `$listener->handle($event)` ke dependency `$pdfService`, dan `$this->assertTrue(true)` dipakai sebagai penanda assertion PHPUnit. Sekarang blok ini tidak pernah tereksekusi karena terhenti di `setUp()`.
- Kegunaan: Memastikan nota PDF otomatis dibuat ketika pembayaran dikonfirmasi berhasil.
- Manfaat & Dampak: Jika file ini suatu saat diaktifkan kembali (misalnya saat pindah balik ke PDF server-side), kontrak dependency injection lewat konstruktornya masih terdokumentasi jelas di sini.

#### Baris 44-58: Skenario pembayaran tanpa ID
```php
    public function test_handle_menangani_null_pembayaran_dengan_aman(): void
    {
        $pembayaran = new Pembayaran(); // Pembayaran tanpa ID
        $event = new PembayaranBerhasil($pembayaran);

        $pdfService = Mockery::mock(PdfNotaService::class);
        $pdfService->shouldReceive('generate')
            ->once()
            ->with($pembayaran);

        $listener = new GeneratePdfNotaListener($pdfService);
        $listener->handle($event);

        $this->assertTrue(true);
    }
```
- Arti: Walau nama method-nya menyebut `null_pembayaran`, kodenya sebenarnya membuat instance `new Pembayaran()` kosong tanpa `id`, lalu tetap mengharapkan `generate()` dipanggil sekali.
- Fungsi: Mengecek apakah listener tetap meneruskan objek `Pembayaran` yang belum tersimpan di database ke service PDF tanpa error saat membaca properti seperti `$pembayaran->id` untuk logging.
- Kegunaan: Dulu dipakai sebagai guardrail agar listener aman saat menerima model pembayaran yang belum memiliki primary key.
- Manfaat & Dampak: Penamaan method agak menyesatkan karena argumen yang dikirim adalah instance model kosong `new Pembayaran()` (tidak pernah bernilai `null`). Bila developer membaca cepat tanpa membuka isinya, ia bisa mengira listener menerima `Pembayaran|null`.

#### Baris 60-76: Skenario pencatatan log saat service PDF melempar exception
```php
    public function test_handle_mencatat_log_saat_pdf_service_gagal(): void
    {
        $this->expectException(Exception::class);

        $pembayaran = new Pembayaran(['id' => 99]);
        $event = new PembayaranBerhasil($pembayaran);

        $pdfService = Mockery::mock(PdfNotaService::class);
        $pdfService->shouldReceive('generate')
            ->andThrow(new Exception("PDF Engine Error"));

        Log::shouldReceive('error')->once();

        $listener = new GeneratePdfNotaListener($pdfService);
        $listener->handle($event);
    }
}
```
- Arti: Memastikan jika `PdfNotaService::generate()` gagal dan melempar `Exception("PDF Engine Error")`, listener mencatatnya lewat `Log::error` sekali lalu melempar ulang exception tersebut.
- Fungsi: `expectException(Exception::class)` dipasang sebelum eksekusi. Mock `$pdfService` dipaksa `andThrow`, sementara facade `Log` diset berekspektasi `error` dipanggil tepat sekali.
- Kegunaan: Dulu dipakai agar kegagalan generator PDF pada queued listener tetap terekam di log sekaligus memicu mekanisme retry queue Laravel karena exception dilempar ulang.
- Manfaat & Dampak: Bila logika logging dihapus atau exception ditelan begitu saja, kegagalan pembuatan nota tidak akan terlacak.

**Catatan Baris Kritis**
- Baris 6, 8, dan 19: File ini adalah dead test karena `App\Listeners\GeneratePdfNotaListener` dan `App\Services\PdfNotaService` sudah dihapus dari folder `app/`. Menempatkan `markTestSkipped()` setelah `parent::setUp()` menambah overhead boot Laravel tiga kali di setiap run test, dan jika suatu hari arsitektur client-side `html2pdf.js` sudah final, file ini layak dihapus agar tidak menumpuk utang teknis di suite test.

## `tests/Unit/Listeners/NotifikasiKhususSubscriberTest.php` (38 baris)

**Konteks File**
File ini memeriksa kontrak pendaftaran event dan konstanta kategori pada `App\Listeners\NotifikasiKhususSubscriber`, yaitu event subscriber yang bertugas menciptakan catatan notifikasi khusus di aplikasi saat event tertentu terjadi (seperti pendaftaran user baru, reservasi dibuat, dan keluhan masuk). Pengujiannya murni di memori tanpa database karena hanya memanggil `subscribe()` dan membaca empat konstanta kelas, tanpa menjalankan method handler-nya.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, import (termasuk tiga import yatim), dan deklarasi kelas
```php
<?php

namespace Tests\Unit\Listeners;

use App\Events\KeluhanDibuat;
use App\Events\ReservasiDibuat;
use App\Listeners\NotifikasiKhususSubscriber;
use App\Models\Keluhan;
use App\Models\NotifikasiKhusus;
use App\Models\Reservasi;
use Illuminate\Auth\Events\Registered;
use Illuminate\Events\Dispatcher;

use Tests\TestCase;

class NotifikasiKhususSubscriberTest extends TestCase
{
```
- Arti: Mendeklarasikan `NotifikasiKhususSubscriberTest` dan mengimpor kelas subscriber, tiga event (`KeluhanDibuat`, `ReservasiDibuat`, `Registered`), `Dispatcher` Laravel, serta tiga model (`Keluhan`, `NotifikasiKhusus`, `Reservasi`).
- Fungsi: Menyiapkan alias kelas untuk method test di bawahnya. Tiga import model di baris 8-10 sebenarnya tidak pernah dipakai di seluruh file, kemungkinan sisa rencana awal untuk menulis test eksekusi handler.
- Kegunaan: Memberi akses ke event dan dispatcher agar test bisa memanggil `subscribe()` langsung dengan argumen bertipe `Illuminate\Events\Dispatcher`.
- Manfaat & Dampak: Import tak terpakai tidak membuat PHP error, tetapi bisa memicu peringatan dari tool linter atau PHPStan jika diaktifkan. Baris kosong di nomor 13 juga cuma soal kerapian format PSR-12.

#### Baris 18-29: Verifikasi peta pemetaan event di method `subscribe`
```php
    public function test_subscribe_mendaftarkan_semua_event_handlers(): void
    {
        $subscriber = new NotifikasiKhususSubscriber();
        $dispatcher = new Dispatcher();

        $events = $subscriber->subscribe($dispatcher);

        $this->assertArrayHasKey(Registered::class, $events);
        $this->assertArrayHasKey(ReservasiDibuat::class, $events);
        $this->assertArrayHasKey(KeluhanDibuat::class, $events);
        $this->assertEquals('handleKeluhanDibuat', $events[KeluhanDibuat::class]);
    }
```
- Arti: Membuat instance `NotifikasiKhususSubscriber` dan `Dispatcher` baru, memanggil `subscribe()`, lalu memastikan array balikan memuat key untuk tiga event utama dan khusus `KeluhanDibuat` terpetakan ke `'handleKeluhanDibuat'`.
- Fungsi: Di Laravel 10 ke atas, subscriber boleh mengembalikan associative array `[EventClass::class => 'methodName']`. Baris 25-27 memeriksa keberadaan key memakai `assertArrayHasKey`, dan baris 28 mengecek nama method handler untuk `KeluhanDibuat`.
- Kegunaan: Menjaga agar event penting di `asri-boarding-house` tidak terlepas dari subscriber notifikasi saat ada pengeditan daftar listener.
- Manfaat & Dampak: Kalau seseorang tidak sengaja menghapus `ReservasiDibuat::class` dari array `subscribe()` atau salah eja `handleKeluhanDibuat`, test ini langsung gagal. Hanya saja, nama method handler untuk `Registered` dan `ReservasiDibuat` belum diverifikasi nilainya, baru dicek key-nya saja.

#### Baris 31-38: Verifikasi nilai empat konstanta kategori notifikasi
```php
    public function test_constants_kategori_terdefinisi_dengan_benar(): void
    {
        $this->assertEquals('reservasi', NotifikasiKhususSubscriber::CAT_RESERVASI);
        $this->assertEquals('tagihan', NotifikasiKhususSubscriber::CAT_TAGIHAN);
        $this->assertEquals('keluhan', NotifikasiKhususSubscriber::CAT_KELUHAN);
        $this->assertEquals('admin', NotifikasiKhususSubscriber::CAT_ADMIN);
    }
}
```
- Arti: Mengecek langsung bahwa empat konstanta publik `CAT_RESERVASI`, `CAT_TAGIHAN`, `CAT_KELUHAN`, dan `CAT_ADMIN` masing-masing bernilai string huruf kecil `'reservasi'`, `'tagihan'`, `'keluhan'`, dan `'admin'`.
- Fungsi: PHPUnit membandingkan nilai keempat konstanta dengan string literal yang diharapkan.
- Kegunaan: Kategori ini dipakai untuk mengelompokkan atau memfilter baris notifikasi di tabel `notifikasi_khusus` (misalnya ikon atau tab filter di dashboard admin).
- Manfaat & Dampak: Jika ada developer mengubah salah satu konstanta menjadi huruf kapital atau typo, query filter notifikasi lama di database bakal meleset. Test ini mencegah perubahan nilai string yang tidak disengaja.

**Catatan Baris Kritis**
- Baris 8-10: Import `Keluhan`, `NotifikasiKhusus`, dan `Reservasi` tidak terpakai dan menunjukkan bahwa test ini belum menguji logika pembuatan record notifikasi di dalam method handler (`handleKeluhanDibuat` dan kawan-kawan).
- Baris 25-28: Jika `NotifikasiKhususSubscriber` mendaftarkan lebih dari tiga event (misalnya event tagihan seperti tersirat dari konstanta `CAT_TAGIHAN`), atau jika method handler yang ditulis di array ternyata tidak eksis (`method_exists`), test ini tetap hijau karena baru memeriksa tiga key dan satu nama method.

## `tests/Unit/Mail/MailablesTest.php` (119 baris)

**Konteks File**
File ini menguji dua kelas mailable di `app/Mail/`: `TagihanBulanMail` (email tagihan bulanan ke penyewa) dan `NotificationMail` (mailable generik berbasis subject, nama view, dan array data). Seluruh pengujian merakit model Eloquent di memori menggunakan `setRelation()` tanpa `RefreshDatabase` dan tanpa `Mail::fake()`, karena fokusnya memeriksa struktur objek `Envelope` dan `Content` yang dikembalikan langsung oleh mailable.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, import model dan `Carbon`, serta deklarasi kelas
```php
<?php

namespace Tests\Unit\Mail;

use App\Mail\NotificationMail;
use App\Mail\TagihanBulanMail;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Tagihan;
use App\Models\User;
use Carbon\Carbon;
use Tests\TestCase;

class MailablesTest extends TestCase
{
```
- Arti: Membuka suite `MailablesTest` yang mengimpor dua kelas mailable target, empat model (`Kamar`, `Penyewa`, `Tagihan`, `User`), dan helper tanggal `Carbon`.
- Fungsi: Menyediakan kelas-kelas pembentuk relasi tagihan agar dapat diinstansiasi langsung di memori tanpa koneksi DB.
- Kegunaan: Menjadi rumah pengujian unit untuk format isi email tagihan dan email notifikasi umum di `asri-boarding-house`.
- Manfaat & Dampak: Karena mailable diuji tanpa rendering SMTP atau query SQL, umpan balik saat memodifikasi template data email muncul dalam hitungan milidetik.

#### Baris 16-35: Penyusunan data lengkap tagihan beserta relasi (Arrange)
```php
    public function test_tagihan_bulan_mail_envelope_and_content_render_correctly()
    {
        // Arrange
        $user = new User(['nama' => 'Budi Santoso']);
        $kamar = new Kamar(['nomor_kamar' => 'A-101']);
        $penyewa = new Penyewa();
        $penyewa->setRelation('user', $user);
        $penyewa->setRelation('kamar', $kamar);

        $tagihan = new Tagihan([
            'order_id' => 'INV-2026-001',
            'periode_bulan' => 7,
            'periode_tahun' => 2026,
            'nominal_pokok' => 1500000,
            'nominal_denda' => 50000,
            'nominal_total' => 1650000,
            'tanggal_jatuh_tempo' => Carbon::create(2026, 8, 5),
        ]);
        $tagihan->setRelation('penyewa', $penyewa);
```
- Arti: Merangkai pohon relasi `Tagihan -> Penyewa -> (User, Kamar)` secara manual di memori dengan nominal pokok 1.500.000, denda 50.000, dan total 1.650.000 (sehingga selisih 100.000 dihitung sebagai deposit).
- Fungsi: `setRelation` mengisikan cache relasi Eloquent sehingga akses `$tagihan->penyewa->user->nama` dan `$tagihan->penyewa->kamar->nomor_kamar` berjalan tanpa lazy loading ke database.
- Kegunaan: Memotret skenario normal ketika admin menerbitkan invoice bulanan yang mencakup pokok, denda, dan komponen deposit.
- Manfaat & Dampak: Selisih `1.650.000 - 1.500.000 - 50.000 = 100.000` dipilih dengan angka yang jelas dan tidak nol agar perhitungan deposit ikut teruji, bukan kebetulan lolos karena semua bernilai nol.

#### Baris 36-51: Eksekusi dan assertion pada `TagihanBulanMail` lengkap
```php
        // Act
        $mailable = new TagihanBulanMail($tagihan);
        $envelope = $mailable->envelope();
        $content = $mailable->content();

        // Assert
        $this->assertStringContainsString('INV-2026-001', $envelope->subject);
        $this->assertEquals('emails.tagihan-baru', $content->view);
        $this->assertEquals('Budi Santoso', $content->with['namaPenyewa']);
        $this->assertEquals('A-101', $content->with['nomorKamar']);
        $this->assertEquals('Rp 1.500.000', $content->with['nominalPokokFormatted']);
        $this->assertEquals('Rp 50.000', $content->with['nominalDendaFormatted']);
        $this->assertEquals('Rp 100.000', $content->with['nominalDepositFormatted']); // 1.65m - 1.5m - 50k
        $this->assertEquals('05 Aug 2026', $content->with['tanggalJatuhTempoFormatted']);
        $this->assertEquals($tagihan, $mailable->getTagihan());
    }
```
- Arti: Memanggil `envelope()` dan `content()` pada `TagihanBulanMail`, lalu mengecek subject, nama view Blade, seluruh variabel rupiah dan tanggal yang sudah diformat, serta getter `getTagihan()`.
- Fungsi: Sembilan assertion memverifikasi: subject memuat nomor order `INV-2026-001`, view mengarah ke `emails.tagihan-baru`, nama dan nomor kamar terambil dari relasi, format rupiah memakai spasi setelah `Rp` dan pemisah titik ribuan, deposit terhitung `Rp 100.000`, tanggal jatuh tempo berformat `d M Y` (`05 Aug 2026`), dan `getTagihan()` mengembalikan objek yang sama.
- Kegunaan: Memastikan penyewa menerima email tagihan dengan angka dan tanggal yang akurat serta tidak salah menunjuk file template.
- Manfaat & Dampak: Kalau format mata uang berubah (misalnya spasi setelah `Rp` hilang) atau nama key array `$content->with` bergeser, test ini langsung memberi peringatan sebelum template Blade melempar `Undefined variable`.

#### Baris 53-77: Penanganan relasi dan field tanggal yang bernilai `null`
```php
    public function test_tagihan_bulan_mail_handles_null_relations_and_dates_gracefully()
    {
        // Arrange
        $tagihan = new Tagihan([
            'order_id' => null,
            'periode_bulan' => null,
            'periode_tahun' => null,
            'nominal_pokok' => null,
            'nominal_denda' => null,
            'nominal_total' => null,
            'tanggal_jatuh_tempo' => null,
        ]);

        // Act
        $mailable = new TagihanBulanMail($tagihan);
        $envelope = $mailable->envelope();
        $content = $mailable->content();

        // Assert
        $this->assertStringContainsString('-', $envelope->subject);
        $this->assertEquals('Penyewa', $content->with['namaPenyewa']);
        $this->assertEquals('-', $content->with['nomorKamar']);
        $this->assertEquals('Rp 0', $content->with['nominalPokokFormatted']);
        $this->assertEquals('-', $content->with['tanggalJatuhTempoFormatted']);
    }
```
- Arti: Memasukkan `Tagihan` yang seluruh kolom utamanya `null` dan tidak punya relasi `penyewa`, lalu memastikan mailable memakai nilai fallback aman alih-alih melempar error.
- Fungsi: Mengecek subject tetap berisi `'-'`, `namaPenyewa` jatuh ke `'Penyewa'`, `nomorKamar` menjadi `'-'`, `nominalPokokFormatted` menjadi `'Rp 0'`, dan `tanggalJatuhTempoFormatted` menjadi `'-'`.
- Kegunaan: Melindungi proses pengiriman email di queue worker agar tidak crash ketika ada data tagihan lama yang kurang lengkap atau relasi penyewanya terhapus (soft delete).
- Manfaat & Dampak: Mencegah job email gagal berulang kali dan memenuhi tabel `failed_jobs` hanya gara-gara satu kolom bernilai `null`.

#### Baris 79-98: Pencegahan nilai deposit negatif saat total lebih kecil dari pokok plus denda
```php
    public function test_tagihan_bulan_mail_prevents_negative_deposit_when_total_is_less_than_sum()
    {
        // Arrange: Kasus dimana nominal_total lebih kecil dari (pokok + denda)
        $tagihan = new Tagihan([
            'order_id' => 'INV-2026-ERR',
            'nominal_pokok' => 1000000,
            'nominal_denda' => 200000,
            'nominal_total' => 1100000, // Total < Pokok + Denda (Harusnya deposit 0, bukan negative -100.000)
            'tanggal_jatuh_tempo' => '2026-12-31',
        ]);

        // Act
        $mailable = new TagihanBulanMail($tagihan);
        $content = $mailable->content();

        // Assert
        $this->assertEquals(0.0, $content->with['nominalDeposit']);
        $this->assertEquals('Rp 0', $content->with['nominalDepositFormatted']);
        $this->assertEquals('31 Dec 2026', $content->with['tanggalJatuhTempoFormatted']);
    }
```
- Arti: Menguji kondisi tepi saat `nominal_total` (1.100.000) lebih kecil dari penjumlahan `nominal_pokok` (1.000.000) dan `nominal_denda` (200.000); nilai deposit harus dijepit ke `0.0` dan diformat `'Rp 0'`, bukan minus.
- Fungsi: Sekaligus menguji bahwa `tanggal_jatuh_tempo` yang diberikan dalam bentuk string `'2026-12-31'` (tidak berupa objek `Carbon`) tetap terformat benar menjadi `'31 Dec 2026'`.
- Kegunaan: Mengamankan tampilan email jika suatu saat ada diskon manual, koreksi admin, atau anomali data yang membuat total tagihan lebih rendah dari pokok ditambah denda.
- Manfaat & Dampak: Tanpa `max(0, ...)` di dalam `TagihanBulanMail`, penyewa bisa melihat angka `Rp -100.000` yang membingungkan dan memicu komplain.

#### Baris 100-119: Pengujian `NotificationMail` generik
```php
    public function test_notification_mail_binds_subject_view_and_data_correctly()
    {
        // Arrange
        $subject = 'Notifikasi Pembayaran Berhasil';
        $viewName = 'emails.pembayaran-sukses';
        $viewData = ['nama' => 'Ahmad', 'total' => 500000];

        // Act
        $mailable = new NotificationMail($subject, $viewName, $viewData);

        // Assert
        $this->assertEquals($subject, $mailable->envelope()->subject);
        $this->assertEquals($viewName, $mailable->content()->view);
        $this->assertEquals($viewData, $mailable->content()->with);
        $this->assertEquals($subject, $mailable->getMailSubject());
        $this->assertEquals($viewName, $mailable->getViewName());
        $this->assertEquals($viewData, $mailable->getViewData());
    }
}
```
- Arti: Memastikan `NotificationMail` meneruskan tiga argumen konstruktor (`$subject`, `$viewName`, `$viewData`) apa adanya ke `envelope()`, `content()`, serta tiga method getter-nya.
- Fungsi: Memeriksa enam assertion: `envelope()->subject`, `content()->view`, `content()->with`, `getMailSubject()`, `getViewName()`, dan `getViewData()`.
- Kegunaan: `NotificationMail` dipakai ulang di banyak fitur notifikasi email sehingga kontrak getter-nya sering dimanfaatkan juga oleh assertion `Mail::assertSent(...)` di feature test lain.
- Manfaat & Dampak: Kalau urutan parameter konstruktor tertukar (misalnya `$subject` dan `$viewName`), seluruh email notifikasi bisa rusak. Test singkat ini langsung mengunci urutan dan nilai baliknya.

**Catatan Baris Kritis**
- Baris 56-64: Di test `null`, `Tagihan` tidak diberi `setRelation('penyewa', null)`. Jika model `Tagihan` di masa depan punya `belongsTo` yang diakses tanpa relasi terpasang dan PHPUnit jalan tanpa DB, Eloquent akan mencoba menembak query hanya kalau foreign key `penyewa_id` tidak null; di sini `penyewa_id` kosong sehingga aman, namun `setRelation('penyewa', null)` akan lebih eksplisit. Selain itu, test ini tidak ikut meng-assert `nominalDendaFormatted` dan `nominalTotalFormatted` (jika ada).
- Baris 16, 53, 79, 100: Keempat method belum menuliskan return type `: void`, sedikit berbeda dari konvensi file unit test lain di klaster ini.

## `tests/Unit/Notifications/ResetPasswordNotificationTest.php` (97 baris)

**Konteks File**
File ini menguji dua kelas notifikasi reset password di `app/Notifications/`: `AdminResetPasswordNotification` dan `PenyewaResetPasswordNotification`. Keduanya dikirim Laravel ketika admin atau penyewa meminta tautan lupa kata sandi. Fokus pengujiannya meliputi dukungan antrean (`ShouldQueue`), format `MailMessage` (subject, view Blade, URL reset, nama penerima, label role, masa kedaluwarsa token), fallback nama saat `nama` kosong, serta kustomisasi generator URL lewat `createUrlUsing()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Import, `RefreshDatabase`, dan cek kontrak `ShouldQueue`
```php
<?php

namespace Tests\Unit\Notifications;

use App\Models\User;
use App\Notifications\AdminResetPasswordNotification;
use App\Notifications\PenyewaResetPasswordNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Notifications\Notification;
use Tests\TestCase;

class ResetPasswordNotificationTest extends TestCase
{
    use RefreshDatabase;

    public function test_base_notification_implements_should_queue()
    {
        $notification = new AdminResetPasswordNotification('token');
        $this->assertInstanceOf(\Illuminate\Contracts\Queue\ShouldQueue::class, $notification);
    }
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan memastikan `AdminResetPasswordNotification` mengimplementasikan antarmuka `ShouldQueue`.
- Fungsi: `assertInstanceOf` mengecek apakah objek notifikasi turunan dari kelas induknya memang ditandai agar dikirim lewat queue worker, sehingga request HTTP "Lupa Password" tidak tersendat menunggu SMTP.
- Kegunaan: Memastikan respons form reset password tetap cepat di sisi pengguna dan pengiriman emailnya bisa dicoba ulang saat SMTP sedang lambat.
- Manfaat & Dampak: Bila `implements ShouldQueue` tidak sengaja dihapus dari base class notifikasi, test ini langsung mendeteksinya. Perlu dicermati bahwa import `Notification` di baris 10 tidak dipakai, dan `RefreshDatabase` di baris 15 juga sebenarnya menganggur karena seluruh `User` di bawah dibuat dengan `factory()->make()` (tidak disimpan ke database).

#### Baris 23-41: Verifikasi email reset password untuk admin
```php
    public function test_admin_reset_password_notification_generates_correct_mail()
    {
        $admin = User::factory()->make([
            'nama' => 'Budi Admin',
            'email' => 'admin@asri.com',
            'role' => User::ROLE_ADMIN,
        ]);

        $notification = new AdminResetPasswordNotification('dummy-token-123');
        /** @var MailMessage $mail */
        $mail = $notification->toMail($admin);

        $this->assertEquals('Reset Password Admin - Asri Boarding House', $mail->subject);
        $this->assertEquals('emails.reset-password', $mail->view);
        $this->assertStringContainsString('admin/reset-password/dummy-token-123', $mail->viewData['urlReset']);
        $this->assertEquals('Budi Admin', $mail->viewData['namaPenyewa']);
        $this->assertEquals('Admin', $mail->viewData['roleName']);
        $this->assertEquals(config('auth.passwords.users.expire', 60), $mail->viewData['expireMinutes']);
    }
```
- Arti: Membuat user admin tiruan di memori, memanggil `toMail($admin)` dengan token `'dummy-token-123'`, lalu memeriksa subject, view, URL reset khusus portal admin, nama, label role, dan durasi kedaluwarsa.
- Fungsi: Baris 37 memastikan URL reset mengarah ke path `admin/reset-password/dummy-token-123` (bukan halaman reset penyewa). Baris 38 memperlihatkan bahwa template bersama `emails.reset-password` masih memakai nama key `namaPenyewa` meskipun penerimanya admin (`'Budi Admin'`). Baris 40 mencocokkan `expireMinutes` dengan nilai konfigurasi `auth.passwords.users.expire` (default 60 menit).
- Kegunaan: Menjaga pemisahan jalur reset password antara admin dan penyewa di `asri-boarding-house`.
- Manfaat & Dampak: Jika route reset admin tertukar dengan route penyewa, admin akan terlempar ke portal yang salah saat mengklik link di email.

#### Baris 43-59: Verifikasi email reset password untuk penyewa
```php
    public function test_penyewa_aktif_uses_penyewa_reset_route()
    {
        $user = User::factory()->make([
            'nama' => 'Andi Penyewa',
            'email' => 'penyewa@asri.com',
            'role' => User::ROLE_PENYEWA,
        ]);

        $notification = new PenyewaResetPasswordNotification('tenant-token-456');
        /** @var MailMessage $mail */
        $mail = $notification->toMail($user);

        $this->assertEquals('Reset Password Penyewa - Asri Boarding House', $mail->subject);
        $this->assertStringContainsString('/reset-password/tenant-token-456', $mail->viewData['urlReset']);
        $this->assertEquals('Andi Penyewa', $mail->viewData['namaPenyewa']);
        $this->assertEquals('Penyewa', $mail->viewData['roleName']);
    }
```
- Arti: Mengecek bahwa `PenyewaResetPasswordNotification` memakai subject khusus penyewa, URL berawalan `/reset-password/tenant-token-456`, nama `'Andi Penyewa'`, dan `roleName` `'Penyewa'`.
- Fungsi: Memanggil `toMail($user)` dengan user factory in-memory lalu memverifikasi empat properti `MailMessage`.
- Kegunaan: Memastikan penyewa diarahkan ke halaman reset password milik penyewa, terpisah dari prefix `admin/`.
- Manfaat & Dampak: Memberi kepastian bahwa subject dan URL reset sesuai dengan peran pengguna. Meskipun nama method menyebut `penyewa_aktif`, test ini tidak membuat profil `Penyewa` sehingga yang diuji murni model `User` dengan `ROLE_PENYEWA`.

#### Baris 61-75: Fallback nama penerima ketika kolom `nama` bernilai `null`
```php
    public function test_penyewa_inaktif_uses_default_reset_route()
    {
        $user = User::factory()->make([
            'nama' => null,
            'email' => 'inaktif@asri.com',
            'role' => User::ROLE_PENYEWA,
        ]);

        $notification = new PenyewaResetPasswordNotification('tenant-token-789');
        /** @var MailMessage $mail */
        $mail = $notification->toMail($user);

        $this->assertStringContainsString('/reset-password/tenant-token-789', $mail->viewData['urlReset']);
        $this->assertEquals('Penyewa', $mail->viewData['namaPenyewa']); // Fallback to role name
    }
```
- Arti: Membuat user penyewa dengan `'nama' => null`, lalu memverifikasi URL reset tetap terbentuk normal dan `namaPenyewa` jatuh kembali ke label role `'Penyewa'`.
- Fungsi: Mengecek ekspresi fallback (seperti `$notifiable->nama ?: $roleName`) di dalam kelas notifikasi.
- Kegunaan: Mencegah sapaan di email berbunyi kosong ("Halo ,") ketika akun belum melengkapi nama.
- Manfaat & Dampak: Sama seperti test sebelumnya, meski namanya `penyewa_inaktif`, tidak ada record `Penyewa` berstatus nonaktif di sini; yang benar-benar membedakannya dari test baris 43 adalah nilai `'nama' => null`.

#### Baris 77-97: Dukungan callback statis `createUrlUsing`
```php
    public function test_custom_create_url_callback_is_respected()
    {
        $user = User::factory()->make([
            'nama' => 'Callback Test User',
            'email' => 'callback@asri.com',
        ]);

        AdminResetPasswordNotification::createUrlUsing(function ($notifiable, $token) {
            return 'https://custom-domain.com/reset/' . $token . '?email=' . $notifiable->getEmailForPasswordReset();
        });

        $notification = new AdminResetPasswordNotification('custom-token');
        /** @var MailMessage $mail */
        $mail = $notification->toMail($user);

        $this->assertEquals('https://custom-domain.com/reset/custom-token?email=callback@asri.com', $mail->viewData['urlReset']);

        // Reset callback to avoid side effects
        AdminResetPasswordNotification::createUrlUsing(null);
    }
}
```
- Arti: Mendaftarkan closure kustom lewat `AdminResetPasswordNotification::createUrlUsing(...)`, memanggil `toMail()`, memeriksa URL yang dihasilkan persis mengikuti domain kustom plus query string email, lalu mengembalikan callback ke `null`.
- Fungsi: Meniru mekanisme standar `ResetPassword::createUrlUsing()` milik Laravel agar pembuatan URL reset dapat di-override tanpa membuat subclass baru.
- Kegunaan: Berguna jika aplikasi suatu saat perlu menautkan reset password ke frontend/domain berbeda atau memodifikasi format URL di environment tertentu.
- Manfaat & Dampak: Baris 95 mencoba membersihkan state statis setelah assertion agar test lain tidak ikut menerima URL `custom-domain.com`.

**Catatan Baris Kritis**
- Baris 84-95: `createUrlUsing(null)` diletakkan di akhir method, tidak dibungkus blok `try ... finally` atau ditaruh di `tearDown()`. Jika assertion di baris 92 gagal, PHPUnit langsung keluar lewat `ExpectationFailedException` dan callback `https://custom-domain.com/reset/...` akan tertinggal aktif untuk seluruh test reset password berikutnya dalam proses yang sama.
- Baris 10 dan 15: Import `Illuminate\Notifications\Notification` tidak dipakai, dan trait `RefreshDatabase` memicu migrasi/transaksi database yang sebenarnya tidak diperlukan karena seluruh data user dibuat dengan `make()`.

## `tests/Unit/Requests/LoginRequestTest.php` (72 baris)

**Konteks File**
File ini menguji `App\Http\Requests\Auth\LoginRequest`, Form Request autentikasi yang menangani validasi email dan password saat login. Karena tidak menyentuh database maupun menjalankan `authenticate()` sungguhan, test ini berjalan cepat di memori dan memakai PHP Reflection untuk mengakses method `protected prepareForValidation()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, import, dan cek `authorize()`
```php
<?php

namespace Tests\Unit\Requests;

use App\Http\Requests\Auth\LoginRequest;
use Tests\TestCase;

class LoginRequestTest extends TestCase
{
    /**
     * Test that the request has the correct authorization.
     */
    public function test_authorize_returns_true(): void
    {
        $request = new LoginRequest();
        $this->assertTrue($request->authorize());
    }
```
- Arti: Membuat instance `LoginRequest` dan memeriksa bahwa `authorize()` selalu mengembalikan `true`.
- Fungsi: Memastikan tidak ada penghalang otorisasi pada request login, karena endpoint login memang harus bisa diakses oleh tamu yang belum terautentikasi.
- Kegunaan: Melindungi alur login agar tidak mendadak membalas HTTP 403 Forbidden.
- Manfaat & Dampak: Perubahan satu kata dari `true` ke `false` di `authorize()` akan mengunci seluruh pengguna dari aplikasi; test sederhana ini mengantisipasi hal itu.

#### Baris 19-32: Verifikasi definisi aturan validasi `rules()`
```php
    /**
     * Test validation rules definition.
     */
    public function test_rules_returns_correct_rules(): void
    {
        $request = new LoginRequest();
        $rules = $request->rules();

        $this->assertArrayHasKey('email', $rules);
        $this->assertArrayHasKey('password', $rules);

        $this->assertEquals(['required', 'string', 'email'], $rules['email']);
        $this->assertEquals(['required', 'string'], $rules['password']);
    }
```
- Arti: Mengecek array yang dikembalikan `LoginRequest::rules()` memiliki dua key (`email` dan `password`) dengan daftar aturan yang persis sesuai ekspektasi.
- Fungsi: `email` wajib `['required', 'string', 'email']` dan `password` wajib `['required', 'string']`.
- Kegunaan: Memastikan input login selalu tervalidasi sebelum masuk ke proses pengecekan kredensial dan hashing password.
- Manfaat & Dampak: Karena memakai `assertEquals` langsung pada array, urutan dan isi rule ikut terkunci ketat. Catatannya, test ini menguji struktur definisi array-nya, bukan perilaku validator saat diberi input email rusak atau array nested.

#### Baris 34-53: Sanitasi email pada `prepareForValidation()` via Reflection
```php
    /**
     * Test email sanitization during request preparation.
     */
    public function test_email_sanitization_in_prepare_for_validation(): void
    {
        $request = new LoginRequest();
        
        $reflection = new \ReflectionClass(LoginRequest::class);
        $prepareForValidation = $reflection->getMethod('prepareForValidation');
        $prepareForValidation->setAccessible(true);

        $request->merge([
            'email' => '  USER@Example.Com  ',
            'password' => 'password123',
        ]);

        $prepareForValidation->invoke($request);

        $this->assertEquals('user@example.com', $request->input('email'));
    }
```
- Arti: Memasukkan email berhuruf besar dan diapit spasi (`'  USER@Example.Com  '`), memanggil method `protected prepareForValidation()` memakai `\ReflectionClass`, lalu memastikan nilainya berubah menjadi `'user@example.com'`.
- Fungsi: `setAccessible(true)` membuka akses ke method `protected` pada PHP (mulai PHP 8.1 sebenarnya sudah otomatis, namun tetap aman ditulis untuk kompatibilitas). `merge()` mengisi payload request sebelum `invoke($request)` dijalankan.
- Kegunaan: Menyeragamkan format email ketika pengguna mengetik di ponsel (yang sering otomatis memberi huruf kapital di awal atau spasi di belakang) supaya tidak gagal login atau gagal validasi `email`.
- Manfaat & Dampak: Menguji sanitasi secara terisolasi tanpa perlu melewati pipeline routing penuh. Namun, test ini belum menguji kasus ketika `email` tidak dikirim (`null`) atau bertipe array agar dipastikan `prepareForValidation()` tidak melempar error tipe data.

#### Baris 55-72: Pembentukan `throttleKey()` untuk rate limiting login
```php
    /**
     * Test that throttleKey correctly handles lowercase conversion,
     * trim, and falls back to a safe default IP when the IP is null.
     */
    public function test_throttle_key_generation(): void
    {
        $request = new LoginRequest();
        
        $request->merge([
            'email' => '  USER@Example.Com  ',
        ]);

        // When request IP is not mocked (resolves to null in tests), it should use '127.0.0.1' fallback.
        $key = $request->throttleKey();
        
        $this->assertEquals('user@example.com|127.0.0.1', $key);
    }
}
```
- Arti: Memastikan `throttleKey()` mengubah email menjadi huruf kecil, memangkas spasi pinggir, dan memakai IP fallback `'127.0.0.1'` ketika request tidak memiliki alamat IP, sehingga hasilnya `'user@example.com|127.0.0.1'`.
- Fungsi: `new LoginRequest()` tanpa `Request::create()` membuat `$request->ip()` mengembalikan `null`. Method `throttleKey()` diuji apakah benar-benar menghasilkan string terstandar `email|ip` untuk dipakai `RateLimiter`.
- Kegunaan: Melindungi login `asri-boarding-house` dari serangan brute force. Kalau penyerang mencoba `Admin@mail.com` lalu `admin@mail.com` lalu ` admin@mail.com `, semuanya masuk ke keranjang hitungan rate limit yang sama.
- Manfaat & Dampak: Jika fungsi `trim` atau `lowercase` hilang di `throttleKey()`, penyerang bisa melewati batas percobaan login hanya dengan mengganti huruf besar/kecil atau menambah spasi.

**Catatan Baris Kritis**
- Baris 68-70: Fallback `'127.0.0.1'` di `throttleKey()` memang mencegah key kosong saat IP `null`, tetapi pada test ini belum ada kasus kedua untuk memverifikasi IP sungguhan (misalnya dari `REMOTE_ADDR`) agar yakin `127.0.0.1` tidak di-hardcode permanen. Kalau sampai di-hardcode di produksi, satu akun yang diserang dari satu IP akan mengunci semua IP lain, atau seluruh user bisa kena throttle bersamaan jika key bergantung pada IP.

## `tests/Unit/Requests/UpdatePenyewaRequestTest.php` (37 baris)

**Konteks File**
File ini menguji dua method helper sanitasi internal di `App\Http\Requests\UpdatePenyewaRequest`, yaitu `sanitizeCurrency()` dan `bersihkanNomorHp()`. Form Request tersebut dipakai saat admin memperbarui data penyewa (termasuk nominal harga sewa/deposit dan nomor HP). File ini murni memakai PHP Reflection tanpa menyentuh database, dan tidak menguji `authorize()` maupun `rules()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Namespace, import, dan pembukaan akses Reflection
```php
<?php

namespace Tests\Unit\Requests;

use App\Http\Requests\UpdatePenyewaRequest;
use Tests\TestCase;

class UpdatePenyewaRequestTest extends TestCase
{
    /**
     * Test sanitization for phone numbers and currencies.
     */
    public function test_request_sanitization(): void
    {
        $request = new UpdatePenyewaRequest();

        $reflection = new \ReflectionClass(UpdatePenyewaRequest::class);

        $sanitizeCurrency = $reflection->getMethod('sanitizeCurrency');
        $sanitizeCurrency->setAccessible(true);

        $bersihkanNomorHp = $reflection->getMethod('bersihkanNomorHp');
        $bersihkanNomorHp->setAccessible(true);
```
- Arti: Membuat instance `UpdatePenyewaRequest`, lalu memakai `\ReflectionClass` untuk mengambil dua method private/protected (`sanitizeCurrency` dan `bersihkanNomorHp`) dan mengizinkan pemanggilannya dari luar kelas.
- Fungsi: `getMethod()` mencari definisi method pada kelas tersebut (termasuk yang diwarisi dari trait sanitasi), lalu `setAccessible(true)` membuka visibilitasnya untuk dipanggil lewat `invoke()`.
- Kegunaan: Memungkinkan pengujian langsung logika konversi format angka rupiah dan nomor telepon tanpa perlu menyusun seluruh payload `UpdatePenyewaRequest` lengkap dengan route model binding penyewa.
- Manfaat & Dampak: Test menjadi ringkas dan cepat. Risikonya, karena terikat pada nama method internal via Reflection, jika developer mengubah nama `sanitizeCurrency` atau `bersihkanNomorHp` saat refactor (meskipun perilaku publik `prepareForValidation()` sama), test ini langsung gagal.

#### Baris 25-37: Assertion konversi mata uang dan normalisasi nomor HP
```php
        // Test currency sanitization
        $this->assertEquals(1500000.0, $sanitizeCurrency->invoke($request, '1.500.000'));
        $this->assertEquals(1500000.5, $sanitizeCurrency->invoke($request, '1.500.000,50'));
        $this->assertEquals(1250000.0, $sanitizeCurrency->invoke($request, 1250000));
        $this->assertEquals(1250000.0, $sanitizeCurrency->invoke($request, '1250000.00'));

        // Test phone number sanitization
        $this->assertEquals('628123456789', $bersihkanNomorHp->invoke($request, '0812-3456-789'));
        $this->assertEquals('628123456789', $bersihkanNomorHp->invoke($request, '+628123456789'));
        $this->assertEquals('628123456789', $bersihkanNomorHp->invoke($request, '628123456789'));
        $this->assertEquals('628123456789', $bersihkanNomorHp->invoke($request, '6208123456789'));
    }
}
```
- Arti: Menjalankan empat variasi input uang (`'1.500.000'`, `'1.500.000,50'`, `1250000`, `'1250000.00'`) dan empat variasi nomor HP Indonesia (`'0812-3456-789'`, `'+628123456789'`, `'628123456789'`, `'6208123456789'`), lalu membandingkan hasilnya.
- Fungsi: Untuk uang, semua format Indonesia (titik ribuan, koma desimal) maupun format numerik/SQL (titik desimal `.00`) harus berakhir sebagai angka float yang akurat. Untuk nomor HP, tanda hubung dan `+` dibuang, prefiks `08` diubah jadi `628`, dan kesalahan ketik umum `6208` ikut dirapikan menjadi `628`.
- Kegunaan: Mencegah angka harga sewa `1.500.000` terbaca sebagai `1.5` di database dan menyeragamkan format nomor HP/wali agar siap dipakai layanan notifikasi WhatsApp.
- Manfaat & Dampak: Baris 27 (`1.500.000,50`) dan baris 29 (`1250000.00`) memastikan pemisah titik vs koma tidak saling tertukar. Baris 35 (`6208...`) menangkap typo klasik admin yang mengetik kode negara `62` lalu lupa menghapus angka `0` di depan `8`.

**Catatan Baris Kritis**
- Baris 26-29: Pemakaian `assertEquals` (perbandingan longgar) alih-alih `assertSame` membuat test tetap lolos walau `sanitizeCurrency` mengembalikan string `'1500000'` atau integer `1500000` alih-alih float `1500000.0`. Kasus input kosong (`''`), `null`, `'Rp 1.500.000'`, atau angka negatif juga belum teruji di sini.
- Baris 19-23: Karena test memanggil helper internal langsung, ia tidak membuktikan bahwa `prepareForValidation()` pada `UpdatePenyewaRequest` benar-benar memanggil kedua method tersebut untuk setiap field uang dan nomor HP.

## `tests/Unit/Requests/Admin/AdminRequestsTest.php` (107 baris)

**Konteks File**
File ini menggabungkan pengujian tiga Form Request khusus portal admin: `KonfirmasiReservasiRequest`, `StorePengeluaranRequest`, dan `UpdatePengeluaranRequest`. Ketiganya dipakai di alur konfirmasi reservasi calon penyewa serta pencatatan/pembaruan pengeluaran operasional kos. Suite ini memakai `RefreshDatabase` untuk membuat user `admin` dan `penyewa` via factory, PHP Reflection untuk menjalankan `prepareForValidation()`, dan facade `Validator` untuk mengeksekusi aturan validasi.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Namespace, import tiga Form Request admin, dan `RefreshDatabase`
```php
<?php

namespace Tests\Unit\Requests\Admin;

use App\Http\Requests\Admin\KonfirmasiReservasiRequest;
use App\Http\Requests\Admin\StorePengeluaranRequest;
use App\Http\Requests\Admin\UpdatePengeluaranRequest;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Validator;
use Tests\TestCase;

class AdminRequestsTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan mengimpor tiga Form Request admin, model `User`, serta facade `Validator`.
- Fungsi: `RefreshDatabase` memastikan tabel `users` siap menerima `User::factory()->create(...)` di tiap test dan bersih kembali setelah selesai.
- Kegunaan: Menyediakan fondasi pengujian otorisasi, sanitasi nominal, dan validasi input untuk request-request sisi admin.
- Manfaat & Dampak: Menggunakan `Validator::make` secara langsung memungkinkan test mengecek kombinasi `rules()` dan `messages()` tanpa perlu memukul endpoint controller penuh.

#### Baris 17-43: Sanitasi deposit dan validasi `KonfirmasiReservasiRequest`
```php
    public function test_konfirmasi_reservasi_request_sanitizes_deposit_and_validates(): void
    {
        $admin = User::factory()->create(['role' => 'admin']);

        $payload = [
            'nik' => '3171012345678901',
            'nama_wali' => 'Budi Santoso',
            'no_wali' => '081234567890',
            'deposit' => 'Rp 500.000',
            'catatan_admin' => 'Konfirmasi via admin',
        ];

        $request = new KonfirmasiReservasiRequest();
        $request->setUserResolver(fn() => $admin);
        $request->merge($payload);

        $reflection = new \ReflectionClass(KonfirmasiReservasiRequest::class);
        $method = $reflection->getMethod('prepareForValidation');
        $method->setAccessible(true);
        $method->invoke($request);

        $validator = Validator::make($request->all(), $request->rules(), $request->messages());

        $this->assertTrue($request->authorize());
        $this->assertFalse($validator->fails());
        $this->assertEquals(500000, $request->input('deposit'));
    }
```
- Arti: Membuat user ber-role `admin`, mengisi payload konfirmasi reservasi dengan `'deposit' => 'Rp 500.000'`, menjalankan `prepareForValidation()` via Reflection, lalu memvalidasi seluruh data request.
- Fungsi: `setUserResolver(fn() => $admin)` menyuplai hasil `$this->user()` di dalam `authorize()` tanpa perlu `actingAs()`. Setelah `prepareForValidation()` berjalan, string `'Rp 500.000'` diharapkan bersih menjadi `500000`, `authorize()` mengembalikan `true`, dan `$validator->fails()` mengembalikan `false`.
- Kegunaan: Memastikan form konfirmasi reservasi menerima input deposit berformat rupiah dari admin dan meloloskannya ke service penyimpanan sebagai angka bersih.
- Manfaat & Dampak: Jika input masking di frontend mengirim `'Rp 500.000'` dan logika sanitasi di backend rusak, validasi `numeric` akan menolak request atau menyimpan angka salah. Test ini menjaga jembatan tersebut tetap aman.

#### Baris 45-53: Penolakan otorisasi bagi user non-admin pada `KonfirmasiReservasiRequest`
```php
    public function test_konfirmasi_reservasi_request_denies_non_admin(): void
    {
        $tenant = User::factory()->create(['role' => 'penyewa']);

        $request = new KonfirmasiReservasiRequest();
        $request->setUserResolver(fn() => $tenant);

        $this->assertFalse($request->authorize());
    }
```
- Arti: Memasang user ber-role `penyewa` ke `KonfirmasiReservasiRequest` dan memastikan `authorize()` mengembalikan `false`.
- Fungsi: Memverifikasi pembatasan hak akses berbasis role di level Form Request.
- Kegunaan: Mencegah penyewa biasa (atau akun yang kebocoran route) memanggil aksi konfirmasi reservasi milik admin.
- Manfaat & Dampak: Kalau suatu saat middleware role di route terlepas, layer `authorize()` di Form Request tetap menjadi benteng kedua yang dijamin oleh test ini.

#### Baris 55-80: Sanitasi nominal dan validasi `StorePengeluaranRequest`
```php
    public function test_store_pengeluaran_request_sanitizes_nominal_and_validates(): void
    {
        $admin = User::factory()->create(['role' => 'admin']);

        $payload = [
            'nama_pengeluaran' => 'Listrik Bulanan',
            'kategori' => 'utilitas',
            'nominal' => '1.250.000,00',
            'tanggal_pengeluaran' => '2026-07-30',
        ];

        $request = new StorePengeluaranRequest();
        $request->setUserResolver(fn() => $admin);
        $request->merge($payload);

        $reflection = new \ReflectionClass(StorePengeluaranRequest::class);
        $method = $reflection->getMethod('prepareForValidation');
        $method->setAccessible(true);
        $method->invoke($request);

        $validator = Validator::make($request->all(), $request->rules(), $request->messages());

        $this->assertTrue($request->authorize());
        $this->assertFalse($validator->fails());
        $this->assertEquals(1250000, $request->input('nominal'));
    }
```
- Arti: Menjalankan alur yang serupa untuk `StorePengeluaranRequest` dengan `nominal` berformat `'1.250.000,00'`, lalu mengecek otorisasi admin, kelolosan validasi, dan hasil sanitasi `1250000`.
- Fungsi: `prepareForValidation()` dipanggil via Reflection agar pemisah ribuan titik dan desimal `,00` dibersihkan sebelum `Validator::make` memeriksa `$request->all()`.
- Kegunaan: Menjaga fitur pencatatan pengeluaran kos agar admin bisa mengetik nominal format Indonesia tanpa ditolak oleh rule numerik Laravel.
- Manfaat & Dampak: Mencegah error pembukuan seperti `1.250.000,00` tersimpan menjadi `125000000` (seratus kali lipat) apabila fungsi sanitasi tidak memisahkan dua digit desimal di belakang koma.

#### Baris 82-107: Pewarisan aturan dan validasi gagal pada `UpdatePengeluaranRequest`
```php
    public function test_update_pengeluaran_request_inherits_store_request_validation(): void
    {
        $admin = User::factory()->create(['role' => 'admin']);

        $request = new UpdatePengeluaranRequest();
        $request->setUserResolver(fn() => $admin);

        $this->assertInstanceOf(StorePengeluaranRequest::class, $request);
        $this->assertTrue($request->authorize());

        $payload = [
            'nama_pengeluaran' => '',
            'kategori' => 'kategori_palsu',
            'nominal' => '-1000',
            'tanggal_pengeluaran' => 'bukan-tanggal',
        ];

        $validator = Validator::make($payload, $request->rules(), $request->messages());

        $this->assertTrue($validator->fails());
        $this->assertArrayHasKey('nama_pengeluaran', $validator->errors()->toArray());
        $this->assertArrayHasKey('kategori', $validator->errors()->toArray());
        $this->assertArrayHasKey('nominal', $validator->errors()->toArray());
        $this->assertArrayHasKey('tanggal_pengeluaran', $validator->errors()->toArray());
    }
}
```
- Arti: Memastikan `UpdatePengeluaranRequest` merupakan turunan langsung/tidak langsung dari `StorePengeluaranRequest`, mengizinkan admin, dan menolak keempat field ketika diisi nilai yang melanggar aturan.
- Fungsi: Baris 89 memeriksa relasi pewarisan dengan `assertInstanceOf`. Baris 92-97 mengirim payload rusak: nama kosong, kategori di luar whitelist (`'kategori_palsu'`), nominal negatif (`'-1000'`), dan tanggal tidak valid (`'bukan-tanggal'`). Baris 101-105 memastikan keempat key tersebut muncul di array error validator.
- Kegunaan: Menghindari duplikasi logika validasi antara form tambah dan edit pengeluaran sekaligus mengonfirmasi bahwa keempat field dijaga ketat.
- Manfaat & Dampak: Kalau ada yang melepas pewarisan `extends StorePengeluaranRequest` atau melonggarkan rule `min:` pada `nominal`, test ini langsung menangkapnya.

**Catatan Baris Kritis**
- Baris 45-53 vs 55-106: Penolakan user non-admin (dan user `null` / guest) hanya diuji pada `KonfirmasiReservasiRequest`, belum pada `StorePengeluaranRequest` maupun `UpdatePengeluaranRequest`. Selain itu, `StorePengeluaranRequest` juga belum diuji penolakan input `nominal` negatif atau `kategori` palsu setelah melewati `prepareForValidation()` (di baris 99, `UpdatePengeluaranRequest` memvalidasi `$payload` mentah tanpa menjalankan `prepareForValidation()`).
- Baris 42 dan 79: `assertEquals` dipakai untuk membandingkan `deposit` dan `nominal`, sehingga tipe datanya (string vs int vs float) tidak dicek secara ketat.

## `tests/Unit/Requests/Penyewa/StoreKeluhanRequestTest.php` (191 baris)

**Konteks File**
File ini menjadi yang terpanjang di klaster 02 (191 baris) dan menguji `App\Http\Requests\Penyewa\StoreKeluhanRequest`, Form Request yang dipakai penyewa saat mengirim laporan keluhan kamar atau fasilitas. Berbeda dari file sebelumnya yang memakai prefiks `test_`, suite ini memakai atribut PHP 8 `#[Test]` dari `PHPUnit\Framework\Attributes\Test`. Cakupannya lengkap: empat skenario otorisasi, satu skenario valid, empat skenario gagal validasi (termasuk unggahan file non-gambar), dan satu skenario sanitasi tag HTML.

### Bedah Per Baris / Blok Kode

#### Baris 1-25: Import, properti `$request`, dan `setUp()`
```php
<?php

namespace Tests\Unit\Requests\Penyewa;

use App\Http\Requests\Penyewa\StoreKeluhanRequest;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Validator;
use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;

class StoreKeluhanRequestTest extends TestCase
{
    use RefreshDatabase;

    private StoreKeluhanRequest $request;

    protected function setUp(): void
    {
        parent::setUp();
        $this->request = new StoreKeluhanRequest();
    }
```
- Arti: Menyiapkan kelas test dengan `RefreshDatabase`, properti privat `StoreKeluhanRequest $request`, dan atribut `#[Test]`.
- Fungsi: Setiap method test mendapat instance `StoreKeluhanRequest` baru lewat `setUp()` agar resolver user maupun input request dari test sebelumnya tidak terbawa. `UploadedFile` diimpor untuk memalsukan unggahan foto bukti keluhan.
- Kegunaan: Mengurangi pengulangan baris `new StoreKeluhanRequest()` di hampir semua test.
- Manfaat & Dampak: Isolasi instance per test membuat skenario `setUserResolver` tetap bersih.

#### Baris 27-54: Dua helper privat pembuat `Kamar` dan `Penyewa`
```php
    private function createKamar(): Kamar
    {
        return Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12,
            'harga_bulan' => 1000000,
            'status' => 'terisi',
        ]);
    }

    private function createPenyewa(User $user, string $status = 'aktif'): Penyewa
    {
        $kamar = $this->createKamar();

        return Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'nik' => '320123456789' . rand(1000, 9999),
            'tanggal_masuk' => now(),
            'status' => $status,
            'tanggal_billing' => 1,
            'deposit' => 300000,
            'no_wali' => '081234567890',
            'nama_wali' => 'Nama Wali Test',
        ]);
    }
```
- Arti: Membuat dua method pembantu untuk menyisipkan satu record `Kamar` bernomor `'101'` dan satu record `Penyewa` yang terikat ke `$user` dengan status default `'aktif'`.
- Fungsi: `createPenyewa()` otomatis memanggil `createKamar()` lebih dulu demi memenuhi foreign key `kamar_id`, lalu membangkitkan NIK 16 digit dengan empat angka acak di belakangnya.
- Kegunaan: Mempermudah pembuatan data penyewa aktif dan nonaktif pada test otorisasi.
- Manfaat & Dampak: Jauh lebih rapi daripada menyalin array `Penyewa::create` berkali-kali. Namun, `nomor_kamar` di baris 30 di-hardcode `'101'`, jadi kalau suatu test memanggil `createPenyewa()` dua kali dan kolom `nomor_kamar` berindeks unik, query kedua bakal melempar `UniqueConstraintViolationException`.

#### Baris 56-94: Empat skenario otorisasi `authorize()`
```php
    #[Test]
    public function authorize_fails_for_null_user()
    {
        $this->request->setUserResolver(fn () => null);

        $this->assertFalse($this->request->authorize());
    }

    #[Test]
    public function authorize_fails_for_user_without_tenant_profile()
    {
        $user = User::factory()->create();

        $this->request->setUserResolver(fn () => $user);

        $this->assertFalse($this->request->authorize());
    }

    #[Test]
    public function authorize_fails_for_user_with_inactive_tenant_profile()
    {
        $user = User::factory()->create();
        $this->createPenyewa($user, 'nonaktif');

        $this->request->setUserResolver(fn () => $user);

        $this->assertFalse($this->request->authorize());
    }

    #[Test]
    public function authorize_passes_for_active_tenant()
    {
        $user = User::factory()->create();
        $this->createPenyewa($user, 'aktif');

        $this->request->setUserResolver(fn () => $user);

        $this->assertTrue($this->request->authorize());
    }
```
- Arti: Menguji empat kondisi pengguna terhadap `authorize()`: tamu (`null`), user terdaftar tanpa profil `Penyewa`, user dengan profil `Penyewa` berstatus `'nonaktif'`, dan user dengan profil `Penyewa` berstatus `'aktif'`. Hanya kondisi terakhir yang menghasilkan `true`.
- Fungsi: Tiap test menyuntikkan resolver user lewat `setUserResolver`, lalu memanggil `$this->request->authorize()`.
- Kegunaan: Memastikan hanya penghuni yang sedang aktif menempati kos yang boleh mengirim tiket keluhan baru, sementara mantan penghuni, calon penghuni baru, atau pengunjung tanpa login ditolak.
- Manfaat & Dampak: Menjaga kotak masuk keluhan admin bersih dari spam akun yang sudah keluar kos. Cakupan empat kasus ini juga mencegah error dereference `null` saat `user()` atau `user()->penyewa` tidak ada.

#### Baris 96-109: Validasi sukses dengan data lengkap dan foto bukti palsu
```php
    #[Test]
    public function validation_passes_with_valid_data()
    {
        $data = [
            'judul' => 'Kamar Mandi Bocor',
            'kategori' => 'kamar',
            'deskripsi' => 'Kran air di kamar mandi terus menetes dan tidak bisa dimatikan.',
            'foto_bukti' => UploadedFile::fake()->create('bukti.jpg', 500, 'image/jpeg'),
        ];

        $validator = Validator::make($data, $this->request->rules(), $this->request->messages());

        $this->assertTrue($validator->passes());
    }
```
- Arti: Mengirim payload keluhan yang valid (judul 17 karakter, kategori `'kamar'`, deskripsi cukup panjang, dan file palsu `'bukti.jpg'` berukuran 500 KB dengan MIME `image/jpeg`), lalu memastikan validator lolos.
- Fungsi: `UploadedFile::fake()->create(...)` membuat file sementara berukuran semu 500 KB tanpa membutuhkan ekstensi PHP GD (berbeda dari `image()`).
- Kegunaan: Memverifikasi jalur bahagia pengiriman keluhan beserta lampiran foto bukti.
- Manfaat & Dampak: Pemakaian `create()` dengan MIME `image/jpeg` memang lolos di mesin tanpa ekstensi GD, tetapi tidak menguji validasi dimensi gambar atau pemeriksaan magic bytes jika rule `foto_bukti` suatu hari diperketat dari `mimes`/`mimetypes` ke `image` dengan pengecekan isi file.

#### Baris 111-157: Penolakan judul pendek, kategori tidak valid, dan deskripsi pendek beserta pesan error
```php
    #[Test]
    public function validation_fails_when_judul_is_too_short()
    {
        $data = [
            'judul' => 'AC',
            'kategori' => 'kamar',
            'deskripsi' => 'Deskripsi keluhan yang valid dan panjang.',
        ];

        $validator = Validator::make($data, $this->request->rules(), $this->request->messages());

        $this->assertFalse($validator->passes());
        $this->assertArrayHasKey('judul', $validator->errors()->toArray());
        $this->assertEquals('Judul keluhan minimal 5 karakter.', $validator->errors()->first('judul'));
    }

    #[Test]
    public function validation_fails_when_kategori_is_invalid()
    {
        $data = [
            'judul' => 'Keluhan Fasilitas',
            'kategori' => 'kategori_sembarangan',
            'deskripsi' => 'Deskripsi keluhan yang valid dan panjang.',
        ];

        $validator = Validator::make($data, $this->request->rules(), $this->request->messages());

        $this->assertFalse($validator->passes());
        $this->assertArrayHasKey('kategori', $validator->errors()->toArray());
        $this->assertEquals('Kategori keluhan tidak valid.', $validator->errors()->first('kategori'));
    }

    #[Test]
    public function validation_fails_when_deskripsi_is_too_short()
    {
        $data = [
            'judul' => 'Keluhan Pendek',
            'kategori' => 'kebersihan',
            'deskripsi' => 'Pendek',
        ];

        $validator = Validator::make($data, $this->request->rules(), $this->request->messages());

        $this->assertFalse($validator->passes());
        $this->assertArrayHasKey('deskripsi', $validator->errors()->toArray());
        $this->assertEquals('Deskripsi keluhan minimal 10 karakter.', $validator->errors()->first('deskripsi'));
    }
```
- Arti: Tiga test negatif yang memverifikasi batas panjang minimal `judul` (5 karakter), daftar enum `kategori`, dan batas panjang minimal `deskripsi` (10 karakter), lengkap dengan pengecekan isi teks pesan error bahasa Indonesia dari `$this->request->messages()`.
- Fungsi: Masing-masing mengubah tepat satu field menjadi tidak valid sementara field lainnya valid, lalu mengecek `passes()` bernilai `false`, key error ada, dan kalimat pesan pertamanya cocok persis.
- Kegunaan: Mengunci kontrak pesan validasi yang ditampilkan langsung ke pengguna di antarmuka form keluhan penyewa.
- Manfaat & Dampak: Sekaligus menguji secara tidak langsung bahwa `foto_bukti` bersifat opsional (karena ketiga payload tidak menyertakannya, tapi yang ditolak hanya field bermasalah yang sedang diuji). Namun, kalau copywriting pesan error diubah sedikit saja, assertion string persis ini ikut gagal dan perlu diperbarui.

#### Baris 159-173: Penolakan lampiran `foto_bukti` non-gambar
```php
    #[Test]
    public function validation_fails_when_foto_bukti_is_not_an_image()
    {
        $data = [
            'judul' => 'Lampu Rusak Halaman',
            'kategori' => 'fasilitas_bersama',
            'deskripsi' => 'Lampu taman belakang mati total.',
            'foto_bukti' => UploadedFile::fake()->create('dokumen.pdf', 500, 'application/pdf'),
        ];

        $validator = Validator::make($data, $this->request->rules(), $this->request->messages());

        $this->assertFalse($validator->passes());
        $this->assertArrayHasKey('foto_bukti', $validator->errors()->toArray());
    }
```
- Arti: Mengunggah file palsu `'dokumen.pdf'` bertipe `application/pdf` pada field `foto_bukti` dan memastikan validator menolaknya.
- Fungsi: Membentuk `UploadedFile::fake()->create` dengan ekstensi `.pdf`, menjalankan validator, dan memastikan key `'foto_bukti'` tercatat gagal.
- Kegunaan: Melindungi endpoint upload keluhan agar pengguna tidak bisa mengunggah dokumen arbitrer (seperti PDF atau skrip) ke folder gambar bukti.
- Manfaat & Dampak: Menjaga keamanan dan kestabilan tampilan galeri bukti keluhan di sisi admin. Batas ukuran file maksimal (misalnya di atas 2 MB atau 5 MB) dan file berbahaya seperti `.php`/`.svg` belum punya test khusus di file ini.

#### Baris 175-191: Sanitasi tag HTML dan pemangkasan spasi di `prepareForValidation()`
```php
    #[Test]
    public function prepare_for_validation_sanitizes_html_and_trims_whitespace()
    {
        $request = StoreKeluhanRequest::create('/penyewa/keluhan', 'POST', [
            'judul' => '  <b>AC Kamar Rusak</b>  ',
            'kategori' => 'kamar',
            'deskripsi' => '  <script>alert(1)</script>Pendingin ruangan tidak menyala sejak sore.  ',
        ]);

        $method = new \ReflectionMethod(StoreKeluhanRequest::class, 'prepareForValidation');
        $method->setAccessible(true);
        $method->invoke($request);

        $this->assertEquals('AC Kamar Rusak', $request->input('judul'));
        $this->assertEquals('alert(1)Pendingin ruangan tidak menyala sejak sore.', $request->input('deskripsi'));
    }
}
```
- Arti: Mengirim `judul` berbungkus tag `<b>` dan `deskripsi` berawalan `<script>alert(1)</script>` yang sama-sama diapit spasi, memanggil `prepareForValidation()` via `\ReflectionMethod`, lalu mengecek tag HTML dan spasi pinggirnya terhapus.
- Fungsi: `StoreKeluhanRequest::create(...)` membangun request POST tiruan dengan parameter body langsung (beda dari `$this->request` di `setUp()`). Setelah `invoke($request)`, `judul` menjadi `'AC Kamar Rusak'` dan `deskripsi` menjadi `'alert(1)Pendingin ruangan tidak menyala sejak sore.'`.
- Kegunaan: Mengurangi risiko injeksi markup HTML saat teks keluhan disimpan dan nantinya ditampilkan di portal admin.
- Manfaat & Dampak: Hasil baris 189 memperlihatkan ciri khas `strip_tags()` PHP, yaitu membuang tag `<script>` dan `</script>` sambil menyisakan teks `'alert(1)'` di dalamnya. Itu aman dari eksekusi HTML di Blade selama template tetap memakai `{{ }}`, bukan `{!! !!}`.

**Catatan Baris Kritis**
- Baris 30: `createKamar()` menanamkan `'nomor_kamar' => '101'` secara statis. Aman selama tiap test hanya membuat satu penyewa, namun akan langsung bentrok jika ada test baru yang membuat dua penyewa di satu method.
- Baris 103: `UploadedFile::fake()->create('bukti.jpg', 500, 'image/jpeg')` hanya mengecek metadata nama dan MIME palsu, belum menguji file gambar beneran maupun skenario melebihi batas ukuran unggahan.
- Baris 189: Assert mengunci bahwa `alert(1)` tetap tertinggal di `deskripsi`. Apabila nanti sanitasi ditingkatkan untuk menghapus seluruh blok `<script>...</script>` beserta isinya, assertion ini harus ikut disesuaikan.

## `tests/Unit/Rules/KamarTersediaRuleTest.php` (130 baris)

**Konteks File**
File ini menguji custom validation rule `App\Rules\KamarTersediaRule` yang memastikan `kamar_id` yang dipilih memang ada di database dan boleh ditempati (baik saat mendaftarkan penyewa baru maupun saat mengaktifkan kembali penyewa lama di kamar yang sama). Pengujiannya memanfaatkan `RefreshDatabase` dan memanggil method `validate($attribute, $value, $fail)` langsung memakai closure callback yang menangkap flag kegagalan atau pesan error lewat reference (`&`).

### Bedah Per Baris / Blok Kode

#### Baris 1-36: Import, `RefreshDatabase`, dan dua helper `createKamar` serta `createUser`
```php
<?php

namespace Tests\Unit\Rules;

use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\User;
use App\Rules\KamarTersediaRule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class KamarTersediaRuleTest extends TestCase
{
    use RefreshDatabase;

    private function createKamar(string $status = KamarTersediaRule::STATUS_TERSEDIA): Kamar
    {
        return Kamar::create([
            'nomor_kamar' => 'K-' . rand(100, 999),
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => $status,
        ]);
    }

    private function createUser(): User
    {
        return User::create([
            'nama' => 'Test User',
            'email' => 'user' . rand(1000, 9999) . '@example.com',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);
    }
```
- Arti: Mendeklarasikan suite test dengan `RefreshDatabase` beserta dua helper untuk membuat baris `Kamar` dan `User` menggunakan nomor kamar serta email acak.
- Fungsi: `createKamar()` memakai konstanta `KamarTersediaRule::STATUS_TERSEDIA` sebagai status bawaan agar tetap sinkron dengan kode rule. Nomor kamar diisi `'K-' . rand(100, 999)` dan email diisi `'user' . rand(1000, 9999) . '@example.com'`.
- Kegunaan: Menyediakan data mentah database secara cepat untuk lima skenario uji ketersediaan kamar.
- Manfaat & Dampak: Penggunaan konstanta `STATUS_TERSEDIA` mencegah typo string. Di sisi lain, rentang `rand(100, 999)` hanya punya 900 kemungkinan; saat ini tiap test paling banyak membuat satu kamar sehingga aman, tetapi kalau ada test membuat banyak kamar, risiko bentrok unik cukup nyata (sebaiknya memakai counter atau `User::factory()`).

#### Baris 38-53: Validasi lolos saat status kamar tersedia
```php
    /**
     * Test pass when room status is 'tersedia'.
     */
    public function test_passes_when_kamar_is_available(): void
    {
        $kamar = $this->createKamar(KamarTersediaRule::STATUS_TERSEDIA);

        $rule = new KamarTersediaRule();
        $calledFail = false;

        $rule->validate('kamar_id', $kamar->id, function () use (&$calledFail) {
            $calledFail = true;
        });

        $this->assertFalse($calledFail, 'Available room should pass validation.');
    }
```
- Arti: Membuat kamar berstatus tersedia, menjalankan `$rule->validate()` dengan closure yang mengubah `$calledFail` menjadi `true` jika dipanggil, lalu memastikan closure tersebut tidak pernah terpanggil.
- Fungsi: Di Laravel 10+, interface `ValidationRule` menandakan validasi lolos ketika callback `$fail` tidak dieksekusi. Pass-by-reference `&$calledFail` mengizinkan perubahan variabel di luar closure.
- Kegunaan: Memastikan kamar kosong bisa dipilih saat pendaftaran penyewa baru atau reservasi.
- Manfaat & Dampak: Pengujian tanpa `Validator::make` terasa lebih ringan dan langsung menguji kontrak `ValidationRule` itu sendiri.

#### Baris 55-83: Validasi gagal saat kamar tidak ditemukan dan saat ID bukan angka
```php
    /**
     * Test fail when room is not found.
     */
    public function test_fails_when_kamar_not_found(): void
    {
        $rule = new KamarTersediaRule();
        $errorMessage = null;

        $rule->validate('kamar_id', 99999, function ($message) use (&$errorMessage) {
            $errorMessage = $message;
        });

        $this->assertEquals('Kamar tidak ditemukan.', $errorMessage);
    }

    /**
     * Test fail when input value is not numeric.
     */
    public function test_fails_when_value_is_not_numeric(): void
    {
        $rule = new KamarTersediaRule();
        $errorMessage = null;

        $rule->validate('kamar_id', 'invalid-id', function ($message) use (&$errorMessage) {
            $errorMessage = $message;
        });

        $this->assertEquals('ID Kamar harus berupa angka.', $errorMessage);
    }
```
- Arti: Dua test negatif: ID `99999` yang tidak ada di tabel `kamar` harus menghasilkan `'Kamar tidak ditemukan.'`, sedangkan string `'invalid-id'` harus menghasilkan `'ID Kamar harus berupa angka.'`.
- Fungsi: Alih-alih hanya mengecek boolean, kedua test menangkap argumen `$message` pertama dari closure `$fail` dan mencocokkannya dengan string ekspektasi.
- Kegunaan: Melindungi query pencarian kamar dari input ID aneh (misalnya manipulasi request POST) sekaligus memberi pesan yang jelas ke admin.
- Manfaat & Dampak: Pengecekan non-numerik sebelum query juga menghindari error SQL type casting pada database yang ketat terhadap tipe integer (seperti PostgreSQL).

#### Baris 85-100: Validasi gagal saat kamar berstatus terisi untuk penyewa baru
```php
    /**
     * Test fail when creating new tenant and room is unavailable.
     */
    public function test_fails_for_new_tenant_when_kamar_is_terisi(): void
    {
        $kamar = $this->createKamar('terisi');

        $rule = new KamarTersediaRule();
        $errorMessage = null;

        $rule->validate('kamar_id', $kamar->id, function ($message) use (&$errorMessage) {
            $errorMessage = $message;
        });

        $this->assertEquals('Kamar yang dipilih tidak tersedia.', $errorMessage);
    }
```
- Arti: Membuat kamar berstatus `'terisi'`, memvalidasinya dengan `new KamarTersediaRule()` (tanpa konteks penyewa lama), lalu memastikan `$fail` dipanggil dengan pesan `'Kamar yang dipilih tidak tersedia.'`.
- Fungsi: Mengecek jalur pendaftaran baru di mana kamar yang tidak berstatus tersedia wajib ditolak.
- Kegunaan: Mencegah double booking saat admin menambahkan penyewa baru ke kamar yang sedang dihuni orang lain.
- Manfaat & Dampak: Tanpa guard ini, dua penyewa aktif bisa sama-sama tercatat di satu kamar dan mengacaukan perhitungan okupansi serta tagihan.

#### Baris 102-130: Validasi gagal saat mengaktifkan kembali penyewa di kamar yang tidak tersedia
```php
    /**
     * Test reactivating tenant on same room when room is not available.
     */
    public function test_fails_when_reactivating_tenant_in_unavailable_room(): void
    {
        $kamar = $this->createKamar('perbaikan');
        $user = $this->createUser();

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'harga_sewa' => 1000000,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'status' => KamarTersediaRule::STATUS_NONAKTIF,
            'no_wali' => '08123456789',
            'nama_wali' => 'Wali Test',
        ]);

        $rule = new KamarTersediaRule($penyewa, KamarTersediaRule::STATUS_AKTIF);
        $errorMessage = null;

        $rule->validate('kamar_id', $kamar->id, function ($message) use (&$errorMessage) {
            $errorMessage = $message;
        });

        $this->assertStringContainsString('Kamar tidak tersedia (status kamar:', $errorMessage);
    }
}
```
- Arti: Membuat kamar berstatus `'perbaikan'` dan penyewa berstatus `STATUS_NONAKTIF` yang dulu menempati kamar itu. Saat rule diinisialisasi dengan target status baru `STATUS_AKTIF` (reaktivasi), validasi harus gagal dengan pesan yang memuat `'Kamar tidak tersedia (status kamar:'`.
- Fungsi: Menguji cabang khusus di `KamarTersediaRule` yang membedakan update biasa (penyewa aktif yang tetap di kamarnya sendiri) dari reaktivasi penyewa nonaktif. `assertStringContainsString` dipakai agar test tidak patah jika di dalam tanda kurung disertakan detail status `'perbaikan'`.
- Kegunaan: Mencegah admin menghidupkan kembali akun penyewa lama ke bekas kamarnya ketika kamar tersebut sekarang sedang dalam perbaikan atau sudah diisi penghuni lain.
- Manfaat & Dampak: Skenario ini adalah edge case yang sering lolos kalau rule hanya mengecek `if ($penyewa->kamar_id == $value) return;`. Catatan menarik: baris 107 memakai string `'perbaikan'`, berbeda dari `DashboardAnalyticsServiceTest` yang memakai `'maintenance'` untuk status kamar; jika kolom `status` memakai enum atau konstanta tertentu, konsistensi nilai status ini perlu selalu dijaga.

**Catatan Baris Kritis**
- Baris 19 dan 32: `rand(100, 999)` dan `rand(1000, 9999)` tidak menjamin keunikan jika helper dipanggil berulang dalam satu test.
- Baris 107: Suite ini belum mencakup test positif saat penyewa aktif mengedit datanya sendiri di kamar yang sama (status kamar `'terisi'`), maupun saat penyewa aktif berpindah ke kamar lain yang `'terisi'`. Juga perhatikan penggunaan string `'perbaikan'` dibandingkan `'maintenance'` di test service analitik.

## `tests/Unit/Rules/TanpaPenyewaAktifLainRuleTest.php` (142 baris)

**Konteks File**
File ini menjadi pasangan dari `KamarTersediaRuleTest` dan menguji `App\Rules\TanpaPenyewaAktifLainRule`. Jika rule sebelumnya mengecek kolom `status` di tabel `kamar`, rule ini langsung memeriksa tabel `penyewa` untuk memastikan tidak ada penghuni berstatus `'aktif'` lain di kamar yang sama. Suite ini memakai `RefreshDatabase`, dua helper pembuat `Kamar` dan `User`, serta pola closure `$fail` dengan reference (`&`).

### Bedah Per Baris / Blok Kode

#### Baris 1-36: Import, `RefreshDatabase`, dan helper `createKamar` serta `createUser`
```php
<?php

namespace Tests\Unit\Rules;

use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\User;
use App\Rules\TanpaPenyewaAktifLainRule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class TanpaPenyewaAktifLainRuleTest extends TestCase
{
    use RefreshDatabase;

    private function createKamar(): Kamar
    {
        return Kamar::create([
            'nomor_kamar' => 'K-' . rand(100, 999),
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);
    }

    private function createUser(): User
    {
        return User::create([
            'nama' => 'Test User',
            'email' => 'user' . rand(1000, 9999) . '@example.com',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);
    }
```
- Arti: Mendefinisikan kelas test dengan `RefreshDatabase` dan dua helper yang hampir identik dengan `KamarTersediaRuleTest`, bedanya `createKamar()` di sini tidak menerima parameter status dan selalu menyetel `'tersedia'`.
- Fungsi: Menyediakan data `Kamar` dan `User` untuk memenuhi foreign key saat membuat baris `Penyewa`.
- Kegunaan: Mempercepat penulisan skenario bentrok penghuni aktif pada satu kamar.
- Manfaat & Dampak: Status kamar sengaja dibuat `'tersedia'` walau nanti ada penyewa aktif di dalamnya pada baris 90-102, sehingga test benar-benar membuktikan rule mengecek tabel `penyewa`, tidak tertipu oleh kolom `status` tabel `kamar`.

#### Baris 38-66: Early return ketika status bukan aktif atau `kamarId` kosong
```php
    /**
     * Test pass when status is not 'aktif'.
     */
    public function test_passes_when_status_is_not_aktif(): void
    {
        $rule = new TanpaPenyewaAktifLainRule(1);
        $calledFail = false;

        $rule->validate('status', 'nonaktif', function () use (&$calledFail) {
            $calledFail = true;
        });

        $this->assertFalse($calledFail, 'Non-aktif status should pass without checking.');
    }

    /**
     * Test pass when kamarId is null or empty.
     */
    public function test_passes_when_kamar_id_is_empty(): void
    {
        $rule = new TanpaPenyewaAktifLainRule(null);
        $calledFail = false;

        $rule->validate('status', TanpaPenyewaAktifLainRule::STATUS_AKTIF, function () use (&$calledFail) {
            $calledFail = true;
        });

        $this->assertFalse($calledFail, 'Empty kamarId should pass validation early.');
    }
```
- Arti: Dua test ini memastikan rule langsung lolos tanpa menyentuh pengecekan bentrok apabila nilai `status` yang diajukan `'nonaktif'` atau `kamarId` di konstruktor bernilai `null`.
- Fungsi: Kedua test menginisialisasi `TanpaPenyewaAktifLainRule` lalu memanggil `validate()` pada atribut `'status'` dengan callback yang menaikkan flag `$calledFail`. Keduanya mengharapkan `$calledFail` tetap `false`.
- Kegunaan: Satu kamar tentu boleh punya banyak riwayat mantan penyewa berstatus `'nonaktif'`. Sementara itu, bila `kamar_id` kosong (karena belum dipilih atau gagal di rule `required` milik field `kamar_id`), rule ini tidak perlu ikut memunculkan error membingungkan di field `status`.
- Manfaat & Dampak: Menjaga pesan error di form admin tetap bersih dan mencegah query SQL yang tidak perlu ketika field `kamar_id` masih kosong.

#### Baris 68-83: Validasi lolos saat kamar belum memiliki penyewa aktif
```php
    /**
     * Test pass when status is 'aktif' and no other active tenant exists in room.
     */
    public function test_passes_when_no_other_active_tenant_exists(): void
    {
        $kamar = $this->createKamar();

        $rule = new TanpaPenyewaAktifLainRule($kamar->id);
        $calledFail = false;

        $rule->validate('status', TanpaPenyewaAktifLainRule::STATUS_AKTIF, function () use (&$calledFail) {
            $calledFail = true;
        });

        $this->assertFalse($calledFail, 'Validation should pass if room has no active tenants.');
    }
```
- Arti: Membuat kamar tanpa satu pun baris `Penyewa`, lalu memvalidasi status `STATUS_AKTIF` untuk kamar tersebut; hasilnya harus lolos.
- Fungsi: Mengecek jalur normal query `Penyewa::where('kamar_id', ...)->where('status', 'aktif')->exists()` ketika mengembalikan `false`.
- Kegunaan: Mengizinkan admin mengaktifkan penyewa baru di kamar kosong.
- Manfaat & Dampak: Memastikan tidak ada kondisi logika terbalik (seperti lupa tanda `!`) pada query pengecekan bentrok.

#### Baris 85-112: Validasi gagal saat sudah ada penyewa aktif lain di kamar yang sama
```php
    /**
     * Test fail when another active tenant exists in room.
     */
    public function test_fails_when_another_active_tenant_exists(): void
    {
        $kamar = $this->createKamar();
        $user = $this->createUser();

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'harga_sewa' => 1000000,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'status' => TanpaPenyewaAktifLainRule::STATUS_AKTIF,
            'no_wali' => '08123456789',
            'nama_wali' => 'Wali Test',
        ]);

        $rule = new TanpaPenyewaAktifLainRule($kamar->id);
        $errorMessage = null;

        $rule->validate('status', TanpaPenyewaAktifLainRule::STATUS_AKTIF, function ($message) use (&$errorMessage) {
            $errorMessage = $message;
        });

        $this->assertEquals('Kamar yang dipilih sudah diisi oleh penyewa aktif lain.', $errorMessage);
    }
```
- Arti: Menyisipkan satu penyewa aktif ke `$kamar`, lalu memvalidasi pendaftaran baru (tanpa parameter `ignorePenyewaId`) di kamar yang sama dengan status aktif; rule wajib menolak dengan pesan `'Kamar yang dipilih sudah diisi oleh penyewa aktif lain.'`.
- Fungsi: Menangkap pesan `$fail` ke `$errorMessage` dan membandingkannya dengan string ekspektasi.
- Kegunaan: Melindungi integritas data agar satu kamar tidak pernah punya dua penyewa aktif sekaligus, bahkan jika status kamar di tabel `kamar` sempat tidak sinkron.
- Manfaat & Dampak: Mencegah double occupancy dan kesalahan pengiriman tagihan bulanan ke dua orang berbeda untuk satu kamar yang sama.

#### Baris 114-142: Validasi lolos saat memperbarui data penyewa aktif yang sama
```php
    /**
     * Test pass when updating current tenant (excluding current tenant ID).
     */
    public function test_passes_when_updating_same_active_tenant(): void
    {
        $kamar = $this->createKamar();
        $user = $this->createUser();

        $penyewa = Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'harga_sewa' => 1000000,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'status' => TanpaPenyewaAktifLainRule::STATUS_AKTIF,
            'no_wali' => '08123456789',
            'nama_wali' => 'Wali Test',
        ]);

        $rule = new TanpaPenyewaAktifLainRule($kamar->id, $penyewa->id);
        $calledFail = false;

        $rule->validate('status', TanpaPenyewaAktifLainRule::STATUS_AKTIF, function () use (&$calledFail) {
            $calledFail = true;
        });

        $this->assertFalse($calledFail, 'Validation should pass when updating current active tenant.');
    }
}
```
- Arti: Membuat penyewa aktif `$penyewa`, lalu memvalidasi dengan meneruskan `$penyewa->id` sebagai argumen kedua konstruktor rule; validasi harus lolos karena yang menempati kamar itu adalah dirinya sendiri.
- Fungsi: Menguji klausa pengecualian `->where('id', '!=', $this->ignorePenyewaId)` di dalam `TanpaPenyewaAktifLainRule`.
- Kegunaan: Memungkinkan admin menyimpan perubahan profil penyewa aktif (misalnya ganti nomor wali atau deposit) tanpa diblokir oleh aturan anti-bentrok.
- Manfaat & Dampak: Kalau klausa `!=` terhapus atau argumen kedua tidak diproses, admin tidak akan pernah bisa mengedit data penyewa yang sedang aktif kecuali menonaktifkannya lebih dulu.

**Catatan Baris Kritis**
- Baris 56-66: Test `test_passes_when_kamar_id_is_empty` hanya menguji `null`, belum menguji string kosong `''` atau `0` seperti yang disebut di docblock ("null or empty"). Selain itu, belum ada test ketika di kamar tersebut terdapat penyewa `'nonaktif'` (seharusnya lolos saat penyewa baru aktif masuk).
- Baris 43: `test_passes_when_status_is_not_aktif` tidak memasukkan penyewa aktif di DB, sehingga meskipun ia mengecek `assertFalse($calledFail)`, ia belum membuktikan secara kuat bahwa `nonaktif` tetap lolos saat di kamar ID `1` sungguh-sungguh ada penyewa aktif.

## `tests/Unit/Rules/ValidGoogleMapsEmbedTest.php` (166 baris)

**Konteks File**
File ini berfokus pada keamanan input HTML di `App\Rules\ValidGoogleMapsEmbed`, rule yang memvalidasi kode embed `<iframe>` Google Maps pada pengaturan halaman profil/lokasi kos (yang nantinya dirender sebagai HTML mentah di frontend). Seluruh 8 test berjalan murni di memori tanpa `RefreshDatabase`, mencakup satu iframe sah dan tujuh vektor kesalahan atau percobaan injeksi XSS.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Import dan skenario iframe Google Maps yang valid
```php
<?php

namespace Tests\Unit\Rules;

use App\Rules\ValidGoogleMapsEmbed;
use Tests\TestCase;

class ValidGoogleMapsEmbedTest extends TestCase
{
    /**
     * Test valid Google Maps embed iframe.
     */
    public function test_valid_google_maps_embed(): void
    {
        $rule = new ValidGoogleMapsEmbed();

        $validIframe = '<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3959.6052329388147!2d110.4357388!3d-7.0555541" width="100%" height="450" style="border:0;" allowfullscreen="" loading="lazy"></iframe>';

        $calledFail = false;
        $failCallback = function ($message) use (&$calledFail) {
            $calledFail = true;
        };

        $rule->validate('google_maps_embed', $validIframe, $failCallback);

        $this->assertFalse($calledFail, 'Valid iframe should pass validation.');
    }
```
- Arti: Memberikan potongan iframe standar salinan Google Maps dengan protokol HTTPS, domain `www.google.com/maps/embed`, dan atribut aman (`width`, `height`, `style`, `allowfullscreen`, `loading`), lalu memastikan validasi lolos.
- Fungsi: Menjalankan `$rule->validate('google_maps_embed', ...)` dan memastikan `$failCallback` tidak terpanggil.
- Kegunaan: Memastikan admin tetap bisa menempelkan kode embed resmi dari tombol "Bagikan -> Sematkan peta" Google Maps tanpa tertolak secara keliru.
- Manfaat & Dampak: Menjaga keseimbangan antara keamanan ketat dan kegunaan nyata: kalau whitelist atribut terlalu sempit (misalnya lupa `loading` atau `allowfullscreen`), test ini langsung gagal.

#### Baris 29-67: Penolakan format non-iframe dan host di luar domain Google
```php
    /**
     * Test invalid iframe format (missing start/end tags).
     */
    public function test_invalid_iframe_format(): void
    {
        $rule = new ValidGoogleMapsEmbed();

        $invalidIframe = 'https://www.google.com/maps/embed';

        $calledFail = false;
        $failCallback = function ($message) use (&$calledFail) {
            $calledFail = true;
            $this->assertStringContainsString('harus diawali dengan <iframe', $message);
        };

        $rule->validate('google_maps_embed', $invalidIframe, $failCallback);

        $this->assertTrue($calledFail, 'Invalid format should fail validation.');
    }

    /**
     * Test disallowed host (not google.com).
     */
    public function test_disallowed_host(): void
    {
        $rule = new ValidGoogleMapsEmbed();

        $invalidIframe = '<iframe src="https://www.attacker.com/maps/embed" width="100%"></iframe>';

        $calledFail = false;
        $failCallback = function ($message) use (&$calledFail) {
            $calledFail = true;
            $this->assertStringContainsString('domain Google resmi', $message);
        };

        $rule->validate('google_maps_embed', $invalidIframe, $failCallback);

        $this->assertTrue($calledFail, 'Disallowed host should fail validation.');
    }
```
- Arti: Test pertama menolak URL polos tanpa tag `<iframe>...</iframe>` dengan pesan memuat `'harus diawali dengan <iframe'`. Test kedua menolak iframe yang `src`-nya mengarah ke `www.attacker.com` dengan pesan memuat `'domain Google resmi'`.
- Fungsi: Di dalam `$failCallback`, selain mengubah `$calledFail = true`, kedua test juga memeriksa cuplikan teks pesan error. Baris `assertTrue($calledFail)` di akhir memastikan callback memang benar-benar tereksekusi (sehingga assertion di dalam closure tidak pernah terlewat).
- Kegunaan: Mencegah admin salah menempelkan tautan biasa dan menutup celah penyisipan halaman phishing/clickjacking pihak ketiga melalui `iframe`.
- Manfaat & Dampak: Jika rule cuma mengecek string `maps/embed` tanpa memverifikasi `parse_url($src, PHP_URL_HOST)`, payload `attacker.com/maps/embed` akan lolos. Test kedua membuktikan pengecekan host bekerja.

#### Baris 69-125: Penolakan tiga vektor serangan XSS (`onload`, tag ekstra, dan komentar HTML)
```php
    /**
     * Test disallowed iframe attributes (e.g. onload script).
     */
    public function test_disallowed_attributes(): void
    {
        $rule = new ValidGoogleMapsEmbed();

        $invalidIframe = '<iframe src="https://www.google.com/maps/embed" onload="alert(1)"></iframe>';

        $calledFail = false;
        $failCallback = function ($message) use (&$calledFail) {
            $calledFail = true;
            $this->assertStringContainsString('tidak diperbolehkan', $message);
        };

        $rule->validate('google_maps_embed', $invalidIframe, $failCallback);

        $this->assertTrue($calledFail, 'Iframe with onload attribute should fail validation.');
    }

    /**
     * Test XSS injection after the iframe.
     */
    public function test_xss_injection_after_iframe(): void
    {
        $rule = new ValidGoogleMapsEmbed();

        $invalidIframe = '<iframe src="https://www.google.com/maps/embed"></iframe><script>alert(1)</script><iframe></iframe>';

        $calledFail = false;
        $failCallback = function ($message) use (&$calledFail) {
            $calledFail = true;
        };

        $rule->validate('google_maps_embed', $invalidIframe, $failCallback);

        $this->assertTrue($calledFail, 'Iframe with script tag appended should fail validation.');
    }

    /**
     * Test XSS injection via comments and iframe manipulation.
     */
    public function test_xss_injection_via_comments(): void
    {
        $rule = new ValidGoogleMapsEmbed();

        $invalidIframe = '<iframe src="https://www.google.com/maps/embed"></iframe><script>alert(1)</script><!-- </iframe>';

        $calledFail = false;
        $failCallback = function ($message) use (&$calledFail) {
            $calledFail = true;
        };

        $rule->validate('google_maps_embed', $invalidIframe, $failCallback);

        $this->assertTrue($calledFail, 'Iframe with comment-based XSS payload should fail validation.');
    }
```
- Arti: Tiga test keamanan yang menyuntikkan event handler `onload="alert(1)"`, menyelipkan `<script>alert(1)</script>` di antara dua iframe, dan menyelipkan `<script>` diikuti komentar HTML `<!-- </iframe>` untuk mengecoh parser regex naif yang cuma mengecek awal `<iframe` dan akhir `</iframe>`.
- Fungsi: Ketiga payload wajib memicu `$failCallback`. Khusus atribut terlarang (`onload`), test juga memastikan pesan error memuat kata `'tidak diperbolehkan'`.
- Kegunaan: Melindungi seluruh pengunjung situs dari Stored XSS karena field embed peta biasanya ditampilkan tanpa escaping (`{!! !!}`).
- Manfaat & Dampak: Payload di baris 96 dan 115 dirancang khusus untuk mematahkan validasi berbasis `str_starts_with` / `str_ends_with` atau regex greedy `^<iframe.*</iframe>$`. Lolosnya ketiga test ini menandakan rule melakukan parsing DOM atau pemeriksaan struktur ketat.

#### Baris 127-166: Penolakan protokol HTTP (non-HTTPS) dan elemen HTML bersarang
```php
    /**
     * Test non-HTTPS source.
     */
    public function test_non_https_src(): void
    {
        $rule = new ValidGoogleMapsEmbed();

        $invalidIframe = '<iframe src="http://www.google.com/maps/embed"></iframe>';

        $calledFail = false;
        $failCallback = function ($message) use (&$calledFail) {
            $calledFail = true;
            $this->assertStringContainsString('protokol HTTPS', $message);
        };

        $rule->validate('google_maps_embed', $invalidIframe, $failCallback);

        $this->assertTrue($calledFail, 'HTTP source should fail validation.');
    }

    /**
     * Test nested HTML element inside iframe.
     */
    public function test_nested_element_inside_iframe(): void
    {
        $rule = new ValidGoogleMapsEmbed();

        $invalidIframe = '<iframe src="https://www.google.com/maps/embed"><div>Fallback</div></iframe>';

        $calledFail = false;
        $failCallback = function ($message) use (&$calledFail) {
            $calledFail = true;
        };

        $rule->validate('google_maps_embed', $invalidIframe, $failCallback);

        $this->assertTrue($calledFail, 'Iframe containing other HTML elements should fail validation.');
    }
}
```
- Arti: Memastikan `src` yang memakai `http://` (non-HTTPS) ditolak dengan pesan memuat `'protokol HTTPS'`, dan iframe yang berisi elemen anak (`<div>Fallback</div>`) juga ditolak.
- Fungsi: Kedua test menjalankan `validate()` dan mengharapkan `$calledFail` bernilai `true`.
- Kegunaan: Mencegah error mixed-content di browser saat website berjalan di HTTPS serta menutup celah penyelundupan markup di dalam body `<iframe>` (seperti `<img onerror=...>` atau fallback text).
- Manfaat & Dampak: Menjaga agar elemen yang diterima murni satu tag `<iframe>` kosong dari sumber Google terenkripsi.

**Catatan Baris Kritis**
- Baris 92-164: Meskipun 7 kasus negatif sudah bagus, ada beberapa edge case keamanan klasik yang belum diuji di sini: subdomain palsu (`https://www.google.com.attacker.com/maps/embed`), path Google di luar embed (`https://www.google.com/url?q=...`), atribut `srcdoc` atau `javascript:` URI, input non-string (`null`/array), dan nilai `style` berbahaya (misalnya `position:fixed;inset:0` atau `expression()`).

## `tests/Unit/Services/AdminPenyewaServiceTest.php` (100 baris)

**Konteks File**
File ini menguji `App\Services\AdminPenyewaService`, service yang dipakai controller admin untuk memfilter daftar penyewa dan mendaftarkan penyewa baru secara manual. Pengujiannya menggabungkan `RefreshDatabase` (menyimpan record nyata ke tabel `users`, `kamar`, dan `penyewa`), `Queue::fake()` untuk menahan pengiriman job `KirimWelcomeMessageJob`, serta mock `BillingService` dari PHPUnit (`$this->createMock`) untuk memutus ketergantungan ke pembuatan tagihan awal.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Import, `RefreshDatabase`, `Queue::fake()`, dan injeksi mock `BillingService`
```php
<?php

namespace Tests\Unit\Services;

use Tests\TestCase;
use App\Services\AdminPenyewaService;
use App\Services\BillingService;
use App\Models\Kamar;
use App\Models\User;
use App\Models\Penyewa;
use App\Jobs\KirimWelcomeMessageJob;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;
use Exception;

class AdminPenyewaServiceTest extends TestCase
{
    use RefreshDatabase;

    protected AdminPenyewaService $service;

    protected function setUp(): void
    {
        parent::setUp();
        Queue::fake();
        $billingService = $this->createMock(BillingService::class);
        $this->service = new AdminPenyewaService($billingService);
    }
```
- Arti: Menyiapkan instance `AdminPenyewaService` di `setUp()` dengan `Queue::fake()` aktif dan dependency `BillingService` diganti mock stub PHPUnit.
- Fungsi: `$this->createMock(BillingService::class)` membuat objek palsu yang tidak menjalankan kode asli `BillingService` dan mengembalikan nilai default tanpa ekspektasi pemanggilan. `Queue::fake()` mencegat semua `dispatch()` job agar tidak benar-benar berjalan.
- Kegunaan: Memfokuskan pengujian pada tanggung jawab `AdminPenyewaService` (query filter, buat user dan penyewa, cek ketersediaan kamar, dispatch welcome job) tanpa tercampur detail internal `BillingService` maupun layanan pesan keluar.
- Manfaat & Dampak: Eksekusi menjadi stabil dan cepat. Karena memakai stub tanpa `expects($this->once())`, test ini memang tidak memverifikasi apakah `AdminPenyewaService` memanggil method tertentu di `BillingService`.

#### Baris 30-48: Filter `getPenyewaQuery()` berdasarkan kata kunci pencarian dan status
```php
    public function test_get_penyewa_query_filters_by_search_and_status(): void
    {
        $user1 = User::create(['nama' => 'Budi Santoso', 'email' => 'budi@example.com', 'no_hp' => '0811111111', 'password' => bcrypt('pass'), 'role' => 'penyewa']);
        $user2 = User::create(['nama' => 'Siti Aminah', 'email' => 'siti@example.com', 'no_hp' => '0822222222', 'password' => bcrypt('pass'), 'role' => 'penyewa']);

        $kamar1 = Kamar::create(['nomor_kamar' => '101', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12.0, 'harga_bulan' => 1000000, 'status' => 'terisi']);
        $kamar2 = Kamar::create(['nomor_kamar' => '102', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12.0, 'harga_bulan' => 1000000, 'status' => 'tersedia']);

        Penyewa::create(['user_id' => $user1->id, 'kamar_id' => $kamar1->id, 'harga_sewa' => 1000000, 'status' => 'aktif', 'nik' => '11111', 'tanggal_masuk' => now()->toDateString(), 'tanggal_billing' => 1, 'tipe_sewa' => 'bulanan', 'durasi' => 6, 'nama_wali' => 'Wali 1', 'no_wali' => '0811111111']);
        Penyewa::create(['user_id' => $user2->id, 'kamar_id' => $kamar2->id, 'harga_sewa' => 1000000, 'status' => 'nonaktif', 'nik' => '22222', 'tanggal_masuk' => now()->toDateString(), 'tanggal_billing' => 1, 'tipe_sewa' => 'bulanan', 'durasi' => 6, 'nama_wali' => 'Wali 2', 'no_wali' => '0822222222']);

        $resultSearch = $this->service->getPenyewaQuery(['search' => 'Budi'])->get();
        $this->assertCount(1, $resultSearch);
        $this->assertEquals('Budi Santoso', $resultSearch->first()->user->nama);

        $resultStatus = $this->service->getPenyewaQuery(['status' => 'aktif'])->get();
        $this->assertCount(1, $resultStatus);
        $this->assertEquals('aktif', $resultStatus->first()->status);
    }
```
- Arti: Menyisipkan dua penyewa (Budi yang aktif di kamar 101, Siti yang nonaktif di kamar 102), lalu mengecek dua pemanggilan `getPenyewaQuery()`: filter `['search' => 'Budi']` mengembalikan 1 hasil bernama `'Budi Santoso'`, dan filter `['status' => 'aktif']` mengembalikan 1 hasil berstatus `'aktif'`.
- Fungsi: `getPenyewaQuery()` mengembalikan Eloquent Builder sehingga test memanggil `->get()` untuk mengeksekusi query SQL ke database pengujian.
- Kegunaan: Memastikan fitur pencarian nama dan dropdown filter status pada halaman indeks penyewa admin bekerja akurat.
- Manfaat & Dampak: Karena `search` mencari lintas relasi `user.nama` (biasanya lewat `whereHas`), test terhadap DB nyata ini jauh lebih andal daripada mocking query builder.

#### Baris 50-75: Pendaftaran penyewa baru berhasil dan mendorong `KirimWelcomeMessageJob`
```php
    public function test_register_penyewa_success(): void
    {
        $admin = User::create(['nama' => 'Admin', 'email' => 'admin@example.com', 'no_hp' => '0800000000', 'password' => bcrypt('pass'), 'role' => 'admin']);
        $kamar = Kamar::create(['nomor_kamar' => '103', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12.0, 'harga_bulan' => 1200000, 'status' => 'tersedia']);

        $data = [
            'nama'          => 'Penyewa Baru',
            'email'         => 'penyewabaru@example.com',
            'no_hp'         => '081234567890',
            'kamar_id'      => $kamar->id,
            'nik'           => '3512345678900001',
            'tanggal_masuk' => now()->toDateString(),
            'tipe_sewa'     => 'bulanan',
            'durasi'        => 6,
            'nama_wali'     => 'Wali Penyewa',
            'no_wali'       => '081299998888',
        ];

        $penyewa = $this->service->registerPenyewa($data, $admin->id);

        $this->assertInstanceOf(Penyewa::class, $penyewa);
        $this->assertDatabaseHas('users', ['email' => 'penyewabaru@example.com']);
        $this->assertDatabaseHas('penyewa', ['nik' => '3512345678900001']);

        Queue::assertPushed(KirimWelcomeMessageJob::class);
    }
```
- Arti: Membuat satu admin dan satu kamar `'tersedia'`, memanggil `registerPenyewa($data, $admin->id)`, lalu memverifikasi nilai balik bertipe `Penyewa`, baris baru tercatat di tabel `users` dan `penyewa`, serta `KirimWelcomeMessageJob` masuk ke antrean.
- Fungsi: `assertDatabaseHas` mengecek keberadaan record di dua tabel secara langsung. `Queue::assertPushed` memverifikasi job sambutan (yang berisi kredensial awal penyewa) didorong ke queue.
- Kegunaan: Menguji alur utama pendaftaran penghuni baru lewat panel admin.
- Manfaat & Dampak: Memberi jaminan bahwa pembuatan akun user, profil penyewa, dan penjadwalan pesan selamat datang berjalan selaras.

#### Baris 77-100: Pendaftaran penyewa gagal saat kamar sudah terisi
```php
    public function test_register_penyewa_fails_when_room_not_available(): void
    {
        $this->expectException(Exception::class);
        $this->expectExceptionMessage('Kamar ini sudah terisi oleh penyewa lain.');

        $admin = User::create(['nama' => 'Admin', 'email' => 'admin2@example.com', 'no_hp' => '0800000001', 'password' => bcrypt('pass'), 'role' => 'admin']);
        $kamar = Kamar::create(['nomor_kamar' => '104', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12.0, 'harga_bulan' => 1200000, 'status' => 'terisi']);

        $data = [
            'nama'          => 'Penyewa Gagal',
            'email'         => 'gagal@example.com',
            'no_hp'         => '081234567891',
            'kamar_id'      => $kamar->id,
            'nik'           => '3512345678900002',
            'tanggal_masuk' => now()->toDateString(),
            'tipe_sewa'     => 'bulanan',
            'durasi'        => 1,
            'nama_wali'     => 'Wali Penyewa',
            'no_wali'       => '081299998888',
        ];

        $this->service->registerPenyewa($data, $admin->id);
    }
}
```
- Arti: Menyiapkan kamar berstatus `'terisi'`, memasang ekspektasi `Exception` dengan pesan `'Kamar ini sudah terisi oleh penyewa lain.'`, lalu memanggil `registerPenyewa()`.
- Fungsi: Memverifikasi lapisan pengaman kedua di level service (di luar Form Request), sehingga walau dua admin submit hampir bersamaan atau pemanggilan datang dari kode lain, kamar terisi tetap ditolak.
- Kegunaan: Mencegah race condition dan double booking saat pendaftaran penyewa baru.
- Manfaat & Dampak: Karena exception dipasang sebelum `registerPenyewa()`, PHPUnit berhenti tepat saat exception dilempar. Namun, karena itu pula test ini tidak mengecek setelah `catch` apakah transaksi di-rollback (yaitu `gagal@example.com` tidak telanjur masuk tabel `users` dan `Queue::assertNotPushed`).

**Catatan Baris Kritis**
- Baris 68-74: `test_register_penyewa_success` belum mengecek apakah `status` kamar `103` ikut berubah menjadi `'terisi'`, apakah `role` user baru adalah `'penyewa'`, apakah `require_password_change` aktif, dan apakah method di mock `BillingService` terpanggil (di baris 26 hanya dibuat stub).
- Baris 79-98: Test kegagalan pendaftaran belum memverifikasi bahwa tabel `users` bebas dari `'gagal@example.com'` dan tidak ada `KirimWelcomeMessageJob` yang terdorong saat exception terjadi.

## `tests/Unit/Services/AuthRedirectServiceTest.php` (104 baris)

**Konteks File**
File ini menguji `App\Services\AuthRedirectService::resolvePostAuthDestination(User $user)`, service penentu halaman tujuan setelah pengguna berhasil login atau menyelesaikan registrasi (termasuk login OAuth yang menyisakan nomor HP sementara berawalan `temp_`). Suite ini memakai `RefreshDatabase` untuk memverifikasi keempat tingkat prioritas tujuan redirect: lengkapi profil, dashboard penyewa aktif, dashboard reservasi pending, dan fallback halaman landing.

### Bedah Per Baris / Blok Kode

#### Baris 1-23: Import, `RefreshDatabase`, dan inisialisasi service
```php
<?php

namespace Tests\Unit\Services;

use Tests\TestCase;
use App\Services\AuthRedirectService;
use App\Models\User;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Reservasi;
use Illuminate\Foundation\Testing\RefreshDatabase;

class AuthRedirectServiceTest extends TestCase
{
    use RefreshDatabase;

    protected AuthRedirectService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = new AuthRedirectService();
    }
```
- Arti: Menyiapkan kelas test dengan `RefreshDatabase` dan membuat instance `AuthRedirectService` baru pada setiap `setUp()`.
- Fungsi: `AuthRedirectService` diinstansiasi langsung dengan `new` tanpa argumen konstruktor, menandakan kelas ini tidak membutuhkan dependency eksternal selain model Eloquent.
- Kegunaan: Menguji pohon keputusan redirect pasca-autentikasi untuk empat profil pengguna berbeda.
- Manfaat & Dampak: Memastikan setiap test dimulai dengan state database kosong sehingga relasi `Penyewa` atau `Reservasi` dari test lain tidak ikut terhitung.

#### Baris 25-39: Prioritas 1, redirect ke `profil.complete` bila nomor HP sementara
```php
    public function test_redirects_to_profil_complete_if_phone_incomplete(): void
    {
        $user = User::create([
            'nama' => 'User Temp',
            'email' => 'temp@example.com',
            'no_hp' => 'temp_123456789',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);

        $destination = $this->service->resolvePostAuthDestination($user);

        $this->assertEquals('route', $destination['type']);
        $this->assertEquals('profil.complete', $destination['target']);
    }
```
- Arti: Membuat user dengan `no_hp` berawalan `'temp_'` (`'temp_123456789'`), lalu mengecek bahwa tujuan yang dikembalikan adalah `['type' => 'route', 'target' => 'profil.complete']`.
- Fungsi: Menguji cabang pengecekan kelengkapan nomor HP (biasanya terjadi pada akun yang baru mendaftar lewat Google OAuth sehingga belum mengisi nomor HP asli).
- Kegunaan: Memaksa pengguna baru melengkapi nomor HP lebih dulu sebelum masuk ke alur reservasi atau dashboard, agar notifikasi WhatsApp dan kontak darurat dapat berjalan.
- Manfaat & Dampak: Jika deteksi prefiks `temp_` berubah atau rusak, pengguna Google login akan lolos ke halaman lain dengan nomor HP palsu yang gagal saat dikirim pesan tagihan.

#### Baris 41-57: Prioritas 2, redirect penyewa aktif ke `penyewa.dashboard`
```php
    public function test_redirects_active_tenant_to_penyewa_dashboard(): void
    {
        $user = User::create([
            'nama' => 'User Tenant',
            'email' => 'tenant@example.com',
            'no_hp' => '08123456789',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);
        $kamar = Kamar::create(['nomor_kamar' => '101', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12.0, 'harga_bulan' => 1000000, 'status' => 'terisi']);
        Penyewa::create(['user_id' => $user->id, 'kamar_id' => $kamar->id, 'harga_sewa' => 1000000, 'status' => 'aktif', 'nik' => '111', 'tanggal_masuk' => now()->toDateString(), 'tanggal_billing' => 1, 'tipe_sewa' => 'bulanan', 'durasi' => 1, 'nama_wali' => 'Wali Tenant', 'no_wali' => '081234567890']);

        $destination = $this->service->resolvePostAuthDestination($user);

        $this->assertEquals('route', $destination['type']);
        $this->assertEquals('penyewa.dashboard', $destination['target']);
    }
```
- Arti: Membuat user dengan nomor HP normal yang memiliki profil `Penyewa` berstatus `'aktif'`, lalu memastikan tujuannya adalah route `'penyewa.dashboard'`.
- Fungsi: Mengecek cabang identifikasi penghuni aktif melalui relasi `penyewa` di database.
- Kegunaan: Membawa penghuni aktif langsung ke dashboard tagihan dan keluhan begitu selesai login.
- Manfaat & Dampak: Mencegah penyewa aktif nyasar ke halaman landing atau halaman reservasi lama.

#### Baris 59-87: Prioritas 3, redirect user dengan reservasi `pending` ke `penyewa.reservasi.dashboard`
```php
    public function test_redirects_user_with_pending_reservasi_to_reservasi_dashboard(): void
    {
        $user = User::create([
            'nama' => 'User Reservasi',
            'email' => 'res@example.com',
            'no_hp' => '08123456789',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);
        $kamar = Kamar::create(['nomor_kamar' => '102', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12.0, 'harga_bulan' => 1000000, 'status' => 'tersedia']);
        Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'order_id' => 'RSV-TEST-1',
            'tanggal_mulai' => now()->toDateString(),
            'tanggal_selesai' => now()->addMonth()->toDateString(),
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
            'total_harga' => 1000000,
            'nominal_dp' => 300000,
            'nominal_sisa' => 700000,
            'status' => 'pending',
        ]);

        $destination = $this->service->resolvePostAuthDestination($user);

        $this->assertEquals('route', $destination['type']);
        $this->assertEquals('penyewa.reservasi.dashboard', $destination['target']);
    }
```
- Arti: Membuat user tanpa profil `Penyewa` yang memiliki satu catatan `Reservasi` berstatus `'pending'`, lalu memastikan tujuannya diarahkan ke route `'penyewa.reservasi.dashboard'`.
- Fungsi: Menyisipkan baris lengkap `Reservasi` (`RSV-TEST-1`, DP 300.000, sisa 700.000, status `'pending'`) lalu mengecek `resolvePostAuthDestination($user)`.
- Kegunaan: Memudahkan calon penghuni yang baru saja memesan kamar dan kembali login untuk langsung melihat status pembayaran DP atau konfirmasi admin.
- Manfaat & Dampak: Tanpa cabang ini, calon penyewa harus mencari sendiri halaman status reservasinya dari halaman depan.

#### Baris 89-104: Fallback ke `landing.index` bagi user tanpa status aktif maupun reservasi
```php
    public function test_fallback_redirects_to_landing_index(): void
    {
        $user = User::create([
            'nama' => 'User Guest',
            'email' => 'guest@example.com',
            'no_hp' => '08123456789',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);

        $destination = $this->service->resolvePostAuthDestination($user);

        $this->assertEquals('route', $destination['type']);
        $this->assertEquals('landing.index', $destination['target']);
    }
}
```
- Arti: Membuat user biasa dengan nomor HP lengkap, tanpa record `Penyewa` dan tanpa `Reservasi`, lalu memastikan tujuannya jatuh ke `'landing.index'`.
- Fungsi: Menguji cabang default di akhir `resolvePostAuthDestination()`.
- Kegunaan: Mengarahkan akun terdaftar baru yang belum memesan kamar ke halaman utama supaya bisa memilih kamar.
- Manfaat & Dampak: Mengonfirmasi bahwa service tidak mengembalikan `null` atau melempar exception ketika tidak satu pun kondisi khusus terpenuhi.

**Catatan Baris Kritis**
- Baris 25-103: Keempat skenario diuji secara terpisah (masing-masing hanya memenuhi satu kondisi). Test belum menguji urutan prioritas saat dua kondisi aktif bersamaan, misalnya user yang punya `no_hp` `'temp_'` sekaligus `Reservasi` pending, atau penyewa aktif yang masih punya riwayat `Reservasi` pending/dibayar. Selain itu, kasus role `admin`, `no_hp` kosong/`null`, serta parameter `intendedUrl` (jika didukung service) belum tercakup di file ini.

## `tests/Unit/Services/DashboardAnalyticsServiceTest.php` (49 baris)

**Konteks File**
File ini menguji `App\Services\DashboardAnalyticsService::getDashboardMetrics()`, service yang menyuplai angka ringkasan okupansi kamar dan seri data grafik 12 bulan untuk halaman dashboard admin. Pengujiannya memakai `RefreshDatabase`, atribut PHP 8 `#[Test]`, dan mengambil instance service lewat service container `app(DashboardAnalyticsService::class)` (bukan `new` langsung).

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Import, `RefreshDatabase`, dan resolusi service dari container
```php
<?php

namespace Tests\Unit\Services;

use Tests\TestCase;
use App\Models\Kamar;
use App\Services\DashboardAnalyticsService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use PHPUnit\Framework\Attributes\Test;

class DashboardAnalyticsServiceTest extends TestCase
{
    use RefreshDatabase;

    private DashboardAnalyticsService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = app(DashboardAnalyticsService::class);
    }
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan menyuntikkan `DashboardAnalyticsService` ke properti `$this->service` lewat helper `app()`.
- Fungsi: `app(DashboardAnalyticsService::class)` membiarkan container Laravel menyelesaikan seluruh dependency konstruktor service secara otomatis (jika ada), sekaligus menguji bahwa kelasnya memang bisa di-resolve tanpa binding error.
- Kegunaan: Menyiapkan instance analitik segar untuk setiap method test.
- Manfaat & Dampak: Kalau konstruktor `DashboardAnalyticsService` kelak menerima dependency baru yang terdaftar di container, test ini tidak perlu diubah pemanggilannya.

#### Baris 23-38: Perhitungan metrik okupansi dan status kamar
```php
    #[Test]
    public function it_calculates_room_occupancy_metrics_correctly()
    {
        Kamar::create(['nomor_kamar' => '101', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12, 'harga_bulan' => 1000000, 'status' => 'terisi']);
        Kamar::create(['nomor_kamar' => '102', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12, 'harga_bulan' => 1000000, 'status' => 'terisi']);
        Kamar::create(['nomor_kamar' => '103', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12, 'harga_bulan' => 1000000, 'status' => 'tersedia']);
        Kamar::create(['nomor_kamar' => '104', 'lantai' => 1, 'tipe' => 'standar', 'luas_m2' => 12, 'harga_bulan' => 1000000, 'status' => 'maintenance']);

        $metrics = $this->service->getDashboardMetrics();

        $this->assertEquals(4, $metrics['totalKamar']);
        $this->assertEquals(2, $metrics['kamarTerisi']);
        $this->assertEquals(1, $metrics['kamarTersedia']);
        $this->assertEquals(1, $metrics['kamarMaintenance']);
        $this->assertEquals(50.0, $metrics['occupancyRate']);
    }
```
- Arti: Membuat empat kamar (dua `'terisi'`, satu `'tersedia'`, satu `'maintenance'`), memanggil `getDashboardMetrics()`, lalu mengecek `totalKamar` = 4, `kamarTerisi` = 2, `kamarTersedia` = 1, `kamarMaintenance` = 1, dan `occupancyRate` = `50.0` (2 dari 4 kamar, artinya kamar maintenance ikut dihitung sebagai penyebut).
- Fungsi: Menjalankan query agregasi status kamar di service dan membandingkan kelima angka metrik hasil perhitungannya.
- Kegunaan: Memastikan kartu statistik ringkasan kamar dan persentase hunian di dashboard admin menampilkan angka yang benar.
- Manfaat & Dampak: Pemilihan 4 kamar dengan 1 `'maintenance'` secara eksplisit mengunci aturan bisnis bahwa rumus `occupancyRate` adalah `kamarTerisi / totalKamar * 100` (50%), bukan `2 / 3` (66,67%).

#### Baris 40-49: Verifikasi panjang array grafik 12 bulan
```php
    #[Test]
    public function it_returns_12_months_chart_arrays()
    {
        $metrics = $this->service->getDashboardMetrics();

        $this->assertCount(12, $metrics['labelsBulan']);
        $this->assertCount(12, $metrics['dataPemasukan']);
        $this->assertCount(12, $metrics['dataPengeluaran']);
    }
}
```
- Arti: Memanggil `getDashboardMetrics()` pada database kosong dan memastikan ketiga array grafik (`labelsBulan`, `dataPemasukan`, `dataPengeluaran`) masing-masing berisi tepat 12 elemen.
- Fungsi: Mengecek bentuk struktur data grafik sekaligus secara tidak langsung memastikan `getDashboardMetrics()` tidak melempar `DivisionByZeroError` ketika `totalKamar` bernilai 0.
- Kegunaan: Menjaga grafik pemasukan vs pengeluaran 12 bulan di dashboard admin tetap selaras jumlah label dan titik datanya meski belum ada transaksi sama sekali.
- Manfaat & Dampak: Jika loop pembuat 12 bulan di service salah batas (`< 11` atau `<= 12` dari 0 sehingga jadi 13), grafik frontend bisa berantakan dan test ini langsung menangkapnya.

**Catatan Baris Kritis**
- Baris 29: Status yang dipakai adalah `'maintenance'`, berbeda dengan `'perbaikan'` di `KamarTersediaRuleTest` baris 107. Pastikan seluruh kode produksi dan validasi memakai nilai status yang seragam agar kamar perbaikan tidak luput dari hitungan `kamarMaintenance`.
- Baris 41-48: Test grafik hanya memeriksa jumlah elemen (`assertCount(12, ...)`), belum menyisipkan data `Pembayaran` atau `Pengeluaran` untuk memverifikasi ketepatan penjumlahan nominal bulanan maupun urutan kronologis `labelsBulan`.

## `tests/Unit/Services/PenyewaAuthServiceTest.php` (59 baris)

**Konteks File**
File ini menguji `App\Services\PenyewaAuthService`, service pembantu autentikasi penyewa yang mendukung login menggunakan password awal berupa nomor HP. Karena pengguna Indonesia sering mengetik nomor HP dengan awalan `08` maupun `62`, suite ini memeriksa dua method utamanya: `getAllPhoneVariations()` dan `attemptInitialPasswordFallback()`. Trait `RefreshDatabase` dipakai karena dua test terakhir membuat user via `User::factory()->create()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Import, `RefreshDatabase`, dan `setUp()`
```php
<?php

namespace Tests\Unit\Services;

use Tests\TestCase;
use App\Services\PenyewaAuthService;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

class PenyewaAuthServiceTest extends TestCase
{
    use RefreshDatabase;

    protected PenyewaAuthService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = new PenyewaAuthService();
    }
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan membuat instance baru `PenyewaAuthService` sebelum tiap method test berjalan.
- Fungsi: Menyiapkan lingkungan database dan objek service tanpa argumen konstruktor.
- Kegunaan: Menjadi wadah pengujian variasi nomor HP dan fallback verifikasi password awal penyewa.
- Manfaat & Dampak: Isolasi penuh per test memastikan record user dengan nomor HP yang sama (`081234567890`) di baris 36 dan 50 tidak pernah saling bertabrakan jika ada constraint unik.

#### Baris 22-31: Variasi format nomor HP `08` dan `62`
```php
    public function test_get_phone_variations_handles_08_and_62(): void
    {
        $variations1 = $this->service->getAllPhoneVariations('08123456789');
        $this->assertContains('08123456789', $variations1);
        $this->assertContains('628123456789', $variations1);

        $variations2 = $this->service->getAllPhoneVariations('628123456789');
        $this->assertContains('628123456789', $variations2);
        $this->assertContains('08123456789', $variations2);
    }
```
- Arti: Memastikan `getAllPhoneVariations()` menghasilkan kedua bentuk (`08123456789` dan `628123456789`), baik ketika input awalnya berawalan `08` maupun ketika berawalan `62`.
- Fungsi: Memanggil method dua kali dengan dua input berlawanan dan mengecek keberadaan kedua string di array hasil memakai `assertContains`.
- Kegunaan: Membantu pencarian atau pencocokan akun penyewa yang nomor HP-nya tercatat dengan format berbeda dari yang diketik pengguna saat login.
- Manfaat & Dampak: Pemakaian `assertContains` (tidak `assertEquals` pada urutan array) membuat test tetap fleksibel jika method juga menghasilkan variasi tambahan seperti `+628123456789` atau `8123456789`.

#### Baris 33-59: Fallback password awal yang cocok dan yang salah
```php
    public function test_attempt_initial_password_fallback_matches_alternative_phone_format(): void
    {
        $user = User::factory()->create([
            'no_hp'                   => '081234567890',
            'password'                => bcrypt('081234567890'),
            'require_password_change' => true,
        ]);

        // User enters '6281234567890' as password
        $result = $this->service->attemptInitialPasswordFallback($user, '6281234567890');

        $this->assertTrue($result);
    }

    public function test_attempt_initial_password_fallback_returns_false_for_invalid_password(): void
    {
        $user = User::factory()->create([
            'no_hp'                   => '081234567890',
            'password'                => bcrypt('081234567890'),
            'require_password_change' => true,
        ]);

        $result = $this->service->attemptInitialPasswordFallback($user, 'wrongpassword');

        $this->assertFalse($result);
    }
}
```
- Arti: Kedua test membuat user dengan `no_hp` dan password hash `081234567890` serta flag `require_password_change` = `true`. Test pertama membuktikan bahwa saat penyewa memasukkan `'6281234567890'`, `attemptInitialPasswordFallback()` mengembalikan `true`. Test kedua membuktikan bahwa input `'wrongpassword'` tetap mengembalikan `false`.
- Fungsi: Menguji pencocokan hash password terhadap variasi nomor HP alternatif ketika `Auth::attempt` biasa gagal pada login pertama kali.
- Kegunaan: Mengurangi komplain penyewa baru yang didaftarkan admin (dengan password bawaan nomor HP) tetapi mengetik awalan `62` alih-alih `08` pada layar login, lalu setelah lolos akan diarahkan mengganti password.
- Manfaat & Dampak: Membantu kenyamanan login awal sambil tetap memastikan string acak seperti `'wrongpassword'` tidak lolos.

**Catatan Baris Kritis**
- Baris 38 dan 52: Ada satu test keamanan penting yang belum hadir di file ini, yaitu ketika `require_password_change` bernilai `false` (penyewa sudah mengganti password-nya). Jika fallback tidak mengunci syarat `require_password_change === true`, atau tidak mengecek `Hash::check` terhadap variasi yang benar, keamanan akun bisa melemah atau memberi peluang tambahan saat login. Test tambahan untuk `require_password_change => false` dan kasus `password` sudah berbeda dari `no_hp` sangat layak dimiliki.

## `tests/Unit/Services/PortalRedirectResolverTest.php` (105 baris)

**Konteks File**
File ini menguji `App\Services\Auth\PortalRedirectResolver`, service yang dipakai middleware autentikasi (`RedirectIfAuthenticated` / `Authenticate` di `bootstrap/app.php`) untuk menentukan tujuan redirect baik bagi tamu (`resolveGuestRedirect`) maupun bagi pengguna yang sudah login (`resolveAuthenticatedRedirect`). Lima test pertama memakai instance dari container Laravel, sementara test keenam menyuntikkan mock `AuthFactory` dan `StatefulGuard` lewat Mockery untuk memverifikasi logout paksa saat non-admin membuka portal admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Import kontrak auth, Mockery, dan `setUp()`
```php
<?php

namespace Tests\Unit\Services;

use App\Models\User;
use App\Services\Auth\PortalRedirectResolver;
use Illuminate\Contracts\Auth\Factory as AuthFactory;
use Illuminate\Contracts\Auth\StatefulGuard;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Mockery;
use Tests\TestCase;

class PortalRedirectResolverTest extends TestCase
{
    use RefreshDatabase;

    private PortalRedirectResolver $resolver;

    protected function setUp(): void
    {
        parent::setUp();
        $this->resolver = app(PortalRedirectResolver::class);
    }
```
- Arti: Mendeklarasikan suite test dengan `RefreshDatabase`, mengimpor interface `AuthFactory` dan `StatefulGuard` untuk kebutuhan mocking, lalu me-resolve `PortalRedirectResolver` dari container di `setUp()`.
- Fungsi: `app(PortalRedirectResolver::class)` menyuntikkan implementasi `AuthFactory` bawaan Laravel ke konstruktor resolver untuk dipakai oleh lima test pertama.
- Kegunaan: Menyiapkan pengujian pemisahan redirect tiga portal login (`admin`, `penyewa`, `reservasi`).
- Manfaat & Dampak: Karena `PortalRedirectResolver` bergantung pada interface `AuthFactory` (bukan facade `Auth::` langsung), dependency injection-nya bisa diverifikasi bersih pada test keenam.

#### Baris 26-51: Redirect tamu (`resolveGuestRedirect`) berdasarkan path yang diakses
```php
    public function test_guest_redirects_to_admin_login_when_accessing_admin_path(): void
    {
        $request = Request::create('/admin/dashboard', 'GET');

        $url = $this->resolver->resolveGuestRedirect($request);

        $this->assertEquals(route('admin.login'), $url);
    }

    public function test_guest_redirects_to_penyewa_login_when_accessing_penyewa_path(): void
    {
        $request = Request::create('/penyewa/dashboard', 'GET');

        $url = $this->resolver->resolveGuestRedirect($request);

        $this->assertEquals(route('penyewa.login'), $url);
    }

    public function test_guest_redirects_to_reservasi_login_for_other_paths(): void
    {
        $request = Request::create('/some-other-path', 'GET');

        $url = $this->resolver->resolveGuestRedirect($request);

        $this->assertEquals(route('reservasi.login'), $url);
    }
```
- Arti: Tiga test yang mensimulasikan tamu (belum login) membuka tiga URL berbeda: `/admin/dashboard` harus diarahkan ke `route('admin.login')`, `/penyewa/dashboard` ke `route('penyewa.login')`, dan path lain `/some-other-path` ke `route('reservasi.login')`.
- Fungsi: `Request::create()` membentuk objek request GET dengan URI tujuan tanpa mengeksekusi router penuh, lalu `resolveGuestRedirect($request)` dipanggil dan URL balikannya dibandingkan dengan helper `route(...)`.
- Kegunaan: Memastikan setiap tamu yang mencoba masuk ke halaman terproteksi langsung dikirim ke halaman login portal yang tepat (admin, penyewa, atau reservasi).
- Manfaat & Dampak: Jika route login berubah URL di `routes/`, assertion berbasis `route(...)` tetap valid sekaligus memverifikasi bahwa nama route tersebut masih terdaftar di aplikasi.

#### Baris 53-77: `resolveAuthenticatedRedirect` untuk request tanpa user dan admin yang membuka `/admin/login`
```php
    public function test_unauthenticated_request_returns_landing_page(): void
    {
        $request = Request::create('/any-route', 'GET');

        $url = $this->resolver->resolveAuthenticatedRedirect($request);

        $this->assertEquals(route('landing.index'), $url);
    }

    public function test_admin_accessing_admin_login_redirects_to_admin_dashboard(): void
    {
        $admin = User::create([
            'nama' => 'Admin User',
            'email' => 'admin@example.com',
            'no_hp' => '08123456789',
            'password' => bcrypt('password'),
            'role' => User::ROLE_ADMIN,
        ]);
        $request = Request::create('/admin/login', 'GET');
        $request->setUserResolver(fn () => $admin);

        $url = $this->resolver->resolveAuthenticatedRedirect($request);

        $this->assertEquals(route('admin.dashboard'), $url);
    }
```
- Arti: Test pertama memeriksa guard defensif: jika `resolveAuthenticatedRedirect()` dipanggil tanpa user terpasang di request, kembalikan `route('landing.index')`. Test kedua memeriksa jika user ber-role `ROLE_ADMIN` membuka `/admin/login`, arahkan ke `route('admin.dashboard')`.
- Fungsi: `setUserResolver(fn () => $admin)` memasang admin ke request tiruan tanpa membuat sesi login penuh.
- Kegunaan: Mencegah admin yang sudah login melihat form login lagi, sekaligus mencegah error null pointer jika resolver dipanggil pada request tanpa sesi user.
- Manfaat & Dampak: Menjaga alur middleware `guest` tetap rapi dan aman dari redirect loop.

#### Baris 79-105: Non-admin mengakses `/admin/login` harus di-logout lewat injected `AuthFactory`
```php
    public function test_non_admin_accessing_admin_portal_logs_out_and_refreshes_via_injected_auth(): void
    {
        $guardMock = Mockery::mock(StatefulGuard::class);
        $guardMock->shouldReceive('logout')->once();

        $authFactoryMock = Mockery::mock(AuthFactory::class);
        $authFactoryMock->shouldReceive('guard')->andReturn($guardMock);

        $resolver = new PortalRedirectResolver($authFactoryMock);

        $user = User::create([
            'nama' => 'Regular User',
            'email' => 'user@example.com',
            'no_hp' => '08123456789',
            'password' => bcrypt('password'),
            'role' => User::ROLE_PENYEWA,
        ]);

        $request = Request::create('/admin/login', 'GET');
        $request->setLaravelSession(app('session')->driver());
        $request->setUserResolver(fn () => $user);

        $url = $resolver->resolveAuthenticatedRedirect($request);

        $this->assertEquals($request->fullUrl(), $url);
    }
}
```
- Arti: Mensimulasikan penyewa (`ROLE_PENYEWA`) yang sedang login lalu membuka `/admin/login`. Resolver diharapkan memanggil `guard()->logout()` tepat sekali dan mengembalikan `$request->fullUrl()` (agar halaman login admin dimuat ulang dalam keadaan sudah logout).
- Fungsi: Baris 81-87 membuat dua mock Mockery: `$guardMock` (`StatefulGuard`) dengan ekspektasi `logout()->once()` dan `$authFactoryMock` (`AuthFactory`) yang mengembalikan `$guardMock`, lalu disuntikkan ke `new PortalRedirectResolver($authFactoryMock)`. Baris 98 memasang driver session nyata via `setLaravelSession(app('session')->driver())` karena di dalam resolver biasanya ada pemanggilan `$request->session()->invalidate()` dan `regenerateToken()` setelah logout.
- Kegunaan: Mengamankan batas antar-portal: akun penyewa yang membuka halaman login admin langsung dikeluarkan dari sesi lamanya supaya bisa login sebagai admin secara bersih tanpa terlempar ke dashboard admin.
- Manfaat & Dampak: Memakai `StatefulGuard` mock membuktikan resolver memanggil `logout()` lewat dependency yang disuntikkan, bukan lewat facade global yang sulit diuji.

**Catatan Baris Kritis**
- Baris 98: Tanpa `setLaravelSession(app('session')->driver())`, pemanggilan `$request->session()` di dalam resolver akan melempar `RuntimeException: Session store not set on request.` karena `Request::create()` tidak otomatis membawa session.
- Baris 85: `$authFactoryMock->shouldReceive('guard')` tidak membatasi argumen nama guard (misalnya `->with('web')`), sehingga guard apa pun diterima. Selain itu, test ini belum memeriksa kasus kebalikannya (admin yang mengakses `/penyewa/login` atau `/reservasi/login`, serta penyewa yang mengakses `/penyewa/login`).

## `tests/Unit/Services/TagihanServiceTest.php` (167 baris)

**Konteks File**
File ini menguji dua alur penting di `App\Services\TagihanService`: konfirmasi pembayaran tunai (`confirmCashPayment`) dan pencarian/paginasi daftar tagihan (`getFilteredPaginatedTagihan`). Karena menyentuh langsung perubahan status finansial di tabel `tagihan` dan `pembayaran` serta memicu event `PembayaranCashDikonfirmasi`, suite ini memakai `RefreshDatabase`, `Event::fake()`, atribut PHP 8 `#[Test]`, dan resolusi service lewat `app(TagihanService::class)`.

### Bedah Per Baris / Blok Kode

#### Baris 1-26: Import, `RefreshDatabase`, dan resolusi `TagihanService`
```php
<?php

namespace Tests\Unit\Services;

use Tests\TestCase;
use App\Models\Tagihan;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Kamar;
use App\Services\TagihanService;
use App\Events\PembayaranCashDikonfirmasi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use PHPUnit\Framework\Attributes\Test;

class TagihanServiceTest extends TestCase
{
    use RefreshDatabase;

    private TagihanService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = app(TagihanService::class);
    }
```
- Arti: Mendeklarasikan kelas test dengan `RefreshDatabase` dan mengambil instance `TagihanService` dari container Laravel pada `setUp()`.
- Fungsi: Mengimpor empat model pembentuk relasi tagihan (`Tagihan`, `User`, `Penyewa`, `Kamar`), event `PembayaranCashDikonfirmasi`, facade `Event`, dan atribut `#[Test]`.
- Kegunaan: Menyediakan titik masuk pengujian untuk logika konfirmasi pembayaran cash dan filter daftar invoice admin.
- Manfaat & Dampak: Menggunakan `app()` memastikan setiap dependency konstruktor `TagihanService` ikut teruji saat di-resolve.

#### Baris 28-86: Penyusunan data relasi lengkap untuk konfirmasi pembayaran tunai
```php
    #[Test]
    public function it_successfully_confirms_cash_payment_and_dispatches_event()
    {
        Event::fake();

        $admin = User::create([
            'nama' => 'Admin Test',
            'email' => 'admin@example.com',
            'no_hp' => '08123456789',
            'password' => bcrypt('password'),
            'role' => 'admin',
        ]);

        $userPenyewa = User::create([
            'nama' => 'Penyewa Test',
            'email' => 'penyewa@example.com',
            'no_hp' => '08987654321',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'terisi',
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $userPenyewa->id,
            'kamar_id' => $kamar->id,
            'harga_sewa' => 1000000,
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'tanggal_keluar_seharusnya' => now()->addMonth()->toDateString(),
            'nama_wali' => 'Wali Test',
            'no_wali' => '081299998888',
            'deposit' => 1000000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        $tagihan = Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'INV-TEST-001',
            'periode_bulan' => now()->month,
            'periode_tahun' => now()->year,
            'tanggal_tagihan' => now()->toDateString(),
            'tanggal_jatuh_tempo' => now()->addDays(5)->toDateString(),
            'nominal_pokok' => 1000000,
            'nominal_denda' => 0,
            'nominal_total' => 1000000,
            'bulan_keterlambatan' => 0,
            'status' => 'pending',
        ]);
```
- Arti: Mengaktifkan `Event::fake()`, lalu menyisipkan lima baris database secara manual: `$admin`, `$userPenyewa`, `$kamar` 101, `$penyewa` aktif, dan `$tagihan` (`INV-TEST-001`) senilai 1.000.000 dengan status `'pending'`.
- Fungsi: `Event::fake()` menahan seluruh event agar listener notifikasi email/WhatsApp tidak ikut jalan selama test, sekaligus merekam event yang dipicu untuk dicek belakangan. Catatan: karena `Event::fake()` dipanggil di baris 31 (tanpa argumen spesifik), model observer Eloquent seperti `PenyewaObserver` juga ikut tertahan selama proses `create()` di bawahnya.
- Kegunaan: Menyiapkan kondisi awal realistis sebelum admin menekan tombol "Konfirmasi Pembayaran Tunai" pada sebuah invoice.
- Manfaat & Dampak: Pembuatan record langsung membuat setiap nilai kolom terlihat jelas di satu tempat. Kelemahannya, setup ini cukup panjang (55 baris) dan terulang lagi di method kedua; memindahnya ke helper privat atau Laravel factory akan membuatnya jauh lebih ringkas dan mudah dirawat bila ada kolom baru `NOT NULL`.

#### Baris 88-110: Eksekusi `confirmCashPayment()` dan verifikasi database serta event
```php
        $pembayaran = $this->service->confirmCashPayment(
            tagihan: $tagihan,
            adminId: $admin->id,
            catatan: 'Pembayaran cash diterima lunas'
        );

        $this->assertDatabaseHas('tagihan', [
            'id' => $tagihan->id,
            'status' => 'lunas',
            'metode_pembayaran' => 'cash',
        ]);

        $this->assertDatabaseHas('pembayaran', [
            'tagihan_id' => $tagihan->id,
            'nominal' => 1000000,
            'status_midtrans' => 'cash_confirmed',
            'dikonfirmasi_oleh' => $admin->id,
        ]);

        Event::assertDispatched(PembayaranCashDikonfirmasi::class, function ($e) use ($pembayaran) {
            return $e->pembayaran->id === $pembayaran->id;
        });
    }
```
- Arti: Memanggil `confirmCashPayment()` memakai PHP 8 named arguments (`tagihan:`, `adminId:`, `catatan:`), lalu mengecek tiga hal: baris `tagihan` berubah menjadi `status = 'lunas'` dan `metode_pembayaran = 'cash'`, baris baru tercipta di tabel `pembayaran` dengan `nominal = 1000000`, `status_midtrans = 'cash_confirmed'`, dan `dikonfirmasi_oleh = $admin->id`, serta event `PembayaranCashDikonfirmasi` terpicu membawa model pembayaran dengan ID yang sama.
- Fungsi: `assertDatabaseHas` memverifikasi perubahan nyata di dua tabel finansial. Sementara itu, `Event::assertDispatched` dengan callback memastikan kelas event-nya terpanggil sekaligus payload `$e->pembayaran->id` merujuk ke record pembayaran yang baru dikembalikan method.
- Kegunaan: Melindungi alur rekonsiliasi pembayaran tunai di panel admin agar status invoice, catatan audit admin yang mengonfirmasi, dan pemicu notifikasi ke penyewa selalu sinkron.
- Manfaat & Dampak: Pemakaian named arguments sekaligus mengunci nama parameter `tagihan`, `adminId`, dan `catatan` di signature method; jika salah satu parameter diubah namanya, PHP langsung melempar `Error: Unknown named parameter`.

#### Baris 112-167: Filter dan paginasi `getFilteredPaginatedTagihan()` berdasarkan `order_id`
```php
    #[Test]
    public function it_correctly_filters_paginated_invoices()
    {
        $userPenyewa = User::create([
            'nama' => 'John Doe',
            'email' => 'john@example.com',
            'no_hp' => '08111111111',
            'password' => bcrypt('password'),
            'role' => 'penyewa',
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'terisi',
        ]);

        $penyewa = Penyewa::create([
            'user_id' => $userPenyewa->id,
            'kamar_id' => $kamar->id,
            'harga_sewa' => 1000000,
            'nik' => '1234567890123457',
            'tanggal_masuk' => now()->toDateString(),
            'tanggal_keluar_seharusnya' => now()->addMonth()->toDateString(),
            'nama_wali' => 'Wali John',
            'no_wali' => '081199998888',
            'deposit' => 1000000,
            'status' => 'aktif',
            'tanggal_billing' => 1,
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);

        Tagihan::create([
            'penyewa_id' => $penyewa->id,
            'order_id' => 'INV-MATCH-001',
            'periode_bulan' => now()->month,
            'periode_tahun' => now()->year,
            'tanggal_tagihan' => now()->toDateString(),
            'tanggal_jatuh_tempo' => now()->addDays(5)->toDateString(),
            'nominal_pokok' => 1000000,
            'nominal_denda' => 0,
            'nominal_total' => 1000000,
            'bulan_keterlambatan' => 0,
            'status' => 'pending',
        ]);

        $result = $this->service->getFilteredPaginatedTagihan(['search' => 'INV-MATCH-001']);

        $this->assertEquals(1, $result->total());
        $this->assertEquals('INV-MATCH-001', $result->first()->order_id);
    }
}
```
- Arti: Membuat satu rangkaian data `User -> Kamar -> Penyewa -> Tagihan` dengan `order_id` `'INV-MATCH-001'`, lalu memanggil `getFilteredPaginatedTagihan(['search' => 'INV-MATCH-001'])` dan mengecek `$result->total()` bernilai 1 serta item pertamanya adalah `'INV-MATCH-001'`.
- Fungsi: Menguji bahwa method mengembalikan objek paginator (`LengthAwarePaginator`, dibuktikan oleh pemanggilan `->total()` dan `->first()`) dan klausa pencarian `search` dapat mencocokkan `order_id`.
- Kegunaan: Memastikan kotak pencarian di halaman daftar tagihan admin berfungsi menemukan invoice tertentu.
- Manfaat & Dampak: Karena hanya ada satu baris tagihan di database saat test berjalan, test ini belum membuktikan bahwa tagihan lain yang tidak cocok (misalnya `'INV-OTHER-999'`) benar-benar tersaring keluar; jika query `search` tidak sengaja terhapus, `total()` tetap bernilai 1 dan test akan tetap hijau.

**Catatan Baris Kritis**
- Baris 31: `Event::fake()` tanpa daftar kelas event ikut membungkam event Eloquent/observer. Lebih presisi memakai `Event::fake([PembayaranCashDikonfirmasi::class])` agar perilaku observer tetap realistis dan hanya event domain target yang dicegat.
- Baris 88-105: Belum ada test negatif untuk `confirmCashPayment()`, misalnya mencegah konfirmasi ganda pada tagihan yang sudah `'lunas'`, serta belum memeriksa apakah `catatan` yang dikirim di baris 91 benar-benar tersimpan di tabel `pembayaran` atau `tagihan`.
- Baris 148-165: `it_correctly_filters_paginated_invoices` tidak memiliki data pembanding (distractor row) sehingga tidak bisa mendeteksi bug filter yang selalu mengembalikan semua baris, dan juga belum menguji filter berdasarkan nama penyewa, status, bulan, atau tahun.
