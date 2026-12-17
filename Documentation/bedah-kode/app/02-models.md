[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode klaster 02: Eloquent models (`app/Models/`)

Dokumen ini membedah 21 model Eloquent di folder `app/Models/` milik proyek Laravel 12 `asri-boarding-house`. Pembahasan berjalan dari baris pertama sampai baris terakhir pada tiap file, mencakup relasi tabel, accessor, local scope, lifecycle hook `booted()`, perhitungan harga sewa, mekanisme cache, serta titik-titik yang rawan bug saat proyek dikembangkan lebih lanjut.

---

## `app/Models/User.php` (289 baris)

**Konteks File**
Model `User` merepresentasikan seluruh akun di `asri-boarding-house`, baik pengelola kost (`admin`) maupun penghuni dan calon penghuni (`penyewa`). Kelas ini mewarisi `Authenticatable` milik Laravel untuk kebutuhan login, sesi, dan reset password, serta dipanggil luas dari middleware (`EnsureProfileIsComplete`, `EnsureTenantIsActive`), controller profil dan autentikasi (`ProfileController`, `ProfileCompletionController`, `DashboardRedirectController`), layanan redirect (`PortalRedirectResolver`), hingga template navigasi Blade.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Deklarasi kelas, trait, dan konstanta role
```php
<?php

namespace App\Models;

// use Illuminate\Contracts\Auth\MustVerifyEmail;
use Database\Factories\UserFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Database\Eloquent\SoftDeletes;

class User extends Authenticatable
{
    /** @use HasFactory<UserFactory> */
    use HasFactory, Notifiable, SoftDeletes;

    public const ROLE_PENYEWA = 'penyewa';
    public const ROLE_ADMIN = 'admin';
```
- Arti: Mendefinisikan model `User` di namespace `App\Models` dengan dukungan factory, pengiriman notifikasi, soft delete, dan dua konstanta peran pengguna.
- Fungsi: Laravel memuat trait `HasFactory` untuk pembuatan data uji, `Notifiable` agar `$user->notify(...)` bisa mengirim email atau notifikasi lain, serta `SoftDeletes` yang membuat `$user->delete()` mengisi kolom `deleted_at` alih-alih menghapus baris dari tabel `users`.
- Kegunaan: Membedakan hak akses antara pengelola (`ROLE_ADMIN`) dan penghuni atau calon penghuni (`ROLE_PENYEWA`) secara konsisten di controller, middleware, dan service seperti `PortalRedirectResolver`.
- Manfaat & Dampak: Menyimpan nilai role sebagai konstanta mencegah salah ketik string `'admin'` atau `'penyewa'` yang tersebar di banyak file. Jika `SoftDeletes` dicabut sembarangan, penghapusan akun akan langsung memutus histori tagihan, pembayaran, dan log audit yang masih merujuk `user_id`.

#### Baris 20-27: Lifecycle hook `booted()` saat akun dihapus
```php
    protected static function booted()
    {
        static::deleted(function ($user) {
            if ($user->penyewa) {
                $user->penyewa->update(['status' => 'nonaktif']);
            }
        });
    }
```
- Arti: Mendaftarkan callback otomatis yang jalan tiap kali sebuah record `User` selesai dihapus (termasuk soft delete).
- Fungsi: Eloquent memicu event `deleted` setelah baris user diberi timestamp `deleted_at`. Callback lalu mengecek apakah user punya record relasi `penyewa`; bila ada, kolom `status` di tabel `penyewa` langsung diperbarui menjadi `'nonaktif'`.
- Kegunaan: Menjaga sinkronisasi status hunian ketika akun penyewa dinonaktifkan atau dihapus dari sistem.
- Manfaat & Dampak: Admin atau proses otomatis tidak perlu selalu ingat menonaktifkan record `penyewa` secara terpisah saat menghapus `User`. Tanpa hook ini, data penyewa bisa tertinggal dengan status `'aktif'` walaupun akun pemiliknya sudah masuk daftar hapus, sehingga merusak angka okupansi kamar dan penagihan rutin.

#### Baris 29-71: Konfigurasi `$fillable`, `$hidden`, dan `casts()`
```php

    /**
     * The attributes that are mass assignable.
     *
     * @var list<string>
     */
    protected $fillable = [
        'nama',
        'email',
        'password',
        'no_hp',
        'nik',
        'nama_wali',
        'no_wali',
        'role',
        'foto',
        'is_active',
        'require_password_change',
    ];

    /**
     * The attributes that should be hidden for serialization.
     *
     * @var list<string>
     */
    protected $hidden = [
        'password',
        'remember_token',
    ];

    /**
     * Get the attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
            'require_password_change' => 'boolean',
        ];
    }
```
- Arti: Menentukan kolom mana yang boleh diisi massal lewat `create()` atau `update()`, kolom mana yang disembunyikan saat diubah ke array atau JSON, dan tipe data otomatis saat dibaca atau ditulis.
- Fungsi: `$fillable` membatasi mass assignment hanya pada 11 atribut terdaftar. `$hidden` menyaring `password` dan `remember_token` dari output `toArray()` atau respons API. Method `casts()` mengubah `email_verified_at` menjadi objek Carbon, otomatis meng-hash `password` saat diisi plain text, dan mengonversi `require_password_change` menjadi boolean.
- Kegunaan: Mendukung proses pendaftaran, pembaruan profil penyewa (NIK, nomor HP, data wali, foto), pembuatan akun oleh admin dengan paksaan ganti sandi pertama kali (`require_password_change`), dan proteksi respons JSON chat.
- Manfaat & Dampak: Cast `'password' => 'hashed'` mengurangi risiko sandi tersimpan mentah jika developer lupa memanggil `Hash::make()`. Di sisi lain, karena `role` dan `is_active` masuk ke `$fillable`, setiap controller wajib memakai `$request->validated()` dan tidak pernah melemparkan `$request->all()` langsung ke `User::update()` agar user tidak bisa menaikkan role dirinya sendiri menjadi admin.

#### Baris 73-103: Accessor nomor HP bersih dan relasi utama
```php
    /**
     * Accessor untuk mendapatkan nomor HP yang bersih dari awalan temporary (temp_).
     */
    public function getDisplayNoHpAttribute(): string
    {
        return ($this->no_hp && !str_starts_with($this->no_hp, 'temp_')) ? $this->no_hp : '';
    }

    /**
     * Relasi ke model Penyewa (hasOne).
     */
    public function penyewa(): \Illuminate\Database\Eloquent\Relations\HasOne
    {
        return $this->hasOne(Penyewa::class, 'user_id', 'id');
    }

    /**
     * Relasi ke model Reservasi (hasMany).
     */
    public function reservasi(): \Illuminate\Database\Eloquent\Relations\HasMany
    {
        return $this->hasMany(Reservasi::class, 'user_id');
    }

    /**
     * Relasi ke model ChatMessage (hasMany).
     */
    public function chatMessages(): \Illuminate\Database\Eloquent\Relations\HasMany
    {
        return $this->hasMany(ChatMessage::class, 'sender_id');
    }
```
- Arti: Menyediakan properti virtual `display_no_hp` serta tiga relasi Eloquent ke tabel `penyewa`, `reservasi`, dan `chat_messages`.
- Fungsi: Saat `$user->display_no_hp` diakses, Laravel memeriksa apakah `no_hp` terisi dan tidak diawali `temp_`; jika masih placeholder, nilainya dikembalikan sebagai string kosong. Relasi `penyewa()` mengikat satu user ke satu record hunian, sedangkan `reservasi()` dan `chatMessages()` mengambil daftar booking serta pesan chat yang dikirim user tersebut.
- Kegunaan: Akun hasil login Google OAuth awalnya diberi nomor HP sementara berawalan `temp_` untuk memenuhi constraint unik tabel sebelum user melengkapi profil. Accessor ini mencegah string `temp_...` muncul di input form atau halaman profil.
- Manfaat & Dampak: Tampilan form lengkapi profil tetap kosong dan bersih bagi pendaftar OAuth baru. Jika pengecekan `str_starts_with($this->no_hp, 'temp_')` dihapus, pengguna akan melihat teks placeholder acak di kolom nomor telepon mereka sendiri.

#### Baris 105-136: Menonaktifkan remember token dan alias atribut `name`
```php
    /**
     * Overrides remember token methods to disable it since database has no remember_token column.
     */
    public function getRememberToken()
    {
        return null;
    }

    public function setRememberToken($value)
    {
        // Do nothing
    }

    public function getRememberTokenName()
    {
        return '';
    }

    /**
     * Map 'name' attribute dynamically to 'nama' database column.
     */
    public function getNameAttribute(): string
    {
        return $this->nama ?? '';
    }

    public function setNameAttribute($value): void
    {
        $this->attributes['nama'] = $value;
    }
```
- Arti: Mematikan mekanisme "Remember Me" berbasis kolom database dan memetakan atribut `name` berbahasa Inggris ke kolom `nama` di tabel `users`.
- Fungsi: Tiga method `getRememberToken`, `setRememberToken`, dan `getRememberTokenName` meng-override bawaan `Authenticatable` agar Laravel tidak mencoba membaca atau meng-update kolom `remember_token` saat proses logout atau login. Sementara itu, `getNameAttribute` dan `setNameAttribute` meneruskan pembacaan maupun penulisan `$user->name` langsung ke kolom `nama`.
- Kegunaan: Skema tabel `users` di proyek ini memakai bahasa Indonesia (`nama`) dan sengaja tidak menyertakan kolom `remember_token`.
- Manfaat & Dampak: Tanpa override remember token, Laravel akan melempar `QueryException: Unknown column 'remember_token'` tiap kali user keluar dari akun. Alias `name` menjaga paket pihak ketiga atau template bawaan Laravel yang memanggil `$user->name` tetap jalan tanpa error.

#### Baris 138-153: Routing notifikasi reset password sesuai role
```php
    /**
     * Send the password reset notification.
     *
     * @param  string  $token
     * @return void
     */
    public function sendPasswordResetNotification($token): void
    {
        if ($this->role === self::ROLE_PENYEWA) {
            $this->notify(new \App\Notifications\PenyewaResetPasswordNotification($token));
        } elseif ($this->role === self::ROLE_ADMIN) {
            $this->notify(new \App\Notifications\AdminResetPasswordNotification($token));
        } else {
            $this->notify(new \Illuminate\Auth\Notifications\ResetPassword($token));
        }
    }
```
- Arti: Meng-override pengiriman email reset password Laravel supaya isi dan tautan email menyesuaikan role pemilik akun.
- Fungsi: Saat fitur lupa password dipicu, Laravel memanggil method ini dengan `$token` reset. Penyewa menerima `PenyewaResetPasswordNotification`, admin menerima `AdminResetPasswordNotification`, dan role lain di luar keduanya jatuh ke notifikasi bawaan framework.
- Kegunaan: Portal login admin dan penyewa punya halaman serta konteks email yang berbeda, sehingga tautan reset password harus diarahkan ke rute yang tepat.
- Manfaat & Dampak: Mencegah admin mendapat email berformat penyewa atau sebaliknya. Jika blok ini dihapus, semua pengguna menerima template reset bahasa Inggris standar Laravel yang rute atau branding-nya bisa tidak selaras dengan aplikasi.

#### Baris 155-173: Anonimisasi data sensitif dan soft delete (`anonymizeAndDelete`)
```php
    /**
     * Anonymize sensitive fields and soft-delete the user within a safe DB transaction.
     *
     * @return void
     * @throws \Exception
     */
    public function anonymizeAndDelete(): void
    {
        \Illuminate\Support\Facades\DB::transaction(function () {
            $timestamp = time();

            $this->update([
                'email' => substr($this->email, 0, 150) . '_deleted_' . $timestamp,
                'no_hp' => substr($this->no_hp ?? '', 0, 4) . '_deleted_' . substr($timestamp, -4),
                'nik'   => $this->nik ? substr($this->nik, 0, 4) . '_deleted_' . substr($timestamp, -4) : null,
            ]);
            $this->delete();
        });
    }
```
- Arti: Mengaburkan email, nomor HP, dan NIK lalu menghapus akun secara lunak di dalam satu transaksi database.
- Fungsi: Method ini membungkus operasi `update()` dan `delete()` ke dalam `DB::transaction`. Email dipotong maksimal 150 karakter lalu ditempeli `_deleted_{unix_timestamp}`; `no_hp` dan `nik` (bila ada) dipotong 4 karakter awal lalu ditambah `_deleted_` dan 4 digit terakhir timestamp, kemudian baris user di-soft-delete.
- Kegunaan: Dipanggil oleh `ProfileController::destroy()` saat user menghapus akunnya sendiri setelah lolos pengecekan `isDeletable()`.
- Manfaat & Dampak: Karena kolom unik (`email`, `no_hp`, `nik`) diubah nilainya sebelum soft delete, orang yang sama bisa mendaftar lagi di kemudian hari memakai email atau nomor HP yang sama tanpa terkena error duplicate entry, sekaligus menyamarkan data pribadi di tabel arsip. Membungkusnya dalam transaksi mencegah kondisi pincang di mana data sudah teranonimisasi tetapi `delete()` gagal, atau akun terhapus sementara email aslinya masih mengunci pendaftaran baru.

#### Baris 175-215: Pengecekan kelengkapan profil, tenant aktif, dan reservasi
```php
    /**
     * Pengecekan kelengkapan data profil penyewa.
     */
    public function isProfileComplete(): bool
    {
        return !empty($this->no_hp) &&
               !str_starts_with($this->no_hp, 'temp_') &&
               !empty($this->nik) &&
               !empty($this->nama_wali) &&
               !empty($this->no_wali);
    }

    /**
     * Cek apakah user adalah penyewa aktif.
     */
    public function isActiveTenant(): bool
    {
        return $this->penyewa && $this->penyewa->status === 'aktif';
    }

    /**
     * Mendapatkan reservasi pending terakhir milik user ini.
     * Mencegah domain leakage (kebocoran query) ke controller.
     */
    public function latestPendingReservasi(): ?Reservasi
    {
        return $this->reservasi()
            ->where('status', 'pending')
            ->latest()
            ->first();
    }

    /**
     * Cek apakah user memiliki reservasi aktif (pending, dp, lunas).
     */
    public function hasActiveReservations(): bool
    {
        return \App\Models\Reservasi::where('user_id', $this->id)
            ->whereIn('status', ['pending', 'dp', 'lunas'])
            ->exists();
    }
```
- Arti: Empat method domain untuk menjawab status akun user tanpa menyebar query ke controller dan middleware.
- Fungsi: `isProfileComplete()` memastikan `no_hp` terisi nyata (bukan `temp_`), ditambah `nik`, `nama_wali`, dan `no_wali`. `isActiveTenant()` mengecek keberadaan relasi `penyewa` dengan status `'aktif'`. `latestPendingReservasi()` mengambil satu reservasi terbaru yang masih `'pending'`, sedangkan `hasActiveReservations()` menjalankan query `EXISTS` pada tabel `reservasi` untuk status `'pending'`, `'dp'`, atau `'lunas'`.
- Kegunaan: Dipakai langsung oleh `EnsureProfileIsComplete`, `EnsureTenantIsActive`, `ProfileCompletionController`, `PortalRedirectResolver`, serta `PenyewaResetPasswordNotification`.
- Manfaat & Dampak: Aturan siapa yang dianggap punya profil lengkap atau berstatus penghuni aktif terkumpul di satu sumber kebenaran. Jika syarat profil berubah (misalnya foto KTP diwajibkan), perubahan cukup dilakukan di `isProfileComplete()` dan seluruh middleware otomatis ikut berubah.

#### Baris 217-259: Helper admin, booking berjalan, dan inisial avatar
```php
    /**
     * Cek apakah user adalah admin.
     */
    public function isAdmin(): bool
    {
        return $this->role === self::ROLE_ADMIN;
    }

    /**
     * Cek apakah user memiliki pembayaran reservasi yang sedang berjalan (pending atau dp saja).
     * Status 'dikonfirmasi'/'lunas' tidak dihitung karena berarti reservasi sudah selesai.
     */
    public function hasBookingInProgress(): bool
    {
        return $this->role === self::ROLE_PENYEWA 
            && !$this->isActiveTenant() 
            && $this->reservasi()->whereIn('status', ['pending', 'dp'])->exists();
    }

    /**
     * Mengambil data reservasi yang masih dalam proses pembayaran (pending/dp).
     */
    public function getLatestActiveReservasiAttribute()
    {
        return $this->reservasi()->whereIn('status', ['pending', 'dp'])->latest()->first();
    }

    /**
     * Menghasilkan inisial dari nama user secara aman.
     */
    public function getInitialsAttribute(): string
    {
        $name = trim($this->nama ?? $this->name ?? '');
        if (empty($name)) {
            return 'U';
        }
        $nameParts = explode(' ', $name);
        $initial = strtoupper(substr($nameParts[0], 0, 1));
        if (isset($nameParts[1]) && !empty($nameParts[1])) {
            $initial .= strtoupper(substr($nameParts[1], 0, 1));
        }
        return $initial;
    }
```
- Arti: Kumpulan method untuk mendeteksi admin, memeriksa apakah calon penyewa sedang menyelesaikan booking, mengambil reservasi berjalan terakhir, dan membentuk inisial 1 sampai 2 huruf dari nama.
- Fungsi: `isAdmin()` membandingkan kolom `role` dengan `ROLE_ADMIN`. `hasBookingInProgress()` bernilai `true` hanya untuk penyewa yang belum aktif tinggal tetapi memiliki reservasi `'pending'` atau `'dp'`. Accessor `latest_active_reservasi` mengambil objek reservasi terbaru pada dua status tersebut. `getInitialsAttribute()` memecah nama berdasarkan spasi dan mengambil huruf pertama kata pertama serta kata kedua, dengan fallback `'U'` jika nama kosong.
- Kegunaan: Dipakai di UI sidebar/topbar untuk avatar inisial saat user belum mengunggah foto profil, serta untuk menampilkan banner atau pintasan lanjut bayar bagi calon penghuni.
- Manfaat & Dampak: Logika pemotongan inisial tidak perlu ditulis ulang di banyak file Blade. Catatan kecilnya, `explode(' ', $name)` akan menghasilkan elemen kosong bila ada dua spasi berurutan di antara kata pertama dan kedua, sehingga nama seperti `"Budi  Santoso"` hanya menghasilkan inisial `"B"` karena `$nameParts[1]` bernilai `''`.

#### Baris 261-289: Penentuan rute dashboard dan kelayakan hapus mandiri
```php
    /**
     * Mendapatkan nama rute dashboard yang sesuai berdasarkan role dan status tenant.
     */
    public function getDashboardRouteName(): string
    {
        if ($this->isAdmin()) {
            return 'admin.dashboard';
        }

        if ($this->role === self::ROLE_PENYEWA) {
            return $this->isActiveTenant() 
                ? 'penyewa.dashboard' 
                : 'penyewa.reservasi.dashboard';
        }

        return 'landing.index';
    }

    /**
     * Mengecek apakah akun user layak untuk dihapus secara mandiri.
     */
    public function isDeletable(): bool
    {
        return !$this->penyewa()->exists() && !$this->reservasi()->exists();
    }
}


```
- Arti: Menentukan nama route dashboard tujuan setelah login atau klik logo, serta memeriksa apakah akun boleh dihapus sendiri oleh pengguna.
- Fungsi: `getDashboardRouteName()` mengarahkan admin ke `admin.dashboard`, penyewa aktif ke `penyewa.dashboard`, calon penyewa ke `penyewa.reservasi.dashboard`, dan role tak dikenal ke `landing.index`. `isDeletable()` menjalankan dua query `EXISTS` untuk memastikan user belum pernah punya record di tabel `penyewa` maupun `reservasi`. Baris 287-289 hanya baris kosong penutup file.
- Kegunaan: Dipanggil `DashboardRedirectController`, `ProfileCompletionController`, `admin-sidebar.blade.php`, serta `ProfileController` (untuk menampilkan atau memblokir tombol hapus akun).
- Manfaat & Dampak: Menyatukan aturan redirect dashboard mencegah calon penyewa terlempar ke halaman penghuni aktif dan terkena loop redirect middleware. Guard `isDeletable()` melindungi integritas catatan transaksi karena akun yang sudah pernah melakukan reservasi atau tercatat sebagai penghuni tidak boleh dihapus mandiri dari halaman profil.

**Catatan Baris Kritis**
- Baris 22-26: Event `static::deleted` hanya mengecek `$user->penyewa` tanpa mengambil relasi yang sudah di-soft-delete, dan mengubah status jadi `'nonaktif'`; jika user di-restore di kemudian hari, status `penyewa` tidak otomatis kembali aktif.
- Baris 35-47: Kolom `role` dan `is_active` berada di `$fillable`; semua controller yang menerima input profil user wajib menjaga validasi ketat agar tidak terjadi privilege escalation lewat mass assignment.
- Baris 161-173: Pada `anonymizeAndDelete()`, pemotongan `substr($this->no_hp ?? '', 0, 4) . '_deleted_' . substr($timestamp, -4)` memang menjaga panjang kolom tetap pendek (maksimal 17 karakter), tetapi memakai hanya 4 digit belakang timestamp membuat ada celah bentrok unik bila nomor berawalan sama (seperti `0812`) dihapus pada detik yang 4 digit akhirnya kebetulan identik.
- Baris 282-285: `isDeletable()` menggunakan `$this->penyewa()->exists()` dan `$this->reservasi()->exists()` tanpa `withTrashed()`; jika histori `penyewa` atau `reservasi` user sebelumnya sudah di-soft-delete oleh admin, `isDeletable()` akan mengembalikan `true` sehingga user bisa menghapus akunnya sendiri walau catatan arsipnya masih ada.

---

## `app/Models/Kamar.php` (186 baris)

**Konteks File**
Model `Kamar` mengelola seluruh unit kamar kost di tabel `kamar`, mulai dari spesifikasi fisik, relasi fasilitas, ketersediaan penghuni aktif, sampai perhitungan harga sewa, diskon promo, dan nominal minimal DP. File ini dipakai di halaman katalog publik (`LandingController`, `landing/show.blade.php`), panel manajemen kamar admin (`Admin\KamarController`), alur pemesanan kamar (`Penyewa\ReservasiController`, `SnapTokenController`), serta observer audit (`KamarObserver`).

### Bedah Per Baris / Blok Kode

#### Baris 1-34: Deklarasi model, `$table`, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\HasOne;
use Illuminate\Database\Eloquent\SoftDeletes;
use InvalidArgumentException;

class Kamar extends Model
{
    use HasFactory, SoftDeletes;

    protected $table = 'kamar';

    protected $fillable = [
        'nomor_kamar',
        'lantai',
        'tipe',
        'luas_m2',
        'harga_bulan',
        'deskripsi',
        'foto',
        'status',
    ];

    protected $casts = [
        'harga_bulan' => 'integer',
        'luas_m2' => 'float',
        'lantai' => 'integer',
    ];
```
- Arti: Menghubungkan model `Kamar` ke tabel tunggal `kamar` dengan dukungan soft delete, daftar kolom mass assignment, dan konversi tipe numerik otomatis.
- Fungsi: Laravel secara default mencari tabel jamak `kamars`, sehingga `$table = 'kamar'` memaksanya menunjuk ke nama tabel bahasa Indonesia. `$casts` memastikan `harga_bulan` dan `lantai` selalu berupa integer, sementara `luas_m2` berupa float untuk mendukung ukuran pecahan seperti `12.5`.
- Kegunaan: Menyimpan data inti setiap kamar (nomor kamar, lantai, tipe seperti VIP/Deluxe/Standar, luas, tarif bulanan, foto, status `tersedia`/`terisi`/`perbaikan`).
- Manfaat & Dampak: Penggunaan `SoftDeletes` menjaga agar laporan keuangan, data penyewa lama, dan reservasi terdahulu tetap bisa menampilkan nomor kamar walau unit tersebut sudah dihapus dari daftar aktif. Casting numerik juga menghindari error tipe ketat saat angka dipakai dalam operasi aritmatika harga.

#### Baris 36-74: Relasi fasilitas, penyewa, dan reservasi
```php
    /**
     * Relasi Many-to-Many ke tabel fasilitas.
     */
    public function fasilitas(): BelongsToMany
    {
        return $this->belongsToMany(Fasilitas::class, 'kamar_fasilitas', 'kamar_id', 'fasilitas_id');
    }

    /**
     * Relasi ke model Penyewa (hasOne) yang berstatus aktif.
     */
    public function penyewaAktif(): HasOne
    {
        return $this->hasOne(Penyewa::class, 'kamar_id', 'id')->where('status', 'aktif');
    }

    /**
     * Relasi ke model Reservasi (hasMany).
     */
    public function reservasi(): HasMany
    {
        return $this->hasMany(Reservasi::class, 'kamar_id');
    }

    /**
     * Relasi ke model Penyewa (hasMany).
     */
    public function penyewa(): HasMany
    {
        return $this->hasMany(Penyewa::class, 'kamar_id');
    }

    /**
     * Relasi ke model Reservasi (hasMany) yang aktif.
     */
    public function reservasiAktif(): HasMany
    {
        return $this->hasMany(Reservasi::class, 'kamar_id')->where('status', '!=', 'batal');
    }
```
- Arti: Mendefinisikan lima jalur relasi dari satu unit kamar ke fasilitas yang tersedia di dalamnya, penghuni saat ini, seluruh histori penghuni, dan daftar reservasinya.
- Fungsi: `fasilitas()` menghubungkan tabel `kamar` dan `fasilitas` lewat pivot `kamar_fasilitas`. `penyewaAktif()` membatasi relasi `hasOne` hanya ke penghuni berstatus `'aktif'`, sedangkan `penyewa()` menarik seluruh riwayat penghuni kamar. `reservasi()` menarik semua booking dan `reservasiAktif()` menyaring yang statusnya bukan `'batal'`.
- Kegunaan: Memuat badge fasilitas di halaman detail kamar publik, menampilkan nama penghuni aktif di tabel kamar admin, serta mencegah penghapusan kamar yang masih terkait reservasi berjalan.
- Manfaat & Dampak: Memisahkan `penyewaAktif()` dari `penyewa()` memungkinkan eager loading `Kamar::with('penyewaAktif.user')` yang jauh lebih ringan dibanding memuat seluruh sejarah penyewa lama.

#### Baris 76-88: Scope filter status dan soft delete (`scopeFilterStatus`)
```php
    /**
     * Local query scope to filter rooms by status and soft delete state.
     */
    public function scopeFilterStatus($query, ?string $status)
    {
        if ($status === 'deleted') {
            return $query->onlyTrashed();
        }
        if ($status) {
            return $query->where('status', $status);
        }
        return $query->withoutTrashed();
    }
```
- Arti: Menyaring query `Kamar` berdasarkan tab filter di halaman admin, termasuk melihat kamar yang sudah masuk tempat sampah.
- Fungsi: Jika parameter `$status` bernilai `'deleted'`, Eloquent mengubah query menjadi `onlyTrashed()`. Jika `$status` berisi string lain (seperti `'tersedia'`, `'terisi'`, `'perbaikan'`), query menambahkan klausa `WHERE status = ?`. Jika kosong atau null, query secara eksplisit hanya menampilkan kamar yang belum di-soft-delete.
- Kegunaan: Dipanggil langsung oleh `Admin\KamarController` pada baris 26 dan 62 saat admin berpindah tab filter kamar.
- Manfaat & Dampak: Logika pemilihan data aktif vs arsip terhapus terpusat di model sehingga tidak diulang di berbagai method controller.

#### Baris 90-132: Mesin kalkulasi harga dasar, harga promo, dan minimal DP
```php
    /**
     * Hitung harga dasar sewa tanpa diskon (Single Responsibility & DRY).
     */
    public function kalkulasiHargaDasar(string $tipeSewa, int $durasi): float
    {
        if ($durasi <= 0) {
            throw new InvalidArgumentException("Durasi sewa harus lebih besar dari nol.");
        }

        return match ($tipeSewa) {
            'harian'   => ($this->harga_bulan / 30) * $durasi,
            'mingguan' => ($this->harga_bulan / 4) * $durasi,
            'bulanan'  => (float) ($this->harga_bulan * $durasi),
            default    => (float) ($this->harga_bulan * $durasi),
        };
    }

    /**
     * Hitung total harga berdasarkan tipe sewa dan durasi (termasuk diskon promo).
     */
    public function kalkulasiHargaSewa(string $tipeSewa, int $durasi, ?float $overrideDiscount = null): float
    {
        $hargaDasar = $this->kalkulasiHargaDasar($tipeSewa, $durasi);

        $discount = $overrideDiscount ?? Setting::getDiscountForDuration($tipeSewa, $durasi);
        if ($discount > 0) {
            $hargaDasar *= (1 - ($discount / 100));
        }

        return (float) ceil($hargaDasar);
    }

    /**
     * Hitung nominal minimal DP (default 30% dari total harga).
     */
    public function kalkulasiMinimalDp(float $totalHarga): float
    {
        if ($totalHarga <= 0) {
            return 0.0;
        }
        $persentaseDp = config('reservasi.dp_percentage', 0.30);
        return (float) ceil($totalHarga * $persentaseDp);
    }
```
- Arti: Tiga method perhitungan finansial untuk menentukan harga sewa sebelum diskon, harga akhir setelah diskon promo, dan nominal minimal uang muka (DP).
- Fungsi: `kalkulasiHargaDasar()` memvalidasi `$durasi > 0` (jika nol atau negatif langsung melempar `InvalidArgumentException`), lalu membagi `harga_bulan` dengan `30` untuk sewa harian, `4` untuk mingguan, atau langsung mengali `$durasi` untuk bulanan. `kalkulasiHargaSewa()` memanggil harga dasar, menerapkan persentase diskon dari parameter `$overrideDiscount` atau dari `Setting::getDiscountForDuration()`, lalu membulatkan hasil ke atas dengan `ceil()`. `kalkulasiMinimalDp()` mengalikan total harga dengan `config('reservasi.dp_percentage', 0.30)` dan membulatkannya ke atas dengan `ceil()`.
- Kegunaan: Menjadi sumber perhitungan tunggal yang dipakai pada halaman detail kamar publik, form reservasi, pembuatan Midtrans Snap Token, dan verifikasi total tagihan di sisi server.
- Manfaat & Dampak: Pemusatan rumus di model menjamin angka yang tampil di browser calon penyewa sama persis dengan nominal yang dikirim ke Midtrans. Pemakaian `ceil()` menghilangkan angka desimal rupiah yang ditolak oleh gateway pembayaran Midtrans (IDR harus bilangan bulat).

#### Baris 134-152: Accessor URL foto kamar dengan fallback non-blocking
```php
    /**
     * Get the room's photo URL with safe fallback image handling (non-blocking I/O).
     */
    public function getFotoUrlAttribute(): string
    {
        if (!empty($this->foto)) {
            return asset('storage/' . $this->foto);
        }

        $fallbackImages = config('reservasi.fallback_images', [
            'vip' => 'https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=600&q=80',
            'deluxe' => 'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=600&q=80',
            'standar' => 'https://images.unsplash.com/photo-1598928506311-c55ded91a20c?auto=format&fit=crop&w=600&q=80'
        ]);

        $tipeLower = strtolower($this->tipe ?? 'standar');

        return $fallbackImages[$tipeLower] ?? $fallbackImages['standar'] ?? 'https://images.unsplash.com/photo-1522771739844-6a9f6d5f14af?auto=format&fit=crop&w=600&q=80';
    }
```
- Arti: Menghasilkan URL foto kamar lokal bila sudah diunggah, atau gambar bawaan sesuai tipe kamar bila kolom `foto` kosong.
- Fungsi: Jika `$this->foto` tidak kosong, accessor langsung mengembalikan `asset('storage/' . $this->foto)` tanpa mengecek fisik file ke disk. Bila kosong, ia membaca daftar URL fallback dari `config/reservasi.php` berdasarkan huruf kecil kolom `tipe`, dengan cadangan berlapis ke tipe `'standar'` dan URL statis terakhir.
- Kegunaan: Dipakai di kartu daftar kamar pada landing page, halaman detail kamar, dan tabel kamar admin.
- Manfaat & Dampak: Sengaja menghindari `Storage::exists()` atau `file_exists()` di dalam loop daftar 32 kamar karena operasi disk berulang memperlambat render halaman. Namun konsekuensinya, jika file foto terhapus manual dari folder `storage/app/public` sementara kolom `foto` di database masih terisi, URL yang dihasilkan tetap mengarah ke gambar broken.

#### Baris 154-186: Accessor daftar paket promo kamar (`promo_packages`)
```php
    /**
     * Mendapatkan daftar paket promo yang sudah terhitung harganya.
     */
    public function getPromoPackagesAttribute(): array
    {
        $packages = [];
        for ($i = 1; $i <= 3; $i++) {
            $type = Setting::get("promo_pkg{$i}_type", 'bulanan');
            $duration = (int) Setting::get("promo_pkg{$i}_duration");

            if ($duration <= 0) {
                continue;
            }

            $originalPrice = $this->kalkulasiHargaDasar($type, $duration);
            $discount = (float) Setting::get("promo_pkg{$i}_discount");

            $packages[] = [
                'name' => Setting::get("promo_pkg{$i}_name"),
                'type' => $type,
                'duration' => $duration,
                'discount' => $discount,
                'desc' => Setting::get("promo_pkg{$i}_desc"),
                'original_price' => (float) ceil($originalPrice),
                'promo_price' => $this->kalkulasiHargaSewa($type, $duration, $discount),
            ];
        }
        return $packages;
    }
}


// Room Availability Scope: Kamar lifecycle status transitions (Tersedia, Terisi, Perbaikan).
```
- Arti: Membangun daftar hingga tiga paket promo siap tampil lengkap dengan harga coret dan harga setelah diskon untuk kamar bersangkutan.
- Fungsi: Melakukan perulangan `$i` dari 1 sampai 3 untuk membaca pengaturan flat `promo_pkg{1..3}_*` lewat `Setting::get()`. Paket dengan durasi `<= 0` dilewati. Setiap paket yang valid dihitung `original_price` (dibulatkan ke atas) dan `promo_price` dengan memanggil `kalkulasiHargaSewa()` sambil menyuntikkan `$discount` secara eksplisit. Baris 186 adalah komentar dokumentasi di akhir file.
- Kegunaan: Dipakai langsung oleh `resources/views/landing/show.blade.php` pada baris 110 (`@foreach($kamar->promo_packages as $pkg)`) untuk menampilkan kartu pilihan paket hemat (misalnya bulanan, triwulan diskon 5%, tahunan diskon 8.33%).
- Manfaat & Dampak: Karena `Setting::get()` memakai request cache statis, pemanggilan berulang dalam loop 3 iterasi tidak memicu query database baru setelah iterasi awal. Mengoper `$discount` ke parameter `$overrideDiscount` juga mencegah lookup diskon dua kali.

**Catatan Baris Kritis**
- Baris 93-120: Seluruh kalkulasi harga sewa (`kalkulasiHargaDasar` dan `kalkulasiHargaSewa`) menentukan uang yang ditagihkan ke penyewa dan dikirim ke Midtrans. Perubahan pembagi harian (`/ 30`) atau mingguan (`/ 4`), ataupun penghapusan `ceil()`, langsung mengubah nominal transaksi dan bisa memicu penolakan payload Midtrans bila muncul angka pecahan.
- Baris 114-117: Tidak ada batas atas (cap `<= 100`) pada `$discount`; jika admin keliru mengisi angka diskon di atas 100 pada halaman setting, `$hargaDasar` bisa menjadi negatif.
- Baris 139-141: `getFotoUrlAttribute()` tidak memvalidasi apakah `$this->foto` adalah URL penuh (`https://...`); berbeda dengan `Gallery`, bila seseorang mengisi URL eksternal ke kolom `foto` kamar, `asset('storage/' . $this->foto)` akan menghasilkan URL rusak.

---

## `app/Models/Fasilitas.php` (62 baris)

**Konteks File**
Model `Fasilitas` mewakili master data fasilitas kamar seperti Wi-Fi, AC, kamar mandi dalam, atau kasur yang tersimpan di tabel `fasilitas`. Model ini berelasi many-to-many dengan `Kamar` lewat tabel pivot `kamar_fasilitas`, dikelola oleh admin pada menu master fasilitas, dan ditampilkan ke calon penyewa di landing page serta detail kamar.

### Bedah Per Baris / Blok Kode

#### Baris 1-26: Deklarasi kelas, penonaktifan timestamp otomatis, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Fasilitas extends Model
{
    use HasFactory;

    protected $table = 'fasilitas';

    public $timestamps = false; // Hanya menggunakan created_at yang didefinisikan secara manual

    protected $fillable = [
        'nama',
        'ikon',
        'deskripsi',
        'is_active',
    ];

    protected $casts = [
        'is_active' => 'boolean',
    ];
```
- Arti: Menghubungkan model ke tabel `fasilitas` tanpa pengelolaan kolom `created_at`/`updated_at` otomatis oleh Eloquent.
- Fungsi: Menetapkan `public $timestamps = false;` agar Laravel tidak menyisipkan `updated_at` saat `INSERT` atau `UPDATE`. Kolom `nama`, `ikon`, `deskripsi`, dan `is_active` dibuka untuk mass assignment, dengan `is_active` dikonversi otomatis ke tipe boolean.
- Kegunaan: Menyimpan katalog fasilitas yang bisa dicentang ketika admin menambah atau mengedit unit kamar.
- Manfaat & Dampak: Karena skema tabel `fasilitas` tidak memiliki `updated_at`, menghapus baris `$timestamps = false` akan langsung menimbulkan error SQL setiap kali admin membuat atau mengubah fasilitas.

#### Baris 28-42: Relasi ke kamar dan scope aktif
```php
    /**
     * Relasi Many-to-Many ke tabel kamar.
     */
    public function kamar(): BelongsToMany
    {
        return $this->belongsToMany(Kamar::class, 'kamar_fasilitas', 'fasilitas_id', 'kamar_id');
    }

    /**
     * Local query scope untuk menyaring fasilitas yang aktif.
     */
    public function scopeAktif($query)
    {
        return $query->where('is_active', true);
    }
```
- Arti: Mendefinisikan relasi balik dari fasilitas ke daftar kamar pemakainya serta filter cepat untuk fasilitas aktif.
- Fungsi: `kamar()` menghubungkan `fasilitas_id` dengan `kamar_id` melalui tabel perantara `kamar_fasilitas`. `scopeAktif()` menambahkan kondisi `WHERE is_active = 1` ketika dipanggil lewat `Fasilitas::aktif()->get()`.
- Kegunaan: Digunakan untuk menghitung berapa kamar yang memakai fasilitas tertentu di panel admin dan menampilkan hanya fasilitas aktif di pilihan form atau halaman depan.
- Manfaat & Dampak: Scope `aktif()` menghindari duplikasi kondisi `where('is_active', true)` di berbagai controller.

#### Baris 44-62: Accessor pemetaan nama ikon menjadi emoji
```php
    /**
     * Get emoji representation of the facility icon name.
     */
    public function getEmojiAttribute(): string
    {
        $map = [
            'wifi' => '📶',
            'snowflake' => '❄️',
            'bath' => '🛁',
            'bed' => '🛏️',
            'door-closed' => '🚪',
            'shower' => '🚿',
            'bolt' => '⚡',
            'desktop' => '🖥️',
        ];

        return $map[strtolower($this->ikon)] ?? '🏠';
    }
}
```
- Arti: Menerjemahkan nama ikon berbasis teks (seperti `'wifi'` atau `'snowflake'`) menjadi simbol emoji untuk tampilan cepat.
- Fungsi: Mengubah nilai `$this->ikon` menjadi huruf kecil lalu mencocokkannya dengan array asosiatif `$map`; bila nama ikon tidak terdaftar, mengembalikan emoji rumah sebagai cadangan.
- Kegunaan: Memberi representasi visual ringan pada daftar fasilitas tanpa harus memuat library SVG tambahan di tempat tertentu.
- Manfaat & Dampak: Memusatkan peta ikon di model menjaga ikon tampil seragam antara halaman admin dan halaman publik.

**Catatan Baris Kritis**
- Baris 60: Pemanggilan `strtolower($this->ikon)` tidak memberi nilai default string kosong (`$this->ikon ?? ''`). Di PHP 8.1 ke atas, jika ada baris fasilitas yang kolom `ikon`-nya bernilai `null`, baris ini akan memicu deprecation warning `Passing null to parameter #1 ($string) of type string is deprecated`.

---

## `app/Models/Penyewa.php` (175 baris)

**Konteks File**
Model `Penyewa` mencatat kontrak hunian aktif maupun riwayat penghuni yang sudah keluar pada tabel `penyewa`. Model ini menjadi penghubung utama antara akun `User`, unit `Kamar`, riwayat `Reservasi`, penagihan bulanan `Tagihan`, dan tiket `Keluhan`, serta dipakai langsung oleh `BillingService`, `PenyewaObserver`, dan controller manajemen penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-40: Deklarasi kelas, `SoftDeletes`, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;

class Penyewa extends Model
{
    use HasFactory, SoftDeletes;

    protected $table = 'penyewa';

    protected $fillable = [
        'user_id',
        'kamar_id',
        'harga_sewa',
        'nik',
        'tanggal_masuk',
        'tanggal_keluar',
        'tanggal_keluar_seharusnya',
        'status',
        'tanggal_billing',
        'tipe_sewa',
        'durasi',
        'deposit',
        'no_wali',
        'nama_wali',
        'catatan',
    ];

    protected $casts = [
        'tanggal_masuk' => 'date',
        'tanggal_keluar' => 'date',
        'tanggal_keluar_seharusnya' => 'date',
        'harga_sewa' => 'decimal:2',
    ];
```
- Arti: Menghubungkan model ke tabel `penyewa` dengan soft delete, 15 kolom yang boleh diisi massal, serta konversi tanggal dan desimal.
- Fungsi: Tiga kolom tanggal (`tanggal_masuk`, `tanggal_keluar`, `tanggal_keluar_seharusnya`) otomatis di-parse menjadi objek `Carbon`, sedangkan `harga_sewa` diformat dengan dua angka di belakang koma.
- Kegunaan: Menyimpan data kontrak penghuni termasuk snapshot `harga_sewa`, jadwal `tanggal_billing`, tipe dan durasi sewa, deposit, hingga kontak wali darurat.
- Manfaat & Dampak: Menyimpan `harga_sewa` langsung di tabel `penyewa` (bukan selalu mengambil dari `kamar.harga_bulan`) membuat tarif penyewa lama tidak ikut berubah mendadak ketika admin menaikkan harga katalog kamar.

#### Baris 42-80: Relasi `user`, `kamar` (dengan `withTrashed`), `keluhan`, `tagihan`, dan `reservasi`
```php
    /**
     * Relasi ke model User (belongsTo).
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class, 'user_id', 'id')->withTrashed();
    }

    /**
     * Relasi ke model Kamar (belongsTo).
     */
    public function kamar(): BelongsTo
    {
        return $this->belongsTo(Kamar::class, 'kamar_id', 'id')->withTrashed();
    }

    /**
     * Relasi ke model Keluhan (hasMany).
     */
    public function keluhan(): HasMany
    {
        return $this->hasMany(Keluhan::class, 'penyewa_id', 'id');
    }

    /**
     * Relasi ke model Tagihan (hasMany).
     */
    public function tagihan(): HasMany
    {
        return $this->hasMany(Tagihan::class, 'penyewa_id', 'id');
    }

    /**
     * Relasi ke model Reservasi (hasMany).
     */
    public function reservasi(): HasMany
    {
        return $this->hasMany(Reservasi::class, 'penyewa_id', 'id');
    }
```
- Arti: Mengikat data penyewa ke induk `User` dan `Kamar` (termasuk yang sudah di-soft-delete), serta ke daftar `Keluhan`, `Tagihan`, dan `Reservasi` miliknya.
- Fungsi: Penggunaan `->withTrashed()` pada `user()` dan `kamar()` menyuruh Eloquent mengabaikan filter `deleted_at IS NULL` saat memuat relasi induk. Tiga relasi `hasMany` lainnya menggunakan `penyewa_id` sebagai foreign key.
- Kegunaan: Menampilkan nama penyewa dan nomor kamar pada laporan tagihan, histori keluhan, serta halaman arsip penyewa nonaktif.
- Manfaat & Dampak: Tanpa `withTrashed()`, halaman detail tagihan atau laporan keuangan akan melempar error `Attempt to read property "nama" on null` setiap kali akun user atau unit kamar yang bersangkutan sudah dihapus secara lunak.

#### Baris 82-119: Deteksi cakupan kontrak aktif (`hasActiveFullPayment` dan `hasActiveCoveredContract`)
```php
    /**
     * Cek apakah penyewa memiliki kontrak Full Payment aktif yang mencakup tanggal tertentu.
     */
    public function hasActiveFullPayment(?string $targetDate = null): bool
    {
        $checkDate = $targetDate 
            ? \Illuminate\Support\Carbon::parse($targetDate)->toDateString() 
            : \Illuminate\Support\Carbon::today()->toDateString();

        return $this->reservasi()
            ->where('is_dp', false)
            ->whereIn('status', ['lunas', 'dikonfirmasi'])
            ->whereDate('tanggal_selesai', '>', $checkDate)
            ->exists();
    }

    /**
     * Cek apakah tanggal tagihan masih tercakup oleh kontrak reservasi aktif
     * (Full Payment maupun kontrak DP multi-bulan yang sisa 70%-nya sudah ditagihkan di awal).
     */
    public function hasActiveCoveredContract(?string $targetDate = null): bool
    {
        $checkDate = $targetDate
            ? \Illuminate\Support\Carbon::parse($targetDate)->toDateString()
            : \Illuminate\Support\Carbon::today()->toDateString();

        return $this->reservasi()
            ->whereIn('status', ['lunas', 'dikonfirmasi'])
            ->whereDate('tanggal_selesai', '>', $checkDate)
            ->where(function ($query) {
                $query->where('is_dp', false)
                    ->orWhere(function ($q) {
                        $q->where('is_dp', true)
                            ->where('durasi', '>', 1);
                    });
            })
            ->exists();
    }
```
- Arti: Mengecek apakah tanggal tertentu masih berada dalam periode kontrak reservasi yang sudah dilunasi atau ditagih sekaligus di awal.
- Fungsi: Kedua method menormalkan `$targetDate` (atau hari ini jika null) menjadi format `YYYY-MM-DD`, lalu menjalankan query `EXISTS` ke relasi `reservasi()`. `hasActiveFullPayment()` mencari reservasi non-DP (`is_dp = false`) yang berstatus `'lunas'` atau `'dikonfirmasi'` dan `tanggal_selesai > $checkDate`. `hasActiveCoveredContract()` memperluas pengecekan itu dengan memasukkan kontrak DP multi-bulan (`is_dp = true` dan `durasi > 1`).
- Kegunaan: `hasActiveCoveredContract()` dipanggil oleh `BillingService` (baris 51) sebelum menerbitkan tagihan bulanan otomatis; jika hasilnya `true`, penagihan bulan tersebut dilewati.
- Manfaat & Dampak: Mencegah bug fatal berupa tagihan ganda bagi penyewa yang sudah bayar paket 3 bulan atau 12 bulan lunas, maupun penyewa DP multi-bulan yang sisa 70% pelunasannya sudah dibuatkan tagihan terpisah sejak awal check-in.

#### Baris 121-157: Accessor status Full Payment, overdue, dan format durasi
```php
    /**
     * Accessor untuk mengecek status apakah penyewa terikat skema Full Payment
     */
    public function getIsFullPaymentAttribute(): bool
    {
        return $this->hasActiveFullPayment();
    }

    /**
     * Accessor untuk mengecek apakah masa sewa penyewa aktif sudah overdue.
     */
    public function getIsOverdueAttribute(): bool
    {
        if ($this->status !== 'aktif' || !$this->tanggal_keluar_seharusnya) {
            return false;
        }

        return \Illuminate\Support\Carbon::parse($this->tanggal_keluar_seharusnya)->isPast();
    }

    /**
     * Accessor untuk memformat durasi sewa secara terpusat.
     */
    public function getDurasiFormattedAttribute(): string
    {
        if (!$this->durasi) {
            return '-';
        }

        $satuan = match ($this->tipe_sewa) {
            'harian' => 'hari',
            'mingguan' => 'minggu',
            default => 'bln',
        };

        return "{$this->durasi} {$satuan}";
    }
```
- Arti: Tiga atribut virtual untuk tampilan UI admin dan portal penyewa: status skema lunas penuh, penanda lewat batas masa sewa, dan teks durasi berformat rapi.
- Fungsi: `getIsFullPaymentAttribute()` membungkus `hasActiveFullPayment()` agar bisa diakses sebagai `$penyewa->is_full_payment`. `getIsOverdueAttribute()` mengecek apakah penyewa masih berstatus `'aktif'` sekaligus tanggal `tanggal_keluar_seharusnya` sudah lewat. `getDurasiFormattedAttribute()` menggabungkan angka `durasi` dengan satuan `'hari'`, `'minggu'`, atau `'bln'`.
- Kegunaan: Menampilkan badge "Full Payment", peringatan masa sewa habis (overdue), serta label seperti `"3 bln"` atau `"14 hari"` di daftar penyewa.
- Manfaat & Dampak: Format durasi dan perhitungan overdue konsisten di seluruh halaman Blade. Satu hal yang perlu diperhatikan saat memakai `$penyewa->is_full_payment` di dalam tabel berisi banyak baris: karena memanggil query `exists()` di belakang layar, penggunaannya di dalam loop tanpa optimasi dapat memicu N+1 query.

#### Baris 159-175: Scope filter status penyewa (`scopeFilterStatus`)
```php
    /**
     * Local query scope to filter tenants by status and soft delete state.
     */
    public function scopeFilterStatus($query, ?string $status)
    {
        if ($status === 'deleted') {
            return $query->onlyTrashed();
        }
        if ($status) {
            return $query->where('status', $status);
        }
        return $query->withoutTrashed();
    }
}


// Relation Mapping: Penyewa maintains strict 1:1 binding with User and 1:N with Tagihan & Reservasi.
```
- Arti: Menyaring daftar penyewa di panel admin menurut status hunian atau kondisi soft delete.
- Fungsi: Sama seperti pola di `Kamar`, nilai `'deleted'` menampilkan data yang sudah masuk trash (`onlyTrashed()`), nilai status lain (seperti `'aktif'` atau `'nonaktif'`) disaring ke kolom `status`, dan tanpa filter hanya menampilkan record aktif yang belum di-soft-delete. Baris 175 adalah komentar penutup file.
- Kegunaan: Dipakai di daftar penyewa admin agar pengelola mudah memilah penghuni aktif, mantan penghuni, dan data di kotak sampah.
- Manfaat & Dampak: Memastikan perilaku filter tab di halaman Kamar, Penyewa, dan Reservasi seragam dan gampang dipelihara.

**Catatan Baris Kritis**
- Baris 102-119: `hasActiveCoveredContract()` menjadi benteng utama pencegah double billing di `BillingService`. Jika perbandingan `whereDate('tanggal_selesai', '>', $checkDate)` atau kondisi `is_dp = true AND durasi > 1` diubah keliru, scheduler tagihan bisa menerbitkan invoice bulanan dobel untuk penyewa paket jangka panjang.
- Baris 124-127: Accessor `is_full_payment` menjalankan query database setiap kali dibaca; hindari memanggilnya secara berulang di dalam loop besar tanpa caching atau agregasi query.
- Baris 138: `Carbon::parse($this->tanggal_keluar_seharusnya)->isPast()` mengecek terhadap jam detik saat ini (`now()`), padahal kolom bertipe `date` di-parse pada jam `00:00:00`. Akibatnya, tepat pada hari H tanggal keluar (sejak pukul 00:00:01), penyewa langsung dianggap `is_overdue = true` sebelum hari tersebut benar-benar berakhir.

---

## `app/Models/Reservasi.php` (175 baris)

**Konteks File**
Model `Reservasi` mewakili transaksi pemesanan kamar online maupun manual pada tabel `reservasi`, mulai dari pengajuan booking (`pending`), pembayaran uang muka (`dp`), pelunasan (`lunas`), konfirmasi check-in menjadi penghuni (`dikonfirmasi`), sampai pembatalan (`batal`). Model ini berinteraksi erat dengan `Penyewa\ReservasiController`, `Api\SnapTokenController`, `Api\MidtransReservasiCallbackController`, dan `Api\ChatController` untuk urusan anti-double-booking, pembayaran Midtrans, serta ruang chat reservasi.

### Bedah Per Baris / Blok Kode

#### Baris 1-49: Deklarasi model, `SoftDeletes`, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\HasOne;
use Illuminate\Database\Eloquent\SoftDeletes;

class Reservasi extends Model
{
    use HasFactory, SoftDeletes;

    protected $table = 'reservasi';

    protected $fillable = [
        'user_id',
        'kamar_id',
        'dikonfirmasi_oleh',
        'penyewa_id',
        'tipe_sewa',
        'tanggal_mulai',
        'tanggal_selesai',
        'durasi',
        'total_harga',
        'status',
        'metode_pembayaran',
        'is_dp',
        'nominal_dp',
        'nominal_sisa',
        'snap_token',
        'order_id',
        'transaction_id',
        'catatan_user',
        'catatan_admin',
        'tanggal_konfirmasi',
    ];

    protected $casts = [
        'tanggal_mulai' => 'date',
        'tanggal_selesai' => 'date',
        'tanggal_konfirmasi' => 'datetime',
        'is_dp' => 'boolean',
        'total_harga' => 'decimal:2',
        'nominal_dp' => 'decimal:2',
        'nominal_sisa' => 'decimal:2',
    ];
```
- Arti: Menghubungkan model ke tabel `reservasi` dengan dukungan soft delete, 20 atribut mass assignable, serta casting tanggal, boolean, dan nominal uang.
- Fungsi: `tanggal_mulai` dan `tanggal_selesai` dikonversi ke objek tanggal Carbon, `tanggal_konfirmasi` menjadi datetime lengkap, `is_dp` jadi boolean untuk membedakan skema DP vs Full Payment, sementara `total_harga`, `nominal_dp`, dan `nominal_sisa` di-cast sebagai `decimal:2`.
- Kegunaan: Menyimpan seluruh jejak booking dan integrasi Midtrans (`snap_token`, `order_id`, `transaction_id`), referensi admin yang mengonfirmasi (`dikonfirmasi_oleh`), serta tautan ke record `penyewa_id` setelah penghuni resmi check-in.
- Manfaat & Dampak: Casting `is_dp` ke boolean membuat kondisi seperti `if ($reservasi->is_dp)` aman di PHP dan JSON. Penyimpanan `order_id` serta `transaction_id` memudahkan rekonsiliasi webhook Midtrans bila terjadi retry callback.

#### Baris 51-63: Accessor kelas CSS badge status (`status_badge_class`)
```php
    /**
     * Accessor untuk kelas CSS status badge Reservasi
     */
    public function getStatusBadgeClassAttribute(): string
    {
        return match($this->status) {
            'pending' => 'admin-badge-warning',
            'dp' => 'admin-badge-info',
            'lunas', 'dikonfirmasi' => 'admin-badge-success',
            'batal' => 'admin-badge-danger',
            default => 'admin-badge-neutral',
        };
    }
```
- Arti: Memetakan status reservasi ke nama kelas CSS badge tampilan panel admin.
- Fungsi: Ekspresi `match` mengembalikan kelas warna kuning untuk `'pending'`, biru untuk `'dp'`, hijau untuk `'lunas'` dan `'dikonfirmasi'`, merah untuk `'batal'`, serta abu-abu netral sebagai cadangan.
- Kegunaan: Dipakai langsung di template Blade daftar dan detail reservasi agar pewarnaan status konsisten tanpa menulis `@if/@elseif` berulang di view.
- Manfaat & Dampak: Perubahan skema warna status cukup diedit di satu method ini dan langsung berlaku di seluruh halaman yang menampilkan badge reservasi.

#### Baris 65-104: Relasi `withTrashed()` dan relasi pesan chat terbaru
```php
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class, 'user_id')->withTrashed();
    }

    public function kamar(): BelongsTo
    {
        return $this->belongsTo(Kamar::class, 'kamar_id')->withTrashed();
    }

    public function dikonfirmasiOleh(): BelongsTo
    {
        return $this->belongsTo(User::class, 'dikonfirmasi_oleh')->withTrashed();
    }

    public function penyewa(): BelongsTo
    {
        return $this->belongsTo(Penyewa::class, 'penyewa_id')->withTrashed();
    }

    public function chatMessages(): HasMany
    {
        return $this->hasMany(ChatMessage::class, 'reservasi_id');
    }

    /**
     * Get the latest chat message for the reservation.
     */
    public function latestMessage(): HasOne
    {
        return $this->hasOne(ChatMessage::class, 'reservasi_id')->latestOfMany('id');
    }

    /**
     * Alias for latestMessage for backward compatibility.
     */
    public function latestChatMessage(): HasOne
    {
        return $this->latestMessage();
    }
```
- Arti: Mendefinisikan empat relasi induk yang semuanya tahan terhadap soft delete, ditambah relasi ke riwayat pesan chat dan satu pesan paling baru.
- Fungsi: `user()`, `kamar()`, `dikonfirmasiOleh()`, dan `penyewa()` semuanya menyertakan `->withTrashed()` sehingga data arsip reservasi tetap menampilkan siapa pemesan, kamar mana yang dipesan, dan admin mana yang menyetujui meskipun record induknya sudah dihapus lunak. `latestMessage()` memakai `latestOfMany('id')` untuk mengambil satu baris pesan dengan `id` terbesar per reservasi secara efisien, dan `latestChatMessage()` menjadi alias agar pemanggil lama tidak rusak.
- Kegunaan: Menampilkan preview pesan terakhir di daftar inbox chat admin tanpa harus memuat seluruh ratusan pesan dari setiap reservasi.
- Manfaat & Dampak: `latestOfMany('id')` memungkinkan eager loading `Reservasi::with('latestMessage')` tanpa membebani memori dengan seluruh koleksi `chatMessages`. Menghapus alias `latestChatMessage()` berisiko memecahkan bagian kode lama yang masih memanggil nama relasi tersebut.

#### Baris 106-120: Local scope `aktif` dan deteksi tumpang tindih tanggal (`scopeOverlapDengan`)
```php
    public function scopeAktif($query)
    {
        // Status 'dikonfirmasi' tidak termasuk karena jika sudah dikonfirmasi,
        // validasi ketersediaan kamar akan dihandle oleh record model Penyewa.
        return $query->whereIn('status', ['pending', 'dp', 'lunas']);
    }

    public function scopeOverlapDengan($query, $kamarId, $mulai, $selesai)
    {
        return $query->where('kamar_id', $kamarId)
            ->where(function ($q) use ($mulai, $selesai) {
                $q->where('tanggal_mulai', '<=', $selesai)
                  ->where('tanggal_selesai', '>=', $mulai);
            });
    }
```
- Arti: Dua scope query untuk menyaring reservasi yang masih menahan jadwal kamar dan mengecek apakah rentang tanggalnya beririsan dengan jadwal baru.
- Fungsi: `scopeAktif()` memilih hanya status `'pending'`, `'dp'`, dan `'lunas'`; status `'dikonfirmasi'` sengaja dikecualikan karena tanggung jawab penguncian kamar sesudah check-in pindah ke tabel `penyewa`. `scopeOverlapDengan()` memfilter `kamar_id` dan menerapkan rumus standar irisan dua interval: `tanggal_mulai <= $selesai` sekaligus `tanggal_selesai >= $mulai`.
- Kegunaan: Menjadi fondasi query bagi method statis `isKamarTerbooking()` maupun pengecekan ketersediaan kamar di controller.
- Manfaat & Dampak: Rumus dua kondisi `<=` dan `>=` mencakup seluruh bentuk bentrokan tanggal (tumpang tindih sebagian di awal, di akhir, melingkupi penuh, atau berada di dalam rentang lama). Mengeluarkan `'dikonfirmasi'` dari `scopeAktif` mencegah blokir palsu jika penghuni sebenarnya sudah checkout lebih awal dari tanggal selesai reservasi awalnya.

#### Baris 122-132: Invalidasi cache chat otomatis di `booted()`
```php
    protected static function booted()
    {
        $clearCache = function ($reservasi) {
            \Illuminate\Support\Facades\Cache::forget("reservasi_status_{$reservasi->id}");
            \Illuminate\Support\Facades\Cache::forget("reservasi_chat_closed_{$reservasi->id}");
        };

        static::created($clearCache);
        static::updated($clearCache);
        static::deleted($clearCache);
    }
```
- Arti: Mendaftarkan pembersihan cache otomatis setiap kali record reservasi dibuat, diubah, atau dihapus.
- Fungsi: Closure `$clearCache` menghapus dua key cache (`reservasi_status_{id}` dan `reservasi_chat_closed_{id}`), lalu didaftarkan ke tiga event Eloquent: `created`, `updated`, dan `deleted`.
- Kegunaan: `Api\ChatController` (baris 71 dan 104) menyimpan status reservasi di cache selama 60 detik saat polling pesan berjalan. Hook `booted()` langsung membuang cache tersebut begitu status reservasi berubah (misalnya jadi `'batal'` atau `'dikonfirmasi'`).
- Manfaat & Dampak: Pengguna dan admin langsung melihat perubahan status ruang chat secara real-time tanpa harus menunggu TTL cache 60 detik kedaluwarsa. Jika hook ini dihapus, chat yang seharusnya sudah ditutup setelah reservasi dibatalkan masih bisa menerima pesan selama hampir satu menit.

#### Baris 134-147: Scope filter status admin (`scopeFilterStatus`)
```php
    /**
     * Local query scope to filter reservations by status and soft delete state.
     */
    public function scopeFilterStatus($query, ?string $status)
    {
        $status = $status ? strtolower($status) : null;
        if ($status === 'deleted') {
            return $query->onlyTrashed();
        }
        if ($status) {
            return $query->where('status', $status);
        }
        return $query->withoutTrashed();
    }
```
- Arti: Menyaring daftar reservasi berdasarkan parameter status dari URL secara case-insensitive, termasuk opsi melihat data terhapus.
- Fungsi: Menormalkan `$status` ke huruf kecil lebih dulu sebelum memeriksa apakah nilainya `'deleted'` (`onlyTrashed()`), status spesifik (`where('status', $status)`), atau kosong (`withoutTrashed()`).
- Kegunaan: Dipakai pada halaman manajemen reservasi admin saat pengelola mengklik tab filter status atau mengetik query string huruf besar seperti `?status=PENDING`.
- Manfaat & Dampak: Normalisasi `strtolower()` membuat filter tidak rapuh terhadap perbedaan huruf besar/kecil di query string URL.

#### Baris 149-175: Pengecekan anti-double-booking lintas tabel (`isKamarTerbooking`)
```php
    /**
     * Mengecek apakah kamar terbooking atau ditempati penyewa aktif pada rentang tanggal tertentu.
     */
    public static function isKamarTerbooking(int $kamarId, string $tanggalMulai, string $tanggalSelesai, ?int $excludeReservasiId = null): bool
    {
        return self::query()
            ->when($excludeReservasiId, function ($query) use ($excludeReservasiId) {
                $query->where('id', '!=', $excludeReservasiId);
            })
            ->overlapDengan($kamarId, $tanggalMulai, $tanggalSelesai)
            ->aktif()
            ->exists() ||
            Penyewa::where('kamar_id', $kamarId)
            ->where('status', 'aktif')
            ->where(function ($q) use ($tanggalMulai, $tanggalSelesai) {
                $q->where('tanggal_masuk', '<=', $tanggalSelesai)
                  ->where(function ($sub) use ($tanggalMulai) {
                      $sub->where('tanggal_keluar', '>=', $tanggalMulai)
                          ->orWhereNull('tanggal_keluar');
                  });
            })
            ->exists();
    }
}


// Lifecycle Management: Reservation booking expiry and check-in transition management.
```
- Arti: Fungsi statis untuk memastikan suatu kamar benar-benar kosong pada rentang tanggal yang diminta sebelum booking dibuat atau dibayar.
- Fungsi: Melakukan dua pemeriksaan `EXISTS` yang digabungkan dengan operator logika `||` (short-circuit OR). Pengecekan pertama mencari reservasi lain (mengecualikan `$excludeReservasiId` jika diisi) yang tanggalnya tumpang tindih lewat `overlapDengan()` dan berstatus `aktif()`. Jika tidak ada, pengecekan kedua memeriksa tabel `penyewa` dengan `status = 'aktif'` yang `tanggal_masuk <= $tanggalSelesai` dan `tanggal_keluar >= $tanggalMulai` atau `tanggal_keluar IS NULL`. Baris 175 adalah komentar penutup file.
- Kegunaan: Dipanggil pada tiga titik sensitif: pembuatan reservasi baru (`Penyewa\ReservasiController:200`), pembuatan Snap Token pembayaran (`Api\SnapTokenController:104`), dan verifikasi callback Midtrans (`Api\MidtransReservasiCallbackController:91`).
- Manfaat & Dampak: Menangani kasus penghuni lama tanpa tanggal keluar pasti (`orWhereNull('tanggal_keluar')`) sehingga kamar berpenghuni tetap tidak bisa dipesan orang lain. Parameter `$excludeReservasiId` sangat menentukan saat callback Midtrans mengecek ulang apakah kamar masih tersedia untuk reservasi itu sendiri agar tidak terdeteksi bentrok dengan record miliknya sendiri.

**Catatan Baris Kritis**
- Baris 122-132: Hook `booted()` hanya terpanggil saat perubahan dilakukan lewat instance Eloquent (`$reservasi->update(...)`). Jika ada bagian kode yang menjalankan mass update langsung lewat Query Builder (`Reservasi::where(...)->update(...)`), event `updated` tidak akan jalan dan cache `reservasi_status_{id}` bisa basi selama 60 detik.
- Baris 152-171: `isKamarTerbooking()` menjalankan pengecekan baca (`EXISTS`) tanpa `lockForUpdate()` di dalam model itu sendiri. Artinya, controller atau service pemanggil wajib membungkus pengecekan ini bersama proses `create()`/`update()` dalam `DB::transaction` dan row lock (misalnya lock baris `kamar`) guna mencegah race condition ketika dua orang mengklik bayar di milidetik yang sama.
- Baris 164-168: Pengecekan `Penyewa` hanya memakai `tanggal_keluar` (tanggal keluar aktual yang biasanya masih `NULL` selama penyewa aktif), tidak mempertimbangkan `tanggal_keluar_seharusnya`. Selama penyewa berstatus `'aktif'` dengan `tanggal_keluar = NULL`, kamar terkunci penuh untuk semua tanggal masa depan setelah `tanggal_masuk`, yang aman untuk mencegah booking ganda tetapi membatasi pre-booking kamar yang kontrak penghuninya akan segera habis.

---

## `app/Models/Tagihan.php` (242 baris)

**Konteks File**
Model `Tagihan` mencatat setiap tagihan sewa bulanan maupun pelunasan kontrak milik penyewa pada tabel `tagihan`. File ini sarat logika presentasi dan aturan bisnis pembayaran: menghitung status keterlambatan secara dinamis (`computed_status`), membangun isi banner peringatan di dashboard penghuni (`banner_status`), membedakan komponen pokok vs deposit untuk data lama, serta menyediakan template pesan konfirmasi WhatsApp. Pemanggil utamanya mencakup `Admin\TagihanController`, `BillingService`, halaman `admin/tagihan/index.blade.php`, `admin/tagihan/show.blade.php`, dan portal penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-34: Deklarasi kelas, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Tagihan extends Model
{
    use HasFactory;

    protected $table = 'tagihan';

    protected $fillable = [
        'penyewa_id',
        'order_id',
        'periode_bulan',
        'periode_tahun',
        'tanggal_tagihan',
        'tanggal_jatuh_tempo',
        'nominal_pokok',
        'nominal_denda',
        'nominal_total',
        'bulan_keterlambatan',
        'status',
        'metode_pembayaran',
        'keterangan',
    ];

    protected $casts = [
        'tanggal_tagihan' => 'date',
        'tanggal_jatuh_tempo' => 'date',
    ];
```
- Arti: Menghubungkan model ke tabel `tagihan` tanpa `SoftDeletes`, mendaftarkan 13 kolom yang boleh diisi massal, dan mengonversi dua kolom tanggal ke Carbon.
- Fungsi: `tanggal_tagihan` dan `tanggal_jatuh_tempo` selalu dikembalikan sebagai instance Carbon sehingga mendukung method seperti `startOfDay()`, `endOfDay()`, dan `diffInDays()`.
- Kegunaan: Menyimpan nomor order Midtrans (`order_id`), periode bulan dan tahun, rincian nominal (pokok, denda, total), tingkat keterlambatan (`bulan_keterlambatan`), status pembayaran, serta keterangan sumber tagihan.
- Manfaat & Dampak: Tidak memakai `SoftDeletes` menjaga integritas pembukuan karena faktur tagihan idealnya dibatalkan/diubah statusnya ketimbang dihapus diam-diam.

#### Baris 36-69: Accessor deteksi Full Payment, nominal deposit, dan nominal pokok tampilan
```php
    /**
     * Cek apakah tagihan merupakan tagihan pelunasan penuh dari reservasi online.
     */
    public function getIsFullPaymentInvoiceAttribute(): bool
    {
        return str_contains($this->keterangan ?? '', 'Full Payment');
    }

    /**
     * Accessor untuk nominal deposit.
     * Tagihan Full Payment reservasi online tidak menagihkan deposit ke tagihan;
     * selisih nominal_total - nominal_pokok pada data lama adalah biaya sewa multi-bulan.
     */
    public function getNominalDepositAttribute(): int
    {
        if ($this->is_full_payment_invoice) {
            return 0;
        }

        return max(0, (int) ($this->nominal_total - $this->nominal_pokok - $this->nominal_denda));
    }

    /**
     * Accessor untuk menampilkan harga pokok sewa secara akurat di detail tagihan
     * (termasuk data historis Full Payment multi-bulan sebelum perbaikan nominal_pokok).
     */
    public function getNominalPokokDisplayAttribute(): float
    {
        if ($this->is_full_payment_invoice && $this->nominal_total > $this->nominal_pokok) {
            return max(0, (float) $this->nominal_total - (float) $this->nominal_denda);
        }

        return (float) $this->nominal_pokok;
    }
```
- Arti: Tiga accessor untuk membongkar komponen nominal pada tagihan sekaligus menangani kompatibilitas data historis Full Payment multi-bulan.
- Fungsi: `getIsFullPaymentInvoiceAttribute()` mengecek keberadaan frasa `'Full Payment'` di kolom `keterangan`. Jika benar, `getNominalDepositAttribute()` memaksa nilai deposit menjadi `0`; jika bukan, deposit dihitung dari selisih `nominal_total - nominal_pokok - nominal_denda` (minimal 0). Sementara itu, `getNominalPokokDisplayAttribute()` mengoreksi tampilan pokok sewa bagi data lama yang kolom `nominal_pokok`-nya hanya sempat terisi harga 1 bulan padahal `nominal_total`-nya adalah harga sewa beberapa bulan sekaligus.
- Kegunaan: Menampilkan rincian kwitansi (Pokok Sewa, Deposit, Denda, Total) secara tepat di halaman detail tagihan admin dan penyewa.
- Manfaat & Dampak: Mencegah kwitansi data lama salah melabeli sisa biaya sewa multi-bulan sebagai "uang deposit", tanpa perlu mengubah angka historis mentah di database produksi.

#### Baris 71-134: Accessor warna badge dan banner peringatan keterlambatan (`banner_status`)
```php
    /**
     * Accessor untuk status badge class
     */
    public function getStatusBadgeClassAttribute(): string
    {
        return match($this->computed_status) {
            'lunas' => 'admin-badge-success',
            'pending' => 'admin-badge-warning',
            'terlambat', 'gagal' => 'admin-badge-danger',
            'kadaluarsa' => 'admin-badge-neutral',
            default => 'admin-badge-neutral',
        };
    }

    /**
     * Accessor untuk data banner status pada Dashboard Penyewa
     */
    public function getBannerStatusAttribute(): array
    {
        $isLate = $this->computed_status === 'terlambat' || $this->bulan_keterlambatan > 0;

        if (!$isLate) {
            $today = now()->startOfDay();
            $dueDate = $this->tanggal_jatuh_tempo?->startOfDay();

            if (!$dueDate) {
                $daysLeft = 0;
            } elseif ($today->gt($dueDate)) {
                $daysLeft = -1;
            } else {
                $daysLeft = (int) $today->diffInDays($dueDate);
            }

            $msg = match(true) {
                $daysLeft > 0 => "{$daysLeft} Hari lagi menuju batas jatuh tempo.",
                $daysLeft === 0 => 'Hari ini adalah batas akhir pembayaran (Jatuh Tempo).',
                default => 'Batas jatuh tempo telah lewat.'
            };

            return [
                'color' => 'bg-yellow-100 dark:bg-yellow-950/40 text-black dark:text-yellow-200 border-black dark:border-white',
                'title' => 'Tagihan Menunggu Pembayaran',
                'message' => $msg,
            ];
        }

        return match((int) $this->bulan_keterlambatan) {
            1 => [
                'color' => 'bg-orange-100 dark:bg-orange-950/40 text-black dark:text-orange-200 border-black dark:border-white',
                'title' => 'Tagihan Terlambat (Bulan 1)',
                'message' => 'Tagihan Terlambat — Belum ada denda.',
            ],
            2 => [
                'color' => 'bg-rose-100 dark:bg-rose-950/40 text-black dark:text-rose-200 border-black dark:border-white',
                'title' => 'Tagihan Terlambat (Bulan 2)',
                'message' => 'Wali/Orang tua Anda telah dihubungi terkait tunggakan.',
            ],
            default => [
                'color' => 'bg-red-200 dark:bg-red-950 text-black dark:text-red-200 border-black dark:border-white',
                'title' => 'Tagihan Terlambat (Bulan 3+)',
                'message' => 'Denda keterlambatan 5% telah diberlakukan secara berkala.',
            ]
        };
    }
```
- Arti: Menghasilkan kelas badge status serta paket data lengkap (`color`, `title`, `message`) untuk kotak notifikasi tagihan di dashboard penyewa.
- Fungsi: `getStatusBadgeClassAttribute()` menggunakan `$this->computed_status` agar tagihan `pending` yang sudah lewat jatuh tempo otomatis berbaju merah (`admin-badge-danger`). Pada `getBannerStatusAttribute()`, jika belum terlambat, kode menghitung selisih hari ke `tanggal_jatuh_tempo` dan menyusun pesan hitung mundur dengan warna kuning. Jika sudah terlambat, kode memetakan eskalasi penagihan menurut `bulan_keterlambatan`: bulan 1 berwarna oranye (belum kena denda), bulan 2 berwarna rose (wali sudah dihubungi), dan selain itu (default, termasuk bulan 3 ke atas) berwarna merah (denda 5% berkala).
- Kegunaan: Memberi penyewa informasi jelas di beranda portalnya soal sisa hari bayar atau tahap sanksi tunggakan yang sedang berjalan.
- Manfaat & Dampak: Semua aturan tampilan eskalasi 3 tahap keterlambatan berkumpul di satu accessor, sehingga template Blade tinggal mencetak `$tagihan->banner_status['title']` dan `['message']`.

#### Baris 136-166: Template pesan konfirmasi WhatsApp dan relasi tabel
```php
    /**
     * Accessor untuk pesan konfirmasi WhatsApp
     */
    public function getWaConfirmationMessageAttribute(): string
    {
        $formattedTotal = number_format($this->nominal_total, 0, ',', '.');
        $periode = sprintf('%02d/%d', $this->periode_bulan, $this->periode_tahun);
        
        return "Selamat pagi/siang/sore Admin Asri Boarding House,\n\n"
             . "Saya ingin mengonfirmasi pembayaran tagihan kost saya dengan rincian sebagai berikut:\n"
             . "• Order ID: #{$this->order_id}\n"
             . "• Periode: {$periode}\n"
             . "• Total Tagihan: Rp {$formattedTotal}\n\n"
             . "Berikut saya lampirkan bukti transfer pembayaran manual untuk dapat diverifikasi. Terima kasih banyak.";
    }

    /**
     * Relasi ke model Penyewa (belongsTo).
     */
    public function penyewa(): BelongsTo
    {
        return $this->belongsTo(Penyewa::class, 'penyewa_id', 'id')->withTrashed();
    }

    /**
     * Relasi ke model Pembayaran (hasMany).
     */
    public function pembayaran(): \Illuminate\Database\Eloquent\Relations\HasMany
    {
        return $this->hasMany(Pembayaran::class, 'tagihan_id', 'id');
    }
```
- Arti: Merakit teks pesan WhatsApp siap kirim untuk konfirmasi transfer manual, serta menghubungkan tagihan ke induk `Penyewa` dan daftar percobaan `Pembayaran`.
- Fungsi: `getWaConfirmationMessageAttribute()` memformat `nominal_total` ke ribuan bertitik, menformat periode menjadi dua digit bulan plus tahun (`MM/YYYY`), dan menggabungkannya ke string multi-baris. Relasi `penyewa()` memakai `withTrashed()` agar histori invoice tetap bisa menampilkan nama penyewa yang telah dihapus lunak, sedangkan `pembayaran()` menampung satu atau lebih riwayat percobaan bayar untuk tagihan yang sama.
- Kegunaan: Teks WA disisipkan ke tautan `https://wa.me/...` di tombol konfirmasi transfer manual penyewa, sehingga penghuni tidak perlu mengetik ulang Order ID atau nominal tagihan.
- Manfaat & Dampak: Mengurangi kesalahan ketik Order ID saat penyewa mengirim bukti transfer manual ke admin lewat WhatsApp.

#### Baris 168-204: Status komputasi real-time (`computed_status`) dan scope SQL `scopeTerlambat`
```php
    /**
     * Accessor untuk status komputasi tanpa merusak nilai mentah status database.
     */
    public function getComputedStatusAttribute(): string
    {
        $rawStatus = $this->attributes['status'] ?? 'pending';
        if ($rawStatus === 'pending' && $this->tanggal_jatuh_tempo && $this->tanggal_jatuh_tempo->endOfDay()->isPast()) {
            return 'terlambat';
        }
        return $rawStatus;
    }

    /**
     * Accessor untuk status tagihan mentah database.
     */
    public function getStatusAttribute($value): string
    {
        return $value ?? 'pending';
    }

    /**
     * Accessor untuk status tampilan tagihan.
     */
    public function getStatusDisplayAttribute(): string
    {
        return $this->computed_status;
    }

    /**
     * Scope untuk menyaring tagihan yang terlambat secara akurat di level database.
     */
    public function scopeTerlambat($query)
    {
        return $query->where('status', 'pending')
            ->whereNotNull('tanggal_jatuh_tempo')
            ->where('tanggal_jatuh_tempo', '<', now()->startOfDay());
    }
```
- Arti: Menentukan status `'terlambat'` secara real-time saat dibaca di PHP maupun saat disaring di SQL tanpa menimpa isi kolom `status` mentah di database.
- Fungsi: `getComputedStatusAttribute()` memeriksa nilai asli `$this->attributes['status']`; jika masih `'pending'` dan akhir hari (`23:59:59`) pada `tanggal_jatuh_tempo` sudah berlalu, accessor mengembalikan `'terlambat'`. `getStatusAttribute()` menjaga agar akses `$tagihan->status` tetap mengembalikan nilai mentah DB (dengan fallback `'pending'`), sementara `status_display` menjadi alias untuk `computed_status`. Di sisi query, `scopeTerlambat()` menyaring tagihan `'pending'` yang `tanggal_jatuh_tempo`-nya lebih kecil dari pukul `00:00:00` hari ini.
- Kegunaan: Dipakai di `admin/tagihan/index.blade.php`, `admin/tagihan/show.blade.php`, laporan tunggakan, dan pengecekan izin konfirmasi pembayaran.
- Manfaat & Dampak: Walaupun cron job penagihan belum sempat jalan tepat pukul 00:01 dini hari, status di layar admin dan penyewa tetap akurat menampilkan `'terlambat'` seketika setelah tengah malam lewat. Pemisahan `status` mentah dan `computed_status` juga mencegah bug ketika kode ingin menyimpan ulang model ke database (nilai mentah tidak tercemar oleh accessor).

#### Baris 206-242: Helper konfirmasi manual, format periode, status bisa dibayar, dan pembayaran lunas
```php
    /**
     * Cek apakah tagihan dapat dikonfirmasi pembayaran cash secara manual.
     */
    public function canBeConfirmedManually(): bool
    {
        return in_array($this->computed_status, ['pending', 'terlambat']);
    }

    /**
     * Accessor untuk pemformatan periode (contoh: 08/2026)
     */
    public function getPeriodeFormattedAttribute(): string
    {
        return sprintf('%02d/%d', $this->periode_bulan, $this->periode_tahun);
    }

    /**
     * Accessor untuk mengecek apakah tagihan dalam status yang dapat dibayar
     */
    public function getCanBePaidAttribute(): bool
    {
        return in_array($this->computed_status, ['pending', 'terlambat', 'gagal']);
    }

    /**
     * Accessor untuk mendapatkan record pembayaran yang terkonfirmasi / lunas
     */
    public function getPembayaranTerkonfirmasiAttribute(): ?Pembayaran
    {
        return $this->pembayaran->first(function ($pembayaran) {
            return in_array($pembayaran->status_midtrans, ['settlement', 'capture', 'cash_confirmed']);
        });
    }
}


// Transactional Integrity: Invoices enforce Belum Lunas, Menunggu Verifikasi, Lunas, and Terlambat.
```
- Arti: Empat method bantu untuk memvalidasi kelayakan bayar/konfirmasi manual, memformat teks periode, dan mengambil satu record pembayaran yang sah lunas.
- Fungsi: `canBeConfirmedManually()` mengizinkan admin mengonfirmasi pembayaran tunai hanya saat `computed_status` berupa `'pending'` atau `'terlambat'`. `getCanBePaidAttribute()` juga memperbolehkan penyewa mencoba bayar ulang ketika statusnya `'gagal'`. `getPeriodeFormattedAttribute()` menghasilkan string `MM/YYYY`. `getPembayaranTerkonfirmasiAttribute()` menyaring koleksi relasi `$this->pembayaran` di memori dan mengembalikan record pertama dengan `status_midtrans` berupa `'settlement'`, `'capture'`, atau `'cash_confirmed'`. Baris 242 adalah komentar penutup file.
- Kegunaan: `canBeConfirmedManually()` dipanggil langsung oleh `Admin\TagihanController` baris 47 dan `admin/tagihan/show.blade.php` baris 161 untuk menampilkan atau menolak tombol "Konfirmasi Tunai". `pembayaran_terkonfirmasi` dipakai saat mencetak informasi metode/waktu lunas pada kwitansi.
- Manfaat & Dampak: Mencegah admin mengonfirmasi tagihan yang sudah lunas dua kali, dan mengisolasi daftar status sukses Midtrans (`settlement`, `capture`, `cash_confirmed`) di satu tempat.

**Catatan Baris Kritis**
- Baris 90 dan 117-133: Ada celah logika kecil pada `getBannerStatusAttribute()`. Jika tagihan baru saja lewat jatuh tempo 1 hari sehingga `computed_status === 'terlambat'`, tetapi cron job bulanan belum menaikkan kolom `bulan_keterlambatan` (masih bernilai `0`), maka `$isLate` bernilai `true` lalu masuk ke `match((int) $this->bulan_keterlambatan)` dan langsung jatuh ke cabang `default` ("Tagihan Terlambat (Bulan 3+) - Denda keterlambatan 5% telah diberlakukan") alih-alih cabang bulan 1!
- Baris 39-42: Deteksi `is_full_payment_invoice` bergantung penuh pada kecocokan string `'Full Payment'` (case-sensitive) di kolom bebas `keterangan`. Jika kalimat keterangan diubah sedikit oleh developer atau admin (misalnya menjadi `'Pelunasan Penuh'`), perhitungan `nominal_deposit` dan `nominal_pokok_display` akan keliru.
- Baris 199-204: `scopeTerlambat()` hanya menyaring `status = 'pending'`. Jika suatu hari ada proses yang mengubah kolom mentah `status` di database menjadi `'terlambat'`, scope ini tidak akan lagi menangkap baris tersebut kecuali diperluas menjadi `whereIn('status', ['pending', 'terlambat'])`.
- Baris 233-238: `getPembayaranTerkonfirmasiAttribute()` mengakses `$this->pembayaran` (lazy loading jika belum di-eager-load dengan `with('pembayaran')`), sehingga memanggilnya dalam daftar tabel banyak tagihan bisa memicu N+1 query.

---

## `app/Models/Pembayaran.php` (51 baris)

**Konteks File**
Model `Pembayaran` menyimpan setiap catatan transaksi pembayaran tagihan pada tabel `pembayaran`, baik transaksi otomatis dari webhook Midtrans (VA, QRIS, e-wallet) maupun pembayaran tunai yang dikonfirmasi manual oleh admin. Model ini terhubung erat dengan `Tagihan`, `User` (sebagai admin verifikator), `Admin\TagihanController`, dan controller callback Midtrans.

### Bedah Per Baris / Blok Kode

#### Baris 1-32: Deklarasi kelas, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Pembayaran extends Model
{
    use HasFactory;

    protected $table = 'pembayaran';

    protected $fillable = [
        'tagihan_id',
        'transaction_id',
        'payment_type',
        'bank',
        'va_number',
        'nominal',
        'status_midtrans',
        'dikonfirmasi_oleh',
        'signature_key',
        'response_json',
        'tanggal_bayar',
    ];

    protected $casts = [
        'response_json' => 'array',
        'tanggal_bayar' => 'datetime',
    ];
```
- Arti: Menghubungkan model ke tabel `pembayaran` dengan 11 kolom yang dapat diisi massal serta konversi payload JSON mentah Midtrans menjadi array PHP.
- Fungsi: Saat menyimpan array respons callback Midtrans ke `response_json`, Laravel otomatis men-serialize-nya menjadi teks JSON di kolom database, dan mengembalikannya sebagai array asosiatif saat dibaca. Kolom `tanggal_bayar` selalu menjadi objek Carbon datetime.
- Kegunaan: Mencatat bukti audit pembayaran lengkap termasuk `transaction_id`, jenis kanal (`payment_type`), bank tujuan, nomor Virtual Account (`va_number`), `signature_key`, serta respons utuh dari Midtrans.
- Manfaat & Dampak: Menyimpan `response_json` dan `signature_key` sangat membantu saat investigasi sengketa transaksi (misalnya pembayaran penyewa sudah terpotong di bank tetapi status di sistem belum berubah).

#### Baris 34-51: Relasi ke `Tagihan` dan admin verifikator (`dikonfirmasiOleh`)
```php
    /**
     * Relasi ke model Tagihan (belongsTo).
     */
    public function tagihan(): BelongsTo
    {
        return $this->belongsTo(Tagihan::class, 'tagihan_id', 'id');
    }

    /**
     * Relasi ke model User (belongsTo).
     */
    public function dikonfirmasiOleh(): BelongsTo
    {
        return $this->belongsTo(User::class, 'dikonfirmasi_oleh', 'id')->withTrashed();
    }
}

// Audit Trail: Payment proof verification metadata and manual receipt references.
```
- Arti: Mengaitkan setiap catatan pembayaran dengan induk tagihannya dan admin yang mengonfirmasi (untuk transaksi manual/tunai).
- Fungsi: `tagihan()` menghubungkan foreign key `tagihan_id` ke `tagihan.id`. `dikonfirmasiOleh()` menghubungkan `dikonfirmasi_oleh` ke `users.id` sambil menambahkan `->withTrashed()` agar nama admin lama tetap terbaca meski akunnya sudah dihapus lunak. Baris 51 adalah komentar penutup file.
- Kegunaan: Menampilkan siapa admin yang memverifikasi pembayaran cash di detail tagihan dan laporan audit keuangan.
- Manfaat & Dampak: Jejak tanggung jawab pembayaran manual tidak hilang hanya karena pergantian staf pengelola kost.

**Catatan Baris Kritis**
- Baris 24-25: Kolom `signature_key` dan `response_json` berisi payload sensitif dari Midtrans; pastikan model `Pembayaran` tidak pernah dikembalikan mentah-mentah ke respons API publik tanpa filter resource/hidden agar `signature_key` tidak bocor ke klien.
- Baris 15-27: Tidak ada cast numerik (`decimal:2` atau `integer`) untuk kolom `nominal`, sehingga nilai yang keluar mengikuti driver database (sering kali string di MySQL/PDO); lakukan casting eksplisit bila dipakai dalam perbandingan ketat (`===`).

---

## `app/Models/Keluhan.php` (60 baris)

**Konteks File**
Model `Keluhan` merepresentasikan tiket laporan kerusakan atau kendala fasilitas yang dikirim penyewa aktif pada tabel `keluhan`, lengkap dengan kategori, foto bukti, status penanganan (`pending`, `diproses`, `selesai`), dan tanggapan pengelola. Model ini dipakai pada fitur keluhan di portal penyewa dan manajemen tiket keluhan di panel admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Deklarasi kelas, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Keluhan extends Model
{
    use HasFactory;

    protected $table = 'keluhan';

    protected $fillable = [
        'penyewa_id',
        'judul',
        'kategori',
        'deskripsi',
        'foto_bukti',
        'status',
        'tanggapan_admin',
        'tanggal_selesai',
    ];

    protected $casts = [
        'tanggal_selesai' => 'datetime',
    ];
```
- Arti: Menghubungkan model ke tabel `keluhan` dengan delapan kolom yang bisa diisi massal dan casting datetime untuk waktu penyelesaian tiket.
- Fungsi: Kolom `tanggal_selesai` otomatis di-parse menjadi objek Carbon agar mudah diformat atau dihitung durasi penanganannya (`diffForHumans()`).
- Kegunaan: Menampung laporan dari penghuni (judul, kategori, deskripsi, path `foto_bukti`) dan balasan resmi admin (`tanggapan_admin`, `status`, `tanggal_selesai`).
- Manfaat & Dampak: Menyimpan `tanggal_selesai` terpisah dari `updated_at` membuat catatan waktu tuntasnya perbaikan tidak tertimpa apabila admin sekadar mengoreksi typo pada catatan tanggapan di kemudian hari.

#### Baris 30-60: Accessor label kategori, badge status, dan relasi ke `Penyewa`
```php
    /**
     * Accessor untuk label Kategori yang bersih
     */
    public function getKategoriLabelAttribute(): string
    {
        return ucwords(str_replace('_', ' ', $this->kategori));
    }

    /**
     * Accessor untuk kelas CSS status badge Keluhan
     */
    public function getStatusBadgeClassAttribute(): string
    {
        return match($this->status) {
            'pending' => 'admin-badge-warning',
            'diproses' => 'admin-badge-info',
            'selesai' => 'admin-badge-success',
            default => 'admin-badge-neutral',
        };
    }

    /**
     * Relasi ke model Penyewa (belongsTo).
     */
    public function penyewa(): BelongsTo
    {
        return $this->belongsTo(Penyewa::class, 'penyewa_id', 'id')->withTrashed();
    }
}

// Tenant Support: Keluhan tracking from Open, Diproses, to Selesai with staff responses.
```
- Arti: Mengubah kode kategori snake_case menjadi teks judul yang enak dibaca, memetakan status ke kelas badge CSS, dan mengaitkan keluhan ke pelapornya.
- Fungsi: `getKategoriLabelAttribute()` mengganti garis bawah `_` dengan spasi lalu mengkapitalkan setiap awal kata (misalnya `'air_listrik'` menjadi `'Air Listrik'`). `getStatusBadgeClassAttribute()` mengembalikan kelas warna kuning untuk `'pending'`, biru untuk `'diproses'`, dan hijau untuk `'selesai'`. Relasi `penyewa()` menyertakan `withTrashed()` agar histori keluhan tetap menampilkan identitas pelapor walau penyewa tersebut sudah keluar dan di-soft-delete. Baris 60 adalah komentar penutup file.
- Kegunaan: Mempermudah render tabel tiket keluhan di halaman admin maupun riwayat laporan penyewa.
- Manfaat & Dampak: Tampilan kategori dan warna badge konsisten di semua view tanpa logika manipulasi string tersebar di file Blade.

**Catatan Baris Kritis**
- Baris 35: `str_replace('_', ' ', $this->kategori)` tidak memberi fallback `?? ''`. Jika ada baris data lama atau hasil testing yang kolom `kategori`-nya bernilai `null`, PHP 8.1+ akan memunculkan deprecation warning.

---

## `app/Models/ChatMessage.php` (39 baris)

**Konteks File**
Model `ChatMessage` menyimpan pesan percakapan di dalam ruang chat reservasi (antara calon penghuni atau penyewa dengan admin) pada tabel `chat_messages`. Model ini diakses oleh `Api\ChatController` untuk pengiriman dan polling pesan, serta ditarik lewat relasi `chatMessages()` dan `latestMessage()` pada model `Reservasi`.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Deklarasi kelas, pengaturan timestamp kustom, `$casts`, dan `$fillable`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class ChatMessage extends Model
{
    use HasFactory;

    protected $table = 'chat_messages';

    public $timestamps = false;

    const CREATED_AT = 'created_at';

    protected $casts = [
        'created_at' => 'datetime',
    ];

    protected $fillable = [
        'reservasi_id',
        'sender_id',
        'message',
        'is_read',
    ];
```
- Arti: Menghubungkan model ke tabel `chat_messages`, mematikan timestamp otomatis Laravel, dan mendaftarkan empat kolom yang boleh diisi massal.
- Fungsi: Dengan `$timestamps = false`, Eloquent tidak mencoba menulis `updated_at` (yang memang tidak ada di skema tabel) maupun mengisi `created_at` secara otomatis di sisi PHP, sehingga pengisian `created_at` bergantung pada default timestamp database atau input eksplisit. Cast `'created_at' => 'datetime'` memastikan kolom waktu pesan tetap dikonversi menjadi objek Carbon saat dibaca.
- Kegunaan: Mencatat isi pesan (`message`), milik reservasi mana (`reservasi_id`), siapa pengirimnya (`sender_id`), dan apakah pesan sudah dibaca lawan bicara (`is_read`).
- Manfaat & Dampak: Pesan chat bersifat append-only (tidak diedit ulang setelah terkirim), jadi meniadakan `updated_at` membuat struktur tabel lebih ringkas.

#### Baris 30-39: Relasi ke `Reservasi` dan pengirim (`sender`) dengan `withTrashed()`
```php
    public function reservasi(): BelongsTo
    {
        return $this->belongsTo(Reservasi::class, 'reservasi_id')->withTrashed();
    }

    public function sender(): BelongsTo
    {
        return $this->belongsTo(User::class, 'sender_id')->withTrashed();
    }
}
```
- Arti: Menghubungkan setiap gelembung pesan ke reservasi tempat pesan itu dikirim dan ke akun `User` pengirimnya, termasuk bila salah satunya sudah dihapus lunak.
- Fungsi: `reservasi()` memetakan `reservasi_id` ke `Reservasi` dan `sender()` memetakan `sender_id` ke `User`, keduanya dengan `->withTrashed()`.
- Kegunaan: Memungkinkan halaman riwayat chat tetap menampilkan nama dan avatar pengirim atau tautan reservasi walau akun atau reservasinya sudah masuk arsip terhapus.
- Manfaat & Dampak: Mencegah error null-object pada serialisasi JSON endpoint chat saat admin meninjau log percakapan lama.

**Catatan Baris Kritis**
- Baris 15-17: Meskipun `const CREATED_AT = 'created_at'` didefinisikan, selama `public $timestamps = false` aktif, Eloquent tidak akan mengisi `created_at` otomatis saat `ChatMessage::create(...)`. Apabila kolom `created_at` di skema SQLite (saat unit test) tidak punya `DEFAULT CURRENT_TIMESTAMP`, nilainya bisa menjadi `null`.
- Baris 19-28: Kolom `is_read` belum dicantumkan di `$casts` sebagai `'boolean'`, berbeda dengan `GuestChatMessage`. Di MySQL, nilai `is_read` akan keluar sebagai integer `0`/`1` di JSON sehingga perbandingan ketat `=== true` di JavaScript bisa meleset.

---

## `app/Models/GuestChatThread.php` (38 baris)

**Konteks File**
Model `GuestChatThread` merepresentasikan satu sesi obrolan tamu publik (pengunjung landing page yang belum login) pada tabel `guest_chat_threads`. Model ini dikelola oleh `Admin\GuestChatController` di sisi admin, widget chat publik untuk pengunjung, serta command terjadwal `PruneClosedGuestChats` yang secara berkala menghapus thread berstatus `'closed'`.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Deklarasi kelas, `$table`, dan `$fillable`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\HasOne;

class GuestChatThread extends Model
{
    use HasFactory;

    protected $table = 'guest_chat_threads';

    protected $fillable = [
        'session_token',
        'name',
        'no_hp',
        'status',
    ];
```
- Arti: Menghubungkan model ke tabel `guest_chat_threads` dan membuka empat kolom utama untuk mass assignment.
- Fungsi: Menyimpan identitas sementara pengunjung berupa `session_token` (pengganti user login), `name`, `no_hp`, dan `status` sesi (seperti `'open'` atau `'closed'`), lengkap dengan `created_at` dan `updated_at` standar Eloquent.
- Kegunaan: Memungkinkan pengunjung yang baru melihat-lihat landing page langsung bertanya ke admin kost tanpa harus membuat akun terlebih dahulu.
- Manfaat & Dampak: Pemisahan thread tamu dari tabel `users` menjaga data akun penyewa tetap bersih dari pengunjung yang sekadar bertanya lalu tidak jadi memesan.

#### Baris 23-38: Relasi daftar pesan (`messages`) dan pesan terakhir (`latestMessage`)
```php
    /**
     * Get all of the messages for the guest chat thread.
     */
    public function messages(): HasMany
    {
        return $this->hasMany(GuestChatMessage::class, 'guest_chat_thread_id');
    }

    /**
     * Get the latest message for the guest chat thread.
     */
    public function latestMessage(): HasOne
    {
        return $this->hasOne(GuestChatMessage::class, 'guest_chat_thread_id')->latestOfMany('id');
    }
}
```
- Arti: Menghubungkan satu thread tamu ke seluruh isi percakapannya dan menyediakan jalan pintas untuk mengambil satu pesan paling akhir.
- Fungsi: `messages()` mengambil semua baris `GuestChatMessage` dengan foreign key `guest_chat_thread_id`. `latestMessage()` memakai `latestOfMany('id')` untuk menarik satu pesan dengan `id` terbesar di setiap thread.
- Kegunaan: `Admin\GuestChatController` (baris 29) memakai `GuestChatThread::with(['latestMessage'])` untuk menampilkan potongan pesan terbaru pada daftar inbox chat tamu.
- Manfaat & Dampak: Daftar thread di panel admin tetap ringan meski ada ratusan pesan di setiap sesi, karena SQL hanya mengambil 1 baris terakhir per thread alih-alih seluruh riwayat pesan.

**Catatan Baris Kritis**
- Baris 16-21: `session_token` adalah kunci autentikasi pengunjung untuk membaca dan mengirim pesan di thread miliknya. Karena tidak ada properti `$hidden = ['session_token']`, controller publik maupun admin harus berhati-hati agar tidak mengekspos `session_token` milik tamu satu ke tampilan atau respons JSON pihak lain yang tidak berhak.

---

## `app/Models/GuestChatMessage.php` (42 baris)

**Konteks File**
Model `GuestChatMessage` menyimpan tiap baris pesan di dalam sesi obrolan tamu publik pada tabel `guest_chat_messages`. Model ini menjadi anak dari `GuestChatThread`, diisi dan dibaca oleh endpoint chat tamu publik serta `Admin\GuestChatController` (saat admin membalas atau menutup thread dengan pesan sistem).

### Bedah Per Baris / Blok Kode

#### Baris 1-25: Deklarasi kelas, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class GuestChatMessage extends Model
{
    use HasFactory;

    protected $table = 'guest_chat_messages';

    protected $fillable = [
        'guest_chat_thread_id',
        'sender_type',
        'sender_id',
        'message',
        'is_read',
    ];

    protected $casts = [
        'is_read' => 'boolean',
    ];
```
- Arti: Menghubungkan model ke tabel `guest_chat_messages`, membuka lima kolom untuk pengisian massal, dan mengonversi status baca ke boolean.
- Fungsi: `sender_type` membedakan asal pesan (tamu, admin, atau sistem), sedangkan `sender_id` diisi ID user jika pengirimnya admin dan bisa `null` bila berasal dari tamu atau pesan sistem otomatis. Cast `'is_read' => 'boolean'` membuat nilai JSON selalu `true`/`false`.
- Kegunaan: Membedakan gelembung chat di kiri vs kanan pada antarmuka widget chat landing page dan inbox admin, serta menghitung badge jumlah pesan belum dibaca.
- Manfaat & Dampak: Dibanding `ChatMessage`, casting `is_read` di sini sudah konsisten boolean sehingga aman untuk pengecekan ketat di sisi frontend JavaScript/Alpine.js.

#### Baris 27-42: Relasi ke `thread` induk dan `sender` admin
```php
    /**
     * Get the thread that owns the message.
     */
    public function thread(): BelongsTo
    {
        return $this->belongsTo(GuestChatThread::class, 'guest_chat_thread_id');
    }

    /**
     * Get the admin user who sent the message.
     */
    public function sender(): BelongsTo
    {
        return $this->belongsTo(User::class, 'sender_id')->withTrashed();
    }
}
```
- Arti: Mengaitkan pesan dengan thread induknya dan dengan akun admin pengirimnya (termasuk jika akun admin sudah dihapus lunak).
- Fungsi: `thread()` merujuk ke `GuestChatThread` lewat `guest_chat_thread_id`. `sender()` merujuk ke `User` lewat `sender_id` dengan tambahan `->withTrashed()`.
- Kegunaan: Memungkinkan tampilan inbox admin menampilkan nama staf yang membalas pertanyaan tamu pada sesi obrolan sebelumnya.
- Manfaat & Dampak: Walau staf admin yang dulu membalas sudah tidak aktif lagi, riwayat percakapan tetap utuh tanpa error relasi kosong.

**Catatan Baris Kritis**
- Baris 38-41: Karena pesan yang dikirim oleh tamu publik memiliki `sender_id = null`, kode view atau API yang mengakses `$message->sender->nama` harus selalu memakai null-safe operator (`$message->sender?->nama`) atau mengecek `sender_type` terlebih dahulu agar tidak memicu error saat merender pesan dari tamu.

---

## `app/Models/Pengeluaran.php` (27 baris)

**Konteks File**
Model `Pengeluaran` mencatat arus kas keluar operasional kost (seperti tagihan listrik, air, perbaikan kamar, atau pembelian perlengkapan) pada tabel `pengeluaran`. Model ini dipakai pada modul manajemen pengeluaran admin, laporan arus kas dan ekspor PDF/CSV di `Admin\LaporanController`, serta diawasi oleh `PengeluaranObserver` untuk pencatatan audit log di `NotifikasiKhusus`.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Deklarasi model, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Pengeluaran extends Model
{
    use HasFactory;

    protected $table = 'pengeluaran';

    protected $fillable = [
        'nama_pengeluaran',
        'kategori',
        'nominal',
        'tanggal_pengeluaran',
        'bukti_nota',
        'keterangan',
    ];

    protected $casts = [
        'tanggal_pengeluaran' => 'date',
        'nominal' => 'decimal:2',
    ];
}
```
- Arti: Definisi model datar yang memetakan tabel `pengeluaran` beserta enam kolom mass assignment dan dua cast tipe data.
- Fungsi: Laravel mengubah `tanggal_pengeluaran` menjadi objek Carbon `date` (sehingga `Admin\LaporanController` baris 309 bisa langsung memanggil `$p->tanggal_pengeluaran->format('Y-m-d')`) dan memformat `nominal` sebagai `decimal:2`.
- Kegunaan: Menampung data pengeluaran operasional beserta path foto `bukti_nota` untuk dihitung selisih saldo bersih terhadap pemasukan tagihan bulanan.
- Manfaat & Dampak: Memakai `decimal:2` mencegah pembulatan floating-point liar saat nominal diformat untuk laporan keuangan atau CSV.

**Catatan Baris Kritis**
- File ini murni definisi struktur tabel, `$fillable`, dan `$casts` tanpa logika percabangan atau jalur keamanan kritis; pengamanan akses dan pencatatan audit saat data dibuat atau dihapus berada di controller serta `PengeluaranObserver`.

---

## `app/Models/Pengumuman.php` (23 baris)

**Konteks File**
Model `Pengumuman` menyimpan informasi atau pemberitahuan resmi dari pengelola kost (seperti jadwal pemadaman listrik, kerja bakti, atau info fasilitas baru) pada tabel `pengumuman`. Model ini dikelola lewat `Admin\NotifikasiController` dan ditampilkan sebagai papan informasi di dashboard portal penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-23: Deklarasi model, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Pengumuman extends Model
{
    use HasFactory;

    protected $table = 'pengumuman';

    protected $fillable = [
        'judul',
        'isi',
        'is_active',
    ];

    protected $casts = [
        'is_active' => 'boolean',
    ];
}
```
- Arti: Model ringkas untuk tabel `pengumuman` dengan tiga kolom yang dapat diisi massal dan konversi boolean pada kolom `is_active`.
- Fungsi: Saat admin mempublikasikan atau menonaktifkan pengumuman, kolom `is_active` dibaca dan ditulis sebagai `true`/`false` oleh Eloquent.
- Kegunaan: Memungkinkan pengelola menyimpan arsip pengumuman lama sambil mengatur mana saja yang masih tampil di halaman beranda penyewa.
- Manfaat & Dampak: Sederhana dan langsung pakai; jika suatu saat butuh filter aktif berulang di banyak tempat, pola `scopeAktif()` seperti di `Faq` atau `Gallery` bisa ditambahkan di sini.

**Catatan Baris Kritis**
- File ini murni boilerplate definisi model datar tanpa jalur keamanan atau query sensitif.

---

## `app/Models/Peraturan.php` (47 baris)

**Konteks File**
Model `Peraturan` menyimpan daftar tata tertib kost (jam bertamu, larangan membawa hewan, aturan kebersihan, dan sebagainya) pada tabel `peraturan`. Data ini dikelola admin lewat modul CMS peraturan dan ditampilkan berurutan berdasarkan kolom `urutan` pada halaman landing page maupun informasi penghuni.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Deklarasi model dan `$fillable`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Peraturan extends Model
{
    use HasFactory;

    protected $table = 'peraturan';

    protected $fillable = [
        'judul',
        'deskripsi',
        'ikon',
        'urutan',
    ];
```
- Arti: Menghubungkan model ke tabel `peraturan` dengan empat kolom utama untuk judul, uraian aturan, nama ikon, dan nomor urut tampil.
- Fungsi: Membuka mass assignment bagi form tambah/ubah tata tertib di panel admin.
- Kegunaan: Mengatur urutan dan visual ikon setiap poin peraturan kost tanpa perlu hardcode HTML di halaman publik.
- Manfaat & Dampak: Pengelola bisa menambah, menghapus, atau menukar urutan poin peraturan langsung dari dashboard tanpa menyentuh kode Blade.

#### Baris 21-47: Accessor warna badge ikon (`badge_color_class`) dan label ikon (`ikon_label`)
```php
    /**
     * Get CSS class for icon background badge.
     */
    public function getBadgeColorClassAttribute(): string
    {
        return match($this->ikon) {
            'sparkles' => 'bg-indigo-300 text-indigo-950 border-2 border-black dark:border-white',
            'bolt' => 'bg-amber-300 text-amber-950 border-2 border-black dark:border-white',
            'computer-desktop' => 'bg-blue-300 text-blue-950 border-2 border-black dark:border-white',
            'credit-card' => 'bg-green-300 text-green-950 border-2 border-black dark:border-white',
            'exclamation-triangle' => 'bg-rose-300 text-rose-950 border-2 border-black dark:border-white',
            'user-group' => 'bg-teal-300 text-teal-950 border-2 border-black dark:border-white',
            'shield-alert' => 'bg-red-300 text-red-950 border-2 border-black dark:border-white',
            'no-symbol' => 'bg-orange-300 text-orange-950 border-2 border-black dark:border-white',
            'moon' => 'bg-purple-300 text-purple-950 border-2 border-black dark:border-white',
            default => 'bg-slate-300 text-slate-950 border-2 border-black dark:border-white',
        };
    }

    /**
     * Get readable icon label.
     */
    public function getIkonLabelAttribute(): string
    {
        return str_replace('-', ' ', $this->ikon ?? '');
    }
}
```
- Arti: Memetakan nama ikon Heroicons ke kombinasi kelas utilitas Tailwind CSS bergaya neobrutalism, serta mengubah nama ikon berkebab-case menjadi teks berjarak spasi.
- Fungsi: `getBadgeColorClassAttribute()` memilih warna latar, teks, dan border kontras (`border-2 border-black dark:border-white`) untuk 9 pilihan ikon plus fallback `bg-slate-300`. `getIkonLabelAttribute()` mengganti tanda hubung `-` menjadi spasi sambil melindungi nilai `null` dengan `?? ''` (misalnya `'shield-alert'` menjadi `'shield alert'`).
- Kegunaan: Memberi variasi warna kotak ikon pada kartu peraturan di landing page dan menampilkan nama ikon yang rapi di tabel CMS admin.
- Manfaat & Dampak: Karena nama kelas Tailwind ditulis lengkap (bukan dirakit dinamis seperti `"bg-{$color}-300"`), Tailwind v4/JIT bisa mendeteksi dan mengompilasi semua kelas warna tersebut saat build Vite tanpa terbuang oleh tree-shaking.

**Catatan Baris Kritis**
- File ini murni model konten dan helper presentasi tampilan tanpa jalur keamanan atau manipulasi transaksi kritis; pastikan setiap nama kelas warna Tailwind baru yang ditambahkan ke `match` tetap ditulis sebagai string utuh agar terbaca oleh compiler CSS.

---

## `app/Models/Faq.php` (35 baris)

**Konteks File**
Model `Faq` mengelola daftar pertanyaan yang sering diajukan calon penghuni beserta jawabannya pada tabel `faqs`. Model ini diinput oleh admin melalui CMS FAQ dan dipanggil di landing page publik dengan scope `aktif()` agar hanya pertanyaan aktif yang tampil sesuai urutan.

### Bedah Per Baris / Blok Kode

#### Baris 1-35: Deklarasi kelas, `$fillable`, `$casts`, dan `scopeAktif()`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Faq extends Model
{
    use HasFactory;

    protected $table = 'faqs';

    protected $fillable = [
        'pertanyaan',
        'jawaban',
        'urutan',
        'is_active',
    ];

    protected $casts = [
        'is_active' => 'boolean',
    ];

    /**
     * Scope a query to only include active FAQs, ordered by sequence ascending.
     *
     * @param \Illuminate\Database\Eloquent\Builder $query
     * @return \Illuminate\Database\Eloquent\Builder
     */
    public function scopeAktif($query)
    {
        return $query->where('is_active', true)->orderBy('urutan', 'asc');
    }
}
```
- Arti: Menghubungkan model ke tabel `faqs`, mengaktifkan mass assignment untuk empat kolom konten, mengonversi `is_active` ke boolean, dan menyediakan query scope `aktif()`.
- Fungsi: Memanggil `Faq::aktif()->get()` otomatis menghasilkan SQL `WHERE is_active = 1 ORDER BY urutan ASC`.
- Kegunaan: Mengisi komponen accordion FAQ di halaman depan publik supaya pertanyaan paling umum (seperti lokasi, jam malam, atau syarat sewa) selalu tampil paling atas sesuai prioritas admin.
- Manfaat & Dampak: Pengurutan `orderBy('urutan', 'asc')` yang dibundel di dalam `scopeAktif()` menjamin tampilan FAQ publik tidak pernah acak walau controller lupa menulis `orderBy` secara manual.

**Catatan Baris Kritis**
- File ini murni model CMS sederhana dengan satu query scope; tidak terdapat jalur keamanan atau transaksi sensitif di dalamnya.

---

## `app/Models/Gallery.php` (55 baris)

**Konteks File**
Model `Gallery` menyimpan foto-foto area kost (fasilitas bersama, eksterior, parkiran, dapur) pada tabel `galleries` untuk ditampilkan di bagian galeri landing page publik. Model ini dikelola oleh admin melalui modul galeri dan menggunakan accessor bergaya Laravel modern (`Attribute::make`) serta scope `aktif()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-26: Deklarasi kelas, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Str;

class Gallery extends Model
{
    use HasFactory;

    protected $table = 'galleries';

    protected $fillable = [
        'judul',
        'deskripsi',
        'foto',
        'urutan',
        'is_active',
    ];

    protected $casts = [
        'is_active' => 'boolean',
    ];
```
- Arti: Menghubungkan model ke tabel `galleries`, memuat helper `Attribute` dan `Str`, membuka lima kolom untuk pengisian massal, dan mengonversi `is_active` menjadi boolean.
- Fungsi: Menyiapkan struktur dasar item galeri yang terdiri dari judul foto, deskripsi singkat, path/URL gambar, nomor urutan, dan status tayang.
- Kegunaan: Mengelola foto dokumentasi lingkungan kost yang dapat dihidupkan, dimatikan, atau diatur urutannya dari panel admin.
- Manfaat & Dampak: Pemisahan status `is_active` membuat admin bisa menyembunyikan foto lama (misalnya area yang sedang direnovasi) tanpa menghapus berkasnya dari database.

#### Baris 28-55: Accessor `fotoUrl()` hybrid (URL eksternal vs storage lokal) dan `scopeAktif()`
```php
    /**
     * Accessor untuk mendapatkan URL foto yang valid (HTTP URL vs Storage Local).
     */
    protected function fotoUrl(): Attribute
    {
        return Attribute::make(
            get: function () {
                if (!$this->foto) {
                    return null;
                }
                return Str::startsWith($this->foto, ['http://', 'https://'])
                    ? $this->foto
                    : asset('storage/' . $this->foto);
            }
        );
    }

    /**
     * Scope a query to only include active gallery items, ordered by sequence ascending.
     *
     * @param \Illuminate\Database\Eloquent\Builder $query
     * @return \Illuminate\Database\Eloquent\Builder
     */
    public function scopeAktif($query)
    {
        return $query->where('is_active', true)->orderBy('urutan', 'asc');
    }
}
```
- Arti: Menghasilkan URL gambar siap pakai bagi tag `<img>` sekaligus menyediakan query scope untuk menarik foto aktif sesuai urutan.
- Fungsi: Saat `$gallery->foto_url` dibaca, closure `get` mengecek apakah kolom `foto` kosong (kembalikan `null`). Jika terisi dan diawali `http://` atau `https://`, string dikembalikan apa adanya; jika berupa path relatif hasil unggahan lokal, ia dibungkus memakai `asset('storage/' . $this->foto)`. `scopeAktif()` menyaring `is_active = true` dan mengurutkannya menaik berdasarkan kolom `urutan`.
- Kegunaan: Mendukung sekaligus foto dummy dari seeder (berupa URL eksternal seperti Unsplash) dan foto asli yang diunggah admin ke disk lokal `storage/app/public`.
- Manfaat & Dampak: Template galeri di landing page cukup memakai `$item->foto_url` tanpa perlu peduli apakah sumber gambarnya berasal dari seeder eksternal atau upload lokal.

**Catatan Baris Kritis**
- Baris 38-40: Karena URL eksternal dengan awalan `http://` atau `https://` dikembalikan langsung apa adanya, pastikan validasi di controller galeri hanya mengizinkan unggahan file gambar atau memvalidasi URL secara ketat agar tidak ada tautan eksternal berbahaya yang lolos ke halaman publik.

---

## `app/Models/CustomerReview.php` (57 baris)

**Konteks File**
Model `CustomerReview` menyimpan ulasan dan rating bintang dari penghuni maupun alumni kost pada tabel `customer_reviews`. Model ini dikelola oleh `Admin\CustomerReviewController` dan ditampilkan sebagai bagian testimoni pada landing page publik untuk membangun kepercayaan calon penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-26: Deklarasi kelas, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Storage;

class CustomerReview extends Model
{
    use HasFactory;

    protected $table = 'customer_reviews';

    protected $fillable = [
        'nama',
        'pekerjaan',
        'bintang',
        'ulasan',
        'foto',
    ];

    protected $casts = [
        'bintang' => 'integer',
    ];
```
- Arti: Menghubungkan model ke tabel `customer_reviews`, membuka lima kolom testimoni untuk mass assignment, dan memastikan nilai rating `bintang` selalu berupa integer.
- Fungsi: Casting `'bintang' => 'integer'` memudahkan perulangan ikon bintang (`for ($i = 1; $i <= $review->bintang; $i++)`) di Blade maupun perhitungan rata-rata rating.
- Kegunaan: Menyimpan nama pemberi ulasan, pekerjaan atau statusnya (misal Mahasiswa UNDIP atau Karyawan Swasta), jumlah bintang 1-5, isi testimoni, dan foto profil opsional.
- Manfaat & Dampak: Data testimoni terpisah rapi dari tabel `users`, sehingga admin bisa mengkurasi ulasan dari Google Maps atau mantan penghuni yang sudah tidak punya akun aktif.

#### Baris 28-57: Tiga accessor `Attribute::make` (`fotoUrl`, `initials`, `pekerjaanFormatted`)
```php
    /**
     * Accessor untuk URL Foto Pelanggan / Storage
     */
    protected function fotoUrl(): Attribute
    {
        return Attribute::make(
            get: fn () => $this->foto ? Storage::url($this->foto) : null
        );
    }

    /**
     * Accessor untuk Inisial Nama Pelanggan
     */
    protected function initials(): Attribute
    {
        return Attribute::make(
            get: fn () => mb_strtoupper(mb_substr($this->nama ?? 'P', 0, 1, 'UTF-8'), 'UTF-8')
        );
    }

    /**
     * Accessor untuk Pekerjaan Formatted
     */
    protected function pekerjaanFormatted(): Attribute
    {
        return Attribute::make(
            get: fn () => $this->pekerjaan ?: 'Penyewa Kost'
        );
    }
}
```
- Arti: Menyediakan tiga atribut tampilan: URL foto dari `Storage`, satu huruf inisial kapital untuk avatar cadangan, dan label pekerjaan dengan teks default.
- Fungsi: `fotoUrl()` memakai `Storage::url($this->foto)` bila kolom `foto` terisi dan `null` bila kosong. `initials()` mengambil karakter pertama dari `$this->nama` (atau `'P'` jika null) memakai fungsi multibyte `mb_substr` dan `mb_strtoupper` dalam encoding UTF-8. `pekerjaanFormatted()` memanfaatkan operator Elvis `?:` sehingga nilai `null` maupun string kosong `''` otomatis jatuh ke `'Penyewa Kost'`.
- Kegunaan: Merender kartu testimoni di landing page dengan rapi walau admin tidak mengisi foto atau kolom pekerjaan pelanggan.
- Manfaat & Dampak: Penggunaan fungsi `mb_*` membuat pemotongan karakter aman terhadap huruf beraksen atau karakter Unicode tanpa menghasilkan karakter rusak.

**Catatan Baris Kritis**
- Baris 34: `Storage::url($this->foto)` mengasumsikan `FILESYSTEM_DISK` default mengarah ke disk yang bisa diakses publik (atau symlink `public/storage` terpasang) dan kolom `foto` tidak berisi URL `https://` eksternal; jika suatu saat seeder mengisi URL penuh ke `foto`, `Storage::url()` akan menempelkan `/storage/` di depan URL eksternal tersebut.

---

## `app/Models/Setting.php` (127 baris)

**Konteks File**
Model `Setting` mengelola seluruh konfigurasi dinamis situs (teks hero landing page, kontak WhatsApp, informasi rekening bank, embed Google Maps, konfigurasi tiga paket promo, hingga teks Tentang Kami) dalam skema key-value di tabel `settings`. Model ini dipakai hampir di seluruh aplikasi, termasuk `Kamar::kalkulasiHargaSewa()`, `Kamar::getPromoPackagesAttribute()`, `Admin\SettingController`, `SettingObserver`, dan mayoritas template Blade. Keunikan file ini terletak pada primary key string dan arsitektur cache dua lapisnya.

### Bedah Per Baris / Blok Kode

#### Baris 1-31: Primary key string, `$fillable`, `$defaults`, dan cache lapis pertama `$requestCache`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Setting extends Model
{
    protected $table = 'settings';

    protected $primaryKey = 'key';

    public $incrementing = false;

    protected $keyType = 'string';

    protected $fillable = [
        'key',
        'value',
    ];

    /**
     * Default configurations for the landing page and system settings.
     */
    public static array $defaults = [];

    /**
     * Cache for setting values to prevent duplicate queries during a single request lifecycle.
     */
    protected static $requestCache = [];
```
- Arti: Mengonfigurasi tabel key-value dengan kolom `key` bertipe string sebagai primary key non-auto-increment, sekaligus menyiapkan penampung statis `$defaults` dan `$requestCache` di memori PHP.
- Fungsi: Tiga properti `$primaryKey = 'key'`, `$incrementing = false`, dan `$keyType = 'string'` wajib diset bersamaan agar `Setting::find('contact_whatsapp')` mencari berdasarkan string `key`, bukan memaksanya menjadi integer `0`. Properti statis `$requestCache` berfungsi sebagai cache lapis pertama (in-memory per siklus request HTTP).
- Kegunaan: Memungkinkan pemanggilan `Setting::get('logo_text')` puluhan kali dalam satu render halaman tanpa memukul Redis/file cache maupun database berulang kali.
- Manfaat & Dampak: Jika `$keyType = 'string'` atau `$incrementing = false` lupa ditulis, Eloquent akan meng-cast primary key menjadi integer `0` saat serialisasi atau `find()`, membuat penyimpanan pengaturan kacau total.

#### Baris 32-48: Hook `booted()` untuk sinkronisasi defaults dan invalidasi cache dua lapis
```php
    /**
     * Boot model events to sync request cache and defaults.
     */
    protected static function booted()
    {
        self::$defaults = config('settings.defaults', []);

        static::saved(function ($setting) {
            self::$requestCache[$setting->key] = $setting->value;
            \Illuminate\Support\Facades\Cache::forget('setting:' . $setting->key);
        });

        static::deleted(function ($setting) {
            unset(self::$requestCache[$setting->key]);
            \Illuminate\Support\Facades\Cache::forget('setting:' . $setting->key);
        });
    }
```
- Arti: Saat model `Setting` diinisialisasi, ia menyalin konfigurasi bawaan dari `config/settings.php` dan memasang pendengar event `saved` serta `deleted` untuk membersihkan kedua lapis cache.
- Fungsi: Setiap kali sebuah pengaturan dibuat atau diubah lewat Eloquent (`save()`, `create()`, `updateOrCreate()`), hook `static::saved` langsung memperbarui nilai terbaru di `$requestCache` sekaligus menghapus key `'setting:' . $setting->key` dari Laravel Cache (lapis kedua). Ketika dihapus lewat `delete()`, key dihapus dari `$requestCache` dengan `unset()` dan dibuang dari Laravel Cache.
- Kegunaan: Menjamin perubahan nomor WhatsApp, nama bank, atau diskon promo oleh admin langsung terasa seketika pada request berikutnya tanpa harus menjalankan `php artisan cache:clear`.
- Manfaat & Dampak: Menjaga konsistensi dua lapis cache secara otomatis. Tanpa hook `saved` dan `deleted`, perubahan pengaturan di panel admin akan tertahan hingga 24 jam (86400 detik) sebelum muncul di halaman publik.

#### Baris 50-69: Pembacaan pengaturan dengan cache dua lapis (`Setting::get`)
```php
    /**
     * Get a setting value by key with optional custom default fallback.
     */
    public static function get(string $key, $default = null)
    {
        if (array_key_exists($key, self::$requestCache)) {
            return self::$requestCache[$key];
        }

        $value = \Illuminate\Support\Facades\Cache::remember('setting:' . $key, 86400, function () use ($key, $default) {
            $setting = self::find($key);
            if ($setting && $setting->value !== null && $setting->value !== '') {
                return $setting->value;
            }
            return $default ?? config("settings.defaults.{$key}");
        });

        self::$requestCache[$key] = $value;
        return $value;
    }
```
- Arti: Mengambil nilai suatu pengaturan melalui jalur cepat tiga tingkat: memori PHP per-request, Laravel Cache lintas-request (24 jam), lalu query database dengan fallback ke nilai default.
- Fungsi: Pertama, `array_key_exists($key, self::$requestCache)` mengecek lapis 1 (memakai `array_key_exists`, bukan `isset`, sehingga nilai `null` yang sah tetap dianggap cache hit). Bila belum ada di memori request, kode masuk ke lapis 2 `Cache::remember('setting:' . $key, 86400, ...)` yang hanya mengeksekusi `self::find($key)` ke database saat cache miss. Bila baris ditemukan dan `value` tidak null maupun string kosong, nilai database dipakai; selain itu, jatuh ke `$default` lalu ke `config("settings.defaults.{$key}")`. Hasil akhirnya disimpan ke `$requestCache[$key]` sebelum dikembalikan.
- Kegunaan: Menjadi pintu masuk utama membaca semua setting situs di controller, service, model `Kamar`, dan puluhan template Blade.
- Manfaat & Dampak: Mengurangi puluhan query `SELECT * FROM settings WHERE key = ...` pada setiap kali landing page dibuka menjadi nol query saat cache hangat, sekaligus menghemat pemanggilan I/O file/Redis cache pada pemanggilan kedua dan seterusnya di dalam request yang sama.

#### Baris 71-93: Lookup persentase diskon promo berdasarkan tipe dan durasi sewa
```php
    /**
     * Get discount percentage for a specific rental type and duration.
     */
    public static function getDiscountForDuration(string $tipeSewa, int $durasi): float
    {
        for ($i = 1; $i <= 3; $i++) {
            $pkgType = self::get("promo_pkg{$i}_type");
            $pkgDuration = (int) self::get("promo_pkg{$i}_duration");

            if ($pkgType === $tipeSewa && $pkgDuration === $durasi) {
                return (float) self::get("promo_pkg{$i}_discount");
            }
        }

        $packages = config('settings.defaults.promo_section.packages', []);
        foreach ($packages as $pkg) {
            if (($pkg['type'] ?? '') === $tipeSewa && ((int) ($pkg['duration'] ?? 0)) === $durasi) {
                return (float) ($pkg['discount_percentage'] ?? 0);
            }
        }

        return 0.0;
    }
```
- Arti: Mencari persentase diskon yang berlaku untuk kombinasi tipe sewa (misalnya `'bulanan'`) dan durasi tertentu (misalnya `3` atau `12`).
- Fungsi: Loop pertama memeriksa tiga paket flat di database/setting (`promo_pkg1_*` sampai `promo_pkg3_*`) melalui `self::get()`. Begitu tipe dan durasi cocok persis, angka diskon dikembalikan dalam tipe `float`. Jika tidak ada yang cocok, method ini melakukan fallback ke array terstruktur `config('settings.defaults.promo_section.packages', [])` sebelum akhirnya mengembalikan `0.0`.
- Kegunaan: Dipanggil langsung oleh `Kamar::kalkulasiHargaSewa()` saat menghitung harga akhir reservasi.
- Manfaat & Dampak: Admin dapat mengubah diskon paket triwulan atau tahunan secara dinamis dari panel setting, sementara fallback ke `config/settings.php` menjaga aturan promo tetap punya sandaran jika baris setting belum lengkap.

#### Baris 95-127: Formatter nomor WhatsApp, delegasi sanitasi Google Maps, dan reset cache test
```php
    /**
     * Format WhatsApp phone number for wa.me links.
     */
    public static function formatWhatsapp(string $nomor): string
    {
        $nomor = preg_replace('/[^0-9]/', '', $nomor);

        if (str_starts_with($nomor, '0')) {
            $nomor = '62' . substr($nomor, 1);
        } elseif (!str_starts_with($nomor, '62')) {
            $nomor = '62' . $nomor;
        }

        return $nomor;
    }

    /**
     * Sanitasi tag iframe Google Maps agar aman dan responsif (Delegated ke SanitizerService).
     */
    public static function sanitizeGoogleMapsEmbed(string $value): string
    {
        return \App\Services\SanitizerService::sanitizeGoogleMapsEmbed($value);
    }

    /**
     * Clear the static request cache (used in testing).
     */
    public static function clearRequestCache(): void
    {
        self::$requestCache = [];
    }
}
```
- Arti: Tiga helper statis untuk menormalkan nomor HP ke format internasional `62...`, mendelegasikan sanitasi HTML `<iframe>` Google Maps ke `SanitizerService`, dan mengosongkan cache memori request.
- Fungsi: `formatWhatsapp()` menghapus seluruh karakter non-digit (`+`, spasi, tanda hubung `-`, tanda kurung) lewat regex `/[^0-9]/`, mengganti awalan `0` menjadi `62`, atau menempelkan `62` di depan bila belum berawalan `62`. `sanitizeGoogleMapsEmbed()` bertindak sebagai facade tipis ke `\App\Services\SanitizerService::sanitizeGoogleMapsEmbed($value)`. `clearRequestCache()` mereset array statis `$requestCache` menjadi kosong `[]`.
- Kegunaan: `formatWhatsapp()` dipakai saat menyusun URL `https://wa.me/{nomor}` agar tombol chat WhatsApp tidak rusak hanya karena admin mengetik `0895-3300-31313` atau `+62 895...`. `sanitizeGoogleMapsEmbed()` dipanggil di `Admin\SettingController` baris 140 sebelum menyimpan kode embed peta, sedangkan `clearRequestCache()` dipanggil di suite testing agar nilai setting dari test pertama tidak bocor ke test berikutnya.
- Manfaat & Dampak: Delegasi sanitasi ke `SanitizerService` menjaga model `Setting` tidak membengkak oleh logika parsing DOM/regex HTML, sementara `formatWhatsapp()` menghilangkan bug tautan `wa.me/08...` yang tidak dikenali WhatsApp.

**Catatan Baris Kritis**
- Baris 59-65: Parameter `$default` di `Setting::get($key, $default)` ikut tersimpan ke dalam `Cache::remember('setting:' . $key, 86400, ...)` apabila baris DB kosong atau belum ada. Jika pemanggil pertama mengoper `$default = 'bulanan'`, maka pemanggil kedua untuk key yang sama dengan `$default = 'harian'` tetap akan menerima `'bulanan'` dari cache selama 24 jam!
- Baris 39-47: Invalidasi cache hanya berjalan lewat event Eloquent (`saved`/`deleted`). Mengubah tabel `settings` langsung lewat `DB::table('settings')->update(...)` atau SQL manual tidak akan membersihkan `Cache` maupun `$requestCache`.
- Baris 100-108: Jika `formatWhatsapp('')` dipanggil dengan string kosong atau teks tanpa angka sama sekali, `$nomor` menjadi `''`, tidak diawali `'0'` maupun `'62'`, sehingga masuk ke cabang `elseif` dan mengembalikan `'62'` mentah tanpa nomor tujuan.
- Baris 122-125: Jika di masa depan proyek dijalankan di atas server stateful seperti Laravel Octane (Swoole/RoadRunner), properti statis `$requestCache` akan bertahan antar-request dan wajib di-reset lewat `clearRequestCache()` pada setiap siklus request.

---

## `app/Models/LogNotifikasi.php` (84 baris)

**Konteks File**
Model `LogNotifikasi` mencatat riwayat pengiriman notifikasi eksternal (email maupun WhatsApp) kepada penyewa terkait tagihan atau pengumuman pada tabel `log_notifikasi`. Model ini diisi oleh service/job pengiriman notifikasi, ditampilkan di halaman manajemen notifikasi admin (`Admin\NotifikasiController`), serta dibersihkan secara berkala oleh command `ClearOldNotificationLogs` dan `AbhPurgeTrash`.

### Bedah Per Baris / Blok Kode

#### Baris 1-29: Deklarasi kelas, `$timestamps = false`, `$fillable`, dan `$casts`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class LogNotifikasi extends Model
{
    use HasFactory;

    protected $table = 'log_notifikasi';

    public $timestamps = false;

    protected $fillable = [
        'penyewa_id',
        'tagihan_id',
        'channel',
        'event',
        'status',
        'pesan',
        'error_msg',
    ];

    protected $casts = [
        'created_at' => 'datetime',
    ];
```
- Arti: Menghubungkan model ke tabel `log_notifikasi` tanpa pengelolaan kolom `updated_at`, mendaftarkan tujuh kolom log pengiriman, dan mengonversi `created_at` menjadi datetime Carbon.
- Fungsi: Mencatat siapa penyewa tujuan, tagihan terkait (opsional), kanal (`email`/`whatsapp`), jenis `event`, `status` terkirim atau gagal, isi `pesan`, serta `error_msg` jika gateway gagal mengirim.
- Kegunaan: Memberi pengelola rekam jejak apakah pengingat jatuh tempo atau pesan ke wali benar-benar terkirim, sekaligus pesan error teknis bila ada kegagalan SMTP atau API WhatsApp.
- Manfaat & Dampak: Sifat log notifikasi adalah write-once (tidak diedit ulang), sehingga `$timestamps = false` sesuai dengan skema tabel yang hanya memiliki `created_at`.

#### Baris 31-45: Relasi ke `Penyewa` (dengan `withTrashed`) dan `Tagihan`
```php
    /**
     * Relasi ke model Penyewa (belongsTo).
     */
    public function penyewa(): BelongsTo
    {
        return $this->belongsTo(Penyewa::class, 'penyewa_id', 'id')->withTrashed();
    }

    /**
     * Relasi ke model Tagihan (belongsTo).
     */
    public function tagihan(): BelongsTo
    {
        return $this->belongsTo(Tagihan::class, 'tagihan_id', 'id');
    }
```
- Arti: Menghubungkan setiap baris log pengiriman ke penyewa penerima dan tagihan yang memicunya.
- Fungsi: `penyewa()` menyertakan `->withTrashed()` agar baris log lama tetap menampilkan identitas penyewa walau sudah di-soft-delete. `tagihan()` merujuk ke `Tagihan` tanpa `withTrashed()` karena model `Tagihan` memang tidak memakai `SoftDeletes`.
- Kegunaan: Dipakai di `Admin\NotifikasiController` baris 28 (`LogNotifikasi::with(['penyewa.user', 'penyewa.kamar'])`) untuk merender tabel log pengiriman.
- Manfaat & Dampak: Eager loading lintas relasi tetap utuh walau sebagian penghuni sudah keluar dari kost.

#### Baris 47-84: Accessor format teks dan serializer modal Alpine.js (`toModalPayload`)
```php
    /**
     * Accessor untuk nama event yang terformat rapi.
     */
    public function getFormattedEventAttribute(): string
    {
        return str_replace('_', ' ', $this->event ?? '');
    }

    /**
     * Accessor untuk tanggal dibuat yang terformat rapi.
     */
    public function getFormattedCreatedAtAttribute(): string
    {
        return $this->created_at ? $this->created_at->format('d M Y H:i') : '-';
    }

    /**
     * Accessor untuk pesan dengan fallback otomatis.
     */
    public function getPesanDisplayAttribute(): string
    {
        return $this->pesan ?? 'Notifikasi otomatis (Isi pesan dinamis)';
    }

    /**
     * Format payload yang aman untuk modal Alpine.js.
     */
    public function toModalPayload(): array
    {
        return [
            'channel' => $this->channel,
            'event' => $this->formatted_event,
            'status' => $this->status,
            'pesan' => $this->pesan_display,
            'waktu' => $this->formatted_created_at,
        ];
    }
}
```
- Arti: Tiga accessor untuk merapikan nama event, waktu kirim, dan isi pesan cadangan, diikuti satu method yang merakit array ringkas siap kirim ke modal detail Alpine.js.
- Fungsi: `getFormattedEventAttribute()` mengganti underscore di nama event menjadi spasi (misalnya `'tagihan_terlambat'` menjadi `'tagihan terlambat'`). `getFormattedCreatedAtAttribute()` memformat `created_at` menjadi `'d M Y H:i'` atau `'-'` jika kosong. `getPesanDisplayAttribute()` mengganti isi pesan kosong dengan teks cadangan. `toModalPayload()` menyatukan lima field aman (`channel`, `event`, `status`, `pesan`, `waktu`) ke dalam satu array asosiatif.
- Kegunaan: Diserialisasi ke tombol detail pada tabel riwayat notifikasi admin agar modal Alpine.js bisa menampilkan detail pesan tanpa request AJAX tambahan dan tanpa membocorkan kolom `error_msg` internal atau relasi besar ke DOM HTML.
- Manfaat & Dampak: Menyaring hanya lima atribut yang dibutuhkan modal membuat ukuran HTML halaman jauh lebih kecil dan memisahkan urusan format data dari template Blade.

**Catatan Baris Kritis**
- Baris 15 dan 27-29: Sama seperti `ChatMessage`, karena `$timestamps = false`, nilai `created_at` tidak diisi otomatis oleh Eloquent saat `create()`; bila skema database tidak mendefinisikan default `CURRENT_TIMESTAMP`, kolom `created_at` bisa kosong sehingga `ClearOldNotificationLogs` (`where('created_at', '<', $threshold)`) tidak akan pernah membersihkan baris tersebut.

---

## `app/Models/NotifikasiKhusus.php` (106 baris)

**Konteks File**
Model `NotifikasiKhusus` berfungsi sebagai audit trail (catatan aktivitas penting sistem) pada tabel `notifikasi_khusus`, mencatat perubahan kamar, pengeluaran, pengaturan, status penyewa, hingga event transaksi dari webhook. Model ini dipanggil secara terpusat oleh `NotifikasiKhususSubscriber` (10 titik pemanggilan) serta empat observer (`KamarObserver`, `PengeluaranObserver`, `PenyewaObserver`, `SettingObserver`), lalu ditampilkan ke admin melalui `resources/views/admin/notifikasi-khusus/index.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-34: Deklarasi kelas, `$fillable`, cast JSON `data_detail`, dan relasi `user()`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class NotifikasiKhusus extends Model
{
    use HasFactory;

    protected $table = 'notifikasi_khusus';

    protected $fillable = [
        'sumber',
        'tipe_aktivitas',
        'deskripsi',
        'data_detail',
        'user_id',
    ];

    protected $casts = [
        'data_detail' => 'array',
    ];

    /**
     * Relasi ke model User (yang memicu aksi, jika ada).
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class, 'user_id', 'id')->withTrashed();
    }
```
- Arti: Menghubungkan model ke tabel `notifikasi_khusus`, membuka lima kolom audit untuk mass assignment, mengubah kolom JSON `data_detail` menjadi array otomatis, dan mengaitkan log dengan user pemicunya.
- Fungsi: Cast `'data_detail' => 'array'` memungkinkan observer langsung melempar `$kamar->toArray()` atau `$kamar->getChanges()` sebagai snapshot data. Relasi `user()` menambahkan `->withTrashed()` agar jejak siapa yang dulu melakukan perubahan tetap utuh walaupun akun user tersebut sudah dihapus lunak.
- Kegunaan: Menyimpan rekaman forensik aktivitas di seluruh sistem: modul asal (`sumber`), jenis aksi (`tipe_aktivitas`), ringkasan teks (`deskripsi`), payload lengkap (`data_detail`), dan pelaku (`user_id`, boleh `null` untuk aksi otomatis/webhook).
- Manfaat & Dampak: Jejak audit tetap bisa ditelusuri kapan saja saat pengelola ingin mengecek siapa yang mengubah harga kamar, menghapus pengeluaran, atau mengubah nomor rekening.

#### Baris 36-73: Tiga accessor modern (`formattedTipeAktivitas`, `pemicuText`, `sumberBadgeClass`)
```php
    /**
     * Accessor: Format tipe aktivitas tanpa underscore
     */
    protected function formattedTipeAktivitas(): Attribute
    {
        return Attribute::make(
            get: fn () => str_replace('_', ' ', strtoupper($this->tipe_aktivitas))
        );
    }

    /**
     * Accessor: Text pemicu aktivitas (User / System)
     */
    protected function pemicuText(): Attribute
    {
        return Attribute::make(
            get: function () {
                if (!$this->user) {
                    return 'System / Webhook Callback';
                }
                return "{$this->user->nama} (" . ucfirst($this->user->role) . ")";
            }
        );
    }

    /**
     * Accessor: Class badge warna berdasarkan sumber log
     */
    protected function sumberBadgeClass(): Attribute
    {
        return Attribute::make(
            get: fn () => match($this->sumber) {
                'reservasi' => 'bg-emerald-100 dark:bg-emerald-950 text-emerald-800 dark:text-emerald-300 border-emerald-800 dark:border-emerald-300',
                'tagihan' => 'bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 border-amber-800 dark:border-amber-300',
                default => 'bg-purple-100 dark:bg-purple-950 text-purple-800 dark:text-purple-300 border-purple-800 dark:border-purple-300',
            }
        );
    }
```
- Arti: Tiga properti tampilan yang merapikan nama tipe aktivitas menjadi huruf kapital berspasi, memformat identitas pelaku aksi, dan memilih warna badge berdasarkan sumber log.
- Fungsi: `formattedTipeAktivitas()` mengubah `'status_updated'` menjadi `'STATUS UPDATED'`. `pemicuText()` mengembalikan `'System / Webhook Callback'` bila `user` kosong (misalnya aksi berasal dari cron job atau webhook Midtrans), atau format `"Nama User (Admin)"` bila dipicu akun yang login. `sumberBadgeClass()` memberi warna hijau emerald untuk `'reservasi'`, kuning amber untuk `'tagihan'`, dan ungu untuk sumber lainnya (kamar, pengeluaran, setting, penyewa).
- Kegunaan: Digunakan langsung oleh tabel log audit dan dirangkum lagi ke dalam `toDetailPayload()`.
- Manfaat & Dampak: Membedakan sekilas mana aktivitas yang dipicu manusia dan mana yang dipicu otomatis oleh sistem/webhook Midtrans.

#### Baris 75-106: Serializer modal detail (`toDetailPayload`) dan helper pencatatan terpusat (`log`)
```php
    /**
     * Payload terstruktur untuk Alpine.js Modal Detail
     */
    public function toDetailPayload(): array
    {
        return [
            'id' => $this->id,
            'sumber' => strtoupper($this->sumber),
            'tipe' => $this->formatted_tipe_aktivitas,
            'deskripsi' => $this->deskripsi,
            'user' => $this->pemicu_text,
            'waktu' => $this->created_at->format('d M Y H:i:s') . ' (' . $this->created_at->diffForHumans() . ')',
            'detail' => $this->data_detail,
        ];
    }

    /**
     * Helper static method untuk mencatat notifikasi khusus / audit log
     */
    public static function log(string $sumber, string $tipeAktivitas, string $deskripsi, $dataDetail = null, ?int $userId = null): self
    {
        $resolvedUserId = $userId ?? (auth()->check() ? auth()->id() : null);

        return self::create([
            'sumber' => $sumber,
            'tipe_aktivitas' => $tipeAktivitas,
            'deskripsi' => $deskripsi,
            'data_detail' => $dataDetail,
            'user_id' => $resolvedUserId,
        ]);
    }
}
```
- Arti: Menyediakan pembuat payload terstruktur untuk modal inspeksi JSON di halaman admin dan method statis satu baris untuk merekam entri audit baru dari mana saja.
- Fungsi: `toDetailPayload()` membentuk array 7 field (`id`, `sumber`, `tipe`, `deskripsi`, `user`, `waktu` lengkap dengan format relatif `diffForHumans()`, serta array `detail`) yang disuntikkan ke modal lewat `Js::from($log->toDetailPayload())` di `admin/notifikasi-khusus/index.blade.php` baris 166. Sementara itu, `NotifikasiKhusus::log(...)` otomatis mengisi `user_id` dari parameter eksplisit `$userId`, atau dari `auth()->id()` jika ada user yang sedang login, atau `null` jika berjalan di background/webhook, lalu menyimpannya lewat `self::create(...)`.
- Kegunaan: Menjadi titik catat tunggal seluruh audit log proyek yang dipanggil oleh `NotifikasiKhususSubscriber` dan seluruh observer.
- Manfaat & Dampak: Pemanggil tidak perlu mengulang pengecekan `auth()->check() ? auth()->id() : null` di puluhan baris observer maupun listener.

**Catatan Baris Kritis**
- Baris 86: `$this->created_at->format(...)` mengasumsikan `created_at` tidak pernah `null`. Jika ada data hasil seed manual tanpa timestamp `created_at`, pemanggilan `toDetailPayload()` akan melempar `Error: Call to a member function format() on null`; memakai null-safe operator (`$this->created_at?->format(...)`) akan lebih aman.
- Baris 94-105: `NotifikasiKhusus::log()` menerima `$dataDetail` mentah apa adanya. Karena observer seperti `KamarObserver` atau listener lain bisa mengirimkan `$model->toArray()`, pastikan tidak ada data sensitif seperti password mentah, token API, atau `signature_key` Midtrans yang ikut diselipkan ke `$dataDetail` sebab nilainya dirender utuh ke modal admin melalui `toDetailPayload()`.

---

## `app/Models/WhatsappClick.php` (26 baris)

**Konteks File**
Model `WhatsappClick` merekam setiap klik tombol WhatsApp oleh pengunjung pada landing page maupun halaman detail kamar ke tabel `whatsapp_clicks`. Data dicatat oleh `Public\LandingController::trackWhatsappClick()` (baris 264) dan diagregasi untuk metrik konversi bulanan di `DashboardAnalyticsService` (baris 106 dan 110).

### Bedah Per Baris / Blok Kode

#### Baris 1-26: Deklarasi kelas, `$fillable`, dan relasi `kamar()`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class WhatsappClick extends Model
{
    protected $table = 'whatsapp_clicks';

    protected $fillable = [
        'source',
        'kamar_id',
        'ip_address',
        'user_agent',
    ];

    /**
     * Get the room associated with this click.
     */
    public function kamar(): BelongsTo
    {
        return $this->belongsTo(Kamar::class, 'kamar_id');
    }
}
```
- Arti: Model analitik sederhana untuk mencatat asal tombol klik (`source`), kamar yang sedang dilihat (`kamar_id`, opsional), alamat IP, dan string browser (`user_agent`), disertai relasi `belongsTo` ke `Kamar`.
- Fungsi: Setiap kali pengunjung mengklik tombol tanya WhatsApp, endpoint tracking menyisipkan satu baris baru lengkap dengan timestamp `created_at` standar Eloquent. Relasi `kamar()` menghubungkan klik dari halaman detail kamar ke unit kamar terkait.
- Kegunaan: Memberi pengelola data analitik di dashboard admin mengenai total klik WhatsApp per bulan dan sumber mana (misalnya tombol melayang, hero, atau detail kamar tertentu) yang paling banyak mendatangkan minat calon penyewa.
- Manfaat & Dampak: Pengelola bisa menilai efektivitas tampilan landing page dan melihat kamar tipe mana yang paling sering ditanyakan pengunjung walau belum berujung reservasi.

**Catatan Baris Kritis**
- Baris 22-25: Relasi `kamar()` di model ini belum menggunakan `->withTrashed()` seperti halnya pada `Penyewa` dan `Reservasi`. Jika suatu saat dashboard analitik menampilkan daftar klik beserta nomor kamar untuk kamar yang sudah dihapus lunak, `$click->kamar` akan bernilai `null`.
- Baris 15-16: Menyimpan `ip_address` dan `user_agent` pengunjung tanpa pembersihan berkala membuat tabel `whatsapp_clicks` terus tumbuh seiring trafik dan menyimpan metadata pengunjung; pertimbangkan pruning berkala seperti `ClearOldNotificationLogs` bila trafik situs membesar.
