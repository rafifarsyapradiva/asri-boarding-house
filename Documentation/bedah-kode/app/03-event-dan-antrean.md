[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode klaster 03: Observers, Events, Listeners, dan Jobs

Dokumen ini membedah 38 file di dalam `app/Observers`, `app/Events`, `app/Listeners`, dan `app/Jobs` milik `asri-boarding-house`. Keempat folder ini menjadi tulang punggung alur reaktif dan antrean latar belakang aplikasi: Observer menjaga konsistensi cache, status kamar, dan jejak audit saat model Eloquent berubah; Event membawa payload domain dari controller atau service; Listener menyaring transaksi dan mengatur jeda antrean; lalu Job mengeksekusi pengiriman WhatsApp dan email lewat `NotifikasiService` dengan mekanisme retry.

---

# Bagian A: Observers

Kelima kelas Observer berikut didaftarkan melalui `AppServiceProvider::registerObservers()` pada `app/Providers/AppServiceProvider.php`. Begitu model terkait disimpan, diubah, atau dihapus lewat Eloquent, hook di bawah ini ikut berjalan otomatis.

## `app/Observers/FasilitasObserver.php` (35 baris)

**Konteks File**
File ini mengamati perubahan pada model `App\Models\Fasilitas` dan didaftarkan lewat `Fasilitas::observe(FasilitasObserver::class)` di `AppServiceProvider`. Setiap kali admin menambah, mengubah, atau menghapus data fasilitas, observer ini membersihkan dua kunci cache yang dibaca oleh halaman landing publik (`LandingController`) agar daftar fasilitas dan info kamar di depan selalu menampilkan data terbaru.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Deklarasi namespace, impor, dan konstanta kunci cache
```php
<?php

namespace App\Observers;

use App\Models\Fasilitas;
use Illuminate\Support\Facades\Cache;

class FasilitasObserver
{
    // Clean Code: Gunakan konstanta untuk kunci cache agar terpusat dan mudah diubah
    public const CACHE_KEY_FASILITAS = 'fasilitas_aktif_landing';
    public const CACHE_KEY_KAMAR = 'kamar_aktif_landing';
```
- Arti: Mendefinisikan kelas `FasilitasObserver` beserta dua konstanta string untuk nama kunci cache yang perlu dihapus.
- Fungsi: PHP memuat referensi kelas `Fasilitas` dan fasad `Cache`, lalu mendaftarkan konstanta `CACHE_KEY_FASILITAS` dan `CACHE_KEY_KAMAR` di level kelas agar bisa dipakai ulang tanpa mengetik string mentah berkali-kali.
- Kegunaan: Menyatukan nama kunci cache landing page untuk fasilitas aktif dan daftar kamar aktif di `asri-boarding-house`.
- Manfaat & Dampak: Risiko salah ketik kunci cache turun drastis saat ada perubahan nama key. Kalau konstanta diubah tanpa menyelaraskan kunci yang dipakai di `LandingController`, cache halaman depan tidak akan pernah dibersihkan saat fasilitas diedit.

#### Baris 14-21: Helper privat pembersih cache
```php
    /**
     * Bersihkan cache terkait fasilitas untuk memperbarui tampilan landing page.
     */
    private function invalidateCache(): void
    {
        Cache::forget(self::CACHE_KEY_FASILITAS);
        Cache::forget(self::CACHE_KEY_KAMAR);
    }
```
- Arti: Membuat satu method internal khusus untuk menghapus dua cache sekaligus.
- Fungsi: Memanggil `Cache::forget()` ke driver cache Laravel (file, database, atau Redis sesuai `.env`) untuk kunci `fasilitas_aktif_landing` dan `kamar_aktif_landing`.
- Kegunaan: Karena halaman landing menampilkan fasilitas di bagian daftar fasilitas sekaligus merangkainya pada kartu kamar, perubahan pada satu fasilitas memengaruhi kedua cache tersebut.
- Manfaat & Dampak: Menghindari duplikasi dua panggilan `Cache::forget()` di beberapa hook. Jika `Cache::forget(self::CACHE_KEY_KAMAR)` dihapus, nama atau ikon fasilitas yang menempel pada kartu kamar di landing page tetap menampilkan versi lama sampai TTL cache habis.

#### Baris 23-35: Hook `saved` dan `deleted`
```php
    public function saved(Fasilitas $fasilitas): void
    {
        $this->invalidateCache();
    }

    /**
     * Handle the Fasilitas "deleted" event.
     */
    public function deleted(Fasilitas $fasilitas): void
    {
        $this->invalidateCache();
    }
}
```
- Arti: Menjalankan pembersihan cache tepat setelah data fasilitas berhasil disimpan (baik buat baru maupun update) atau dihapus.
- Fungsi: Laravel Eloquent memicu event `saved` setelah operasi `create`/`update` sukses dan event `deleted` setelah `delete()` sukses, lalu meneruskan instance `$fasilitas` ke kedua method ini.
- Kegunaan: Memastikan admin tidak perlu klik tombol clear cache manual sesudah mengedit daftar fasilitas kos di panel admin.
- Manfaat & Dampak: Memakai `saved` sekaligus menutup dua event (`created` dan `updated`) dalam satu method sehingga kode lebih ringkas. Perlu diingat, hook Eloquent ini tidak jalan kalau data diubah memakai query builder massal seperti `Fasilitas::where(...)->update(...)` atau `DB::table('fasilitas')->delete()`.

**Catatan Baris Kritis**
- Baris 11-12 dan 19-20: Kunci cache `fasilitas_all` yang dipakai di `Admin\FasilitasController` dan `KamarObserver` tidak dibersihkan di sini (saat ini masih dibersihkan manual di controller). Kalau suatu hari pembersihan manual di controller dihapus, dropdown fasilitas admin bisa menampilkan cache basi.

---

## `app/Observers/KamarObserver.php` (98 baris)

**Konteks File**
Observer ini mengawasi seluruh siklus hidup model `App\Models\Kamar`, mulai dari dibuat, diubah, dihapus lembut (soft delete), dipulihkan, sampai dihapus permanen, dan didaftarkan di `AppServiceProvider`. Selain membersihkan cache landing dan cache daftar fasilitas, setiap mutasi kamar otomatis dicatat ke tabel audit `notifikasi_khusus` melalui `NotifikasiKhusus::log()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Namespace, impor, dan konstanta cache serta nama event log
```php
<?php

namespace App\Observers;

use App\Models\Kamar;
use App\Models\NotifikasiKhusus;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Number;

class KamarObserver
{
    // Clean Code: Gunakan konstanta untuk menghindari magic strings
    public const CACHE_KEY_KAMAR_LANDING = 'kamar_aktif_landing';
    public const CACHE_KEY_FASILITAS_ALL = 'fasilitas_all';

    public const LOG_SOURCE = 'admin';

    public const EVENT_CREATED = 'kamar_dibuat';
    public const EVENT_STATUS_UPDATED = 'kamar_status_diperbarui';
    public const EVENT_UPDATED = 'kamar_diperbarui';
    public const EVENT_DELETED = 'kamar_dihapus';
    public const EVENT_RESTORED = 'kamar_dipulihkan';
    public const EVENT_FORCE_DELETED = 'kamar_dihapus_permanen';
```
- Arti: Memuat kelas model `Kamar`, `NotifikasiKhusus`, fasad `Cache`, dan helper `Number`, lalu menaruh semua string kunci cache, sumber log, dan tipe aktivitas dalam konstanta publik.
- Fungsi: Menyediakan referensi konstanta statis yang dapat dipakai langsung oleh method observer maupun test untuk memverifikasi isi log.
- Kegunaan: Menjaga keseragaman label tipe aktivitas di halaman riwayat `notifikasi_khusus` admin saat terjadi perubahan data kamar.
- Manfaat & Dampak: Semua tipe event kamar terkumpul di satu tempat, sehingga filter log atau unit test bisa merujuk ke `KamarObserver::EVENT_STATUS_UPDATED` daripada menebak string mentah.

#### Baris 25-32: Helper pembersih cache kamar dan fasilitas
```php
    /**
     * Hapus cache yang berkaitan dengan data kamar.
     */
    private function invalidateCache(): void
    {
        Cache::forget(self::CACHE_KEY_KAMAR_LANDING);
        Cache::forget(self::CACHE_KEY_FASILITAS_ALL);
    }
```
- Arti: Menghapus dua entri cache setiap kali data kamar berubah.
- Fungsi: Membuang kunci `kamar_aktif_landing` dan `fasilitas_all` dari store cache Laravel.
- Kegunaan: Menyegarkan tampilan katalog kamar di landing page sekaligus cache daftar fasilitas yang di-load di panel manajemen kamar.
- Manfaat & Dampak: Pengunjung langsung melihat perubahan harga, ketersediaan, atau kamar baru tanpa menunggu cache kedaluwarsa. Kalau dihapus, kamar yang sudah terisi bisa tetap tampil tersedia di halaman depan.

#### Baris 34-49: Hook `created` untuk kamar baru
```php
    public function created(Kamar $kamar): void
    {
        $this->invalidateCache();

        // Clean Code: Gunakan Number helper bawaan Laravel untuk format mata uang Rupiah
        $hargaFormat = Number::currency($kamar->harga_bulan, in: 'IDR', locale: 'id');
        $deskripsi = sprintf(
            "Kamar baru ditambahkan: Kamar %s (Lantai %s, Tipe %s, %s/bulan)",
            $kamar->nomor_kamar,
            $kamar->lantai,
            strtoupper((string) $kamar->tipe),
            $hargaFormat
        );

        NotifikasiKhusus::log(self::LOG_SOURCE, self::EVENT_CREATED, $deskripsi, $kamar->toArray());
    }
```
- Arti: Membersihkan cache lalu mencatat log audit lengkap dengan format harga Rupiah setiap ada kamar baru tersimpan.
- Fungsi: Memanggil `Number::currency()` dengan locale `id` dan mata uang `IDR`, menyusun kalimat deskripsi memakai `sprintf`, lalu memasukkan baris baru ke tabel `notifikasi_khusus` beserta snapshot array atribut kamar di kolom `data_detail`.
- Kegunaan: Memberi jejak audit di dashboard admin siapa yang menambahkan kamar baru dan berapa harga bulanannya saat pertama kali dibuat.
- Manfaat & Dampak: Penggunaan `(string) $kamar->tipe` sebelum `strtoupper()` mencegah deprecation warning di PHP 8.1+ apabila nilai tipe kebetulan `null`. Perlu diperhatikan bahwa `Number::currency()` membutuhkan ekstensi PHP `intl` aktif di server; bila ekstensi `intl` dimatikan di XAMPP/server produksi, operasi tambah kamar akan langsung melempar exception.

#### Baris 51-73: Hook `updated` dengan pembedaan perubahan status dan perubahan detail lain
```php
    public function updated(Kamar $kamar): void
    {
        $this->invalidateCache();

        // Fix Critical Bug: Gunakan wasChanged() pada event updated() bukan isDirty()
        if ($kamar->wasChanged('status')) {
            $deskripsi = sprintf(
                "Status Kamar %s diubah menjadi %s",
                $kamar->nomor_kamar,
                strtoupper((string) $kamar->status)
            );

            NotifikasiKhusus::log(self::LOG_SOURCE, self::EVENT_STATUS_UPDATED, $deskripsi, [
                'nomor_kamar' => $kamar->nomor_kamar,
                'status_sebelum' => $kamar->getOriginal('status'),
                'status_baru' => $kamar->status,
            ]);
        } else {
            $deskripsi = sprintf("Detail Kamar %s diperbarui oleh Admin", $kamar->nomor_kamar);
            
            NotifikasiKhusus::log(self::LOG_SOURCE, self::EVENT_UPDATED, $deskripsi, $kamar->getChanges());
        }
    }
```
- Arti: Mengecek apakah kolom `status` berubah setelah update; jika ya, catat sebagai pembaruan status, jika bukan, catat perubahan atribut lainnya.
- Fungsi: Memeriksa `$kamar->wasChanged('status')`. Pada cabang `if`, kode mengambil nilai lama dengan `$kamar->getOriginal('status')` dan nilai baru `$kamar->status`. Pada cabang `else`, kode menyimpan daftar kolom yang berubah melalui `$kamar->getChanges()`.
- Kegunaan: Memisahkan perubahan status hunian kamar (misalnya `tersedia` menjadi `terisi` atau `perbaikan`) dari edit deskripsi, lantai, atau tarif kamar agar admin mudah memantau mutasi ketersediaan.
- Manfaat & Dampak: Menggunakan `wasChanged('status')` adalah pilihan tepat di dalam hook `updated()`, sebab setelah model tersimpan Eloquent menyinkronkan dirty attributes sehingga `isDirty()` sudah bernilai `false`. Catatan kecil: `$kamar->getOriginal('status')` di dalam hook `updated()` pada versi Laravel modern sebenarnya sudah disinkronkan ke nilai baru setelah `syncOriginal()` dipanggil sebelum event `updated` ditembak (kecuali diambil lewat `getRawOriginal()` sebelum sync atau ditangkap pada `updating`). Akibatnya, `status_sebelum` di `data_detail` berpotensi berisi nilai yang sama dengan `status_baru`. Selain itu, jika admin mengubah status sekaligus harga dalam satu kali simpan, cabang `else` tidak ikut dicatat.

#### Baris 75-98: Hook `deleted`, `restored`, dan `forceDeleted`
```php
    public function deleted(Kamar $kamar): void
    {
        $this->invalidateCache();

        $deskripsi = sprintf("Kamar %s telah dihapus dari sistem", $kamar->nomor_kamar);
        NotifikasiKhusus::log(self::LOG_SOURCE, self::EVENT_DELETED, $deskripsi, $kamar->toArray());
    }

    public function restored(Kamar $kamar): void
    {
        $this->invalidateCache();

        $deskripsi = sprintf("Kamar %s telah dipulihkan ke sistem", $kamar->nomor_kamar);
        NotifikasiKhusus::log(self::LOG_SOURCE, self::EVENT_RESTORED, $deskripsi, $kamar->toArray());
    }

    public function forceDeleted(Kamar $kamar): void
    {
        $this->invalidateCache();

        $deskripsi = sprintf("Kamar %s telah dihapus secara permanen dari sistem", $kamar->nomor_kamar);
        NotifikasiKhusus::log(self::LOG_SOURCE, self::EVENT_FORCE_DELETED, $deskripsi, $kamar->toArray());
    }
}
```
- Arti: Menangani tiga tahap siklus penghapusan model yang memakai trait `SoftDeletes`: hapus sementara, kembalikan dari tong sampah, dan hapus permanen dari database.
- Fungsi: Ketiganya menghapus cache landing/fasilitas lalu menyimpan snapshot lengkap `$kamar->toArray()` ke `NotifikasiKhusus::log()` dengan tipe event masing-masing.
- Kegunaan: Melindungi jejak data kamar ketika ada kamar yang diarsipkan, dikembalikan, atau dibuang permanen oleh admin.
- Manfaat & Dampak: Menyimpan `$kamar->toArray()` saat `forceDeleted` sangat membantu audit karena baris asli di tabel `kamar` sudah benar-benar hilang dari database. Tanpa hook `restored`, kamar yang baru dipulihkan tidak akan muncul di halaman landing sampai cache kedaluwarsa.

**Catatan Baris Kritis**
- Baris 39: `Number::currency()` bergantung pada ekstensi PHP `intl`; server tanpa `ext-intl` akan gagal menyimpan kamar baru.
- Baris 56 dan 65: Pemakaian `wasChanged('status')` sudah benar di hook `updated()`, tetapi `$kamar->getOriginal('status')` di dalam `updated()` pada Eloquent telah di-sync dengan atribut baru sebelum event `updated` dipicu, sehingga nilai `status_sebelum` bisa sama dengan `status_baru` (seharusnya memakai `getPrevious()` di Laravel 12 atau menangkap nilai lama di hook `updating`).
- Baris 53-72: Karena `PenyewaObserver` juga memanggil `$penyewa->kamar?->update(['status' => 'terisi'])`, perubahan status otomatis oleh sistem itu akan memicu `KamarObserver::updated()` dengan `LOG_SOURCE = 'admin'`, meski dipicu dari alur transisi penyewa.

---

## `app/Observers/PengeluaranObserver.php` (34 baris)

**Konteks File**
Observer ini dipasang ke model `App\Models\Pengeluaran` di `AppServiceProvider`. Tugasnya murni mencatat aktivitas keuangan operasional kos (pembuatan dan penghapusan catatan pengeluaran) ke tabel audit `notifikasi_khusus`.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor, dan konstanta audit
```php
<?php

namespace App\Observers;

use App\Models\Pengeluaran;
use App\Models\NotifikasiKhusus;
use Illuminate\Support\Number;

class PengeluaranObserver
{
    public const LOG_SOURCE = 'admin';
    public const EVENT_CREATED = 'pengeluaran_dicatat';
    public const EVENT_DELETED = 'pengeluaran_dihapus';
```
- Arti: Menyiapkan kelas observer pengeluaran beserta konstanta sumber log `'admin'` dan dua jenis event audit.
- Fungsi: Mengimpor model `Pengeluaran`, model log `NotifikasiKhusus`, dan helper format angka `Number`.
- Kegunaan: Memberi label standar pada setiap catatan pengeluaran baru maupun pengeluaran yang dihapus di log aktivitas admin.
- Manfaat & Dampak: Menghilangkan magic string dan memudahkan pengujian otomatis untuk memverifikasi pencatatan log pengeluaran.

#### Baris 15-27: Hook `created` saat pengeluaran baru dicatat
```php
    public function created(Pengeluaran $pengeluaran): void
    {
        // Clean Code: Gunakan Number helper bawaan Laravel untuk format mata uang Rupiah
        $nominalFormat = Number::currency($pengeluaran->nominal, in: 'IDR', locale: 'id');
        $deskripsi = sprintf(
            "Pengeluaran baru dicatat: %s (Kategori: %s, %s)",
            $pengeluaran->nama_pengeluaran,
            strtoupper((string) $pengeluaran->kategori),
            $nominalFormat
        );

        NotifikasiKhusus::log(self::LOG_SOURCE, self::EVENT_CREATED, $deskripsi, $pengeluaran->toArray());
    }
```
- Arti: Memformat nominal pengeluaran ke Rupiah lalu menuliskannya ke log audit bersama seluruh data model pengeluaran.
- Fungsi: Dipicu otomatis oleh Eloquent sesudah baris baru masuk ke tabel `pengeluaran`. `NotifikasiKhusus::log()` otomatis mengisi `user_id` dari `auth()->id()` bila request berasal dari sesi login admin.
- Kegunaan: Mencatat setiap pengeluaran operasional kos seperti listrik, air, atau perbaikan fasilitas sehingga pemilik kos bisa melacak histori pencatatan kas keluar.
- Manfaat & Dampak: Snapshot `$pengeluaran->toArray()` merekam nominal awal, tanggal, dan keterangan secara utuh. Sama seperti `KamarObserver`, pemanggilan `Number::currency()` mensyaratkan ekstensi PHP `intl` aktif; bila tidak aktif, form tambah pengeluaran akan error 500.

#### Baris 29-34: Hook `deleted` saat pengeluaran dihapus
```php
    public function deleted(Pengeluaran $pengeluaran): void
    {
        $deskripsi = sprintf("Catatan pengeluaran ID #%s (%s) dihapus", $pengeluaran->id, $pengeluaran->nama_pengeluaran);
        NotifikasiKhusus::log(self::LOG_SOURCE, self::EVENT_DELETED, $deskripsi, $pengeluaran->toArray());
    }
}
```
- Arti: Merekam kejadian penghapusan catatan pengeluaran ke tabel audit.
- Fungsi: Menyusun pesan singkat berisi ID dan nama pengeluaran lalu menyimpannya bersama seluruh atribut baris yang baru dihapus ke `notifikasi_khusus`.
- Kegunaan: Mencegah penghapusan data keuangan tanpa jejak di laporan pengeluaran kos.
- Manfaat & Dampak: Meski baris pengeluaran dihapus dari tabel utama, nominal dan detail lengkapnya tetap tersimpan di kolom JSON `data_detail` pada `notifikasi_khusus`. Perhatikan bahwa observer ini belum memiliki hook `updated`, sehingga koreksi nominal pengeluaran yang sudah ada tidak tercatat di audit log.

**Catatan Baris Kritis**
- Baris 18: Ketergantungan pada `Number::currency()` membutuhkan ekstensi PHP `intl`.
- Baris 15-33: Tidak ada hook `updated()`, jadi jika seorang admin mengubah nominal pengeluaran yang sudah tercatat (alih-alih menghapus lalu membuat baru), perubahan nominal tersebut tidak masuk ke jejak audit `notifikasi_khusus`.

---

## `app/Observers/PenyewaObserver.php` (91 baris)

**Konteks File**
Observer ini mengawasi model `App\Models\Penyewa` dan didaftarkan di `AppServiceProvider`. Perannya paling padat dibanding observer lain: mengisi otomatis tanggal rencana keluar saat penyewa dibuat, mengubah status kamar menjadi `'terisi'` saat penyewa masuk atau diaktifkan ulang, mengisi `tanggal_keluar` saat status berubah menjadi `'nonaktif'`, serta mencatat log checkout ke `notifikasi_khusus`.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, impor, dan konstanta konfigurasi
```php
<?php

namespace App\Observers;

use App\Models\Penyewa;
use App\Models\Setting;
use App\Models\NotifikasiKhusus;
use Illuminate\Support\Carbon;

class PenyewaObserver
{
    // Clean Code: Ekstrak magic number ke dalam konstanta konfigurasi sewa default
    public const DEFAULT_LEASE_DURATION_MONTHS = 12;

    public const LOG_SOURCE = 'admin';
    public const EVENT_CHECKOUT = 'penyewa_checkout';
```
- Arti: Mendeklarasikan dependensi model `Penyewa`, `Setting`, `NotifikasiKhusus`, dan `Carbon`, lalu menetapkan durasi sewa cadangan selama 12 bulan serta label log checkout.
- Fungsi: Menyediakan nilai konstanta untuk fallback pengaturan dan parameter logging.
- Kegunaan: Menjadi angka cadangan kalau pengaturan `durasi_sewa_default` di tabel `settings` belum diisi atau kosong.
- Manfaat & Dampak: Mengubah durasi default cadangan cukup dilakukan di satu baris ini saja tanpa mengacak-acak logika tanggal di bawahnya.

#### Baris 18-29: Hook `creating` untuk hitung otomatis `tanggal_keluar_seharusnya`
```php
    /**
     * Handle the Penyewa "creating" event.
     */
    public function creating(Penyewa $penyewa): void
    {
        if (empty($penyewa->tanggal_keluar_seharusnya) && $penyewa->tanggal_masuk) {
            $durasiDefault = (int) Setting::get('durasi_sewa_default', self::DEFAULT_LEASE_DURATION_MONTHS);
            $penyewa->tanggal_keluar_seharusnya = Carbon::parse($penyewa->tanggal_masuk)
                ->addMonths($durasiDefault)
                ->toDateString();
        }
    }
```
- Arti: Sebelum baris penyewa baru benar-benar di-insert ke database, sistem mengecek apakah `tanggal_keluar_seharusnya` masih kosong sementara `tanggal_masuk` sudah ada. Jika iya, tanggal keluar dihitung otomatis dari `tanggal_masuk` ditambah durasi sewa default.
- Fungsi: Berjalan pada event `creating` (sebelum SQL `INSERT`). Membaca nilai `durasi_sewa_default` via `Setting::get()` (yang juga menggunakan cache), mengonversinya ke integer, menambahkan bulan lewat `Carbon::parse()->addMonths()`, lalu memformatnya menjadi string `YYYY-MM-DD`.
- Kegunaan: Mempermudah pembuatan data penyewa baru (baik dari form admin maupun dari konfirmasi reservasi) agar kontrak selalu punya estimasi tanggal selesai sewa.
- Manfaat & Dampak: Karena jalan di `creating`, nilai langsung ikut tertulis pada query `INSERT` pertama tanpa perlu query `UPDATE` tambahan. Hati-hati bila `Setting::get('durasi_sewa_default')` mengembalikan `0` atau string non-numerik, hasil cast `(int)` bisa menjadi `0` sehingga `tanggal_keluar_seharusnya` sama persis dengan `tanggal_masuk`.

#### Baris 31-41: Hook `created` untuk menandai kamar terisi
```php
    /**
     * Handle the Penyewa "created" event.
     */
    public function created(Penyewa $penyewa): void
    {
        // Clean Logic: Gunakan loadMissing untuk mencegah N+1 query
        $penyewa->loadMissing('kamar');
        $penyewa->kamar?->update([
            'status' => 'terisi',
        ]);
    }
```
- Arti: Begitu data penyewa baru tersimpan di database, kamar yang ditempati langsung diubah statusnya menjadi `'terisi'`.
- Fungsi: Memuat relasi `kamar` hanya jika belum ter-load (`loadMissing`), lalu memakai nullsafe operator `?->` untuk memanggil `update(['status' => 'terisi'])`.
- Kegunaan: Menjamin kamar tidak bisa dipesan ganda oleh calon penyewa lain sesaat setelah penyewa baru resmi dibuat.
- Manfaat & Dampak: Nullsafe operator mencegah fatal error jika kebetulan `kamar_id` tidak merujuk ke kamar yang valid. Efek sampingnya, `update()` ini ikut memicu `KamarObserver::updated()`, yang otomatis membersihkan cache `kamar_aktif_landing` dan menulis log perubahan status kamar.

#### Baris 43-51: Hook `updating` untuk mengisi tanggal keluar saat checkout
```php
    /**
     * Handle the Penyewa "updating" event.
     */
    public function updating(Penyewa $penyewa): void
    {
        if ($penyewa->isDirty('status') && $penyewa->status === 'nonaktif') {
            $penyewa->tanggal_keluar = Carbon::today()->toDateString();
        }
    }
```
- Arti: Tepat sebelum data penyewa di-update ke database, jika kolom `status` sedang diubah menjadi `'nonaktif'`, kolom `tanggal_keluar` otomatis diisi tanggal hari ini.
- Fungsi: Memakai `isDirty('status')` yang valid di fase `updating` (sebelum SQL `UPDATE` dijalankan) untuk memodifikasi atribut `$penyewa->tanggal_keluar` dalam query yang sama.
- Kegunaan: Mengotomatiskan pencatatan tanggal keluar aktual saat admin menonaktifkan atau men-checkout penyewa.
- Manfaat & Dampak: Tidak perlu query update kedua. Namun perhatikan satu hal: baris 49 selalu menimpa `$penyewa->tanggal_keluar` dengan tanggal hari ini, bahkan kalau admin secara sengaja sudah mengisi tanggal keluar mundur (backdate) pada form.

#### Baris 53-91: Hook `updated` untuk audit log checkout dan reaktivasi kamar
```php
    /**
     * Handle the Penyewa "updated" event.
     */
    public function updated(Penyewa $penyewa): void
    {
        // Fix Critical Bug: Gunakan wasChanged() pada event updated() bukan isDirty()
        if ($penyewa->wasChanged('status') && $penyewa->status === 'nonaktif') {
            // Clean Logic: Eager load relasi yang dibutuhkan untuk log deskripsi
            $penyewa->loadMissing(['kamar', 'user']);

            // Clean Logic: Gunakan Nullsafe operator untuk menghindari Null Pointer Exception
            $nomorKamar = $penyewa->kamar?->nomor_kamar ?? '-';
            $namaUser = $penyewa->user?->nama ?? '-';

            $deskripsi = sprintf(
                "Penyewa Kamar %s (%s) telah di-checkout dari sistem oleh Admin",
                $nomorKamar,
                $namaUser
            );

            NotifikasiKhusus::log(
                self::LOG_SOURCE,
                self::EVENT_CHECKOUT,
                $deskripsi,
                [
                    'penyewa_id' => $penyewa->id,
                    'user_id' => $penyewa->user_id,
                    'kamar_id' => $penyewa->kamar_id,
                ]
            );
        }

        // Saat penyewa lama diaktifkan kembali (reservasi ulang), tandai kamar sebagai 'terisi'
        if ($penyewa->wasChanged('status') && $penyewa->status === 'aktif') {
            $penyewa->loadMissing('kamar');
            $penyewa->kamar?->update(['status' => 'terisi']);
        }
    }
}
```
- Arti: Setelah pembaruan penyewa tersimpan, ada dua kondisi yang diperiksa: kalau status berubah menjadi `'nonaktif'`, catat log checkout; kalau status berubah menjadi `'aktif'`, tandai kamarnya sebagai `'terisi'`.
- Fungsi: Memeriksa `$penyewa->wasChanged('status')`. Pada kasus checkout, kode memuat relasi `kamar` dan `user` lewat `loadMissing`, mengambil nomor kamar dan nama dengan fallback `'-'`, lalu memanggil `NotifikasiKhusus::log()`. Pada kasus reaktivasi, kode memuat relasi `kamar` dan mengubah statusnya menjadi `'terisi'`.
- Kegunaan: Mencatat histori checkout penyewa di panel admin sekaligus mendukung skenario penyewa lama yang melakukan reservasi ulang (record `penyewa` lama diaktifkan kembali tanpa membuat baris baru).
- Manfaat & Dampak: Pemakaian `wasChanged()` memperbaiki bug klasik penggunaan `isDirty()` di hook `updated()`. Menariknya, saat penyewa di-checkout menjadi `'nonaktif'`, observer ini sengaja atau tidak sengaja belum mengubah status kamar menjadi `'tersedia'` (perubahan status kamar saat checkout harus ditangani oleh service/controller pemanggil; kalau ada jalur baru yang cuma mengubah `$penyewa->update(['status' => 'nonaktif'])`, kamar akan tetap terkunci di status `'terisi'`).

**Catatan Baris Kritis**
- Baris 34-41: Setiap `Penyewa::create()` tanpa melihat nilai `status` awal (misalnya jika seeder atau impor data lama membuat penyewa dengan status `'nonaktif'`) akan tetap memaksa status kamarnya menjadi `'terisi'`.
- Baris 48-50: Menimpa `tanggal_keluar` tanpa mengecek apakah `$penyewa->isDirty('tanggal_keluar')` atau sudah diisi manual, sehingga tanggal checkout custom bisa tertimpa tanggal hari ini.
- Baris 59-83: Hook checkout mencatat log tetapi tidak mengosongkan status kamar; pastikan seluruh jalur checkout tetap memperbarui status `kamar` dalam transaksi database yang sama.

---

## `app/Observers/SettingObserver.php` (41 baris)

**Konteks File**
Observer ini dipasang ke model `App\Models\Setting` melalui `AppServiceProvider`. Di `asri-boarding-house`, tabel `settings` menyimpan konfigurasi landing page (hero text, nomor WhatsApp, alamat, paket promo) serta aturan bisnis seperti durasi sewa default. Observer ini membersihkan cache aplikasi dan cache memori internal `LayoutSettingComposer`, serta mencatat perubahan pengaturan ke audit log.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor, dan konstanta
```php
<?php

namespace App\Observers;

use App\Models\Setting;
use App\Models\NotifikasiKhusus;
use Illuminate\Support\Facades\Cache;

class SettingObserver
{
    public const CACHE_PREFIX = 'setting:';
    public const LOG_SOURCE = 'admin';
    public const EVENT_SETTING_CHANGED = 'pengaturan_konten_diubah';
```
- Arti: Mendefinisikan awalan kunci cache `'setting:'`, sumber log `'admin'`, dan label event `'pengaturan_konten_diubah'`.
- Fungsi: Menyelaraskan prefix kunci cache dengan yang dipakai pada `Setting::get()` (`'setting:' . $key`).
- Kegunaan: Memastikan penghapusan cache tepat sasaran ke kunci yang dibaca saat rendering halaman dan perhitungan diskon promo.
- Manfaat & Dampak: Jika prefix diubah hanya di model `Setting` tanpa mengubah `CACHE_PREFIX` di sini, penghapusan cache oleh observer tidak akan mengenai targetnya.

#### Baris 15-34: Hook `saved` untuk invalidasi cache dan pencatatan audit
```php
    public function saved(Setting $setting): void
    {
        Cache::forget(self::CACHE_PREFIX . $setting->key);
        \App\Http\View\Composers\LayoutSettingComposer::resetCache();

        $deskripsi = sprintf(
            "Pengaturan konten Landing Page diperbarui oleh Admin (Kunci: %s)",
            $setting->key
        );

        NotifikasiKhusus::log(
            self::LOG_SOURCE,
            self::EVENT_SETTING_CHANGED,
            $deskripsi,
            [
                'key' => $setting->key,
                'value' => $setting->value,
            ]
        );
    }
```
- Arti: Setelah satu kunci setting dibuat atau diperbarui, hapus cache Laravel untuk kunci itu, kosongkan cache statis di `LayoutSettingComposer`, lalu catat log perubahan ke `notifikasi_khusus`.
- Fungsi: Menghapus kunci `'setting:' . $setting->key` dari store cache, memanggil `LayoutSettingComposer::resetCache()` (yang mengeset `$cachedSettings = null`), lalu menyimpan pasangan `key` dan `value` baru sebagai `data_detail` audit log.
- Kegunaan: Menjaga tampilan header, footer, hero section, dan kontak WhatsApp pada seluruh layout Blade langsung berubah setelah admin menekan simpan di halaman pengaturan konten.
- Manfaat & Dampak: Reset cache statis pada `LayoutSettingComposer` sangat berguna terutama pada pengujian otomatis atau server long-lived (seperti Octane) agar nilai lama tidak menyangkut di memori PHP. Perlu diketahui bahwa `Setting::booted()` di `app/Models/Setting.php` juga memanggil `Cache::forget('setting:' . $setting->key)` sehingga ada pemanggilan `Cache::forget` dua kali, dan saat admin menyimpan 20 setting sekaligus lewat `SettingController::update()`, baris 25-33 akan menuliskan 20 baris log terpisah ke tabel `notifikasi_khusus`.

#### Baris 36-41: Hook `deleted` saat setting dihapus
```php
    public function deleted(Setting $setting): void
    {
        Cache::forget(self::CACHE_PREFIX . $setting->key);
        \App\Http\View\Composers\LayoutSettingComposer::resetCache();
    }
}
```
- Arti: Menghapus cache Laravel dan cache internal `LayoutSettingComposer` saat sebuah baris setting dihapus dari database.
- Fungsi: Memastikan pemanggilan `Setting::get()` berikutnya akan jatuh ke nilai fallback di `config/settings.defaults.*` bukannya mengembalikan nilai lama dari cache.
- Kegunaan: Menjaga konsistensi konfigurasi jika ada key setting yang di-reset dengan cara dihapus dari tabel `settings`.
- Manfaat & Dampak: Tanpa baris 39, view yang dirender dalam request atau test yang sama sesudah `delete()` masih akan membaca array `$cachedSettings` lama dari `LayoutSettingComposer`.

**Catatan Baris Kritis**
- Baris 25-33: Mencatat `'value' => $setting->value` mentah ke `notifikasi_khusus`. Selama tabel `settings` hanya berisi konten publik landing page dan parameter bisnis umum, ini aman; namun jika kelak ada API key atau kredensial rahasia disimpan di tabel `settings`, nilainya akan ikut terekam dalam bentuk teks biasa di tabel audit.
- Baris 17 dan 38: Duplikasi minor dengan `Cache::forget()` yang sudah ada di `Setting::booted()`.

---

# Bagian B: Events

Semua event domain di `app/Events/` ditulis sebagai pembawa data (immutable DTO event) memakai `declare(strict_types=1)` dan properti `public readonly`. Ketika controller atau service memanggil `event(new NamaEvent(...))`, Laravel menyalurkannya ke listener terkait yang terdeteksi otomatis melalui `bootstrap/app.php` (`->withEvents(discover: [__DIR__.'/../app/Listeners'])`).

## `app/Events/DendaDikenakan.php` (26 baris)

**Konteks File**
Event ini ditembak oleh `App\Services\BillingService` (baik saat pemrosesan batch penagihan harian maupun saat pengenaan denda manual/otomatis) tepat ketika nominal denda keterlambatan selesai ditambahkan ke sebuah `Tagihan`. Setelah dipicu, event ini ditangkap oleh `HandleDendaDikenakan` untuk menjadwalkan pengiriman pengingat denda dan oleh `NotifikasiKhususSubscriber::handleDendaDikenakan` untuk mencatat audit log.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Mode strict types, namespace, dan impor
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Tagihan;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Mengaktifkan pengecekan tipe ketat PHP, menetapkan namespace `App\Events`, dan memuat model `Tagihan` beserta dua trait inti event Laravel.
- Fungsi: `declare(strict_types=1)` menolak konversi tipe implisit saat pemanggilan method/konstruktor di file ini. `Dispatchable` menyediakan method statis `DendaDikenakan::dispatch()`, sementara `SerializesModels` mengubah instance Eloquent menjadi pengenal model (ID + nama kelas) saat event diserialisasi ke antrean.
- Kegunaan: Menjaga payload event tetap ringan di tabel `jobs` karena listener penerima event ini bersifat queued (`ShouldQueue`).
- Manfaat & Dampak: Tanpa `SerializesModels`, seluruh objek `Tagihan` beserta relasi yang sedang termuat akan diserialisasi mentah ke JSON payload antrean, yang membengkakkan ukuran baris antrean dan rentan menyajikan data usang saat worker mengeksekusinya.

#### Baris 11-26: Definisi kelas dan constructor property promotion `readonly`
```php
/**
 * Event yang dipicu ketika denda keterlambatan berhasil dikenakan pada tagihan.
 */
class DendaDikenakan
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Tagihan $tagihan Instansi tagihan yang dikenakan denda.
     */
    public function __construct(public readonly Tagihan $tagihan)
    {
    }
}
```
- Arti: Mendeklarasikan kelas `DendaDikenakan` yang langsung menerima dan menyimpan satu objek `Tagihan` dalam properti publik bersifat baca-saja (`readonly`).
- Fungsi: PHP 8.2+ otomatis membuat properti `$this->tagihan` dari parameter konstruktor sekaligus mengunci referensinya agar tidak bisa diganti ke objek lain setelah event dibuat.
- Kegunaan: Memberikan akses baca ke `$event->tagihan` bagi `HandleDendaDikenakan` dan `NotifikasiKhususSubscriber` tanpa perlu menulis getter terpisah.
- Manfaat & Dampak: Sifat `readonly` mencegah satu listener menimpa properti `$event->tagihan` lalu merusak data yang diterima listener berikutnya. Namun karena event ini tidak membawa properti `actorId`, `NotifikasiKhususSubscriber::handleDendaDikenakan` yang membaca `$event->actorId ?? null` di dalam queue worker tidak akan mendapatkan ID admin pembuat denda.

**Catatan Baris Kritis**
- Baris 16 dan 23: Karena `SerializesModels` memuat ulang model `Tagihan` dari database saat worker memproses listener antrean, tagihan yang dihapus sebelum worker berjalan bisa menyebabkan `ModelNotFoundException` di level listener bila tidak dicegah.

---

## `app/Events/KeluhanDibuat.php` (26 baris)

**Konteks File**
Event ini dipicu oleh `App\Http\Controllers\Penyewa\KeluhanController` segera setelah penyewa berhasil mengirim laporan keluhan kamar atau fasilitas baru. Dua pihak mendengarkannya: `KirimNotifikasiKeluhanDibuat` (untuk mengirim pemberitahuan ke admin via `NotifikasiService`) dan `NotifikasiKhususSubscriber::handleKeluhanDibuat` (untuk merekamnya ke log aktivitas).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Deklarasi tipe ketat dan impor dependensi
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Keluhan;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Memasang `strict_types=1` dan menarik model `Keluhan` bersama trait `Dispatchable` dan `SerializesModels`.
- Fungsi: Menyiapkan kontrak tipe yang ketat dan kemampuan serialisasi model Eloquent untuk listener antrean.
- Kegunaan: Mendukung pengiriman notifikasi keluhan secara asinkron agar halaman penyewa tidak perlu menunggu respon API WhatsApp atau SMTP email saat menekan tombol kirim keluhan.
- Manfaat & Dampak: Pengiriman form keluhan penyewa terasa cepat karena proses I/O jaringan dipindahkan ke belakang layar oleh listener `ShouldQueue`.

#### Baris 11-26: Kelas `KeluhanDibuat` dan properti `$keluhan`
```php
/**
 * Event yang dipicu ketika keluhan baru berhasil dibuat oleh penyewa.
 */
class KeluhanDibuat
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Keluhan $keluhan Instansi keluhan yang dibuat.
     */
    public function __construct(public readonly Keluhan $keluhan)
    {
    }
}
```
- Arti: Membungkus record `Keluhan` yang baru tersimpan ke dalam properti `$keluhan` yang hanya bisa dibaca.
- Fungsi: Menerima instance `App\Models\Keluhan` saat konstruksi dan menyimpannya agar bisa diakses langsung oleh seluruh listener terdaftar.
- Kegunaan: Menyalurkan judul keluhan, isi laporan, dan relasi penyewa/kamar ke `KirimNotifikasiKeluhanDibuat` dan `NotifikasiKhususSubscriber`.
- Manfaat & Dampak: Memisahkan logika penyimpanan keluhan di controller dari logika notifikasi maupun audit log; jika kelak tim ingin menambah saluran notifikasi baru (seperti Telegram), cukup tambah listener baru tanpa menyentuh `Penyewa\KeluhanController`.

**Catatan Baris Kritis**
- File ini murni definisi DTO event datar tanpa percabangan atau jalur keamanan kritis; keamanan otorisasi pembuatan keluhan berada di `Penyewa\KeluhanController`.

---

## `app/Events/KeluhanDitanggapi.php` (26 baris)

**Konteks File**
Event ini dipicu oleh `App\Http\Controllers\Admin\KeluhanController` ketika admin mengisi tanggapan atau memperbarui status penyelesaian sebuah keluhan penyewa. Listener `KirimNotifikasiKeluhanDitanggapi` meresponsnya untuk memberi tahu penyewa lewat `NotifikasiService`, sementara `NotifikasiKhususSubscriber::handleKeluhanDitanggapi` mencatat status dan tanggapan ke tabel audit.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Strict typing, namespace, dan impor trait
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Keluhan;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Mengaktifkan pengecekan tipe ketat dan mengimpor model `Keluhan`, `Dispatchable`, serta `SerializesModels`.
- Fungsi: Menjadikan event siap dipanggil lewat `event(new KeluhanDitanggapi($keluhan))` maupun `KeluhanDitanggapi::dispatch($keluhan)` dan aman masuk antrean database.
- Kegunaan: Memindahkan beban kirim notifikasi tanggapan keluhan keluar dari siklus HTTP request panel admin.
- Manfaat & Dampak: Admin tidak mengalami hang di halaman detail keluhan walau layanan WhatsApp pihak ketiga sedang lambat.

#### Baris 11-26: Deklarasi kelas dan konstruktor `KeluhanDitanggapi`
```php
/**
 * Event yang dipicu ketika keluhan ditanggapi atau diperbarui oleh admin.
 */
class KeluhanDitanggapi
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Keluhan $keluhan Instansi keluhan yang ditanggapi.
     */
    public function __construct(public readonly Keluhan $keluhan)
    {
    }
}
```
- Arti: Menyimpan objek `Keluhan` yang sudah diperbarui status dan tanggapannya sebagai properti `public readonly`.
- Fungsi: Menahan referensi model `Keluhan` secara immutable selama penyebaran event ke semua listener.
- Kegunaan: Memberikan status terbaru dan isi balasan admin ke `KirimNotifikasiKeluhanDitanggapi` serta `NotifikasiKhususSubscriber`.
- Manfaat & Dampak: Karena `SerializesModels` mengambil ulang data dari database ketika worker berjalan, listener selalu membaca teks tanggapan dan status terkini dari database. Seperti `DendaDikenakan`, kelas ini juga tidak membawa `actorId`, sehingga audit log asinkron di subscriber tidak menangkap ID admin yang menanggapi.

**Catatan Baris Kritis**
- Baris 23: Tidak menyertakan ID admin penanggap (`actorId`), padahal `NotifikasiKhususSubscriber::handleKeluhanDitanggapi()` mengakses `$event->actorId ?? null` saat dijalankan di queue worker.

---

## `app/Events/NotifikasiWali.php` (26 baris)

**Konteks File**
Event ini dirancang untuk memicu pengiriman pemberitahuan tagihan menunggak ke nomor WhatsApp wali atau orang tua penyewa. Event ini dipasangkan dengan listener `HandleNotifikasiWali` yang menjadwalkan `KirimNotifikasiWaliJob`. Di codebase saat ini, alur ini terverifikasi pada `BusinessPolicyEnforcementTest` dan `EventsTest`, sedangkan pemanggilan langsung dari controller atau service produksi belum dipasang (pengiriman ke wali saat ini berjalan melalui cabang eskalasi di `NotifikasiService::kirimReminderJatuhTempo`).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Deklarasi strict types dan impor
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Tagihan;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Memasang `strict_types=1` dan mengimpor model `Tagihan` beserta trait dispatch dan serialisasi model.
- Fungsi: Memastikan hanya instance `App\Models\Tagihan` valid yang bisa dibungkus dan diserialisasi ke antrean.
- Kegunaan: Menyediakan jalur event khusus yang terpisah untuk eskalasi notifikasi ke wali penyewa.
- Manfaat & Dampak: Ketika eskalasi wali suatu saat dipindahkan dari pemanggilan langsung ke arsitektur event-driven, kontrak event dan listener antreannya sudah siap pakai.

#### Baris 11-26: Deklarasi kelas dan properti `$tagihan`
```php
/**
 * Event yang dipicu ketika notifikasi tagihan perlu dikirimkan kepada wali/orang tua penyewa.
 */
class NotifikasiWali
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Tagihan $tagihan Instansi tagihan yang dinotifikasikan ke wali.
     */
    public function __construct(public readonly Tagihan $tagihan)
    {
    }
}
```
- Arti: Mendefinisikan kelas event `NotifikasiWali` yang memegang satu referensi baca-saja ke `Tagihan`.
- Fungsi: Mengekspos `$event->tagihan` agar `HandleNotifikasiWali` bisa meneruskannya ke `KirimNotifikasiWaliJob`.
- Kegunaan: Membawa informasi tagihan (periode, nominal, denda, serta relasi penyewa yang menyimpan kontak wali) menuju job pengiriman pesan.
- Manfaat & Dampak: Desainnya konsisten dengan `TagihanDibuat`, `ReminderPenyewa`, dan `DendaDikenakan`, sehingga mudah dipahami oleh developer baru.

**Catatan Baris Kritis**
- File ini murni definisi DTO event datar tanpa jalur keamanan kritis; perhatiannya hanya pada sisi integrasi karena belum ada caller produksi yang men-dispatch event ini secara langsung.

---

## `app/Events/PembayaranBerhasil.php` (26 baris)

**Konteks File**
Event ini ditembak oleh `App\Http\Controllers\Api\MidtransCallbackController` (saat webhook Midtrans mengonfirmasi pelunasan tagihan bulanan) dan oleh `App\Services\BillingService` (saat pembayaran lunas diproses dari service, termasuk skema pembayaran penuh saat transisi penyewa). Event ini didengarkan oleh `NotifikasiKhususSubscriber::handlePembayaranBerhasil` untuk mencatat pelunasan ke log audit. Sebagai catatan riwayat proyek, listener lama `GeneratePdfNotaListener` sudah tidak lagi dipakai karena pembuatan nota dipindahkan ke sisi browser memakai `html2pdf.js`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Mode ketat dan impor model `Pembayaran`
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Pembayaran;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Mengaktifkan `strict_types=1` dan mengimpor model `Pembayaran` bersama trait standar event Laravel.
- Fungsi: Memastikan objek yang diteruskan benar-benar instance `App\Models\Pembayaran` dan dapat diserialisasi dengan aman untuk listener antrean.
- Kegunaan: Menjadi pembawa sinyal transaksi sukses dari gateway pembayaran Midtrans ke lapisan listener aplikasi.
- Manfaat & Dampak: Webhook Midtrans wajib mengembalikan respons HTTP 200 dengan cepat agar tidak dianggap timeout oleh Midtrans; memakai event yang ditangani listener queued menjaga waktu respons webhook tetap singkat.

#### Baris 11-26: Kelas `PembayaranBerhasil` dan properti `$pembayaran`
```php
/**
 * Event yang dipicu ketika pembayaran tagihan berhasil divalidasi/diselesaikan.
 */
class PembayaranBerhasil
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Pembayaran $pembayaran Instansi pembayaran yang berhasil.
     */
    public function __construct(public readonly Pembayaran $pembayaran)
    {
    }
}
```
- Arti: Menyimpan objek `Pembayaran` sebagai properti publik `readonly`.
- Fungsi: Menyalurkan data pembayaran (nominal, tipe pembayaran, relasi tagihan, penyewa, kamar) ke listener seperti `NotifikasiKhususSubscriber`.
- Kegunaan: Mencatat pelunasan tagihan bulanan via Midtrans ke tabel `notifikasi_khusus` dan membuka titik ekstensi jika kelak ingin menambahkan listener lain saat pembayaran online sukses.
- Manfaat & Dampak: Properti `readonly` menjamin integritas referensi model pembayaran sepanjang pipeline event. Hati-hati agar event ini hanya di-dispatch setelah verifikasi signature Midtrans lulus dan status transaksi benar-benar `settlement` atau `capture`.

**Catatan Baris Kritis**
- Baris 23: Event ini menandakan uang sudah masuk; walau kelasnya sendiri hanyalah DTO, pemanggilnya wajib memicu event ini hanya sesudah validasi signature dan transaksi database commit agar tidak muncul log pelunasan palsu.

---

## `app/Events/PembayaranCashDikonfirmasi.php` (26 baris)

**Konteks File**
Event ini dipicu oleh `App\Services\TagihanService` dan `App\Services\BillingService` ketika admin menekan tombol konfirmasi pembayaran tunai (cash) untuk sebuah tagihan bulanan. Dua listener langsung bereaksi: `KirimEmailPembayaranCashListener` (yang men-dispatch `KirimNotifikasiPembayaranJob` untuk mengirim WhatsApp dan email kwitansi) dan `NotifikasiKhususSubscriber::handlePembayaranCashDikonfirmasi` (untuk mencatat log audit).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Strict typing dan impor
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Pembayaran;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Menetapkan `strict_types=1`, namespace `App\Events`, dan mengimpor model `Pembayaran` beserta trait `Dispatchable` dan `SerializesModels`.
- Fungsi: Menyiapkan kelas agar bisa di-dispatch dan diserialisasi ke antrean queue tanpa membawa objek mentah berlebihan.
- Kegunaan: Memisahkan alur konfirmasi pembayaran tunai dari jalur pembayaran online Midtrans (`PembayaranBerhasil`).
- Manfaat & Dampak: Membedakan event cash dan online memudahkan sistem memilih teks audit log dan perlakuan notifikasi yang berbeda antara transaksi manual admin dan callback gateway.

#### Baris 11-26: Deklarasi kelas dan properti `$pembayaran`
```php
/**
 * Event yang dipicu ketika pembayaran tunai/cash dikonfirmasi manual oleh admin.
 */
class PembayaranCashDikonfirmasi
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Pembayaran $pembayaran Instansi pembayaran cash yang dikonfirmasi.
     */
    public function __construct(public readonly Pembayaran $pembayaran)
    {
    }
}
```
- Arti: Membungkus model `Pembayaran` tunai yang sudah disahkan admin ke dalam properti baca-saja `$pembayaran`.
- Fungsi: Mengirimkan data pembayaran tersebut ke `KirimEmailPembayaranCashListener` dan `NotifikasiKhususSubscriber`.
- Kegunaan: Memicu pengiriman bukti lunas WhatsApp dan email ke penyewa sekaligus pencatatan log konfirmasi kasir/admin.
- Manfaat & Dampak: Properti `readonly` mencegah mutasi referensi antar listener. Sama seperti beberapa event admin lainnya, kelas ini belum menyimpan `actorId` admin yang mengonfirmasi cash, sehingga `NotifikasiKhususSubscriber` di antrean tidak bisa mencatat siapa admin yang menekan tombol konfirmasi.

**Catatan Baris Kritis**
- Baris 23: Ketiadaan properti `actorId` berdampak pada hilangnya identitas admin pada audit log konfirmasi pembayaran tunai saat `NotifikasiKhususSubscriber` berjalan secara asinkron di queue worker.

---

## `app/Events/ReminderPenyewa.php` (26 baris)

**Konteks File**
Event ini di-dispatch oleh `App\Services\BillingService` ketika job penjadwalan harian menemukan tagihan yang mendekati atau melewati tanggal jatuh tempo dan butuh pengingat pembayaran. Listener `HandleReminderPenyewa` menangkapnya lalu menjadwalkan `KirimReminderJatuhTempoJob` dengan jeda bertahap (`StaggersJobs`).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Mode ketat, namespace, dan impor
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Tagihan;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Mengaktifkan `strict_types=1` dan menarik model `Tagihan` beserta trait dispatch dan serialisasi model.
- Fungsi: Memastikan payload hanya menerima `Tagihan` dan diserialisasi cukup dengan kunci utamanya saat masuk queue.
- Kegunaan: Mendukung pengiriman pengingat massal untuk banyak penyewa sekaligus dalam satu eksekusi scheduler.
- Manfaat & Dampak: Karena hanya ID tagihan yang masuk ke tabel antrean, menembakkan puluhan event `ReminderPenyewa` sekaligus tidak membuat tabel `jobs` membengkak.

#### Baris 11-26: Deklarasi kelas dan konstruktor `ReminderPenyewa`
```php
/**
 * Event yang dipicu saat reminder/pengingat pembayaran tagihan perlu dikirim ke penyewa.
 */
class ReminderPenyewa
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Tagihan $tagihan Instansi tagihan yang diingatkan pembayarannya.
     */
    public function __construct(public readonly Tagihan $tagihan)
    {
    }
}
```
- Arti: Mendefinisikan kelas event `ReminderPenyewa` dengan satu properti publik baca-saja `$tagihan`.
- Fungsi: Meneruskan tagihan target ke `HandleReminderPenyewa` yang selanjutnya memasukkannya ke `KirimReminderJatuhTempoJob`.
- Kegunaan: Menjaga komunikasi penagihan berjalan otomatis sebelum dan sesudah jatuh tempo tanpa admin harus menghubungi penyewa satu per satu.
- Manfaat & Dampak: Memisahkan keputusan "tagihan mana yang harus diingatkan" di `BillingService` dari mekanisme antrean dan jeda pengiriman di listener/job.

**Catatan Baris Kritis**
- File ini murni definisi DTO event datar tanpa jalur keamanan kritis.

---

## `app/Events/ReservasiDibayar.php` (26 baris)

**Konteks File**
Event ini ditembak dari dua tempat: `App\Http\Controllers\Api\MidtransReservasiCallbackController` (saat webhook Midtrans mengonfirmasi pelunasan DP atau pembayaran penuh reservasi) dan `App\Http\Controllers\Penyewa\ReservasiController` (saat pengecekan/sinkronisasi status bayar oleh penyewa mendeteksi transaksi sudah lunas). Event ini diterima oleh `HandleReservasiDibayar` (mengirim notifikasi WhatsApp/email ke calon penyewa) dan `NotifikasiKhususSubscriber::handleReservasiDibayar` (mencatat log pelunasan reservasi).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Strict typing dan impor model `Reservasi`
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Reservasi;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Memasang `strict_types=1` dan mengimpor `Reservasi`, `Dispatchable`, serta `SerializesModels`.
- Fungsi: Menyiapkan event pembayaran reservasi agar bisa di-dispatch dan diserialisasi aman untuk listener antrean.
- Kegunaan: Menghubungkan tahapan pembayaran reservasi (DP maupun lunas) dengan notifikasi konfirmasi pembayaran ke calon penghuni dan pencatatan log admin.
- Manfaat & Dampak: Respons webhook Midtrans maupun halaman status reservasi tetap cepat tanpa terhambat proses pengiriman pesan eksternal.

#### Baris 11-26: Kelas `ReservasiDibayar` dan properti `$reservasi`
```php
/**
 * Event yang dipicu ketika DP/pembayaran reservasi kamar boarding house berhasil dilakukan.
 */
class ReservasiDibayar
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Reservasi $reservasi Instansi reservasi yang telah dibayar.
     */
    public function __construct(public readonly Reservasi $reservasi)
    {
    }
}
```
- Arti: Menyimpan instance `Reservasi` dalam properti publik `readonly`.
- Fungsi: Memberikan akses langsung ke `$event->reservasi` untuk `HandleReservasiDibayar` dan `NotifikasiKhususSubscriber`.
- Kegunaan: Memicu pengiriman bukti bahwa pembayaran reservasi telah diterima dan tinggal menunggu konfirmasi check-in dari admin.
- Manfaat & Dampak: Karena dua controller berbeda bisa memicu event ini (webhook Midtrans dan sinkronisasi manual dari halaman penyewa), pemanggilnya harus mengunci baris reservasi (`lockForUpdate`) dan mengecek status sebelumnya agar event ini tidak ter-dispatch dua kali untuk pembayaran yang sama.

**Catatan Baris Kritis**
- Baris 23: Meski kelas ini hanya DTO, pemicu eventnya berada di jalur transaksi uang dari dua entry point berbeda; kegagalan idempotency di pemanggil akan berakibat notifikasi dan log reservasi dibayar terkirim ganda.

---

## `app/Events/ReservasiDibuat.php` (26 baris)

**Konteks File**
Event ini di-dispatch oleh `App\Services\ReservasiService` tepat setelah calon penyewa selesai mengajukan reservasi kamar baru. Event ini ditangkap oleh `HandleReservasiDibuat` (untuk men-dispatch `KirimNotifikasiAdminReservasiJob` agar admin segera tahu ada pesanan masuk) dan `NotifikasiKhususSubscriber::handleReservasiDibuat` (untuk merekam pengajuan di log aktivitas).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Deklarasi strict types dan impor
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Reservasi;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Mengaktifkan pengecekan tipe ketat dan mengimpor model `Reservasi` beserta trait `Dispatchable` dan `SerializesModels`.
- Fungsi: Memastikan payload event bertipe `Reservasi` dan mendukung serialisasi ID model untuk antrean.
- Kegunaan: Memberitahukan lapisan notifikasi dan logging segera sesudah draf reservasi tersimpan di database.
- Manfaat & Dampak: Proses pengajuan reservasi dari sisi calon penyewa tidak melambat meskipun pengiriman pesan ke admin membutuhkan koneksi HTTP ke API WhatsApp.

#### Baris 11-26: Deklarasi kelas dan properti `$reservasi`
```php
/**
 * Event yang dipicu ketika draf/pengajuan reservasi kamar baru berhasil dibuat.
 */
class ReservasiDibuat
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Reservasi $reservasi Instansi reservasi yang baru saja dibuat.
     */
    public function __construct(public readonly Reservasi $reservasi)
    {
    }
}
```
- Arti: Mendefinisikan kelas event `ReservasiDibuat` yang menahan satu objek `Reservasi` secara baca-saja.
- Fungsi: Menyediakan `$event->reservasi` bagi `HandleReservasiDibuat` dan `NotifikasiKhususSubscriber`.
- Kegunaan: Memastikan admin mendapat notifikasi cepat saat ada calon penghuni baru memesan kamar di `asri-boarding-house`.
- Manfaat & Dampak: Referensi model tidak bisa diganti secara tidak sengaja di tengah eksekusi banyak listener.

**Catatan Baris Kritis**
- File ini murni definisi DTO event datar tanpa jalur keamanan kritis.

---

## `app/Events/ReservasiDikonfirmasi.php` (38 baris)

**Konteks File**
Berbeda dari 10 event lainnya yang hanya membawa satu model, event ini membawa `Reservasi` sekaligus parameter opsional `?Penyewa`. Event ini dipicu oleh `App\Services\TransisiPenyewaService` ketika admin mengonfirmasi reservasi dan secara resmi mengubah status calon penghuni menjadi penyewa aktif. Tiga listener meresponsnya: `HandleReservasiDikonfirmasi` (kirim notifikasi konfirmasi ke user), `ProsesTransisiPenyewa` (kirim notifikasi transisi penyewa lewat `NotifikasiService`), dan `NotifikasiKhususSubscriber::handleReservasiDikonfirmasi` (mencatat audit log).

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Strict typing dan impor dua model
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Penyewa;
use App\Models\Reservasi;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Mengaktifkan `strict_types=1` dan mengimpor dua model (`Penyewa` dan `Reservasi`) bersama trait event Laravel.
- Fungsi: Menyiapkan kelas agar bisa membawa sekaligus menserialisasi dua model Eloquent ketika masuk antrean queue.
- Kegunaan: Mengakomodasi alur transisi di mana reservasi dan record penyewa baru lahir dalam satu transaksi konfirmasi.
- Manfaat & Dampak: Kedua model sama-sama ditangani oleh `SerializesModels`, jadi antrean hanya menyimpan pasangan kelas dan primary key masing-masing.

#### Baris 12-29: Konstruktor dengan parameter opsional `$penyewa`
```php
/**
 * Event yang dipicu ketika reservasi kamar dikonfirmasi oleh admin.
 */
class ReservasiDikonfirmasi
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Reservasi $reservasi Instansi reservasi yang dikonfirmasi.
     * @param Penyewa|null $penyewa Entitas penyewa terkait (dapat dilewatkan secara manual jika relasi belum dimuat/eager loaded).
     */
    public function __construct(
        public readonly Reservasi $reservasi,
        public readonly ?Penyewa $penyewa = null
    ) {
    }
```
- Arti: Menerima wajib satu objek `Reservasi` dan secara opsional satu objek `Penyewa` (default `null`), keduanya disimpan sebagai properti `public readonly`.
- Fungsi: Memungkinkan pemanggil seperti `TransisiPenyewaService` meneruskan `$penyewaBaru` secara langsung (`new ReservasiDikonfirmasi($reservasi, $penyewaBaru)`), namun tetap kompatibel jika ada kode atau test yang hanya memanggil `new ReservasiDikonfirmasi($reservasi)`.
- Kegunaan: Menghindari risiko relasi `$reservasi->penyewa` belum ter-refresh atau belum ter-eager-load saat event dibuat di ujung transaksi.
- Manfaat & Dampak: Memberi fleksibilitas pemanggilan tanpa merusak backward compatibility. Seperti event aksi admin lainnya, properti `actorId` juga tidak tersedia di konstruktor ini meskipun dibaca oleh `NotifikasiKhususSubscriber`.

#### Baris 31-38: Helper fallback `getPenyewa()`
```php
    /**
     * Mendapatkan instansi Penyewa terkait (menggunakan fallback ke relasi reservasi jika null).
     */
    public function getPenyewa(): ?Penyewa
    {
        return $this->penyewa ?? $this->reservasi->penyewa;
    }
}
```
- Arti: Mengembalikan properti `$this->penyewa` jika ada; jika `null`, otomatis mengambilnya dari relasi `$this->reservasi->penyewa`.
- Fungsi: Menggunakan operator null coalescing (`??`) untuk resolusi lazy fallback terhadap relasi Eloquent `penyewa` pada `Reservasi`.
- Kegunaan: Menyediakan cara standar yang aman bagi listener untuk mendapatkan objek `Penyewa` tanpa mengulang logika pengecekan null.
- Manfaat & Dampak: Menjaga kode listener lebih bersih; menariknya, di `ProsesTransisiPenyewa` (baris 28), listener menulis ulang ekspresi `$event->penyewa ?? $event->reservasi?->penyewa` alih-alih langsung memanggil `$event->getPenyewa()`. Bila `$this->penyewa` null dan relasi belum dimuat, pemanggilan `$this->reservasi->penyewa` akan memicu 1 lazy query ke database.

**Catatan Baris Kritis**
- Baris 25-29: Tidak membawa `actorId` admin yang mengonfirmasi reservasi, sehingga `NotifikasiKhususSubscriber::handleReservasiDikonfirmasi()` tidak dapat mencatat identitas admin saat berjalan di queue worker.

---

## `app/Events/TagihanDibuat.php` (26 baris)

**Konteks File**
Event ini di-dispatch oleh `App\Services\BillingService` di tiga skenario: pembuatan tagihan bulanan massal/otomatis, pembuatan tagihan manual oleh admin, serta pembuatan tagihan awal terkait sewa penyewa. Event ini didengarkan oleh `HandleTagihanDibuat` (untuk mengantrekan `KirimNotifikasiTagihanJob` dengan stagger delay) dan `NotifikasiKhususSubscriber::handleTagihanDibuat` (untuk audit log).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Strict typing dan impor
```php
<?php

declare(strict_types=1);

namespace App\Events;

use App\Models\Tagihan;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;
```
- Arti: Mengaktifkan `strict_types=1` dan memuat model `Tagihan`, `Dispatchable`, serta `SerializesModels`.
- Fungsi: Memastikan validasi tipe ketat dan serialisasi model yang ringan saat event diteruskan ke listener queued.
- Kegunaan: Menopang proses penerbitan tagihan massal setiap awal bulan bagi seluruh penyewa aktif tanpa memblokir proses HTTP atau perintah artisan.
- Manfaat & Dampak: Pembuatan puluhan tagihan dalam satu batch tetap cepat dan aman dari timeout karena seluruh pengiriman WhatsApp dan email diserahkan ke antrean.

#### Baris 11-26: Deklarasi kelas dan properti `$tagihan`
```php
/**
 * Event yang dipicu ketika tagihan bulanan baru berhasil diterbitkan untuk penyewa.
 */
class TagihanDibuat
{
    use Dispatchable, SerializesModels;

    /**
     * Membuat instansi event baru.
     *
     * @param Tagihan $tagihan Instansi tagihan yang baru dibuat.
     */
    public function __construct(public readonly Tagihan $tagihan)
    {
    }
}
```
- Arti: Menyimpan objek `Tagihan` baru ke dalam properti publik `readonly`.
- Fungsi: Membagikan tagihan baru tersebut ke `HandleTagihanDibuat` dan `NotifikasiKhususSubscriber`.
- Kegunaan: Menjadi pemicu otomatis pengiriman rincian tagihan bulanan via WhatsApp dan email sekaligus pencatatan log penerbitan tagihan.
- Manfaat & Dampak: Properti `readonly` mencegah modifikasi referensi antar listener. Sama seperti event admin lain, properti `actorId` tidak disertakan sehingga audit log asinkron di subscriber akan menyimpan `user_id = null` pada saat jalan di queue worker.

**Catatan Baris Kritis**
- Baris 23: Tidak menyertakan `actorId`, sehingga ketika admin menerbitkan tagihan secara manual dan `NotifikasiKhususSubscriber` berjalan di queue worker, log akan tercatat sebagai aksi sistem, bukan admin yang menerbitkan.

---

# Bagian C: Listeners dan trait pendukung

Seluruh listener di folder `app/Listeners/` didaftarkan secara otomatis oleh Laravel melalui konfigurasi `withEvents(discover: [__DIR__.'/../app/Listeners'])` di `bootstrap/app.php`. Semuanya mengimplementasikan `ShouldQueue` dan memasang `$afterCommit = true` agar pekerjaan antrean baru dikirim sesudah transaksi database benar-benar di-commit.

## `app/Listeners/Traits/StaggersJobs.php` (100 baris)

**Konteks File**
Trait ini dipakai oleh empat listener penagihan dan pengingat yang rawan dipicu secara massal dalam satu batch: `HandleTagihanDibuat`, `HandleReminderPenyewa`, `HandleDendaDikenakan`, dan `HandleNotifikasiWali`. Fungsinya memberi jeda bertahap (stagger delay) pada setiap job pengiriman WhatsApp/email agar tidak membanjiri API Fonnte (yang bisa memblokir nomor bila mengirim pesan beruntun tanpa jeda) maupun server SMTP dalam satu detik yang sama.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Namespace, konstanta default, dan state statis in-memory
```php
<?php

namespace App\Listeners\Traits;

use Illuminate\Support\Facades\Date;

trait StaggersJobs
{
    /** @var int Default step delay dalam detik */
    public const DEFAULT_STAGGER_STEP = 3;

    /** @var int Default maksimal delay dalam detik */
    public const DEFAULT_STAGGER_MAX_DELAY = 1800;

    /** @var float Default threshold reset (detik) */
    public const DEFAULT_STAGGER_RESET_THRESHOLD = 5.0;

    protected static int $delaySeconds = 0;
    protected static ?float $lastDispatchTime = null;
```
- Arti: Mendefinisikan nilai cadangan jeda 3 detik per job, batas maksimal tunda 1800 detik (30 menit), ambang reset 5 detik, serta dua variabel statis untuk melacak akumulasi detik tunda dan waktu dispatch terakhir.
- Fungsi: `Date` diimpor agar perhitungan waktu memakai jam virtual Laravel (Carbon). Properti statis `$delaySeconds` dan `$lastDispatchTime` disimpan per kelas pemakai trait di memori proses PHP.
- Kegunaan: Menyimpan posisi jeda saat beberapa event penagihan atau pengingat diproses berurutan di satu worker `asri-boarding-house`.
- Manfaat & Dampak: Di PHP, setiap kelas yang memakai trait ini mendapatkan salinan properti statisnya sendiri, jadi jeda pada `HandleTagihanDibuat` tidak bercampur dengan `HandleReminderPenyewa`. Karena statusnya hidup di memori proses PHP, mekanisme ini bekerja di dalam satu proses worker long-running (`php artisan queue:work`), bukan lintas beberapa proses worker paralel.

#### Baris 21-45: Perhitungan delay bertahap pada `getStaggerDelay()`
```php
    /**
     * Hitung delay stagger secara dinamis dan aman.
     * Menggunakan getter untuk fallback nilai konfigurasi agar mudah di-override di tingkat class.
     */
    protected function getStaggerDelay(?int $step = null, ?int $maxDelay = null): int
    {
        $now = $this->getCurrentTimeInSeconds();

        $resetThreshold = $this->getStaggerResetThreshold();
        $actualStep = $step ?? $this->getStaggerStep();
        $actualMaxDelay = $maxDelay ?? $this->getStaggerMaxDelay();

        // Reset delay jika request berikutnya terpaut lebih dari threshold (misal: ganti batch/request baru)
        if (static::$lastDispatchTime !== null && ($now - static::$lastDispatchTime) > $resetThreshold) {
            static::resetStaggerDelay();
        }

        static::$lastDispatchTime = $now;
        $current = static::$delaySeconds;

        // Batasi delay maksimum agar tidak menumpuk ke waktu yang tidak wajar
        static::$delaySeconds = min($actualMaxDelay, static::$delaySeconds + $actualStep);

        return $current;
    }
```
- Arti: Menghitung jumlah detik tunda untuk job yang sedang akan di-dispatch, lalu menaikkan counter untuk job berikutnya.
- Fungsi: Membaca waktu sekarang dengan presisi mikrodetik; jika selisih sejak dispatch terakhir melampaui `$resetThreshold` (default 5 detik), counter di-reset ke `0`. Job pertama dalam satu batch menerima return `0` (langsung jalan), sementara `static::$delaySeconds` dinaikkan sebesar `$actualStep` (3, 6, 9, ...) dan dijepit oleh `min($actualMaxDelay, ...)` agar tidak melampaui 30 menit.
- Kegunaan: Memberi jarak 3 detik antar pengiriman pesan WhatsApp dan email saat sistem menerbitkan tagihan bulanan atau reminder jatuh tempo untuk banyak kamar sekaligus.
- Manfaat & Dampak: Job pertama tidak ikut tertunda secara percuma karena nilai yang dikembalikan adalah `$current` sebelum penambahan. Parameter opsional `$step` dan `$maxDelay` juga memudahkan listener tertentu meminta jarak berbeda tanpa mengubah config global.

#### Baris 47-54: Pembungkus waktu presisi tinggi yang ramah pengujian
```php
    /**
     * Mengambil waktu sekarang dalam format detik (presisi mikrodetik).
     * Dibungkus ke dalam metode agar dapat dimock secara penuh menggunakan helper Carbon/Laravel.
     */
    protected function getCurrentTimeInSeconds(): float
    {
        return Date::now()->getPreciseTimestamp(6) / 1e6;
    }
```
- Arti: Mengambil timestamp sekarang sampai 6 digit di belakang koma (presisi mikrodetik) dalam satuan detik.
- Fungsi: Memanggil `Date::now()->getPreciseTimestamp(6)` lalu membaginya dengan `1000000` (`1e6`).
- Kegunaan: Membandingkan jeda waktu antar-dispatch dengan akurat tanpa bergantung pada fungsi PHP mentah `microtime(true)`.
- Manfaat & Dampak: Karena lewat fasad `Date`, unit test bisa memajukan atau membekukan waktu menggunakan `Carbon::setTestNow()` atau `$this->travel(6)->seconds()` untuk menguji logika reset threshold tanpa perlu memanggil `sleep()`.

#### Baris 56-90: Tiga getter dinamis untuk konfigurasi stagger
```php
    /**
     * Getter dinamis untuk step delay (dapat dioverride dengan properti $staggerStep di class tujuan atau config).
     */
    protected function getStaggerStep(): int
    {
        if (property_exists($this, 'staggerStep') && $this->staggerStep !== null) {
            return (int) $this->staggerStep;
        }

        return (int) config('queue.stagger.step', self::DEFAULT_STAGGER_STEP);
    }

    /**
     * Getter dinamis untuk batas maksimal delay (dapat dioverride dengan properti $staggerMaxDelay di class tujuan atau config).
     */
    protected function getStaggerMaxDelay(): int
    {
        if (property_exists($this, 'staggerMaxDelay') && $this->staggerMaxDelay !== null) {
            return (int) $this->staggerMaxDelay;
        }

        return (int) config('queue.stagger.max_delay', self::DEFAULT_STAGGER_MAX_DELAY);
    }

    /**
     * Getter dinamis untuk batas waktu reset delay (dapat dioverride dengan properti $staggerResetThreshold di class tujuan atau config).
     */
    protected function getStaggerResetThreshold(): float
    {
        if (property_exists($this, 'staggerResetThreshold') && $this->staggerResetThreshold !== null) {
            return (float) $this->staggerResetThreshold;
        }

        return (float) config('queue.stagger.reset_threshold', self::DEFAULT_STAGGER_RESET_THRESHOLD);
    }
```
- Arti: Mengambil nilai step, batas tunda maksimum, dan ambang reset dengan urutan prioritas: properti di kelas listener, lalu file `config/queue.php` bagian `stagger`, dan terakhir konstanta default trait.
- Fungsi: Mengecek keberadaan properti dinamis memakai `property_exists()` dan memastikan nilainya tidak `null`, sebelum jatuh ke `config('queue.stagger.*')` yang membaca variabel lingkungan `QUEUE_STAGGER_STEP`, `QUEUE_STAGGER_MAX_DELAY`, serta `QUEUE_STAGGER_RESET_THRESHOLD`.
- Kegunaan: Memungkinkan devops menyetel kecepatan pengiriman pesan lewat `.env` tanpa menyentuh kode PHP, atau menyetel jeda khusus hanya di satu listener tertentu.
- Manfaat & Dampak: Pemisahan prioritas konfigurasi membuat trait ini fleksibel untuk beragam tingkat kepadatan penyewa kos. Jika sebuah kelas menurunkan nilai negatif di config tanpa validasi, `addSeconds()` bisa menjadwalkan waktu di masa lalu, jadi pastikan nilai `.env` selalu positif.

#### Baris 92-100: Reset state statis untuk test dan pembersihan
```php
    /**
     * Reset status delay untuk testing atau pembersihan memori.
     */
    public static function resetStaggerDelay(): void
    {
        static::$delaySeconds = 0;
        static::$lastDispatchTime = null;
    }
}
```
- Arti: Mengembalikan counter tunda ke `0` dan menghapus catatan waktu dispatch terakhir.
- Fungsi: Dipanggil internal oleh `getStaggerDelay()` saat batas idle terlewati, dan tersedia sebagai method publik statis agar test suite dapat membersihkan state antar test case.
- Kegunaan: Mencegah state statis bocor dari satu skenario pengujian ke pengujian berikutnya.
- Manfaat & Dampak: Tanpa method reset publik ini, urutan eksekusi PHPUnit bisa memengaruhi nilai delay dan menghasilkan test flaky.

**Catatan Baris Kritis**
- Baris 18-19 dan 34-44: Karena menggunakan state statis di memori proses PHP, kalau di produksi dijalankan beberapa worker paralel (`numprocs > 1` di Supervisor) atau driver `queue:listen` (proses baru per job), counter tidak dibagikan lintas proses. Untuk skala besar dengan banyak worker, mekanisme serupa biasanya perlu dipindahkan ke Redis atomic counter atau Laravel RateLimited middleware.

---

## `app/Listeners/HandleDendaDikenakan.php` (29 baris)

**Konteks File**
Listener ini merespons event `App\Events\DendaDikenakan` yang dipicu oleh `BillingService`. Saat denda keterlambatan berhasil disimpan ke database, listener ini menjadwalkan `KirimReminderJatuhTempoJob` dengan jeda bertahap agar penyewa menerima pemberitahuan bahwa tagihannya kini sudah dikenai denda.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Deklarasi kelas queued, trait, dan `$afterCommit`
```php
<?php

namespace App\Listeners;

use App\Events\DendaDikenakan;
use App\Jobs\KirimReminderJatuhTempoJob;
use App\Listeners\Traits\StaggersJobs;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class HandleDendaDikenakan implements ShouldQueue
{
    use InteractsWithQueue, StaggersJobs;

    public bool $afterCommit = true;
```
- Arti: Mendeklarasikan listener antrean yang memakai trait `InteractsWithQueue` serta `StaggersJobs`, dan baru dimasukkan ke queue sesudah transaksi database di-commit.
- Fungsi: Kontrak `ShouldQueue` membuat Laravel mendorong pemanggilan listener ini ke tabel `jobs`. Properti `$afterCommit = true` menunda pengiriman ke antrean sampai transaksi pembungkus di `BillingService` selesai commit tanpa rollback.
- Kegunaan: Mencegah pesan pemberitahuan denda tetap terkirim ke penyewa seandainya proses simpan denda gagal dan database melakukan rollback.
- Manfaat & Dampak: Menjaga konsistensi antara status denda di database dan pesan WhatsApp yang diterima penyewa.

#### Baris 17-29: Method `handle()` dan dispatch berjeda ke `KirimReminderJatuhTempoJob`
```php
    /**
     * Handle the event.
     */
    public function handle(DendaDikenakan $event): void
    {
        if (! $event->tagihan) {
            return;
        }

        KirimReminderJatuhTempoJob::dispatch($event->tagihan)
            ->delay(now()->addSeconds($this->getStaggerDelay()));
    }
}
```
- Arti: Memastikan objek tagihan tersedia, lalu men-dispatch `KirimReminderJatuhTempoJob` dengan tambahan waktu tunda dari `getStaggerDelay()`.
- Fungsi: Mengecek `! $event->tagihan` sebagai guard clause, kemudian mendorong job baru ke antrean dengan waktu eksekusi `now()->addSeconds(...)`.
- Kegunaan: Memberi tahu penyewa ketika denda baru saja jatuh, tanpa menghantam API WhatsApp secara serentak jika ada puluhan tagihan yang melewati tenggat di hari yang sama.
- Manfaat & Dampak: Menggunakan ulang `KirimReminderJatuhTempoJob` menjaga seluruh logika pemformatan pesan dan penanganan retry terpusat di satu kelas job. Catatan arsitektur: karena listener ini `ShouldQueue` dan job yang dipanggilnya juga `ShouldQueue`, satu event denda melewati dua kali antrean di tabel `jobs`.

**Catatan Baris Kritis**
- Baris 15: Jangan hapus `public bool $afterCommit = true`, karena denda dikenakan di dalam transaksi database pada `BillingService`; tanpa itu, worker bisa membaca nominal denda lama (`0`) sebelum transaksi selesai commit.

---

## `app/Listeners/HandleNotifikasiWali.php` (29 baris)

**Konteks File**
Listener ini menangani event `App\Events\NotifikasiWali` dan meneruskannya ke `KirimNotifikasiWaliJob` dengan jeda bertahap. Perannya memisahkan pengiriman pesan eskalasi tunggakan kepada orang tua atau wali penyewa ke dalam antrean latar belakang.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Deklarasi listener antrean dan properti `$afterCommit`
```php
<?php

namespace App\Listeners;

use App\Events\NotifikasiWali;
use App\Jobs\KirimNotifikasiWaliJob;
use App\Listeners\Traits\StaggersJobs;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class HandleNotifikasiWali implements ShouldQueue
{
    use InteractsWithQueue, StaggersJobs;

    public bool $afterCommit = true;
```
- Arti: Menyiapkan listener asinkron dengan dukungan interaksi queue, jeda bertahap `StaggersJobs`, dan eksekusi pasca-commit transaksi.
- Fungsi: Terdeteksi otomatis oleh Laravel event discovery berdasarkan type-hint parameter `NotifikasiWali` di method `handle()`.
- Kegunaan: Menahan pengiriman notifikasi wali sampai perubahan status tagihan benar-benar tersimpan di database.
- Manfaat & Dampak: Jika pengiriman notifikasi wali dipicu dalam satu loop massal di scheduler, antrean tetap terkendali dan terhindar dari burst trafik ke gateway WhatsApp.

#### Baris 17-29: Guard clause dan dispatch `KirimNotifikasiWaliJob`
```php
    /**
     * Handle the event.
     */
    public function handle(NotifikasiWali $event): void
    {
        if (! $event->tagihan) {
            return;
        }

        KirimNotifikasiWaliJob::dispatch($event->tagihan)
            ->delay(now()->addSeconds($this->getStaggerDelay()));
    }
}
```
- Arti: Jika `$event->tagihan` ada, jadwalkan `KirimNotifikasiWaliJob` dengan delay bertahap.
- Fungsi: Menghitung detik tunda via `$this->getStaggerDelay()` lalu menaruh job pengiriman pesan wali di antrean Laravel.
- Kegunaan: Mengirim pemberitahuan tunggakan ke nomor wali penyewa sesuai jadwal bertahap.
- Manfaat & Dampak: Kesalahan sementara pada layanan pihak ketiga akan ditangani oleh konfigurasi retry dan backoff di `KirimNotifikasiWaliJob`, bukan gagal diam-diam di listener.

**Catatan Baris Kritis**
- Baris 15: Menjaga `$afterCommit = true` mencegah pesan ke orang tua/wali terkirim untuk status tagihan yang gagal tersimpan.

---

## `app/Listeners/HandleReminderPenyewa.php` (29 baris)

**Konteks File**
Listener ini menangkap event `App\Events\ReminderPenyewa` yang di-dispatch oleh `BillingService` pada proses pengecekan jatuh tempo harian. Tugasnya menjadwalkan `KirimReminderJatuhTempoJob` secara bertahap untuk tiap tagihan yang perlu diingatkan.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Deklarasi kelas, trait stagger, dan `$afterCommit`
```php
<?php

namespace App\Listeners;

use App\Events\ReminderPenyewa;
use App\Jobs\KirimReminderJatuhTempoJob;
use App\Listeners\Traits\StaggersJobs;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class HandleReminderPenyewa implements ShouldQueue
{
    use InteractsWithQueue, StaggersJobs;

    public bool $afterCommit = true;
```
- Arti: Membuat listener berbasis antrean yang dilengkapi penjadwalan jeda `StaggersJobs` dan flag `$afterCommit = true`.
- Fungsi: Laravel secara otomatis mengikat event `ReminderPenyewa` ke kelas ini melalui auto-discovery.
- Kegunaan: Mengatur lalu lintas pengiriman pesan pengingat jatuh tempo harian agar tidak meledak di jam yang sama setiap pagi.
- Manfaat & Dampak: Scheduler `BillingService` selesai cepat karena tidak perlu menunggu proses kirim WhatsApp setiap penyewa satu per satu.

#### Baris 17-29: Eksekusi `handle()` ke `KirimReminderJatuhTempoJob`
```php
    /**
     * Handle the event.
     */
    public function handle(ReminderPenyewa $event): void
    {
        if (! $event->tagihan) {
            return;
        }

        KirimReminderJatuhTempoJob::dispatch($event->tagihan)
            ->delay(now()->addSeconds($this->getStaggerDelay()));
    }
}
```
- Arti: Mengecek kelengkapan objek tagihan lalu mengantrekan `KirimReminderJatuhTempoJob` dengan tambahan delay dari `StaggersJobs`.
- Fungsi: Mendorong job dengan timestamp `available_at` yang digeser 0, 3, 6, ... detik dari waktu saat ini.
- Kegunaan: Mengirim pengingat jatuh tempo ke nomor WhatsApp penyewa (dan jika sudah lewat masa tenggang tertentu, `NotifikasiService::kirimReminderJatuhTempo` di dalam job juga dapat mengeksekusi eskalasi ke wali).
- Manfaat & Dampak: Memberi jeda aman bagi API WhatsApp sekaligus menjaga kode tetap tipis karena detail template dan pengiriman sudah berada di `NotifikasiService`.

**Catatan Baris Kritis**
- Baris 26-27: Sama seperti `HandleDendaDikenakan`, `HandleReminderPenyewa` juga men-dispatch `KirimReminderJatuhTempoJob`; pastikan `BillingService` tidak menembakkan `DendaDikenakan` dan `ReminderPenyewa` sekaligus untuk tagihan yang sama di hari yang sama agar penyewa tidak menerima dua pesan identik.

---

## `app/Listeners/HandleReservasiDibayar.php` (28 baris)

**Konteks File**
Listener ini merespons event `App\Events\ReservasiDibayar` dari `MidtransReservasiCallbackController` dan `Penyewa\ReservasiController`. Begitu DP atau pelunasan reservasi sukses dibayar, listener ini langsung men-dispatch `KirimNotifikasiUserReservasiJob` agar calon penghuni menerima konfirmasi pembayaran.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Deklarasi kelas antrean tanpa stagger
```php
<?php

namespace App\Listeners;

use App\Events\ReservasiDibayar;
use App\Jobs\KirimNotifikasiUserReservasiJob;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class HandleReservasiDibayar implements ShouldQueue
{
    use InteractsWithQueue;

    public bool $afterCommit = true;
```
- Arti: Mendefinisikan listener antrean yang dijalankan setelah transaksi pembayaran reservasi selesai commit, tanpa jeda stagger.
- Fungsi: Mendaftarkan kelas agar di-handle oleh worker queue secara asinkron sesudah commit DB.
- Kegunaan: Memisahkan pengiriman pesan bukti bayar reservasi dari respon HTTP callback Midtrans.
- Manfaat & Dampak: Tidak memakai `StaggersJobs` karena pembayaran reservasi terjadi secara individual per calon penyewa, dan penyewa berharap segera menerima konfirmasi sesudah transfer berhasil.

#### Baris 16-28: Dispatch langsung ke `KirimNotifikasiUserReservasiJob`
```php
    /**
     * Handle the event.
     */
    public function handle(ReservasiDibayar $event): void
    {
        if (! $event->reservasi) {
            return;
        }

        KirimNotifikasiUserReservasiJob::dispatch($event->reservasi);
    }
}
```
- Arti: Jika objek reservasi tersedia, langsung antrekan `KirimNotifikasiUserReservasiJob` dengan tipe default (`'dibayar'`).
- Fungsi: Memanggil konstruktor `KirimNotifikasiUserReservasiJob($event->reservasi)` tanpa argumen kedua sehingga parameter `$type` memakai nilai bawaan `'dibayar'`.
- Kegunaan: Mengirim pesan WhatsApp dan email ke calon penghuni yang berisi informasi bahwa pembayaran reservasinya telah diterima dan menunggu konfirmasi dari admin.
- Manfaat & Dampak: Jika pembayaran reservasi gagal commit di controller akibat error database, listener tidak akan pernah masuk antrean berkat `$afterCommit = true`.

**Catatan Baris Kritis**
- Baris 14 dan 25: Flag `$afterCommit = true` wajib dipertahankan agar calon penghuni tidak menerima pesan "pembayaran diterima" apabila transaksi penyimpanan status reservasi di callback Midtrans mengalami rollback.

---

## `app/Listeners/HandleReservasiDibuat.php` (28 baris)

**Konteks File**
Listener ini menangkap event `App\Events\ReservasiDibuat` yang di-dispatch oleh `ReservasiService` saat ada pengajuan reservasi baru dari halaman publik atau portal calon penyewa. Listener ini men-dispatch `KirimNotifikasiAdminReservasiJob` supaya admin kos langsung mendapat pemberitahuan pesanan masuk.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Deklarasi kelas, trait antrean, dan `$afterCommit`
```php
<?php

namespace App\Listeners;

use App\Events\ReservasiDibuat;
use App\Jobs\KirimNotifikasiAdminReservasiJob;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class HandleReservasiDibuat implements ShouldQueue
{
    use InteractsWithQueue;

    public bool $afterCommit = true;
```
- Arti: Menyiapkan listener antrean pasca-commit untuk menindaklanjuti reservasi baru.
- Fungsi: Otomatis terhubung ke `ReservasiDibuat` melalui Laravel auto-discovery dan baru didorong ke antrean setelah transaksi pembuatan reservasi berhasil commit.
- Kegunaan: Menjaga halaman checkout/booking calon penyewa tetap responsif tanpa menunggu respon pengiriman notifikasi ke admin.
- Manfaat & Dampak: Jika validasi atau penyimpanan reservasi di `ReservasiService` rollback, admin tidak akan dikirimi notifikasi pesanan hantu.

#### Baris 16-28: Eksekusi `handle()` dan dispatch `KirimNotifikasiAdminReservasiJob`
```php
    /**
     * Handle the event.
     */
    public function handle(ReservasiDibuat $event): void
    {
        if (! $event->reservasi) {
            return;
        }

        KirimNotifikasiAdminReservasiJob::dispatch($event->reservasi);
    }
}
```
- Arti: Mengecek ketersediaan `$event->reservasi` lalu langsung mendorong `KirimNotifikasiAdminReservasiJob` ke queue tanpa delay.
- Fungsi: Menjadwalkan job yang akan memanggil `NotifikasiService::kirimNotifikasiReservasiBaru()`.
- Kegunaan: Memastikan admin segera menerima rincian kamar, durasi, dan identitas pemesan begitu reservasi tercatat.
- Manfaat & Dampak: Admin bisa merespons pesanan lebih cepat, dan bila API WhatsApp sedang gangguan sesaat, job akan mencoba ulang otomatis lewat konfigurasi `QueueConfiguration`.

**Catatan Baris Kritis**
- Baris 14: `$afterCommit = true` penting dipertahankan agar notifikasi admin hanya keluar untuk reservasi yang benar-benar tersimpan di database.

---

## `app/Listeners/HandleReservasiDikonfirmasi.php` (28 baris)

**Konteks File**
Listener ini adalah salah satu dari tiga pendengar event `App\Events\ReservasiDikonfirmasi` (bersama `ProsesTransisiPenyewa` dan `NotifikasiKhususSubscriber`) yang dipicu oleh `TransisiPenyewaService` setelah admin menyetujui reservasi. Tugas khususnya men-dispatch `KirimNotifikasiUserReservasiJob` dengan tipe `'dikonfirmasi'`.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Deklarasi kelas antrean dan `$afterCommit`
```php
<?php

namespace App\Listeners;

use App\Events\ReservasiDikonfirmasi;
use App\Jobs\KirimNotifikasiUserReservasiJob;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class HandleReservasiDikonfirmasi implements ShouldQueue
{
    use InteractsWithQueue;

    public bool $afterCommit = true;
```
- Arti: Mendefinisikan listener queued pasca-commit untuk event konfirmasi reservasi.
- Fungsi: Menerima event `ReservasiDikonfirmasi` secara otomatis lewat discovery dan memastikan antrean baru terisi jika seluruh transaksi transisi penyewa sudah commit.
- Kegunaan: Memberi tahu calon penghuni sesegera mungkin ketika admin menyetujui reservasinya.
- Manfaat & Dampak: Halaman panel admin tidak macet saat menekan tombol konfirmasi reservasi walaupun pengiriman pesan eksternal sedang lambat.

#### Baris 16-28: Dispatch `KirimNotifikasiUserReservasiJob` dengan tipe `'dikonfirmasi'`
```php
    /**
     * Handle the event.
     */
    public function handle(ReservasiDikonfirmasi $event): void
    {
        if (! $event->reservasi) {
            return;
        }

        KirimNotifikasiUserReservasiJob::dispatch($event->reservasi, 'dikonfirmasi');
    }
}
```
- Arti: Memastikan model reservasi tersedia lalu memanggil `KirimNotifikasiUserReservasiJob` dengan argumen kedua `'dikonfirmasi'`.
- Fungsi: Argumen `'dikonfirmasi'` diteruskan ke `NotifikasiService::kirimNotifikasiUserReservasi()`, yang memilih template `templateReservasiDikonfirmasi()` (berbeda dari template `'dibayar'`).
- Kegunaan: Mengirim kabar resmi ke penyewa bahwa reservasinya sudah dikonfirmasi dan ia siap masuk kamar.
- Manfaat & Dampak: Pemakaian ulang satu job `KirimNotifikasiUserReservasiJob` untuk dua tahap (`'dibayar'` dan `'dikonfirmasi'`) mengurangi duplikasi kelas job. Perhatikan juga relasinya dengan `ProsesTransisiPenyewa` yang ikut mendengar event yang sama, jadi pastikan pesan dari keduanya saling melengkapi dan tidak dianggap duplikat oleh penyewa.

**Catatan Baris Kritis**
- Baris 25: String literal `'dikonfirmasi'` harus persis sama dengan pengecekan di `NotifikasiService::kirimNotifikasiUserReservasi()` (`$type === 'dikonfirmasi'`); salah ketik satu huruf saja akan membuat sistem diam-diam memakai cabang `else` (`templateReservasiDibayar`).

## `app/Listeners/HandleTagihanDibuat.php` (29 baris)

**Konteks File**
Listener ini menangani event `App\Events\TagihanDibuat` yang ditembak oleh `BillingService` ketika tagihan bulanan baru diterbitkan, baik secara massal lewat scheduler bulanan maupun satuan lewat form admin. Tugasnya mengantrekan `KirimNotifikasiTagihanJob` dengan penundaan bertahap dari `StaggersJobs`.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Deklarasi kelas queued, trait stagger, dan `$afterCommit`
```php
<?php

namespace App\Listeners;

use App\Events\TagihanDibuat;
use App\Jobs\KirimNotifikasiTagihanJob;
use App\Listeners\Traits\StaggersJobs;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class HandleTagihanDibuat implements ShouldQueue
{
    use InteractsWithQueue, StaggersJobs;

    public bool $afterCommit = true;
```
- Arti: Mendefinisikan listener antrean yang menunggu transaksi database selesai commit dan memanfaatkan trait `StaggersJobs`.
- Fungsi: Laravel auto-discovery mengikat `TagihanDibuat` ke kelas ini, lalu memasukkannya ke antrean `jobs` sesudah insert tagihan di `BillingService` ter-commit.
- Kegunaan: Melindungi alur penerbitan tagihan awal bulan yang biasanya menghasilkan puluhan tagihan sekaligus dalam hitungan detik.
- Manfaat & Dampak: Apabila proses generate tagihan gagal di tengah transaksi dan rollback, tidak ada satu pun notifikasi tagihan palsu yang terkirim ke penyewa.

#### Baris 17-29: Guard clause dan dispatch berjeda `KirimNotifikasiTagihanJob`
```php
    /**
     * Handle the event.
     */
    public function handle(TagihanDibuat $event): void
    {
        if (! $event->tagihan) {
            return;
        }

        KirimNotifikasiTagihanJob::dispatch($event->tagihan)
            ->delay(now()->addSeconds($this->getStaggerDelay()));
    }
}
```
- Arti: Mengecek ketersediaan `$event->tagihan` lalu menjadwalkan `KirimNotifikasiTagihanJob` dengan jeda waktu bertingkat.
- Fungsi: Memanggil `getStaggerDelay()` (0, 3, 6, ... detik, mentok di 1800 detik) dan menempelkannya ke `delay()` sebelum mendorong job ke antrean.
- Kegunaan: Mengirim rincian tagihan bulanan via WhatsApp dan email secara berurutan agar akun pengirim tidak kena pembatasan rate limit.
- Manfaat & Dampak: Mengurangi risiko gagal kirim massal saat awal bulan dan menyerahkan urusan retry serta backoff sepenuhnya ke `KirimNotifikasiTagihanJob`.

**Catatan Baris Kritis**
- Baris 15: Properti `$afterCommit = true` tidak boleh dihapus karena pembuatan tagihan massal dibungkus transaksi database; tanpa ini, worker dapat membaca ID tagihan yang belum tampak atau batal tersimpan.

---

## `app/Listeners/KirimEmailPembayaranCashListener.php` (28 baris)

**Konteks File**
Listener ini merespons event `App\Events\PembayaranCashDikonfirmasi` yang dipicu oleh `TagihanService` dan `BillingService` saat admin menyetujui pembayaran tunai secara manual. Meski nama kelasnya hanya menyebut "Email", tugas aslinya men-dispatch `KirimNotifikasiPembayaranJob` yang mengirim WhatsApp sekaligus email konfirmasi lunas ke penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Deklarasi kelas antrean dan `$afterCommit`
```php
<?php

namespace App\Listeners;

use App\Events\PembayaranCashDikonfirmasi;
use App\Jobs\KirimNotifikasiPembayaranJob;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class KirimEmailPembayaranCashListener implements ShouldQueue
{
    use InteractsWithQueue;

    public bool $afterCommit = true;
```
- Arti: Menyiapkan listener antrean pasca-commit untuk konfirmasi pembayaran tunai.
- Fungsi: Terhubung ke `PembayaranCashDikonfirmasi` lewat auto-discovery dan baru masuk antrean setelah status tagihan lunas serta record pembayaran tunai selesai di-commit.
- Kegunaan: Membebaskan tombol "Konfirmasi Cash" di halaman admin dari waktu tunggu pengiriman SMTP dan API WhatsApp.
- Manfaat & Dampak: Admin bisa langsung lanjut mengonfirmasi pembayaran penyewa lain tanpa halaman tertahan.

#### Baris 16-28: Eksekusi `handle()` menuju `KirimNotifikasiPembayaranJob`
```php
    /**
     * Handle the event: kirim WhatsApp + Email ke penyewa ketika
     * admin mengonfirmasi pembayaran cash secara manual.
     */
    public function handle(PembayaranCashDikonfirmasi $event): void
    {
        if (! $event->pembayaran) {
            return;
        }

        KirimNotifikasiPembayaranJob::dispatch($event->pembayaran);
    }
}
```
- Arti: Memastikan objek pembayaran ada, lalu langsung men-dispatch `KirimNotifikasiPembayaranJob` tanpa delay.
- Fungsi: Mendorong `KirimNotifikasiPembayaranJob` ke antrean dengan membawa instance `Pembayaran`.
- Kegunaan: Memberi bukti penerimaan uang tunai ke penyewa melalui WhatsApp dan email lengkap dengan tautan unduh nota.
- Manfaat & Dampak: Nama kelas `KirimEmailPembayaranCashListener` sedikit ketinggalan dari perilakunya yang sekarang mengirim WhatsApp dan email sekaligus, jadi komentar docblock pada baris 17-18 membantu developer memahami cakupan aslinya. Jika diubah menjadi tidak memakai `KirimNotifikasiPembayaranJob`, mekanisme retry 3 kali dan backoff akan hilang.

**Catatan Baris Kritis**
- Baris 14 dan 26: Menjaga `$afterCommit = true` mencegah bukti lunas terkirim ke penyewa apabila transaksi pencatatan pembayaran tunai gagal commit.

---

## `app/Listeners/KirimNotifikasiKeluhanDibuat.php` (30 baris)

**Konteks File**
Listener ini merespons event `App\Events\KeluhanDibuat` yang ditembak oleh `Penyewa\KeluhanController`. Berbeda dari listener `Handle*` yang men-dispatch Job terpisah, listener ini menyuntikkan `NotifikasiService` langsung lewat dependency injection dan memanggil `kirimNotifikasiKeluhanDibuat()` di dalam proses queue listener sendiri.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Deklarasi kelas queued, `$afterCommit`, dan constructor injection
```php
<?php

namespace App\Listeners;

use App\Events\KeluhanDibuat;
use App\Services\NotifikasiService;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class KirimNotifikasiKeluhanDibuat implements ShouldQueue
{
    use InteractsWithQueue;

    public ?bool $afterCommit = true;

    /**
     * Create the event listener.
     */
    public function __construct(protected NotifikasiService $notifikasiService)
    {
    }
```
- Arti: Mendefinisikan listener asinkron dengan flag pasca-commit bertipe nullable boolean (`?bool`) dan menerima `NotifikasiService` melalui container Laravel.
- Fungsi: Ketika worker mengambil listener ini dari antrean, Laravel service container otomatis menginstansiasi `NotifikasiService` dan memasukkannya ke properti `$this->notifikasiService`.
- Kegunaan: Menyiapkan layanan pengirim notifikasi WhatsApp/email untuk meneruskan laporan keluhan penyewa ke admin.
- Manfaat & Dampak: Tidak ada double queue hop karena listener langsung menjalankan pengiriman di worker. Catatan kecil: properti `$afterCommit` bertipe `?bool` di sini (sedangkan di kelas `Handle*` bertipe `bool`); keduanya valid di Laravel, hanya berbeda gaya penulisan.

#### Baris 23-30: Pemanggilan langsung `NotifikasiService::kirimNotifikasiKeluhanDibuat()`
```php
    /**
     * Handle the event.
     */
    public function handle(KeluhanDibuat $event): void
    {
        $this->notifikasiService->kirimNotifikasiKeluhanDibuat($event->keluhan);
    }
}
```
- Arti: Meneruskan objek `$event->keluhan` langsung ke `NotifikasiService::kirimNotifikasiKeluhanDibuat()`.
- Fungsi: Mengeksekusi logika pengiriman pemberitahuan keluhan baru ke pihak pengelola kos.
- Kegunaan: Membantu admin segera tahu saat ada laporan kerusakan keran, AC, Wi-Fi, atau masalah kamar lainnya dari penyewa.
- Manfaat & Dampak: Perhatikan bahwa argumen kedua `$throwOnError` pada `kirimNotifikasiKeluhanDibuat(Keluhan $keluhan, bool $throwOnError = false)` tidak diisi (bernilai default `false`). Artinya, jika pengiriman WhatsApp atau email gagal sementara, error hanya dicatat ke log dan tidak melempar exception, sehingga queue worker menganggap listener sukses dan tidak melakukan retry seperti pada kelas-kelas Job.

**Catatan Baris Kritis**
- Baris 28: Tidak mengisi argumen `true` untuk `$throwOnError` dan tidak memakai `QueueConfiguration` (`$deleteWhenMissingModels`, `tries`, `backoff`); jika terjadi gangguan jaringan sementara saat kirim notifikasi keluhan, notifikasi tidak akan dicoba ulang oleh worker.

---

## `app/Listeners/KirimNotifikasiKeluhanDitanggapi.php` (30 baris)

**Konteks File**
Listener ini menangkap event `App\Events\KeluhanDitanggapi` dari `Admin\KeluhanController`. Polanya identik dengan `KirimNotifikasiKeluhanDibuat`: dijalankan di queue worker pasca-commit dan langsung memanggil `NotifikasiService` untuk memberi tahu penyewa bahwa keluhannya telah ditanggapi atau diubah statusnya oleh admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Deklarasi kelas queued dan injeksi `NotifikasiService`
```php
<?php

namespace App\Listeners;

use App\Events\KeluhanDitanggapi;
use App\Services\NotifikasiService;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class KirimNotifikasiKeluhanDitanggapi implements ShouldQueue
{
    use InteractsWithQueue;

    public ?bool $afterCommit = true;

    /**
     * Create the event listener.
     */
    public function __construct(protected NotifikasiService $notifikasiService)
    {
    }
```
- Arti: Membuat listener antrean dengan `$afterCommit = true` dan menyuntikkan `NotifikasiService` lewat konstruktor.
- Fungsi: Service container Laravel menyuntikkan instance `NotifikasiService` saat worker membangkitkan listener dari tabel antrean.
- Kegunaan: Menghubungkan aksi balasan keluhan di dashboard admin ke layanan pengiriman pesan penyewa tanpa menahan browser admin.
- Manfaat & Dampak: Transaksi update keluhan dipastikan sudah selesai commit sebelum pesan dibaca dan dikirim ke penyewa.

#### Baris 23-30: Eksekusi `kirimNotifikasiKeluhanDitanggapi()`
```php
    /**
     * Handle the event.
     */
    public function handle(KeluhanDitanggapi $event): void
    {
        $this->notifikasiService->kirimNotifikasiKeluhanDitanggapi($event->keluhan);
    }
}
```
- Arti: Memanggil method pengiriman notifikasi tanggapan keluhan pada `NotifikasiService` dengan payload `$event->keluhan`.
- Fungsi: Mengirimkan status terbaru dan balasan admin ke saluran notifikasi milik penyewa pelapor.
- Kegunaan: Menjaga penyewa tetap mendapat update perkembangan keluhannya tanpa harus bolak-balik memeriksa dashboard.
- Manfaat & Dampak: Sama seperti `KirimNotifikasiKeluhanDibuat`, karena argumen `$throwOnError` dibiarkan default `false`, kegagalan pengiriman tidak memicu retry otomatis di queue worker.

**Catatan Baris Kritis**
- Baris 28: Kegagalan API pihak ketiga ditelan oleh default `$throwOnError = false` di `NotifikasiService`, jadi tidak ada percobaan ulang otomatis maupun pencatatan ke `failed_jobs`.

---

## `app/Listeners/ProsesTransisiPenyewa.php` (36 baris)

**Konteks File**
Listener ini merespons event `App\Events\ReservasiDikonfirmasi` yang dipicu oleh `TransisiPenyewaService` sesudah admin mengonfirmasi reservasi dan membuat atau mengaktifkan record `Penyewa`. Tugasnya mengirim notifikasi khusus transisi akun menjadi penyewa aktif lewat `NotifikasiService::kirimNotifikasiTransisiPenyewa()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Deklarasi kelas queued, `$afterCommit`, dan injeksi `NotifikasiService`
```php
<?php

namespace App\Listeners;

use App\Events\ReservasiDikonfirmasi;
use App\Services\NotifikasiService;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class ProsesTransisiPenyewa implements ShouldQueue
{
    use InteractsWithQueue;

    public ?bool $afterCommit = true;

    /**
     * Create the event listener.
     */
    public function __construct(protected NotifikasiService $notifikasiService)
    {
    }
```
- Arti: Mendeklarasikan listener antrean pasca-commit yang menyuntikkan `NotifikasiService` untuk memproses pengiriman pesan transisi penyewa.
- Fungsi: Diikat otomatis ke event `ReservasiDikonfirmasi` lewat auto-discovery Laravel dan baru masuk antrean setelah seluruh transaksi di `TransisiPenyewaService` berhasil commit.
- Kegunaan: Memisahkan pengiriman pesan sambutan/transisi penyewa dari transaksi berat pembuatan akun penyewa dan tagihan awal.
- Manfaat & Dampak: Bila terjadi error di tengah transaksi konfirmasi reservasi, penyewa tidak akan dikirimi pesan transisi yang keliru.

#### Baris 23-36: Resolusi objek `$penyewa`, nomor kamar, dan kirim notifikasi transisi
```php
    /**
     * Handle the event.
     */
    public function handle(ReservasiDikonfirmasi $event): void
    {
        $penyewa = $event->penyewa ?? $event->reservasi?->penyewa;

        if ($penyewa) {
            $nomorKamar = $event->reservasi?->kamar?->nomor_kamar ?? '-';
            $this->notifikasiService->kirimNotifikasiTransisiPenyewa($penyewa, $nomorKamar);
        }
    }
}
```
- Arti: Mencari objek `Penyewa` dari `$event->penyewa` atau fallback ke relasi reservasi; jika ditemukan, ambil nomor kamar (atau `'-'` jika kosong) lalu kirim notifikasi transisi penyewa.
- Fungsi: Menggunakan null coalescing (`??`) dan nullsafe operator (`?->`) agar aman bila salah satu relasi belum terisi, lalu memanggil `kirimNotifikasiTransisiPenyewa($penyewa, $nomorKamar)`.
- Kegunaan: Memberi informasi ke penghuni baru mengenai aktifnya status penyewa mereka di kamar tertentu sesudah reservasi disetujui admin.
- Manfaat & Dampak: Pengecekan `if ($penyewa)` mencegah error bila event dipicu tanpa entitas penyewa yang valid. Secara konsistensi kode, baris 28 sebenarnya bisa memanfaatkan helper `$event->getPenyewa()` yang sudah disediakan di `ReservasiDikonfirmasi`. Selain itu, parameter `$throwOnError` dibiarkan default `false`, sehingga pengiriman yang gagal tidak otomatis di-retry oleh antrean.

**Catatan Baris Kritis**
- Baris 26-34: Event `ReservasiDikonfirmasi` didengar oleh `HandleReservasiDikonfirmasi` sekaligus `ProsesTransisiPenyewa`; perubahan isi template pada salah satunya harus memperhatikan template yang lain agar penyewa tidak menerima informasi yang bertabrakan.
- Baris 32: Pemanggilan tanpa argumen `$throwOnError = true` membuat gangguan sementara SMTP/WhatsApp tidak memicu retry queue worker.

---

## `app/Listeners/NotifikasiKhususSubscriber.php` (296 baris)

**Konteks File**
Kelas ini bertindak sebagai pencatat audit log terpusat (centralized event subscriber) untuk 10 event domain utama di `asri-boarding-house`, mulai dari pendaftaran akun (`Illuminate\Auth\Events\Registered`), siklus reservasi, pembayaran tagihan, keluhan, pembuatan tagihan, sampai pengenaan denda. Semua catatan masuk ke tabel `notifikasi_khusus` melalui `NotifikasiKhusus::log()` untuk ditampilkan di halaman riwayat aktivitas panel admin. Karena seluruh method penanganannya diawali `handle*` dengan type-hint kelas Event, Laravel auto-discovery dari `bootstrap/app.php` dapat menemukannya otomatis, sementara method `subscribe()` di bagian bawah juga menyediakan pemetaan eksplisit standar Laravel Subscriber.

### Bedah Per Baris / Blok Kode

#### Baris 1-30: Impor 10 event, konfigurasi queued subscriber, dan konstanta kategori
```php
<?php

namespace App\Listeners;

use App\Events\ReservasiDibuat;
use App\Events\ReservasiDibayar;
use App\Events\ReservasiDikonfirmasi;
use App\Events\PembayaranBerhasil;
use App\Events\PembayaranCashDikonfirmasi;
use App\Events\KeluhanDibuat;
use App\Events\KeluhanDitanggapi;
use App\Events\TagihanDibuat;
use App\Events\DendaDikenakan;
use App\Models\NotifikasiKhusus;
use Illuminate\Auth\Events\Registered;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Events\Dispatcher;
use Illuminate\Queue\InteractsWithQueue;

class NotifikasiKhususSubscriber implements ShouldQueue
{
    use InteractsWithQueue;

    public bool $afterCommit = true;

    public const CAT_RESERVASI = 'reservasi';
    public const CAT_TAGIHAN = 'tagihan';
    public const CAT_KELUHAN = 'keluhan';
    public const CAT_ADMIN = 'admin';
```
- Arti: Mengimpor 9 event kustom aplikasi ditambah event bawaan Laravel `Registered`, menetapkan subscriber sebagai queued listener pasca-commit, dan mendefinisikan 4 konstanta sumber/kategori log.
- Fungsi: Konstanta `CAT_RESERVASI`, `CAT_TAGIHAN`, `CAT_KELUHAN`, dan `CAT_ADMIN` mengisi kolom `sumber` pada tabel `notifikasi_khusus` (yang juga dipakai accessor `sumberBadgeClass` pada model `NotifikasiKhusus` untuk menentukan warna badge di UI).
- Kegunaan: Memusatkan pencatatan audit log di satu kelas agar semua layanan dan controller tidak penuh oleh panggilan `NotifikasiKhusus::log()` yang berceceran.
- Manfaat & Dampak: Dengan `ShouldQueue` dan `$afterCommit = true`, penulisan log audit tidak membebani respon request utama dan tidak mencatat transaksi yang akhirnya rollback.

#### Baris 31-49: Helper `formatRupiah()` dan `resolveActorId()`
```php
    /**
     * Helper formatting rupiah seragam (DRY).
     */
    private function formatRupiah(float|int|null $amount): string
    {
        return 'Rp ' . number_format($amount ?? 0, 0, ',', '.');
    }

    /**
     * Mengekstrak actor_id secara aman tanpa melempar exception di luar HTTP request session context
     */
    private function resolveActorId(?int $explicitActorId = null): ?int
    {
        if ($explicitActorId !== null) {
            return $explicitActorId;
        }

        return auth()->check() ? auth()->id() : null;
    }
```
- Arti: Menyediakan dua helper privat: satu untuk memformat angka ke format `Rp 1.500.000`, dan satu lagi untuk menentukan `user_id` pelaku aksi.
- Fungsi: `formatRupiah()` memakai `number_format()` PHP bawaan (tidak bergantung pada ekstensi `intl` seperti `Number::currency()`). `resolveActorId()` mengembalikan `$explicitActorId` jika diberikan, lalu fallback ke `auth()->id()` jika sesi login aktif, atau `null` bila berjalan di luar sesi HTTP.
- Kegunaan: Menyeragamkan tampilan nominal di teks deskripsi log dan mencegah error saat membaca sesi autentikasi di CLI/queue.
- Manfaat & Dampak: Ada celah penting di `resolveActorId()`: karena kelas ini `implements ShouldQueue`, ketika handler dieksekusi di proses queue worker, `auth()->check()` selalu bernilai `false`. Selama kelas Event belum membawa properti `actorId` yang di-capture sebelum masuk queue, semua handler aksi admin yang memanggil `resolveActorId($event->actorId ?? null)` akan menghasilkan `null` pada lingkungan dengan driver queue asinkron (`database`/`redis`), dan hanya terisi ID admin bila driver queue adalah `sync`.

#### Baris 51-64: Handler `handleUserRegistered()`
```php
    /**
     * Tangani event pendaftaran user baru
     */
    public function handleUserRegistered(Registered $event): void
    {
        $user = $event->user;
        NotifikasiKhusus::log(
            self::CAT_RESERVASI,
            'user_terdaftar',
            "Pengguna baru terdaftar: {$user->nama} ({$user->email})",
            $user->only(['id', 'nama', 'email', 'no_hp']),
            $user->id
        );
    }
```
- Arti: Mencatat setiap pendaftaran akun baru dari event bawaan Laravel `Registered` ke tabel `notifikasi_khusus`.
- Fungsi: Mengambil `$event->user`, menyusun ringkasan nama dan email, memilih hanya 4 kolom aman (`id`, `nama`, `email`, `no_hp`) via `$user->only(...)`, lalu menyimpannya dengan kategori `'reservasi'` dan pelaku `$user->id`.
- Kegunaan: Memberi tahu admin lewat log aktivitas ketika ada calon penyewa baru membuat akun di situs.
- Manfaat & Dampak: Memakai `$user->only(['id', 'nama', 'email', 'no_hp'])` adalah praktik keamanan yang baik karena menghindarkan hash `password` atau `remember_token` terekam di kolom JSON `data_detail`.

#### Baris 66-87: Handler `handleReservasiDibuat()`
```php
    /**
     * Tangani event reservasi baru dibuat
     */
    public function handleReservasiDibuat(ReservasiDibuat $event): void
    {
        $reservasi = $event->reservasi;
        $kamarNomor = $reservasi->kamar?->nomor_kamar ?? '-';
        $userNama = $reservasi->user?->nama ?? 'Penyewa';

        NotifikasiKhusus::log(
            self::CAT_RESERVASI,
            'reservasi_baru',
            "Reservasi baru diajukan oleh {$userNama} untuk Kamar {$kamarNomor} (Durasi: {$reservasi->durasi} bulan, Total: " . $this->formatRupiah($reservasi->total_harga) . ")",
            [
                'reservasi_id' => $reservasi->id,
                'kamar_id' => $reservasi->kamar_id,
                'total_harga' => $reservasi->total_harga,
                'durasi' => $reservasi->durasi,
            ],
            $reservasi->user_id
        );
    }
```
- Arti: Merekam pengajuan reservasi baru lengkap dengan nama pemesan, nomor kamar, durasi sewa, dan total harga.
- Fungsi: Mengambil relasi `kamar` dan `user` dengan nullsafe operator, memformat total harga via `formatRupiah()`, lalu menyimpan log dengan tipe `'reservasi_baru'` dan pelaku `$reservasi->user_id`.
- Kegunaan: Menyediakan jejak pengajuan booking kamar untuk pemantauan tim admin.
- Manfaat & Dampak: Karena pelaku langsung diambil dari `$reservasi->user_id`, identitas pemesan tetap akurat walau dijalankan di queue worker. Catatan kecil: teks `"Durasi: {$reservasi->durasi} bulan"` mengasumsikan satuan selalu bulan, padahal jika ada sewa harian atau mingguan, teks deskripsi bisa kurang tepat meski nilai durasi di `data_detail` tetap tersimpan.

#### Baris 89-109: Handler `handleReservasiDibayar()`
```php
    /**
     * Tangani event reservasi dibayar
     */
    public function handleReservasiDibayar(ReservasiDibayar $event): void
    {
        $reservasi = $event->reservasi;
        $userNama = $reservasi->user?->nama ?? 'Penyewa';
        $metode = $reservasi->metode_pembayaran ?? 'midtrans';

        NotifikasiKhusus::log(
            self::CAT_RESERVASI,
            'reservasi_dibayar',
            "Reservasi ID #{$reservasi->id} telah lunas dibayar via {$metode} oleh {$userNama}",
            [
                'reservasi_id' => $reservasi->id,
                'metode_pembayaran' => $metode,
                'total_harga' => $reservasi->total_harga,
            ],
            $reservasi->user_id
        );
    }
```
- Arti: Mencatat keberhasilan pembayaran reservasi beserta metode pembayaran dan total harga.
- Fungsi: Membaca `$reservasi->metode_pembayaran` dengan fallback `'midtrans'`, lalu mencatat log bertipe `'reservasi_dibayar'` pada kategori `'reservasi'` dengan `user_id` milik pemesan.
- Kegunaan: Mempermudah admin mencocokkan pembayaran masuk dari Midtrans dengan daftar reservasi yang menunggu konfirmasi.
- Manfaat & Dampak: Memakai `$reservasi->user_id` menjaga atribusi pemicu tetap tepat meskipun event awalnya dipicu oleh webhook callback Midtrans tanpa sesi login.

#### Baris 111-132: Handler `handleReservasiDikonfirmasi()`
```php
    /**
     * Tangani event reservasi dikonfirmasi admin
     */
    public function handleReservasiDikonfirmasi(ReservasiDikonfirmasi $event): void
    {
        $reservasi = $event->reservasi;
        $userNama = $reservasi->user?->nama ?? 'Penyewa';
        $kamarNomor = $reservasi->kamar?->nomor_kamar ?? '-';
        $actorId = $this->resolveActorId($event->actorId ?? null);

        NotifikasiKhusus::log(
            self::CAT_ADMIN,
            'reservasi_dikonfirmasi',
            "Reservasi ID #{$reservasi->id} dikonfirmasi oleh Admin (Kamar {$kamarNomor} sekarang ditempati oleh {$userNama})",
            [
                'reservasi_id' => $reservasi->id,
                'penyewa_id' => $reservasi->penyewa_id,
                'kamar_id' => $reservasi->kamar_id,
            ],
            $actorId
        );
    }
```
- Arti: Mencatat persetujuan reservasi oleh admin beserta ID reservasi, ID penyewa, dan ID kamar.
- Fungsi: Mencoba membaca `$event->actorId ?? null` lewat `resolveActorId()`, lalu menyimpan entri kategori `'admin'` dengan tipe `'reservasi_dikonfirmasi'`.
- Kegunaan: Menjadi bukti historis kapan sebuah reservasi disahkan menjadi hunian aktif.
- Manfaat & Dampak: Baris 119 membaca `$event->actorId ?? null`, padahal kelas `ReservasiDikonfirmasi` tidak memiliki properti `actorId`. Selain itu, baris 127 membaca `$reservasi->penyewa_id`; apabila kolom `penyewa_id` tidak ada di tabel `reservasi` atau belum tersinkron sementara objek `$event->penyewa` tersedia, nilainya akan menjadi `null` (padahal bisa menggunakan `$event->getPenyewa()?->id`).

#### Baris 134-158: Handler `handlePembayaranBerhasil()`
```php
    /**
     * Tangani event pembayaran tagihan bulanan berhasil via Midtrans
     */
    public function handlePembayaranBerhasil(PembayaranBerhasil $event): void
    {
        $pembayaran = $event->pembayaran;
        $tagihan = $pembayaran->tagihan;
        $penyewa = $tagihan?->penyewa;
        $userNama = $penyewa?->user?->nama ?? 'Penyewa';
        $kamarNomor = $penyewa?->kamar?->nomor_kamar ?? '-';

        NotifikasiKhusus::log(
            self::CAT_TAGIHAN,
            'tagihan_lunas',
            "Tagihan Periode {$tagihan?->periode_bulan}/{$tagihan?->periode_tahun} Kamar {$kamarNomor} ({$userNama}) lunas via Midtrans sebesar " . $this->formatRupiah($pembayaran->nominal),
            [
                'pembayaran_id' => $pembayaran->id,
                'tagihan_id' => $tagihan?->id,
                'penyewa_id' => $penyewa?->id,
                'nominal' => $pembayaran->nominal,
                'payment_type' => $pembayaran->payment_type,
            ],
            $penyewa?->user_id
        );
    }
```
- Arti: Menelusuri relasi `pembayaran -> tagihan -> penyewa -> user & kamar` lalu mencatat pelunasan tagihan bulanan via Midtrans ke log audit.
- Fungsi: Menggunakan rantai nullsafe `?->` agar aman bila ada relasi terputus, menyusun deskripsi berisi periode bulan/tahun, nomor kamar, nama penyewa, dan nominal terformat, lalu menuliskan log kategori `'tagihan'` bertipe `'tagihan_lunas'`.
- Kegunaan: Memberi ringkasan pelunasan otomatis Midtrans di panel audit admin dengan detail `payment_type` (QRIS, VA, e-wallet, dsb.).
- Manfaat & Dampak: Karena pelaku log diisi `$penyewa?->user_id`, log pelunasan tetap terhubung ke akun penyewa pembayar walaupun dipicu oleh webhook Midtrans.

#### Baris 160-183: Handler `handlePembayaranCashDikonfirmasi()`
```php
    /**
     * Tangani event pembayaran tagihan bulanan cash dikonfirmasi
     */
    public function handlePembayaranCashDikonfirmasi(PembayaranCashDikonfirmasi $event): void
    {
        $pembayaran = $event->pembayaran;
        $tagihan = $pembayaran->tagihan;
        $penyewa = $tagihan?->penyewa;
        $userNama = $penyewa?->user?->nama ?? 'Penyewa';
        $kamarNomor = $penyewa?->kamar?->nomor_kamar ?? '-';
        $actorId = $this->resolveActorId($event->actorId ?? null);

        NotifikasiKhusus::log(
            self::CAT_ADMIN,
            'tagihan_lunas',
            "Tagihan Periode {$tagihan?->periode_bulan}/{$tagihan?->periode_tahun} Kamar {$kamarNomor} ({$userNama}) dikonfirmasi lunas secara Cash oleh Admin sebesar " . $this->formatRupiah($tagihan?->nominal_total),
            [
                'tagihan_id' => $tagihan?->id,
                'penyewa_id' => $penyewa?->id,
                'nominal_total' => $tagihan?->nominal_total,
            ],
            $actorId
        );
    }
```
- Arti: Mencatat pelunasan tagihan secara tunai (cash) yang disahkan oleh admin ke kategori `'admin'` dengan tipe `'tagihan_lunas'`.
- Fungsi: Mengambil data periode dan `nominal_total` dari `$tagihan`, mencari `$actorId` lewat `resolveActorId()`, lalu menyimpan snapshot ID tagihan, penyewa, dan nominal total.
- Kegunaan: Membedakan jejak audit penerimaan uang tunai oleh admin dari pelunasan otomatis via Midtrans (`CAT_ADMIN` vs `CAT_TAGIHAN`).
- Manfaat & Dampak: Perhatikan dua hal: pertama, nominal diambil dari `$tagihan?->nominal_total` (bukan `$pembayaran->nominal`, meski pada pelunasan penuh keduanya sama); kedua, karena `PembayaranCashDikonfirmasi` tidak memiliki properti `actorId`, `$actorId` akan jatuh ke `null` saat dijalankan di queue worker.

#### Baris 185-205: Handler `handleKeluhanDibuat()`
```php
    /**
     * Tangani event keluhan baru dibuat oleh penyewa
     */
    public function handleKeluhanDibuat(KeluhanDibuat $event): void
    {
        $keluhan = $event->keluhan;
        $userNama = $keluhan->penyewa?->user?->nama ?? 'Penyewa';
        $kamarNomor = $keluhan->penyewa?->kamar?->nomor_kamar ?? '-';

        NotifikasiKhusus::log(
            self::CAT_KELUHAN,
            'keluhan_baru',
            "Keluhan baru dilaporkan oleh {$userNama} (Kamar {$kamarNomor}): \"{$keluhan->judul}\"",
            [
                'keluhan_id' => $keluhan->id,
                'penyewa_id' => $keluhan->penyewa_id,
                'judul' => $keluhan->judul,
            ],
            $keluhan->penyewa?->user_id
        );
    }
```
- Arti: Merekam laporan keluhan baru dari penyewa beserta nomor kamar dan judul keluhannya.
- Fungsi: Menyimpan baris audit berkategori `'keluhan'` dan bertipe `'keluhan_baru'` dengan `user_id` diambil dari `$keluhan->penyewa?->user_id`.
- Kegunaan: Memunculkan daftar keluhan masuk pada linimasa log aktivitas di panel admin.
- Manfaat & Dampak: Pengambilan `user_id` langsung dari relasi penyewa membuat identitas pelapor tetap terekam benar di queue worker.

#### Baris 207-227: Handler `handleKeluhanDitanggapi()`
```php
    /**
     * Tangani event keluhan ditanggapi admin
     */
    public function handleKeluhanDitanggapi(KeluhanDitanggapi $event): void
    {
        $keluhan = $event->keluhan;
        $userNama = $keluhan->penyewa?->user?->nama ?? 'Penyewa';
        $actorId = $this->resolveActorId($event->actorId ?? null);

        NotifikasiKhusus::log(
            self::CAT_ADMIN,
            'keluhan_ditanggapi',
            "Keluhan ID #{$keluhan->id} dari {$userNama} ditanggapi oleh Admin. Status: " . strtoupper($keluhan->status),
            [
                'keluhan_id' => $keluhan->id,
                'status' => $keluhan->status,
                'tanggapan' => $keluhan->tanggapan,
            ],
            $actorId
        );
    }
```
- Arti: Mencatat tanggapan dan perubahan status keluhan yang dilakukan oleh admin.
- Fungsi: Mengubah status keluhan menjadi huruf besar via `strtoupper($keluhan->status)`, lalu menyimpan status dan teks tanggapan di `data_detail` dengan kategori `'admin'`.
- Kegunaan: Melacak respon admin terhadap setiap aduan penghuni kos sebagai bahan evaluasi pelayanan.
- Manfaat & Dampak: Pemanggilan `strtoupper($keluhan->status)` tidak memiliki cast `(string)` seperti di `KamarObserver`, sehingga bila status keluhan kebetulan `null` PHP 8.1+ akan memunculkan deprecation warning. Sama seperti handler aksi admin lain, `$actorId` tidak terbawa di queue asinkron karena `KeluhanDitanggapi` belum punya properti `actorId`.

#### Baris 229-251: Handler `handleTagihanDibuat()`
```php
    /**
     * Tangani event tagihan baru dibuat
     */
    public function handleTagihanDibuat(TagihanDibuat $event): void
    {
        $tagihan = $event->tagihan;
        $penyewa = $tagihan->penyewa;
        $userNama = $penyewa?->user?->nama ?? 'Penyewa';
        $kamarNomor = $penyewa?->kamar?->nomor_kamar ?? '-';
        $actorId = $this->resolveActorId($event->actorId ?? null);

        NotifikasiKhusus::log(
            self::CAT_ADMIN,
            'tagihan_dibuat',
            "Tagihan baru dibuat untuk Kamar {$kamarNomor} ({$userNama}) Periode {$tagihan->periode_bulan}/{$tagihan->periode_tahun} sebesar " . $this->formatRupiah($tagihan->nominal_total),
            [
                'tagihan_id' => $tagihan->id,
                'penyewa_id' => $penyewa?->id,
                'nominal_total' => $tagihan->nominal_total,
            ],
            $actorId
        );
    }
```
- Arti: Merekam penerbitan tagihan baru lengkap dengan kamar, nama penyewa, periode bulan/tahun, dan nominal total.
- Fungsi: Menyimpan catatan audit ke `notifikasi_khusus` dengan kategori `'admin'` dan tipe `'tagihan_dibuat'`.
- Kegunaan: Mencatat setiap tagihan yang diterbitkan sistem maupun dibuat manual oleh admin.
- Manfaat & Dampak: Ketika scheduler awal bulan menerbitkan banyak tagihan sekaligus, semua pencatatan log diproses terpisah lewat queue sehingga perintah pembuatan tagihan tetap cepat.

#### Baris 253-275: Handler `handleDendaDikenakan()`
```php
    /**
     * Tangani event denda dikenakan
     */
    public function handleDendaDikenakan(DendaDikenakan $event): void
    {
        $tagihan = $event->tagihan;
        $penyewa = $tagihan->penyewa;
        $userNama = $penyewa?->user?->nama ?? 'Penyewa';
        $kamarNomor = $penyewa?->kamar?->nomor_kamar ?? '-';
        $actorId = $this->resolveActorId($event->actorId ?? null);

        NotifikasiKhusus::log(
            self::CAT_ADMIN,
            'denda_dikenakan',
            "Denda keterlambatan dikenakan pada Tagihan ID #{$tagihan->id} Kamar {$kamarNomor} ({$userNama}) sebesar " . $this->formatRupiah($tagihan->nominal_denda),
            [
                'tagihan_id' => $tagihan->id,
                'penyewa_id' => $penyewa?->id,
                'nominal_denda' => $tagihan->nominal_denda,
            ],
            $actorId
        );
    }
```
- Arti: Mencatat pengenaan denda keterlambatan pada suatu tagihan beserta nominal dendanya.
- Fungsi: Membaca `$tagihan->nominal_denda`, memformatnya dengan `formatRupiah()`, lalu menyimpannya ke tabel `notifikasi_khusus` dengan tipe `'denda_dikenakan'`.
- Kegunaan: Memberi bukti audit kapan denda diterapkan dan berapa nilainya jika suatu saat penyewa mempertanyakan rincian denda.
- Manfaat & Dampak: Data `nominal_denda` saat kejadian langsung terabadikan di `data_detail`, tetap terbaca walau nanti ada penyesuaian manual pada tagihan.

#### Baris 277-296: Pemetaan event pada `subscribe()`
```php
    /**
     * Daftarkan pendengar untuk subscriber ini
     */
    public function subscribe(Dispatcher $events): array
    {
        return [
            Registered::class => 'handleUserRegistered',
            ReservasiDibuat::class => 'handleReservasiDibuat',
            ReservasiDibayar::class => 'handleReservasiDibayar',
            ReservasiDikonfirmasi::class => 'handleReservasiDikonfirmasi',
            PembayaranBerhasil::class => 'handlePembayaranBerhasil',
            PembayaranCashDikonfirmasi::class => 'handlePembayaranCashDikonfirmasi',
            KeluhanDibuat::class => 'handleKeluhanDibuat',
            KeluhanDitanggapi::class => 'handleKeluhanDitanggapi',
            TagihanDibuat::class => 'handleTagihanDibuat',
            DendaDikenakan::class => 'handleDendaDikenakan',
        ];
    }
}
```
- Arti: Mengembalikan peta asosiatif dari 10 nama kelas Event menuju 10 nama method handler di kelas ini.
- Fungsi: Merupakan format standar Laravel Event Subscriber yang digunakan ketika subscriber didaftarkan lewat `Event::subscribe()`. Di proyek ini, `bootstrap/app.php` juga menyalakan event auto-discovery pada `app/Listeners`, yang secara otomatis memindai method berawalan `handle*` dengan parameter Event.
- Kegunaan: Mendokumentasikan sekaligus mengikat 10 event bisnis utama ke pusat pencatatan audit `NotifikasiKhusus`.
- Manfaat & Dampak: Semua 10 jalur audit terlihat jelas dalam satu daftar. Jangan tambahkan panggilan manual `Event::subscribe(NotifikasiKhususSubscriber::class)` di `AppServiceProvider` selama `app/Listeners` masih tercakup `withEvents(discover: ...)`, karena hal tersebut bisa menyebabkan setiap event memanggil handler dua kali dan menggandakan baris di tabel `notifikasi_khusus`.

**Catatan Baris Kritis**
- Baris 42-49, 119, 170, 214, 238, dan 262: Lima handler aksi admin mengakses `$event->actorId ?? null`, tetapi kelima kelas Event tersebut tidak memiliki properti `actorId`; karena subscriber berjalan di queue (`ShouldQueue`), `auth()->check()` bernilai `false` di worker sehingga `user_id` tersimpan sebagai `null` ("System / Webhook Callback") pada queue asinkron.
- Baris 127: Membaca `$reservasi->penyewa_id`, padahal `ReservasiDikonfirmasi` menyediakan `$event->getPenyewa()` jika relasi belum tersinkron di kolom tersebut.
- Baris 280-294: Jangan mendaftarkan subscriber ini secara manual sekaligus membiarkan auto-discovery aktif pada folder `app/Listeners`, karena berisiko menciptakan duplikasi log audit.

---

# Bagian D: Jobs dan trait konfigurasi antrean

Delapan kelas Job di `app/Jobs/` menjadi eksekutor akhir yang benar-benar memanggil `NotifikasiService` di dalam proses worker (`php artisan queue:work`). Semuanya berbagi kebijakan retry, timeout, exponential backoff, dan pembersihan model hilang melalui satu trait terpusat: `QueueConfiguration`.

## `app/Jobs/Traits/QueueConfiguration.php` (59 baris)

**Konteks File**
Trait ini dipakai oleh seluruh 8 kelas Job di `app/Jobs/`. Alih-alih menuliskan ulang empat trait standar antrean Laravel dan menyalin konfigurasi `tries`, `timeout`, `backoff`, serta `$deleteWhenMissingModels` di tiap file Job, semua aturan eksekusi antrean disatukan di sini dan terhubung ke bagian `jobs` pada `config/queue.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Penggabungan trait dasar queue dan `$deleteWhenMissingModels`
```php
<?php

namespace App\Jobs\Traits;

use Illuminate\Bus\Queueable;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

/**
 * Trait QueueConfiguration
 *
 * Menggabungkan trait dasar Laravel Queue serta menyediakan konfigurasi terpusat
 * untuk jumlah retry, timeout, backoff strategy, dan penanganan model terhapus.
 */
trait QueueConfiguration
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    /**
     * Hapus job secara otomatis jika model Eloquent sudah tidak ditemukan.
     */
    public bool $deleteWhenMissingModels = true;
```
- Arti: Mengimpor dan menggabungkan empat trait inti Laravel Job (`Dispatchable`, `InteractsWithQueue`, `Queueable`, `SerializesModels`) sekaligus menyalakan penghapusan otomatis bila model Eloquent yang diantrekan sudah hilang dari database.
- Fungsi: Setiap Job yang memakai `use QueueConfiguration;` langsung mendukung `::dispatch()`, `->delay()`, serialisasi ID model, dan mekanisme silent-delete saat unserialize model gagal karena record telah dihapus.
- Kegunaan: Mencegah antrean dipenuhi error `ModelNotFoundException` di tabel `failed_jobs` ketika admin menghapus sebuah tagihan, reservasi, atau penyewa sebelum job notifikasinya sempat diproses worker.
- Manfaat & Dampak: Mengurangi boilerplate berulang di 8 file Job. Bila `$deleteWhenMissingModels` diubah ke `false`, setiap record yang terhapus sebelum worker berjalan akan memicu kegagalan penuh dan memenuhi daftar failed jobs.

#### Baris 25-41: Method dinamis `tries()` dan `timeout()`
```php
    /**
     * Mendapatkan jumlah percobaan maksimal untuk job ini.
     * Mengambil nilai dari config `queue.jobs.tries` dengan fallback default = 3.
     */
    public function tries(): int
    {
        return (int) (config('queue.jobs.tries') ?? 3);
    }

    /**
     * Mendapatkan batas waktu eksekusi job dalam detik.
     * Mengambil nilai dari config `queue.jobs.timeout` dengan fallback default = 60 detik.
     */
    public function timeout(): int
    {
        return (int) (config('queue.jobs.timeout') ?? 60);
    }
```
- Arti: Mengembalikan jumlah percobaan maksimal (default `3`) dan batas lama eksekusi per percobaan dalam detik (default `60`) dengan membaca konfigurasi `config/queue.php`.
- Fungsi: Laravel Queue Worker memanggil `tries()` dan `timeout()` secara dinamis saat memproses job. Nilai utamanya diambil dari `QUEUE_JOBS_TRIES` dan `QUEUE_JOBS_TIMEOUT` di `config/queue.php` dengan fallback operator `??`.
- Kegunaan: Menghentikan job yang macet menunggu respon API WhatsApp atau SMTP lebih dari 60 detik, lalu memberi maksimal 3 kesempatan sebelum menyerah dan memanggil method `failed()`.
- Manfaat & Dampak: Menaruhnya dalam method (bukan properti statis) memungkinkan perubahan nilai lewat `.env` atau saat pengujian tanpa mengubah kode kelas Job. Selalu jaga agar `timeout()` (default 60 detik) lebih kecil dari `retry_after` koneksi database di `config/queue.php` (default 90 detik), karena jika timeout lebih besar dari `retry_after`, worker kedua bisa menarik job yang sama saat worker pertama masih mengerjakannya dan mengirim notifikasi ganda.

#### Baris 43-59: Strategi jeda ulang pada `backoff()`
```php
    /**
     * Mendapatkan jeda waktu sebelum mencoba kembali job yang gagal.
     * Mengembalikan 0 saat unit test berjalan agar test tidak tertahan (sleep),
     * atau array Exponential Backoff [30s, 60s, 120s] pada environment production/staging.
     *
     * @return array<int>|int
     */
    public function backoff(): array|int
    {
        if (app()->runningUnitTests() || app()->environment('testing')) {
            return 0;
        }

        return config('queue.jobs.backoff') ?? [30, 60, 120];
    }
}
```
- Arti: Mengatur jeda tunggu antar percobaan ulang: langsung `0` detik saat environment testing agar test berjalan instan, atau membaca pola backoff `[30, 60, 120]` detik pada environment normal.
- Fungsi: Saat percobaan pertama gagal, worker menunggu 30 detik sebelum percobaan kedua; jika gagal lagi, menunggu 60 detik sebelum percobaan ketiga; dan bila `tries` ditingkatkan di atas 3, jeda berikutnya 120 detik.
- Kegunaan: Memberi waktu pulih bagi layanan pihak ketiga (API Fonnte atau SMTP server) saat mengalami gangguan sementara atau rate limiting.
- Manfaat & Dampak: Pengecekan `runningUnitTests()` dan `environment('testing')` membuat suite PHPUnit tidak terjeda puluhan detik saat memverifikasi kegagalan job. Jika baris pengecekan testing dihapus, eksekusi test yang mensimulasikan retry sinkron bisa melambat drastis.

**Catatan Baris Kritis**
- Baris 38-41: Pastikan `QUEUE_JOBS_TIMEOUT` tidak pernah diatur sama atau lebih besar dari `DB_QUEUE_RETRY_AFTER` (90 detik di `config/queue.php`), karena akan menyebabkan duplikasi eksekusi job (double WhatsApp/email) pada worker yang lambat.

---

## `app/Jobs/KirimNotifikasiAdminReservasiJob.php` (40 baris)

**Konteks File**
Job ini di-dispatch oleh `HandleReservasiDibuat` setelah ada reservasi kamar baru yang masuk. Tugasnya memanggil `NotifikasiService::kirimNotifikasiReservasiBaru()` untuk mengirim pemberitahuan pesanan baru ke nomor WhatsApp admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Deklarasi kelas, `QueueConfiguration`, dan konstruktor
```php
<?php

namespace App\Jobs;

use App\Models\Reservasi;
use App\Services\NotifikasiService;
use App\Jobs\Traits\QueueConfiguration;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Log;

class KirimNotifikasiAdminReservasiJob implements ShouldQueue
{
    use QueueConfiguration;

    /**
     * Create a new job instance.
     */
    public function __construct(public Reservasi $reservasi)
    {
    }
```
- Arti: Mendefinisikan job antrean yang mewarisi semua pengaturan dari `QueueConfiguration` dan menyimpan objek `$reservasi` sebagai properti publik.
- Fungsi: Saat di-dispatch, `SerializesModels` menyimpan ID `Reservasi` ke payload antrean dan memuat ulang record aslinya saat worker bekerja.
- Kegunaan: Menahan konteks reservasi baru yang akan dilaporkan ke pengelola kos.
- Manfaat & Dampak: Berkat `$deleteWhenMissingModels = true` dari `QueueConfiguration`, jika reservasi terhapus sebelum antrean sempat dijalankan, job dibuang rapi tanpa memunculkan error.

#### Baris 22-28: Eksekusi pengiriman pada `handle()`
```php
    /**
     * Execute the job.
     */
    public function handle(NotifikasiService $notifikasiService): void
    {
        $notifikasiService->kirimNotifikasiReservasiBaru($this->reservasi);
    }
```
- Arti: Menerima `NotifikasiService` lewat dependency injection Laravel lalu memanggil `kirimNotifikasiReservasiBaru($this->reservasi)`.
- Fungsi: Mengirim pesan ringkasan reservasi baru ke nomor `config('reservasi.admin_wa')` lewat gateway Fonnte.
- Kegunaan: Memberi peringatan cepat ke admin supaya segera memantau proses pembayaran dan verifikasi kamar.
- Manfaat & Dampak: Di dalam `NotifikasiService::kirimNotifikasiReservasiBaru()`, semua `\Throwable` ditangkap internal dengan `try/catch` dan dicatat lewat `Log::error()` tanpa dilempar ulang. Akibatnya, jika API Fonnte sedang down, job ini tetap dianggap selesai oleh worker sehingga mekanisme retry 3 kali dan method `failed()` di bawahnya tidak terpicu oleh error Fonnte.

#### Baris 30-40: Penanganan kegagalan akhir pada `failed()`
```php
    /**
     * Handle a job failure.
     */
    public function failed(\Throwable $exception): void
    {
        Log::error('KirimNotifikasiAdminReservasiJob exhausted all attempts.', [
            'reservasi_id' => $this->reservasi?->getKey(),
            'error' => $exception->getMessage(),
        ]);
    }
}
```
- Arti: Mencatat pesan error terstruktur ke file log Laravel apabila semua percobaan job habis dan job dinyatakan gagal permanen.
- Fungsi: Laravel memanggil hook `failed()` setelah percobaan terakhir gagal atau terjadi fatal exception (seperti timeout). Penggunaan `$this->reservasi?->getKey()` mengambil ID reservasi secara aman tanpa memicu error baru jika properti model bermasalah.
- Kegunaan: Membantu developer atau tim operasional melacak reservasi mana yang notifikasi adminnya gagal terkirim.
- Manfaat & Dampak: Konteks log berisi `reservasi_id` dan pesan exception sehingga mudah ditelusuri di `storage/logs/laravel.log`.

**Catatan Baris Kritis**
- Baris 27: Karena `NotifikasiService::kirimNotifikasiReservasiBaru()` menelan exception di blok `catch (\Throwable $e)` tanpa melemparnya kembali, retry otomatis `QueueConfiguration` tidak akan aktif saat API WhatsApp gagal merespons.

---

## `app/Jobs/KirimNotifikasiKustomJob.php` (45 baris)

**Konteks File**
Job ini di-dispatch langsung oleh `App\Http\Controllers\Admin\NotifikasiController` (baris 106 untuk saluran `'whatsapp'` dan baris 112 untuk `'email'`) saat admin mengirim pengumuman atau pesan kustom/broadcast ke satu atau banyak penyewa. Di dalam worker, job ini memanggil `NotifikasiService::kirimNotifikasiKustomDirect()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Deklarasi kelas dan empat parameter konstruktor
```php
<?php

namespace App\Jobs;

use App\Models\Penyewa;
use App\Services\NotifikasiService;
use App\Jobs\Traits\QueueConfiguration;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Log;

class KirimNotifikasiKustomJob implements ShouldQueue
{
    use QueueConfiguration;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Penyewa $penyewa,
        public string $channel,
        public string $pesan,
        public string $subject = 'Pengumuman Asri Boarding House'
    ) {
    }
```
- Arti: Menyimpan target `$penyewa`, jenis saluran (`'whatsapp'` atau `'email'`), isi teks `$pesan`, serta `$subject` email dengan nilai bawaan `'Pengumuman Asri Boarding House'`.
- Fungsi: Mengemas seluruh parameter pesan manual admin ke dalam payload antrean; objek `$penyewa` diserialisasi sebagai referensi ID oleh `SerializesModels`, sedangkan tiga string lainnya tersimpan utuh di payload job.
- Kegunaan: Mengakomodasi pengiriman pengumuman massal (misalnya info jadwal pembersihan tandon air atau perubahan aturan kos) ke banyak penyewa sekaligus tanpa membuat request admin timeout.
- Manfaat & Dampak: Parameter default pada `$subject` memungkinkan pemanggil jalur WhatsApp mengirim hanya 3 argumen, sementara jalur email bisa meneruskan judul pengumuman kustom.

#### Baris 26-32: Eksekusi `kirimNotifikasiKustomDirect()` di `handle()`
```php
    /**
     * Execute the job.
     */
    public function handle(NotifikasiService $notifikasiService): void
    {
        $notifikasiService->kirimNotifikasiKustomDirect($this->penyewa, $this->channel, $this->pesan, $this->subject);
    }
```
- Arti: Meneruskan keempat properti job ke `NotifikasiService::kirimNotifikasiKustomDirect()`.
- Fungsi: Di `NotifikasiService`, method ini memvalidasi kelengkapan relasi `user`, mengirim pesan ke WhatsApp (Fonnte) atau email (`NotificationMail` memakai template `emails.broadcast-kustom`), mencatat ke `log_notifikasi`, dan sengaja melempar `\Exception` apabila pengiriman gagal atau nama channel tidak valid.
- Kegunaan: Menjalankan pengiriman pengumuman secara andal dengan retry otomatis jika server email atau WhatsApp sedang gangguan sementara.
- Manfaat & Dampak: Berbeda dari job reservasi yang errornya tertelan service, `kirimNotifikasiKustomDirect()` benar-benar melempar exception, sehingga retry 3 kali dan exponential backoff dari `QueueConfiguration` aktif penuh di job ini.

#### Baris 34-45: Pencatatan kegagalan pada `failed()`
```php
    /**
     * Handle a job failure.
     */
    public function failed(\Throwable $exception): void
    {
        Log::error('KirimNotifikasiKustomJob exhausted all attempts.', [
            'penyewa_id' => $this->penyewa?->getKey(),
            'channel' => $this->channel,
            'error' => $exception->getMessage(),
        ]);
    }
}
```
- Arti: Menuliskan log error yang memuat `penyewa_id`, `channel`, dan pesan exception setelah seluruh percobaan ulang gagal.
- Fungsi: Dipicu oleh worker Laravel ketika job masuk ke `failed_jobs`.
- Kegunaan: Memudahkan admin/developer memeriksa saluran mana (`whatsapp` atau `email`) yang gagal bagi penyewa tertentu tanpa perlu membongkar payload mentah di tabel `failed_jobs`.
- Manfaat & Dampak: Tidak menyertakan isi `$this->pesan` secara mentah di log error sehingga log tetap ringkas dan tidak membanjiri file log bila pesan pengumuman panjang.

**Catatan Baris Kritis**
- Baris 20 dan 31: Nilai `$this->channel` divalidasi di `NotifikasiService::kirimNotifikasiKustomDirect()` hanya menerima `'whatsapp'` atau `'email'`; nilai selain itu akan melempar exception berulang kali sebanyak `tries()` sebelum masuk ke `failed()`.

---

## `app/Jobs/KirimNotifikasiPembayaranJob.php` (40 baris)

**Konteks File**
Job ini di-dispatch oleh `KirimEmailPembayaranCashListener` sesudah admin mengonfirmasi pembayaran tagihan bulanan secara tunai (cash). Tugasnya memanggil `NotifikasiService::kirimNotifikasiPembayaran()` dengan flag `$throwOnError = true` untuk mengirim bukti lunas lewat WhatsApp dan email ke penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Deklarasi kelas dan properti `$pembayaran`
```php
<?php

namespace App\Jobs;

use App\Models\Pembayaran;
use App\Services\NotifikasiService;
use App\Jobs\Traits\QueueConfiguration;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Log;

class KirimNotifikasiPembayaranJob implements ShouldQueue
{
    use QueueConfiguration;

    /**
     * Create a new job instance.
     */
    public function __construct(public Pembayaran $pembayaran)
    {
    }
```
- Arti: Membuat job antrean berbasis `QueueConfiguration` yang membungkus satu model `Pembayaran`.
- Fungsi: Menyimpan referensi ID `Pembayaran` di antrean dan menghidupkannya kembali dari database saat worker mengeksekusi job.
- Kegunaan: Membawa data pembayaran lunas (nominal, metode bayar, relasi tagihan dan penyewa) menuju proses pengiriman bukti pembayaran.
- Manfaat & Dampak: Melindungi antrean dari error model hilang apabila record pembayaran dihapus sebelum worker sempat berjalan.

#### Baris 22-28: Eksekusi `handle()` dengan `$throwOnError = true`
```php
    /**
     * Execute the job.
     */
    public function handle(NotifikasiService $notifikasiService): void
    {
        $notifikasiService->kirimNotifikasiPembayaran($this->pembayaran, true);
    }
```
- Arti: Memanggil `kirimNotifikasiPembayaran($this->pembayaran, true)` agar layanan mengirim WhatsApp sekaligus email konfirmasi pembayaran dan melempar exception jika salah satu saluran gagal.
- Fungsi: Argumen kedua `true` (`$throwOnError`) memerintahkan `NotifikasiService` untuk melempar `\Exception` apabila `$failures` tidak kosong (baik gagal kirim WA maupun gagal kirim email), sehingga worker menandai percobaan gagal dan menjadwalkan retry sesuai `backoff()`.
- Kegunaan: Menjaga agar penyewa tetap menerima bukti pelunasan dan tautan unduh nota meskipun terjadi gangguan jaringan singkat pada saat konfirmasi.
- Manfaat & Dampak: Ada satu sisi teknis yang perlu dipahami: apabila pengiriman WhatsApp pada percobaan ke-1 berhasil tetapi email SMTP gagal, exception tetap dilempar sehingga pada percobaan ke-2 `kirimNotifikasiPembayaran()` akan mencoba mengirim WhatsApp dan email lagi.

#### Baris 30-40: Hook kegagalan `failed()`
```php
    /**
     * Handle a job failure.
     */
    public function failed(\Throwable $exception): void
    {
        Log::error('KirimNotifikasiPembayaranJob exhausted all attempts.', [
            'pembayaran_id' => $this->pembayaran?->getKey(),
            'error' => $exception->getMessage(),
        ]);
    }
}
```
- Arti: Merekam ID pembayaran dan pesan kegagalan ke log Laravel setelah semua 3 percobaan gagal.
- Fungsi: Memberi jejak operasional untuk investigasi kegagalan pengiriman bukti pembayaran tunai.
- Kegunaan: Memudahkan admin mengirim ulang bukti pembayaran dari menu riwayat notifikasi bila terjadi gangguan SMTP atau Fonnte berkepanjangan.
- Manfaat & Dampak: Penggunaan `$this->pembayaran?->getKey()` menjaga logging tetap aman dari null pointer error.

**Catatan Baris Kritis**
- Baris 27: Pemakaian `$throwOnError = true` mengaktifkan retry queue penuh, tetapi karena WhatsApp dan email dikirim dalam satu method `kirimNotifikasiPembayaran()`, kegagalan parsial di satu saluran akan memicu pengiriman ulang kedua saluran pada percobaan retry berikutnya.

---

## `app/Jobs/KirimNotifikasiTagihanJob.php` (40 baris)

**Konteks File**
Job ini di-dispatch oleh `HandleTagihanDibuat` dengan jeda bertahap (`StaggersJobs`) setiap kali tagihan bulanan baru diterbitkan oleh `BillingService`. Di dalam worker, job memanggil `NotifikasiService::kirimNotifikasiTagihan()` dengan `$throwOnError = true` untuk mengirim informasi tagihan lewat WhatsApp dan email (`TagihanBulanMail`).

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Deklarasi kelas dan properti `$tagihan`
```php
<?php

namespace App\Jobs;

use App\Models\Tagihan;
use App\Services\NotifikasiService;
use App\Jobs\Traits\QueueConfiguration;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Log;

class KirimNotifikasiTagihanJob implements ShouldQueue
{
    use QueueConfiguration;

    /**
     * Create a new job instance.
     */
    public function __construct(public Tagihan $tagihan)
    {
    }
```
- Arti: Mendefinisikan kelas job antrean memakai `QueueConfiguration` dan menerima satu instance `Tagihan`.
- Fungsi: Menyerialisasi ID tagihan ke tabel antrean dan memulihkannya ketika waktu delay stagger tiba.
- Kegunaan: Menjadi unit kerja per tagihan saat sistem menerbitkan tagihan bulanan untuk seluruh penyewa aktif.
- Manfaat & Dampak: Bila admin membatalkan atau menghapus sebuah tagihan selama masa jeda stagger, `$deleteWhenMissingModels = true` otomatis membatalkan job sehingga penyewa tidak mendapat notifikasi tagihan yang sudah dihapus.

#### Baris 22-28: Eksekusi `handle()` dengan `$throwOnError = true`
```php
    /**
     * Execute the job.
     */
    public function handle(NotifikasiService $notifikasiService): void
    {
        $notifikasiService->kirimNotifikasiTagihan($this->tagihan, true);
    }
```
- Arti: Memanggil `kirimNotifikasiTagihan($this->tagihan, true)` agar pengiriman WhatsApp dan email tagihan bulanan melempar exception jika ada saluran yang gagal.
- Fungsi: Memuat relasi `penyewa.user` dan `penyewa.kamar` di dalam `NotifikasiService`, mengirim WhatsApp lewat Fonnte dan email lewat `TagihanBulanMail`, serta mengaktifkan retry queue otomatis bila terjadi kegagalan.
- Kegunaan: Menjamin informasi tagihan bulanan sampai ke penyewa meski penyedia layanan pesan sempat tersendat di awal bulan.
- Manfaat & Dampak: Seperti pada `KirimNotifikasiPembayaranJob`, kegagalan salah satu kanal (misal email gagal sementara WA berhasil) akan memicu retry seluruh method pada percobaan berikutnya.

#### Baris 30-40: Pencatatan kegagalan pada `failed()`
```php
    /**
     * Handle a job failure.
     */
    public function failed(\Throwable $exception): void
    {
        Log::error('KirimNotifikasiTagihanJob exhausted all attempts.', [
            'tagihan_id' => $this->tagihan?->getKey(),
            'error' => $exception->getMessage(),
        ]);
    }
}
```
- Arti: Mencatat `tagihan_id` dan pesan error ke log aplikasi jika ketiga percobaan pengiriman tagihan gagal semua.
- Fungsi: Menjadi pengaman observabilitas terakhir sebelum job berhenti dicoba ulang dan tercatat di tabel `failed_jobs`.
- Kegunaan: Membantu tim menemukan penyewa mana yang belum menerima tagihan awal bulan akibat nomor WhatsApp mati atau alamat email tidak valid.
- Manfaat & Dampak: Log ringkas dengan `tagihan_id` mempermudah pencarian dan pengiriman ulang dari dashboard admin.

**Catatan Baris Kritis**
- Baris 27: Retry akibat kegagalan parsial pada salah satu kanal (WhatsApp vs email) bisa menyebabkan kanal yang sudah berhasil pada percobaan pertama terkirim ulang pada percobaan kedua.

---

## `app/Jobs/KirimNotifikasiUserReservasiJob.php` (41 baris)

**Konteks File**
Job ini dipakai bersama oleh dua listener reservasi: `HandleReservasiDibayar` (tanpa argumen kedua, memakai default `'dibayar'`) dan `HandleReservasiDikonfirmasi` (mengirim argumen `'dikonfirmasi'`). Di dalam worker, job ini memanggil `NotifikasiService::kirimNotifikasiUserReservasi()` untuk mengirim pesan status reservasi via WhatsApp ke calon penghuni.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Deklarasi kelas dan parameter `$reservasi` serta `$type`
```php
<?php

namespace App\Jobs;

use App\Models\Reservasi;
use App\Services\NotifikasiService;
use App\Jobs\Traits\QueueConfiguration;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Log;

class KirimNotifikasiUserReservasiJob implements ShouldQueue
{
    use QueueConfiguration;

    /**
     * Create a new job instance.
     */
    public function __construct(public Reservasi $reservasi, public string $type = 'dibayar')
    {
    }
```
- Arti: Membuat job antrean yang menerima objek `Reservasi` dan string `$type` dengan nilai default `'dibayar'`.
- Fungsi: Menyatukan dua jenis pemberitahuan reservasi ke pengguna (`'dibayar'` dan `'dikonfirmasi'`) dalam satu kelas job yang sama.
- Kegunaan: Mengurangi jumlah kelas job yang hampir identik pada alur pemesanan kamar di `asri-boarding-house`.
- Manfaat & Dampak: Jika nanti ditambah tahap reservasi lain (misalnya `'ditolak'` atau `'kedaluwarsa'`), pembuat kode harus memperbarui cabang `if/else` di `NotifikasiService::kirimNotifikasiUserReservasi()` juga, karena saat ini selain `'dikonfirmasi'` semuanya masuk ke template `'dibayar'`.

#### Baris 22-28: Eksekusi `kirimNotifikasiUserReservasi()` pada `handle()`
```php
    /**
     * Execute the job.
     */
    public function handle(NotifikasiService $notifikasiService): void
    {
        $notifikasiService->kirimNotifikasiUserReservasi($this->reservasi, $this->type);
    }
```
- Arti: Memanggil `NotifikasiService::kirimNotifikasiUserReservasi()` dengan membawa objek reservasi dan tipe pesan.
- Fungsi: Di `NotifikasiService`, method memilih `templateReservasiDikonfirmasi()` jika `$type === 'dikonfirmasi'` atau `templateReservasiDibayar()` untuk nilai lain, lalu mengirimnya via Fonnte ke nomor HP user.
- Kegunaan: Memberi kepastian ke calon penghuni bahwa uang DP/lunas sudah diterima dan nantinya bahwa reservasinya telah disetujui admin.
- Manfaat & Dampak: Sama seperti `KirimNotifikasiAdminReservasiJob`, method `kirimNotifikasiUserReservasi()` menangkap semua `\Throwable` di dalam blok `try/catch` internal tanpa melempar balik, sehingga error pengiriman dari Fonnte tidak akan memicu retry otomatis maupun masuk ke `failed()`.

#### Baris 30-41: Pencatatan kegagalan pada `failed()`
```php
    /**
     * Handle a job failure.
     */
    public function failed(\Throwable $exception): void
    {
        Log::error('KirimNotifikasiUserReservasiJob exhausted all attempts.', [
            'reservasi_id' => $this->reservasi?->getKey(),
            'type' => $this->type,
            'error' => $exception->getMessage(),
        ]);
    }
}
```
- Arti: Mencatat `reservasi_id`, `type`, dan pesan exception ke log error bila job gagal permanen.
- Fungsi: Menyediakan informasi tipe notifikasi (`'dibayar'` atau `'dikonfirmasi'`) di log agar mudah dibedakan saat troubleshooting.
- Kegunaan: Melacak kasus kegagalan worker (seperti timeout atau exception fatal di luar try/catch service) pada notifikasi reservasi pengguna.
- Manfaat & Dampak: Menyertakan `'type' => $this->type` mencegah kebingungan saat satu reservasi mengalami kegagalan di tahap pembayaran atau konfirmasi.

**Catatan Baris Kritis**
- Baris 18 dan 27: Karena `NotifikasiService::kirimNotifikasiUserReservasi()` menelan `\Throwable` secara internal, kegagalan jaringan ke API Fonnte tidak memicu retry 3 kali dan backoff `QueueConfiguration`.

---

## `app/Jobs/KirimNotifikasiWaliJob.php` (40 baris)

**Konteks File**
Job ini di-dispatch oleh `HandleNotifikasiWali` dengan jeda stagger ketika event `NotifikasiWali` dipicu. Tugasnya memanggil `NotifikasiService::kirimNotifikasiWali()` dengan `$throwOnError = true` untuk mengirim pesan pemberitahuan tunggakan ke nomor WhatsApp wali atau orang tua penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Deklarasi kelas dan properti `$tagihan`
```php
<?php

namespace App\Jobs;

use App\Models\Tagihan;
use App\Services\NotifikasiService;
use App\Jobs\Traits\QueueConfiguration;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Log;

class KirimNotifikasiWaliJob implements ShouldQueue
{
    use QueueConfiguration;

    /**
     * Create a new job instance.
     */
    public function __construct(public Tagihan $tagihan)
    {
    }
```
- Arti: Mendefinisikan job antrean berbasis `QueueConfiguration` yang membawa satu objek `Tagihan`.
- Fungsi: Menyimpan pengenal model `Tagihan` di antrean dan mengambil kembali data tagihan terbaru saat worker menjalankannya.
- Kegunaan: Memisahkan pengiriman pesan ke kontak darurat/wali penyewa ke dalam job tersendiri.
- Manfaat & Dampak: Bila tagihan sudah dihapus sebelum antrean dijalankan, job langsung dihapus tanpa error oleh `$deleteWhenMissingModels = true`.

#### Baris 22-28: Eksekusi `kirimNotifikasiWali()` dengan `$throwOnError = true`
```php
    /**
     * Execute the job.
     */
    public function handle(NotifikasiService $notifikasiService): void
    {
        $notifikasiService->kirimNotifikasiWali($this->tagihan, true);
    }
```
- Arti: Memanggil `NotifikasiService::kirimNotifikasiWali($this->tagihan, true)` untuk mengirim pesan WhatsApp ke wali dan melempar exception jika pengiriman gagal.
- Fungsi: Mengaktifkan mekanisme retry 3 kali dan backoff `[30, 60, 120]` detik dari `QueueConfiguration` apabila koneksi ke Fonnte bermasalah.
- Kegunaan: Memberi tahu orang tua/wali apabila penyewa menunggak pembayaran kos melewati batas toleransi.
- Manfaat & Dampak: Karena hanya ada satu saluran pengiriman (WhatsApp ke wali), tidak ada risiko pengiriman ganda lintas kanal saat retry terjadi.

#### Baris 30-40: Pencatatan kegagalan pada `failed()`
```php
    /**
     * Handle a job failure.
     */
    public function failed(\Throwable $exception): void
    {
        Log::error('KirimNotifikasiWaliJob exhausted all attempts.', [
            'tagihan_id' => $this->tagihan?->getKey(),
            'error' => $exception->getMessage(),
        ]);
    }
}
```
- Arti: Mencatat error bersama `tagihan_id` ke log aplikasi bila seluruh percobaan kirim ke wali tetap gagal.
- Fungsi: Menandai secara jelas di log bahwa pesan eskalasi wali untuk tagihan tertentu tidak berhasil keluar.
- Kegunaan: Menjadi bahan tindak lanjut manual admin untuk menghubungi nomor orang tua/wali secara langsung.
- Manfaat & Dampak: Menjaga kegagalan eskalasi tidak hilang tanpa jejak.

**Catatan Baris Kritis**
- Baris 27: Sebelum mengirim, `NotifikasiService::kirimNotifikasiWali()` perlu mengandalkan status tagihan terkini dari database; jika penyewa keburu melunasi tagihan selama masa jeda stagger sebelum job ini berjalan, pastikan pemeriksaan status tagihan di dalam service tetap terjaga agar wali tidak menerima pesan tunggakan palsu.

---

## `app/Jobs/KirimReminderJatuhTempoJob.php` (40 baris)

**Konteks File**
Job ini di-dispatch oleh dua listener berbeda: `HandleReminderPenyewa` (pengingat mendekati atau tepat jatuh tempo) dan `HandleDendaDikenakan` (pemberitahuan saat denda keterlambatan mulai berlaku), keduanya dengan jeda bertahap `StaggersJobs`. Di dalam worker, job ini memanggil `NotifikasiService::kirimReminderJatuhTempo()` dengan `$throwOnError = true`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Deklarasi kelas dan properti `$tagihan`
```php
<?php

namespace App\Jobs;

use App\Models\Tagihan;
use App\Services\NotifikasiService;
use App\Jobs\Traits\QueueConfiguration;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Log;

class KirimReminderJatuhTempoJob implements ShouldQueue
{
    use QueueConfiguration;

    /**
     * Create a new job instance.
     */
    public function __construct(public Tagihan $tagihan)
    {
    }
```
- Arti: Mendefinisikan job antrean berbasis `QueueConfiguration` dengan payload satu objek `Tagihan`.
- Fungsi: Menyerialisasi ID tagihan ke tabel `jobs` lalu mengambil kondisi tagihan terbaru (termasuk nominal denda terbaru jika baru saja dikenakan) saat worker mengeksekusinya.
- Kegunaan: Menjadi eksekutor tunggal untuk seluruh pesan pengingat jatuh tempo dan pemberitahuan denda.
- Manfaat & Dampak: Jika tagihan sudah dihapus sebelum jeda stagger berakhir, job otomatis dibersihkan oleh `$deleteWhenMissingModels = true`.

#### Baris 22-28: Eksekusi `kirimReminderJatuhTempo()` dengan `$throwOnError = true`
```php
    /**
     * Execute the job.
     */
    public function handle(NotifikasiService $notifikasiService): void
    {
        $notifikasiService->kirimReminderJatuhTempo($this->tagihan, true);
    }
```
- Arti: Menjalankan `kirimReminderJatuhTempo($this->tagihan, true)` agar pengiriman reminder ke penyewa (dan eskalasi ke wali jika melewati batas hari keterlambatan) melempar exception saat gagal.
- Fungsi: Mengaktifkan percobaan ulang hingga 3 kali dengan jeda `[30, 60, 120]` detik bila API WhatsApp gagal diakses.
- Kegunaan: Meningkatkan disiplin pembayaran tepat waktu dan mengurangi keterlambatan sewa tanpa admin menagih manual lewat chat.
- Manfaat & Dampak: Pengiriman reminder harian tetap terjaga meski terjadi gangguan koneksi singkat di jam kerja scheduler.

#### Baris 30-40: Pencatatan kegagalan pada `failed()`
```php
    /**
     * Handle a job failure.
     */
    public function failed(\Throwable $exception): void
    {
        Log::error('KirimReminderJatuhTempoJob exhausted all attempts.', [
            'tagihan_id' => $this->tagihan?->getKey(),
            'error' => $exception->getMessage(),
        ]);
    }
}
```
- Arti: Menuliskan log error dengan `tagihan_id` dan pesan error setelah 3 kali percobaan gagal semua.
- Fungsi: Merekam kegagalan permanen di `storage/logs/laravel.log` bersamaan dengan masuknya job ke tabel `failed_jobs`.
- Kegunaan: Memberi sinyal kepada admin jika ada nomor penyewa yang tidak terdaftar di WhatsApp atau token Fonnte bermasalah.
- Manfaat & Dampak: Nullsafe `$this->tagihan?->getKey()` memastikan proses logging error sendiri tidak pernah crash.

**Catatan Baris Kritis**
- Baris 27: Karena `HandleReminderPenyewa` dan `HandleDendaDikenakan` sama-sama mengantrekan job ini, dan `NotifikasiService::kirimReminderJatuhTempo()` juga bisa memicu pengiriman ke wali pada keterlambatan tertentu, kehati-hatian pada idempotency pengiriman per hari di `BillingService` dan `NotifikasiService` mencegah spam pesan ke penyewa dan walinya.

---

## `app/Jobs/KirimWelcomeMessageJob.php` (40 baris)

**Konteks File**
Job ini tidak dipicu lewat Event/Listener, melainkan di-dispatch langsung oleh `App\Services\AdminPenyewaService` (baris 110) ketika admin menambahkan data penyewa baru secara manual lewat dashboard admin. Di worker, job memanggil `NotifikasiService::kirimNotifikasiWelcomePenyewa()` dengan `$throwOnError = true` untuk mengirim pesan selamat datang berisi info akses akun via WhatsApp dan email.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Deklarasi kelas dan properti `$penyewa`
```php
<?php

namespace App\Jobs;

use App\Models\Penyewa;
use App\Services\NotifikasiService;
use App\Jobs\Traits\QueueConfiguration;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Log;

class KirimWelcomeMessageJob implements ShouldQueue
{
    use QueueConfiguration;

    /**
     * Create a new job instance.
     */
    public function __construct(public Penyewa $penyewa)
    {
    }
```
- Arti: Membuat job antrean berbasis `QueueConfiguration` yang menerima model `Penyewa` baru.
- Fungsi: Menyerialisasi primary key `Penyewa` ke antrean dan memuat ulang model lengkap beserta relasinya saat worker berjalan.
- Kegunaan: Memisahkan pengiriman email dan WhatsApp sambutan dari proses simpan form tambah penyewa di panel admin.
- Manfaat & Dampak: Admin tidak perlu menunggu koneksi SMTP dan Fonnte selesai saat mendaftarkan penghuni baru secara langsung (walk-in).

#### Baris 22-28: Eksekusi `kirimNotifikasiWelcomePenyewa()` dengan `$throwOnError = true`
```php
    /**
     * Execute the job.
     */
    public function handle(NotifikasiService $notifikasiService): void
    {
        $notifikasiService->kirimNotifikasiWelcomePenyewa($this->penyewa, true);
    }
```
- Arti: Memanggil `NotifikasiService::kirimNotifikasiWelcomePenyewa($this->penyewa, true)` agar pesan sambutan dikirim lewat WhatsApp dan email dengan penanganan error ketat.
- Fungsi: Dengan argumen kedua `true`, kegagalan salah satu saluran melempar exception yang memicu retry hingga 3 kali dengan exponential backoff `[30, 60, 120]` detik.
- Kegunaan: Memastikan penghuni baru yang didaftarkan manual oleh admin menerima detail akun dan ucapan selamat datang untuk mulai login ke portal penyewa.
- Manfaat & Dampak: Sama seperti job multi-kanal lain (`Pembayaran` dan `Tagihan`), jika WhatsApp sukses namun email gagal pada percobaan pertama, retry akan menjalankan ulang pengiriman untuk kedua saluran tersebut.

#### Baris 30-40: Pencatatan kegagalan pada `failed()`
```php
    /**
     * Handle a job failure.
     */
    public function failed(\Throwable $exception): void
    {
        Log::error('KirimWelcomeMessageJob exhausted all attempts.', [
            'penyewa_id' => $this->penyewa?->getKey(),
            'error' => $exception->getMessage(),
        ]);
    }
}
```
- Arti: Mencatat `penyewa_id` dan pesan error saat seluruh percobaan pengiriman pesan selamat datang gagal.
- Fungsi: Memberikan catatan permanen di log aplikasi untuk menindaklanjuti kegagalan onboarding penyewa.
- Kegunaan: Membantu admin tahu bahwa penghuni baru belum menerima info login otomatis sehingga admin bisa mengabari manual atau mengirim ulang.
- Manfaat & Dampak: Konteks `penyewa_id` mempercepat pengecekan nomor HP atau alamat email yang mungkin salah ketik saat pendaftaran.

**Catatan Baris Kritis**
- Baris 18 dan 27: Karena job ini di-dispatch langsung dari `AdminPenyewaService` tanpa listener `$afterCommit = true`, ia bergantung pada pengaturan koneksi queue `'after_commit' => env('QUEUE_AFTER_COMMIT', true)` di `config/queue.php` agar tidak diambil worker sebelum transaksi pembuatan user dan penyewa di `AdminPenyewaService` selesai commit.
