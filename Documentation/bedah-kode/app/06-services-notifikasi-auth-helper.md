[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode `app/` Klaster 06: Services notifikasi, autentikasi, kalender, dan sanitizer

Klaster ini mengumpulkan tujuh file layanan di bawah `app/Services/` yang memegang urusan lintas fitur di `asri-boarding-house`. Dua file pertama (`NotifikasiService.php` dan `NotificationTemplateBuilder.php`) mengurus seluruh pengiriman pesan WhatsApp lewat Fonnte serta email sistem lengkap dengan pencatatan audit. Tiga file berikutnya (`PortalRedirectResolver.php`, `AuthRedirectService.php`, dan `PenyewaAuthService.php`) mengatur pengalihan portal multi-role dan autentikasi fallback password awal penyewa. Dua file terakhir (`CalendarStyleHelper.php` dan `SanitizerService.php`) menyediakan utilitas tampilan warna jadwal kalender admin serta pembersihan tag `iframe` Google Maps.

---

## `app/Services/NotifikasiService.php` (996 baris)

**Konteks File**
File ini menjadi orkestrator pusat pengiriman notifikasi WhatsApp (via `FonnteService`) dan Email (via `Mail` Laravel) di seluruh proyek `asri-boarding-house`. Hampir semua jalur komunikasi keluar bermuara ke sini: delapan queue job di `app/Jobs/` (seperti `KirimNotifikasiTagihanJob`, `KirimNotifikasiPembayaranJob`, `KirimReminderJatuhTempoJob`, `KirimWelcomeMessageJob`, `KirimNotifikasiWaliJob`, `KirimNotifikasiKustomJob`, `KirimNotifikasiAdminReservasiJob`, `KirimNotifikasiUserReservasiJob`), tiga event listener di `app/Listeners/` (`KirimNotifikasiKeluhanDibuat`, `KirimNotifikasiKeluhanDitanggapi`, `ProsesTransisiPenyewa`), command cron `ReminderHabisKontrakCommand`, serta controller notifikasi admin maupun penyewa (`Admin\NotifikasiController` dan `Penyewa\NotifikasiController`).

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Pembuka PHP, namespace, dan import dependensi
```php
<?php

namespace App\Services;

use App\Models\Tagihan;
use App\Models\Penyewa;
use App\Models\LogNotifikasi;
use App\Models\Reservasi;
use App\Models\Pembayaran;
use App\Models\Keluhan;
use App\Services\FonnteService;
use App\Mail\TagihanBulanMail;
use App\Mail\NotificationMail;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Log;
use App\Services\Notifications\NotificationTemplateBuilder;
```
- Arti: Mendefinisikan namespace `App\Services` dan mengimpor enam model Eloquent, dua service pendukung (`FonnteService` dan `NotificationTemplateBuilder`), dua class Mailable (`TagihanBulanMail` dan `NotificationMail`), serta facade `Mail` dan `Log`.
- Fungsi: Mendaftarkan alias class supaya seluruh method di dalam `NotifikasiService` dapat memakai type-hinting dan pemanggilan singkat tanpa menulis namespace penuh terus-menerus.
- Kegunaan: Menyiapkan seluruh objek domain kos (tagihan, penyewa, reservasi, pembayaran, keluhan, hingga tabel audit `log_notifikasi`) yang datanya diolah menjadi isi pesan WhatsApp dan email.
- Manfaat & Dampak: Daftar dependensi di bagian atas langsung memberi gambaran seberapa luas jangkauan service ini. Jika salah satu `use` terhapus, misalnya `LogNotifikasi` atau `NotificationTemplateBuilder`, PHP akan melempar fatal error `Class not found` tepat saat metode terkait dipanggil oleh queue worker atau listener.

#### Baris 18-30: Deklarasi class, properti builder, dan constructor DI
```php
class NotifikasiService
{
    protected NotificationTemplateBuilder $templateBuilder;

    /**
     * Create a new service instance.
     */
    public function __construct(
        protected FonnteService $fonnte,
        ?NotificationTemplateBuilder $templateBuilder = null
    ) {
        $this->templateBuilder = $templateBuilder ?? new NotificationTemplateBuilder();
    }
```
- Arti: Membuka definisi class `NotifikasiService` dengan satu properti `protected` untuk builder template dan constructor yang menerima `FonnteService` wajib serta `NotificationTemplateBuilder` opsional.
- Fungsi: Laravel Service Container otomatis menyuntikkan instance `FonnteService` lewat constructor property promotion PHP 8. Parameter `$templateBuilder` dibuat nullable dengan fallback `new NotificationTemplateBuilder()`, sehingga pemanggilan manual seperti `new NotifikasiService($fonnte)` pada kode lama atau unit test tetap jalan tanpa error.
- Kegunaan: Menyambungkan layer pengiriman WhatsApp (`FonnteService`) dan penyusun teks pesan (`NotificationTemplateBuilder`) sebelum metode pengiriman mana pun dieksekusi.
- Manfaat & Dampak: Desain constructor seperti ini mempermudah mocking `FonnteService` maupun `NotificationTemplateBuilder` di pengujian otomatis. Kalau properti `$fonnte` diubah jadi opsional atau tidak di-inject, semua pengiriman WhatsApp bakal gagal dengan error akses properti yang belum diinisialisasi.

#### Baris 33-50: Persiapan data notifikasi tagihan baru
```php
    /**
     * Kirim notifikasi tagihan bulanan baru ke penyewa (WhatsApp & Email).
     */
    public function kirimNotifikasiTagihan(Tagihan $tagihan, bool $throwOnError = false): void
    {
        // Eager load penyewa, user, dan kamar
        $tagihan->load(['penyewa.user', 'penyewa.kamar']);
        $penyewa = $tagihan->penyewa;

        if (!$penyewa || !$penyewa->user) {
            Log::warning('Gagal mengirim notifikasi tagihan: Data penyewa atau user tidak lengkap.', [
                'tagihan_id' => $tagihan->id,
            ]);
            return;
        }

        $pesan = $this->templateTagihanBaru($tagihan, $penyewa);
        $failures = [];
```
- Arti: Method publik untuk mengirim pemberitahuan tagihan bulanan baru ke penyewa, diawali dengan memuat relasi yang dibutuhkan, mengecek kelengkapan akun, lalu merakit teks pesan dan array penampung error `$failures`.
- Fungsi: `$tagihan->load(['penyewa.user', 'penyewa.kamar'])` memaksa Eloquent mengambil data penyewa, user, dan kamar dalam query terpisah yang terkontrol. Jika relasi penyewa atau user ternyata hilang (misalnya data yatim), proses berhenti lebih awal sambil menulis catatan level `warning` ke log aplikasi.
- Kegunaan: Dipanggil oleh `KirimNotifikasiTagihanJob` (dengan `$throwOnError = true`) ketika penagihan bulanan otomatis atau manual menerbitkan tagihan baru bagi penghuni kos.
- Manfaat & Dampak: Pengecekan dini mencegah crash `Attempt to read property on null` ketika kode mengakses `$penyewa->user->no_hp` atau email. Array `$failures` sengaja disiapkan agar kegagalan di satu kanal (misalnya WA gagal) tidak otomatis membatalkan upaya kirim di kanal lain (Email).

#### Baris 52-85: Eksekusi pengiriman tagihan baru ke WhatsApp dan Email
```php
        // Kirim WhatsApp
        try {
            $this->kirimDanLog(
                $penyewa,
                $tagihan,
                'whatsapp',
                'tagihan_baru',
                $pesan,
                fn($msg) => $this->fonnte->kirimPesan($penyewa->user->no_hp, $msg),
                true
            );
        } catch (\Throwable $e) {
            $failures['whatsapp'] = $e->getMessage();
        }

        // Kirim Email
        try {
            $this->kirimDanLog(
                $penyewa,
                $tagihan,
                'email',
                'tagihan_baru',
                $pesan,
                fn($msg) => Mail::to($penyewa->user->email)->send(new TagihanBulanMail($tagihan)),
                true
            );
        } catch (\Throwable $e) {
            $failures['email'] = $e->getMessage();
        }

        if ($throwOnError && !empty($failures)) {
            throw new \Exception('Gagal mengirim notifikasi tagihan: ' . json_encode($failures));
        }
    }
```
- Arti: Mengirim notifikasi tagihan ke WhatsApp dan Email secara terpisah melalui helper `kirimDanLog()`, mencatat pesan error tiap kanal yang gagal ke `$failures`, lalu melempar satu exception gabungan jika `$throwOnError` bernilai `true`.
- Fungsi: Setiap blok `try/catch` memanggil `kirimDanLog()` dengan argumen terakhir `true` supaya kegagalan callback maupun exception tercatat ke tabel `log_notifikasi` sekaligus naik ke blok `catch` lokal. Untuk WhatsApp, arrow function menembak API Fonnte; untuk Email, Laravel merender dan mengirim Mailable `TagihanBulanMail`. Di akhir, jika salah satu atau kedua kanal gagal dan pemanggil meminta error dilempar, exception baru dilempar berisi ringkasan JSON kegagalan.
- Kegunaan: Menjaga mekanisme retry pada Laravel Queue. Saat `KirimNotifikasiTagihanJob` menangkap exception tersebut, queue worker menjadwalkan ulang job; pada percobaan ulang, kanal yang sudah sukses akan otomatis dilewati oleh cek idempotensi di `kirimDanLog()`.
- Manfaat & Dampak: Memisahkan dua blok `try/catch` membuat email tetap terkirim meski API Fonnte sedang down, begitu juga sebaliknya. Jika blok `try/catch` disatukan tanpa `$failures`, gangguan pada Fonnte akan langsung mematikan pengiriman email tagihan untuk penyewa.

#### Baris 87-120: Validasi akun dan pengiriman WhatsApp welcome penyewa baru
```php
    /**
     * Kirim notifikasi welcome penyewa baru (WhatsApp + Email).
     */
    public function kirimNotifikasiWelcomePenyewa(Penyewa $penyewa, bool $throwOnError = false): void
    {
        $penyewa->loadMissing(['user', 'kamar']);

        if (!$penyewa->user) {
            Log::warning('Gagal mengirim notifikasi welcome penyewa: Data user tidak lengkap.', [
                'penyewa_id' => $penyewa->id,
            ]);
            return;
        }

        $noHp = $penyewa->user->no_hp;

        // Kirim WhatsApp (hanya jika nomor HP valid)
        if (!empty($noHp) && !str_starts_with($noHp, 'temp_')) {
            $pesan = $this->templateWelcomePenyewa($penyewa);
            $this->kirimDanLog(
                $penyewa,
                null,
                'whatsapp',
                'welcome_penyewa',
                $pesan,
                fn($msg) => $this->fonnte->kirimPesan($noHp, $msg),
                $throwOnError
            );
        } else {
            Log::info('WhatsApp welcome message skipped: temporary or empty phone number.', [
                'penyewa_id' => $penyewa->id,
                'no_hp' => $noHp,
            ]);
        }
```
- Arti: Memuat relasi user dan kamar jika belum dimuat, memeriksa keberadaan user, lalu mengirim WhatsApp sambutan hanya bila nomor HP ada dan bukan placeholder berawalan `temp_`.
- Fungsi: `loadMissing(['user', 'kamar'])` menghindari query ganda bila relasi sudah tersedia dari pemanggil. Pengujian `!str_starts_with($noHp, 'temp_')` menyaring akun pendaftar Google OAuth yang nomor HP-nya masih sementara. Jika lolos, pesan dari `templateWelcomePenyewa()` dikirim via Fonnte dengan event `welcome_penyewa` dan `tagihan` bernilai `null`.
- Kegunaan: Dipanggil dari `KirimWelcomeMessageJob` setelah admin menambahkan penyewa baru atau saat aktivasi akun penghuni agar mereka langsung menerima info kamar dan kredensial login awal.
- Manfaat & Dampak: Menyaring nomor `temp_` mencegah kuota API Fonnte terbuang dan menghindari pencatatan error palsu di `log_notifikasi`. Perhatikan bahwa karena pemanggilan WA di sini tidak dibungkus `try/catch` lokal, jika `$throwOnError` bernilai `true` dan WA gagal, exception langsung memutus eksekusi sehingga blok pengiriman Email di baris 122-148 tidak dijalankan pada percobaan itu.

#### Baris 122-149: Pengiriman email welcome penyewa baru
```php
        // Kirim Email (selalu dikirim jika email tersedia)
        $email = $penyewa->user->email ?? null;
        if ($email) {
            $viewData = [
                'namaPenyewa'  => $penyewa->user->nama ?? 'Penyewa',
                'nomorKamar'   => $penyewa->kamar?->nomor_kamar ?? '-',
                'hargaSewa'    => $penyewa->kamar ? ('Rp ' . number_format($penyewa->kamar->harga_bulan ?? 0, 0, ',', '.') . '/bulan') : null,
                'urlDashboard' => rtrim(config('app.url'), '/') . '/penyewa/dashboard',
            ];
            try {
                $this->kirimDanLog(
                    $penyewa,
                    null,
                    'email',
                    'welcome_penyewa',
                    'Email selamat datang penyewa baru.',
                    fn($msg) => Mail::to($email)->send(
                        new NotificationMail('Selamat Datang di Asri Boarding House! 🏠', 'emails.welcome-penyewa', $viewData)
                    ),
                    $throwOnError
                );
            } catch (\Throwable $e) {
                Log::error('Gagal mengirim email welcome penyewa: ' . $e->getMessage(), [
                    'penyewa_id' => $penyewa->id,
                ]);
            }
        }
    }
```
- Arti: Jika penyewa memiliki alamat email, susun data tampilan email sambutan lalu kirim memakai `NotificationMail` dan template Blade `emails.welcome-penyewa`.
- Fungsi: Kode memformat harga sewa kamar ke format rupiah tanpa desimal dan membangun URL dashboard dari `config('app.url')` dengan menghapus garis miring akhir via `rtrim()`. Email lalu dikirim lewat `kirimDanLog()` dengan ringkasan teks statis `'Email selamat datang penyewa baru.'` sebagai kolom `pesan` di log. Blok `catch` menelan exception dan hanya mencatat ke `Log::error`.
- Kegunaan: Memberikan alternatif bukti pendaftaran dan tautan cepat ke portal penyewa melalui kotak masuk email, termasuk untuk penyewa yang nomor WhatsApp-nya masih `temp_`.
- Manfaat & Dampak: Email tetap dicoba meski nomor HP belum lengkap. Namun karena `catch (\Throwable $e)` hanya menulis log tanpa melempar ulang `$e`, parameter `$throwOnError = true` yang diteruskan ke `kirimDanLog` akhirnya tertahan di sini; kegagalan email welcome tidak akan memicu retry otomatis di queue job.

#### Baris 151-186: Notifikasi keluhan baru ke WhatsApp admin
```php
    /**
     * Kirim notifikasi keluhan baru ke WA Admin.
     */
    public function kirimNotifikasiKeluhanDibuat(Keluhan $keluhan, bool $throwOnError = false): void
    {
        $keluhan->loadMissing('penyewa.kamar');
        $penyewa = $keluhan->penyewa;
        if (!$penyewa) {
            Log::warning('Batal kirim notif keluhan baru: data penyewa kosong.');
            return;
        }

        $nomorKamar = $penyewa->kamar?->nomor_kamar ?? '-';
        $appUrl = rtrim(config('app.url'), '/');
        
        $pesan = "🔔 *LAPORAN KELUHAN BARU* 🔔\n\n" .
                 "Halo Admin, terdapat keluhan baru dari penyewa:\n\n" .
                 "🏠 *Kamar:* Kamar {$nomorKamar}\n" .
                 "📁 *Kategori:* {$keluhan->kategori}\n" .
                 "📝 *Judul:* {$keluhan->judul}\n\n" .
                 "Silakan periksa detailnya melalui tautan berikut:\n" .
                 "🔗 {$appUrl}/admin/keluhan/{$keluhan->id}";

        $adminWa = config('reservasi.admin_wa');
        if ($adminWa) {
            $this->kirimDanLog(
                $penyewa,
                null,
                'whatsapp',
                'keluhan_baru',
                $pesan,
                fn($msg) => $this->fonnte->kirimPesan($adminWa, $msg),
                $throwOnError
            );
        }
    }
```
- Arti: Merangkai pesan WhatsApp berisi nomor kamar, kategori, judul keluhan, dan tautan langsung ke detail keluhan di panel admin, lalu mengirimkannya ke nomor WhatsApp admin dari konfigurasi.
- Fungsi: Method memuat relasi `penyewa.kamar`, mengambil nomor tujuan dari `config('reservasi.admin_wa')`, lalu meneruskan pengiriman melalui `kirimDanLog()` dengan event `'keluhan_baru'` dan `$tagihan = null`.
- Kegunaan: Dipanggil oleh listener `App\Listeners\KirimNotifikasiKeluhanDibuat` setiap kali penyewa mengirim laporan kerusakan atau komplain baru dari portal penyewa.
- Manfaat & Dampak: Admin bisa langsung tahu ada laporan masuk tanpa harus membuka panel terus-menerus. Di sisi lain, ada titik rawan pada pemakaian `kirimDanLog()` dengan `$tagihan = null`: cek idempotensi di baris 306-320 hanya menyaring kombinasi `penyewa_id` + `channel` + `event` + `status = 'sukses'`. Artinya, begitu satu penyewa pernah sukses memicu `keluhan_baru`, keluhan kedua dari penyewa yang sama akan dianggap duplikat dan dilewati oleh `kirimDanLog()`.

#### Baris 188-224: Notifikasi tanggapan keluhan ke WhatsApp penyewa
```php
    /**
     * Kirim notifikasi keluhan ditanggapi ke WA Penyewa.
     */
    public function kirimNotifikasiKeluhanDitanggapi(Keluhan $keluhan, bool $throwOnError = false): void
    {
        $keluhan->loadMissing('penyewa.user');
        $penyewa = $keluhan->penyewa;
        if (!$penyewa || !$penyewa->user) {
            Log::warning('Batal kirim notif keluhan ditanggapi: data penyewa/user kosong.');
            return;
        }

        $namaPenyewa = $penyewa->user->nama ?? 'Penyewa';
        $tanggapanAdmin = $keluhan->tanggapan_admin ?? '-';
        $appUrl = rtrim(config('app.url'), '/');
        
        $pesan = "🛠️ *UPDATE KELUHAN PENYEWA* 🛠️\n\n" .
                 "Halo *{$namaPenyewa}*,\n\n" .
                 "Keluhan Anda mengenai *'{$keluhan->judul}'* saat ini berstatus: *[{$keluhan->status}]*.\n\n" .
                 "💬 *Tanggapan Admin:*\n" .
                 "\"{$tanggapanAdmin}\"\n\n" .
                 "Silakan cek perkembangan keluhan Anda selengkapnya di:\n" .
                 "🔗 {$appUrl}/penyewa/keluhan/{$keluhan->id}\n\n" .
                 "— *Manajemen Asri Boarding House*";

        if ($penyewa->user->no_hp) {
            $this->kirimDanLog(
                $penyewa,
                null,
                'whatsapp',
                'keluhan_ditanggapi',
                $pesan,
                fn($msg) => $this->fonnte->kirimPesan($penyewa->user->no_hp, $msg),
                $throwOnError
            );
        }
    }
```
- Arti: Memberi tahu penyewa lewat WhatsApp ketika admin memperbarui status atau membalas keluhannya, lengkap dengan isi tanggapan admin dan tautan halaman detail keluhan.
- Fungsi: Memuat `penyewa.user`, membangun string pesan WhatsApp dengan format bold tanda bintang, lalu mengirimkannya ke `$penyewa->user->no_hp` melalui `kirimDanLog()` dengan event `'keluhan_ditanggapi'`.
- Kegunaan: Dipanggil oleh listener `App\Listeners\KirimNotifikasiKeluhanDitanggapi` begitu admin menyimpan perubahan status atau balasan di halaman manajemen keluhan.
- Manfaat & Dampak: Penyewa mendapat kabar cepat apakah keluhannya sedang diproses atau sudah selesai. Namun method ini berbagi kendala idempotensi yang sama dengan `kirimNotifikasiKeluhanDibuat`: karena `tagihan_id` bernilai `null` dan tabel `log_notifikasi` tidak menyimpan `keluhan_id`, tanggapan kedua untuk penyewa yang sama akan terblokir oleh cek duplikat di `kirimDanLog()`.

#### Baris 226-255: Notifikasi transisi penyewa aktif ke WhatsApp
```php
    /**
     * Kirim notifikasi transisi selamat datang penyewa aktif ke WA Penyewa & Email.
     */
    public function kirimNotifikasiTransisiPenyewa(Penyewa $penyewa, string $nomorKamar, bool $throwOnError = false): void
    {
        $penyewa->loadMissing(['user', 'kamar']);
        if (!$penyewa->user) {
            Log::warning('Batal kirim notif transisi penyewa: data user kosong.');
            return;
        }

        $pesan = "🏠 *SELAMAT DATANG PENYEWA BARU* 🏠\n\n" .
                 "Halo *{$penyewa->user->nama}*,\n\n" .
                 "Selamat bergabung sebagai penyewa baru di Asri Boarding House!\n" .
                 "🚪 Kamar Anda (*Kamar {$nomorKamar}*) telah resmi *AKTIF*.\n\n" .
                 "Silakan gunakan portal penyewa Anda untuk mempermudah administrasi selama menyewa.\n\n" .
                 "Selamat beristirahat!\n" .
                 "— *Manajemen Asri Boarding House*";

        if ($penyewa->user->no_hp) {
            $this->kirimDanLog(
                $penyewa,
                null,
                'whatsapp',
                'transisi_aktif',
                $pesan,
                fn($msg) => $this->fonnte->kirimPesan($penyewa->user->no_hp, $msg),
                $throwOnError
            );
        }
```
- Arti: Mengirim ucapan selamat bergabung lewat WhatsApp saat status calon penyewa (dari alur reservasi) resmi naik menjadi penyewa aktif dengan nomor kamar yang sudah ditetapkan.
- Fungsi: Setelah memastikan `$penyewa->user` ada, kode menyusun pesan aktivasi kamar memakai parameter `$nomorKamar` dan mengirimnya melalui `kirimDanLog()` dengan event `'transisi_aktif'` bila `no_hp` terisi.
- Kegunaan: Dipanggil oleh listener `App\Listeners\ProsesTransisiPenyewa` ketika reservasi dikonfirmasi dan data penyewa aktif baru terbentuk.
- Manfaat & Dampak: Penyewa tahu kapan akses portal penghuni aktifnya sudah bisa dipakai penuh. Berbeda dari `kirimNotifikasiWelcomePenyewa`, method ini tidak menyertakan password awal (karena user reservasi sudah membuat akun sendiri) dan tidak melakukan filter `temp_` pada `no_hp` karena nomor HP umumnya sudah diverifikasi saat proses reservasi.

#### Baris 257-284: Pengiriman email pada transisi penyewa aktif
```php
        // Kirim Email Welcome
        $email = $penyewa->user->email ?? null;
        if ($email) {
            $viewData = [
                'namaPenyewa'  => $penyewa->user->nama ?? 'Penyewa',
                'nomorKamar'   => $nomorKamar,
                'hargaSewa'    => $penyewa->kamar ? ('Rp ' . number_format($penyewa->kamar->harga_bulan ?? 0, 0, ',', '.') . '/bulan') : null,
                'urlDashboard' => rtrim(config('app.url'), '/') . '/penyewa/dashboard',
            ];
            try {
                $this->kirimDanLog(
                    $penyewa,
                    null,
                    'email',
                    'transisi_aktif',
                    'Email selamat datang penyewa baru (transisi aktif).',
                    fn($msg) => Mail::to($email)->send(
                        new \App\Mail\NotificationMail('Selamat Datang di Asri Boarding House! 🏠', 'emails.welcome-penyewa', $viewData)
                    ),
                    $throwOnError
                );
            } catch (\Throwable $e) {
                Log::error('Gagal mengirim email welcome (transisi penyewa): ' . $e->getMessage(), [
                    'penyewa_id' => $penyewa->id,
                ]);
            }
        }
    }
```
- Arti: Melengkapi pesan WhatsApp transisi aktif dengan mengirim email selamat datang ke alamat email penyewa memakai view `emails.welcome-penyewa`.
- Fungsi: Menyusun `$viewData` (nama, nomor kamar, harga bulanan terformat, tautan dashboard), lalu mengirimnya lewat `kirimDanLog()` dengan event `'transisi_aktif'` dan channel `'email'`. Exception di dalam blok `try` ditangkap dan dicatat lewat `Log::error`.
- Kegunaan: Mengirim salinan informasi kamar aktif ke email penyewa tepat setelah transisi dari reservasi ke status penghuni aktif.
- Manfaat & Dampak: Penyewa tetap menerima konfirmasi tertulis walaupun pesan WhatsApp gagal masuk. Sama seperti baris 143, pemakaian FQCN `\App\Mail\NotificationMail` di sini sebenarnya tidak perlu karena sudah diimpor di baris 13, dan `catch` lokal menahan exception sehingga `$throwOnError` tidak naik ke caller.

#### Baris 286-320: Cek idempotensi di helper `kirimDanLog()`
```php
    /**
     * Eksekusi callback pengiriman notifikasi dan simpan log audit.
     */
    protected function kirimDanLog(Penyewa $penyewa, ?Tagihan $tagihan, string $channel, string $event, string $pesan, callable $fn, bool $throwOnError = false): void
    {
        // Check if already sent successfully to prevent duplicate deliveries on job retries
        if ($tagihan) {
            $exists = LogNotifikasi::where('tagihan_id', $tagihan->id)
                ->where('channel', $channel)
                ->where('event', $event)
                ->where('status', 'sukses')
                ->exists();
            if ($exists) {
                Log::info("Notification already sent successfully, skipping to avoid duplicates", [
                    'tagihan_id' => $tagihan->id,
                    'channel' => $channel,
                    'event' => $event
                ]);
                return;
            }
        } elseif ($penyewa) {
            $exists = LogNotifikasi::where('penyewa_id', $penyewa->id)
                ->where('channel', $channel)
                ->where('event', $event)
                ->where('status', 'sukses')
                ->exists();
            if ($exists) {
                Log::info("Welcome/Penyewa notification already sent successfully, skipping to avoid duplicates", [
                    'penyewa_id' => $penyewa->id,
                    'channel' => $channel,
                    'event' => $event
                ]);
                return;
            }
        }
```
- Arti: Pintu gerbang anti-duplikat sebelum pesan benar-benar dikirim ke Fonnte atau SMTP. Jika tabel `log_notifikasi` sudah punya baris berstatus `'sukses'` untuk kombinasi yang sama, pengiriman dilewati.
- Fungsi: Saat `$tagihan` tidak null, query memeriksa `tagihan_id`, `channel`, `event`, dan `status = 'sukses'`. Jika `$tagihan` null, query berpindah ke cabang `elseif ($penyewa)` dan memeriksa `penyewa_id`, `channel`, `event`, dan `status = 'sukses'`. Bila hasil `exists()` bernilai `true`, method menulis `Log::info` lalu `return` tanpa menjalankan callback `$fn`.
- Kegunaan: Mencegah spam notifikasi ke penghuni ketika Laravel Queue melakukan retry karena salah satu kanal (misalnya Email) gagal sedangkan kanal lain (WhatsApp) sudah terkirim pada percobaan pertama.
- Manfaat & Dampak: Untuk notifikasi berbasis tagihan (`tagihan_baru`, `pembayaran_sukses`, `reminder_penyewa`, `denda_dikenakan`), mekanisme ini aman karena setiap bulan menghasilkan `tagihan_id` baru. Namun untuk event tanpa `tagihan_id` yang bisa terjadi berulang kali pada satu penyewa (seperti `keluhan_baru`, `keluhan_ditanggapi`, dan `broadcast_admin` lewat `kirimNotifikasiKustomDirect`), cabang `elseif ($penyewa)` akan memblokir pengiriman kedua dan seterusnya untuk penyewa tersebut.

#### Baris 322-353: Eksekusi callback kirim dan penanganan exception di `kirimDanLog()`
```php
        $errorMsg = null;
        $failed = false;
        try {
            $result = $fn($pesan);
            if ($result === false) {
                $status = 'gagal';
                $errorMsg = 'Callback returned false';
                Log::error("Notif gagal: $event via $channel");
                $failed = true;
            } else {
                $status = 'sukses';
            }
        } catch (\Throwable $e) {
            $status = 'gagal';
            $errorMsg = $e->getMessage();
            Log::error("Notif gagal: $event via $channel. Error: " . $errorMsg);
            
            LogNotifikasi::create([
                'penyewa_id' => $penyewa->id,
                'tagihan_id' => $tagihan?->id,
                'channel'    => $channel,
                'event'      => $event,
                'status'     => $status,
                'pesan'      => $pesan,
                'error_msg'  => $errorMsg,
            ]);

            if ($throwOnError) {
                throw $e;
            }
            return;
        }
```
- Arti: Menjalankan closure pengiriman `$fn($pesan)` di dalam `try/catch`, menandai status `'gagal'` baik ketika callback mengembalikan `false` maupun saat melempar exception, lalu segera mencatat log ke database bila terjadi exception.
- Fungsi: `FonnteService::kirimPesan()` dapat mengembalikan boolean `false` alih-alih melempar exception saat respons HTTP gagal, sehingga pengecekan ketat `$result === false` menangkap kegagalan tersebut. Jika terjadi `Throwable` (misalnya timeout jaringan SMTP atau error SSL), blok `catch` langsung membuat baris `LogNotifikasi` berstatus `'gagal'` lengkap dengan `$e->getMessage()`, lalu melempar ulang `$e` hanya jika `$throwOnError` bernilai `true`.
- Kegunaan: Memberikan jejak audit lengkap di halaman Admin Notifikasi agar pengelola kos bisa melihat pesan mana yang gagal dan kenapa, lalu menekan tombol kirim ulang.
- Manfaat & Dampak: Memastikan setiap kegagalan tetap terekam di database sebelum exception dilempar ke queue worker. Kalau `LogNotifikasi::create()` tidak ditaruh sebelum `throw $e`, kegagalan dari SMTP/Fonnte yang melempar exception tidak akan pernah muncul di panel riwayat notifikasi admin.

#### Baris 355-368: Penyimpanan log hasil normal dan pelemparan error callback `false`
```php
        LogNotifikasi::create([
            'penyewa_id' => $penyewa->id,
            'tagihan_id' => $tagihan?->id,
            'channel'    => $channel,
            'event'      => $event,
            'status'     => $status,
            'pesan'      => $pesan,
            'error_msg'  => $errorMsg,
        ]);

        if ($failed && $throwOnError) {
            throw new \Exception("Gagal mengirim notifikasi via $channel: $errorMsg");
        }
    }
```
- Arti: Mencatat hasil akhir eksekusi yang tidak melempar exception (baik `'sukses'` maupun `'gagal'` karena return `false`) ke tabel `log_notifikasi`, lalu melempar `\Exception` baru jika `$failed` dan `$throwOnError` sama-sama aktif.
- Fungsi: `LogNotifikasi::create()` memasukkan satu record audit baru. Setelah tersimpan, kondisi `$failed && $throwOnError` mengubah kegagalan berbasis return `false` menjadi exception standar agar Laravel Queue menganggap job tersebut gagal dan memasukkannya ke antrean retry.
- Kegunaan: Menyatukan perilaku kegagalan Fonnte (yang mengembalikan `false`) dan Mail (yang melempar exception) agar keduanya bisa memicu retry otomatis di background job.
- Manfaat & Dampak: Tanpa blok `if ($failed && $throwOnError)` ini, `KirimNotifikasiTagihanJob` akan menganggap pengiriman WhatsApp berhasil padahal Fonnte mengembalikan `false`, sehingga pesan penting tidak pernah dicoba ulang.

#### Baris 370-413: Enam method wrapper delegasi template tagihan dan pengingat
```php
    /**
     * Template WhatsApp: Tagihan Baru
     */
    public function templateTagihanBaru(Tagihan $tagihan, Penyewa $penyewa): string
    {
        return $this->templateBuilder->buildTagihanBaru($tagihan, $penyewa);
    }

    /**
     * Template WhatsApp: Pembayaran Berhasil
     */
    public function templatePembayaranBerhasil(Pembayaran $pembayaran): string
    {
        return $this->templateBuilder->buildPembayaranBerhasil($pembayaran);
    }

    /**
     * Template WhatsApp: Reminder Habis Kontrak H-14 & H-7
     */
    public function templateReminderHabisKontrak(Penyewa $penyewa, int $sisaHari): string
    {
        return $this->templateBuilder->buildReminderHabisKontrak($penyewa, $sisaHari);
    }

    public function templateReminderJatuhTempo(Tagihan $tagihan, Penyewa $penyewa): string
    {
        return $this->templateBuilder->buildReminderJatuhTempo($tagihan, $penyewa);
    }

    /**
     * Template WhatsApp: Notifikasi Wali
     */
    public function templateNotifikasiWali(Tagihan $tagihan, Penyewa $penyewa): string
    {
        return $this->templateBuilder->buildNotifikasiWali($tagihan, $penyewa);
    }

    /**
     * Template WhatsApp: Denda
     */
    public function templateDenda(Tagihan $tagihan, Penyewa $penyewa): string
    {
        return $this->templateBuilder->buildDenda($tagihan, $penyewa);
    }
```
- Arti: Enam method publik tipis yang meneruskan pembuatan teks pesan WhatsApp (tagihan baru, pembayaran berhasil, pengingat habis kontrak, pengingat jatuh tempo, notifikasi wali, dan denda) ke objek `$this->templateBuilder`.
- Fungsi: Bertindak sebagai facade/proxy di atas `NotificationTemplateBuilder` agar seluruh pemanggil luar (termasuk `Admin\NotifikasiController` saat kirim ulang dan `formatLogMessage()`) tetap dapat memanggil method pada `NotifikasiService` tanpa harus meng-inject builder secara langsung.
- Kegunaan: Menjaga kompatibilitas antarmuka publik setelah logika penyusunan string panjang dipisahkan keluar dari `NotifikasiService` ke `NotificationTemplateBuilder`.
- Manfaat & Dampak: Kode pengiriman dan kode formatting string tidak lagi bercampur di satu method raksasa. Jika salah satu method wrapper ini dihapus tanpa mengubah `Admin\NotifikasiController` (baris 148-163), tombol kirim ulang notifikasi di panel admin langsung error `Call to undefined method`.

#### Baris 415-437: Template welcome email, wrapper welcome penyewa, dan template reservasi dasar
```php
    /**
     * Template WhatsApp: Welcome Email / Message
     */
    public function templateWelcomeEmail(Penyewa $penyewa): string
    {
        return "Selamat datang di Asri Boarding House! Akun penyewa Anda telah berhasil dibuat.";
    }

    /**
     * Template WhatsApp: Welcome Penyewa Baru
     */
    public function templateWelcomePenyewa(Penyewa $penyewa): string
    {
        return $this->templateBuilder->buildWelcomePenyewa($penyewa);
    }

    /**
     * Template WhatsApp: Reservasi
     */
    public function templateReservasi(Penyewa $penyewa): string
    {
        return "Terima kasih, reservasi Anda sedang diproses oleh admin Asri Boarding House.";
    }
```
- Arti: Menyediakan dua string pesan singkat statis (`templateWelcomeEmail` dan `templateReservasi`) serta satu delegasi `templateWelcomePenyewa` ke `NotificationTemplateBuilder`.
- Fungsi: `templateWelcomeEmail` dan `templateReservasi` menerima objek `Penyewa` tetapi langsung mengembalikan kalimat tetap tanpa membaca properti model apa pun. Sementara itu, `templateWelcomePenyewa` memanggil `buildWelcomePenyewa($penyewa)` untuk merangkai detail kamar dan kredensial akun.
- Kegunaan: `templateWelcomePenyewa` dipakai aktif saat pengiriman welcome penyewa baru dan fitur retry di admin panel; dua method lainnya dipertahankan sebagai template ringkas warisan versi awal.
- Manfaat & Dampak: Menyimpan dua method singkat ini menjaga backward compatibility jika masih ada test atau kode lama yang memanggilnya, meski di alur produksi sekarang pengiriman email welcome sudah memakai Blade view `emails.welcome-penyewa` dan reservasi memakai tiga template v2.1 di bawah.

#### Baris 439-461: Tiga method wrapper template alur reservasi v2.1
```php
    /**
     * Template WhatsApp: Reservasi Dibuat (BARU v2.1)
     */
    public function templateReservasiDibuat(Reservasi $reservasi): string
    {
        return $this->templateBuilder->buildReservasiDibuat($reservasi);
    }

    /**
     * Template WhatsApp: Reservasi Dibayar (BARU v2.1)
     */
    public function templateReservasiDibayar(Reservasi $reservasi): string
    {
        return $this->templateBuilder->buildReservasiDibayar($reservasi);
    }

    /**
     * Template WhatsApp: Reservasi Dikonfirmasi (BARU v2.1)
     */
    public function templateReservasiDikonfirmasi(Reservasi $reservasi): string
    {
        return $this->templateBuilder->buildReservasiDikonfirmasi($reservasi);
    }
```
- Arti: Tiga method delegasi ke `NotificationTemplateBuilder` untuk menyusun pesan WhatsApp tiga tahap siklus reservasi kamar: dibuat, dibayar, dan dikonfirmasi.
- Fungsi: Masing-masing menerima model `Reservasi` dan langsung mengembalikan string hasil `buildReservasiDibuat`, `buildReservasiDibayar`, serta `buildReservasiDikonfirmasi`.
- Kegunaan: Dipakai oleh `kirimNotifikasiReservasiBaru()`, `kirimNotifikasiPembayaranReservasi()`, dan `kirimNotifikasiUserReservasi()` di bagian bawah file ini.
- Manfaat & Dampak: Format teks ketiga tahap reservasi terpusat di satu builder sehingga perubahan redaksi pesan (misalnya mengubah nama kos atau tautan panel) cukup dikerjakan di `NotificationTemplateBuilder` saja.

#### Baris 463-480: Pengiriman notifikasi reservasi baru ke WhatsApp admin
```php
    /**
     * Kirim notifikasi reservasi baru ke nomor HP Admin.
     */
    public function kirimNotifikasiReservasiBaru(Reservasi $reservasi): void
    {
        try {
            $reservasi->loadMissing(['user', 'kamar']);
            $adminWa = config('reservasi.admin_wa');
            if ($adminWa) {
                $message = $this->templateReservasiDibuat($reservasi);
                $this->fonnte->kirimPesan($adminWa, $message);
            }
        } catch (\Throwable $e) {
            Log::error("Gagal mengirim notifikasi reservasi baru ke admin via Fonnte: " . $e->getMessage(), [
                'reservasi_id' => $reservasi->id,
            ]);
        }
    }
```
- Arti: Memberi tahu admin lewat WhatsApp setiap kali ada calon penghuni membuat reservasi baru di situs web.
- Fungsi: Memuat relasi `user` dan `kamar` jika belum ada, mengambil nomor WA admin dari `config('reservasi.admin_wa')`, merangkai pesan lewat `templateReservasiDibuat()`, lalu menembak langsung `$this->fonnte->kirimPesan()` tanpa melewati `kirimDanLog()`. Jika terjadi error, pesan ditangkap dan ditulis ke `Log::error`.
- Kegunaan: Dipanggil oleh `KirimNotifikasiAdminReservasiJob` begitu calon penyewa menyelesaikan pengisian formulir booking kamar.
- Manfaat & Dampak: Pengiriman langsung tanpa `kirimDanLog()` dipakai karena calon penyewa pada tahap reservasi belum memiliki baris di tabel `penyewa` (`penyewa_id` wajib di `LogNotifikasi`). Konsekuensinya, pengiriman ini tidak terekam di panel riwayat `log_notifikasi` dan tidak melempar ulang error untuk memicu retry queue.

#### Baris 482-498: Pengiriman notifikasi pembayaran reservasi sukses ke calon penyewa
```php
    /**
     * Kirim notifikasi pembayaran reservasi sukses ke calon penyewa.
     */
    public function kirimNotifikasiPembayaranReservasi(Reservasi $reservasi): void
    {
        try {
            $user = $reservasi->user;
            if ($user && $user->no_hp) {
                $message = $this->templateReservasiDibayar($reservasi);
                $this->fonnte->kirimPesan($user->no_hp, $message);
            }
        } catch (\Throwable $e) {
            Log::error("Gagal mengirim notifikasi pembayaran reservasi ke penyewa via Fonnte: " . $e->getMessage(), [
                'reservasi_id' => $reservasi->id,
            ]);
        }
    }
```
- Arti: Mengirim konfirmasi WhatsApp ke calon penyewa setelah pembayaran booking (DP maupun lunas) diterima oleh sistem.
- Fungsi: Membaca relasi `$reservasi->user`, memastikan nomor HP tersedia, menyusun teks melalui `templateReservasiDibayar()`, lalu memanggil `FonnteService::kirimPesan()`. Error apa pun ditangkap dan masuk ke file log Laravel.
- Kegunaan: Menjadi jalur khusus memberi kabar bahwa uang reservasi sudah masuk, meski pada implementasi queue job saat ini `KirimNotifikasiUserReservasiJob` memakai method lebih umum `kirimNotifikasiUserReservasi()` di baris 708.
- Manfaat & Dampak: Calon penyewa segera memperoleh kepastian pembayaran tanpa menunggu konfirmasi manual admin. Sama seperti method sebelumnya, kegagalan di sini hanya dicatat di file log dan tidak tercatat di tabel `log_notifikasi`.

#### Baris 500-531: Validasi data dan pengiriman WhatsApp pembayaran tagihan berhasil
```php
    /**
     * Kirim notifikasi pembayaran sukses (WhatsApp & Email).
     */
    public function kirimNotifikasiPembayaran(Pembayaran $pembayaran, bool $throwOnError = false): void
    {
        $pembayaran->loadMissing(['tagihan.penyewa.user']);
        $penyewa = $pembayaran->tagihan?->penyewa;

        if (!$penyewa || !$penyewa->user) {
            Log::warning('Gagal mengirim notifikasi pembayaran: Data penyewa atau user tidak lengkap.', [
                'pembayaran_id' => $pembayaran->id,
            ]);
            return;
        }

        $message = $this->templatePembayaranBerhasil($pembayaran);
        $failures = [];

        // Kirim WhatsApp
        try {
            $this->kirimDanLog(
                $penyewa,
                $pembayaran->tagihan,
                'whatsapp',
                'pembayaran_sukses',
                $message,
                fn($msg) => $this->fonnte->kirimPesan($penyewa->user->no_hp, $msg),
                true
            );
        } catch (\Throwable $e) {
            $failures['whatsapp'] = $e->getMessage();
        }
```
- Arti: Memuat rantai relasi `tagihan.penyewa.user` dari record pembayaran, menghentikan proses bila akun penyewa tidak utuh, merangkai teks konfirmasi lunas, lalu mengirimkannya ke WhatsApp lewat `kirimDanLog()`.
- Fungsi: Null-safe operator `$pembayaran->tagihan?->penyewa` menjaga kode tetap aman saat `tagihan` ternyata null. Pengiriman WA berjalan dengan event `'pembayaran_sukses'` dan `$throwOnError = true` ke `kirimDanLog()`, lalu exception-nya ditampung ke `$failures['whatsapp']` supaya proses masih bisa lanjut ke kanal Email.
- Kegunaan: Dipanggil oleh `KirimNotifikasiPembayaranJob` (dengan `$throwOnError = true`) setelah webhook Midtrans atau verifikasi admin menandai pembayaran tagihan bulanan sebagai berhasil.
- Manfaat & Dampak: Penghuni langsung menerima tautan unduh nota PDF begitu pembayaran beres. Pola penampungan `$failures` memastikan email tanda terima tetap jalan sekalipun layanan WhatsApp Fonnte sedang terganggu.

#### Baris 533-561: Pengiriman email konfirmasi pembayaran dan pengecekan kegagalan gabungan
```php
        // Kirim Email
        $viewData = [
            'namaPenyewa' => $penyewa->user->nama ?? 'Penyewa',
            'periodeSewa' => $pembayaran->tagihan ? $pembayaran->tagihan->periode_bulan . '/' . $pembayaran->tagihan->periode_tahun : '-/-',
            'metodePembayaran' => $pembayaran->payment_type ?? '-',
            'nominalBayarFormatted' => 'Rp ' . number_format($pembayaran->nominal ?? 0, 0, ',', '.'),
            'urlNota' => rtrim(config('app.url'), '/') . '/penyewa/nota/' . $pembayaran->id . '/download',
        ];

        try {
            $this->kirimDanLog(
                $penyewa,
                $pembayaran->tagihan,
                'email',
                'pembayaran_sukses',
                $message,
                fn($msg) => Mail::to($penyewa->user->email)->send(
                    new NotificationMail('Konfirmasi Pembayaran Berhasil - Asri Boarding House', 'emails.pembayaran-sukses', $viewData)
                ),
                true
            );
        } catch (\Throwable $e) {
            $failures['email'] = $e->getMessage();
        }

        if ($throwOnError && !empty($failures)) {
            throw new \Exception('Gagal mengirim notifikasi pembayaran: ' . json_encode($failures));
        }
    }
```
- Arti: Menyusun data ringkasan pembayaran untuk template Blade `emails.pembayaran-sukses`, mengirim email melalui `kirimDanLog()`, lalu melempar exception gabungan bila `$throwOnError` aktif dan ada kanal yang gagal.
- Fungsi: `urlNota` dirakit ke rute `/penyewa/nota/{id}/download` memakai `config('app.url')`. Kolom `pesan` pada `LogNotifikasi` diisi dengan `$message` (teks template WA yang sudah jadi), sementara isi email aslinya dirender dari Mailable `NotificationMail`. Jika `$failures` tidak kosong dan pemanggil mengaktifkan `$throwOnError`, exception dilempar supaya queue job mengulang pengiriman.
- Kegunaan: Memberi bukti bayar permanen di email penyewa yang mudah dicari ulang di kemudian hari beserta tombol langsung untuk mengunduh nota PDF.
- Manfaat & Dampak: Menyimpan `$message` pada kolom `pesan` log email membuat tampilan riwayat notifikasi di portal penyewa dan panel admin tetap informatif walau kanal yang dikirim adalah email. Jika ada gangguan sementara di SMTP, exception di baris 559 memicu retry job tanpa mengirim ulang WhatsApp yang sudah sukses.

#### Baris 563-602: Penentuan jenis pengingat (toleransi vs denda) dan pengiriman WhatsApp jatuh tempo
```php
    /**
     * Kirim reminder jatuh tempo / denda ke penyewa via WhatsApp.
     */
    public function kirimReminderJatuhTempo(Tagihan $tagihan, bool $throwOnError = false): void
    {
        $tagihan->loadMissing(['penyewa.user', 'penyewa.kamar']);
        $penyewa = $tagihan->penyewa;

        if (!$penyewa || !$penyewa->user) {
            Log::warning('Gagal mengirim reminder: Data penyewa atau user tidak lengkap.', [
                'tagihan_id' => $tagihan->id,
            ]);
            return;
        }

        // Tentukan template pesan berdasarkan status denda (nominal_denda > 0)
        if ($tagihan->nominal_denda > 0) {
            $message = $this->templateDenda($tagihan, $penyewa);
            $event = 'denda_dikenakan';
        } else {
            $message = $this->templateReminderJatuhTempo($tagihan, $penyewa);
            $event = 'reminder_penyewa';
        }

        $failures = [];

        // Kirim WhatsApp
        try {
            $this->kirimDanLog(
                $penyewa,
                $tagihan,
                'whatsapp',
                $event,
                $message,
                fn($msg) => $this->fonnte->kirimPesan($penyewa->user->no_hp, $msg),
                true
            );
        } catch (\Throwable $e) {
            $failures['whatsapp'] = $e->getMessage();
        }
```
- Arti: Memilih otomatis apakah tagihan ini masuk kategori pengingat masa toleransi (`reminder_penyewa`) atau pemberitahuan denda 5% (`denda_dikenakan`) berdasarkan nilai `nominal_denda`, lalu mengirim pesan WhatsApp ke penyewa.
- Fungsi: Saat `$tagihan->nominal_denda > 0`, method memanggil `templateDenda()` dan memakai nama event `'denda_dikenakan'`; jika masih nol, method memakai `templateReminderJatuhTempo()` dan event `'reminder_penyewa'`. Pesan lalu dikirim lewat `kirimDanLog()` dengan kegagalan ditampung ke `$failures['whatsapp']`.
- Kegunaan: Dipanggil oleh `KirimReminderJatuhTempoJob` yang dijadwalkan dari proses penagihan `BillingService` ketika tagihan melewati tanggal 10 (jatuh tempo) atau melewati pergantian bulan (kena denda).
- Manfaat & Dampak: Pemisahan nama event `'reminder_penyewa'` dan `'denda_dikenakan'` di `log_notifikasi` sangat berguna karena satu tagihan yang sama bisa menerima pengingat toleransi dulu, lalu tetap lolos kirim ulang pesan denda di bulan berikutnya tanpa terblokir oleh cek idempotensi `kirimDanLog()`.

#### Baris 604-633: Eskalasi WhatsApp otomatis ke nomor wali saat menunggak lebih dari satu bulan
```php
        // Eskalasi Wali: Jika kolom bulan_keterlambatan > 1, kirim juga ke nomor wali
        if ($tagihan->bulan_keterlambatan > 1 && !empty($penyewa->no_wali)) {
            try {
                // Check if already sent under 'notifikasi_wali' or 'notifikasi_wali_eskalasi' to avoid duplicates
                $alreadySentWali = LogNotifikasi::where('tagihan_id', $tagihan->id)
                    ->where('channel', 'whatsapp')
                    ->whereIn('event', ['notifikasi_wali', 'notifikasi_wali_eskalasi'])
                    ->where('status', 'sukses')
                    ->exists();

                if (!$alreadySentWali) {
                    $pesanWali = $this->templateNotifikasiWali($tagihan, $penyewa);
                    $this->kirimDanLog(
                        $penyewa,
                        $tagihan,
                        'whatsapp',
                        'notifikasi_wali_eskalasi',
                        $pesanWali,
                        fn($msg) => $this->fonnte->kirimPesan($penyewa->no_wali, $msg),
                        false
                    );
                } else {
                    Log::info("Eskalasi wali skipped karena notifikasi wali sudah pernah berhasil dikirim untuk tagihan ini.", [
                        'tagihan_id' => $tagihan->id
                    ]);
                }
            } catch (\Throwable $e) {
                Log::error("Gagal mengirim eskalasi wali via Fonnte: " . $e->getMessage());
            }
        }
```
- Arti: Ketika keterlambatan tagihan sudah melewati 1 bulan (`bulan_keterlambatan > 1`) dan penyewa punya nomor wali, sistem otomatis mengirim pesan eskalasi ke nomor wali asalkan belum pernah terkirim sukses sebelumnya.
- Fungsi: Sebelum mengirim, query mengecek tabel `log_notifikasi` untuk dua nama event sekaligus (`notifikasi_wali` dan `notifikasi_wali_eskalasi`) pada `tagihan_id` yang sama. Jika belum pernah sukses, pesan disusun lewat `templateNotifikasiWali()` lalu dikirim ke `$penyewa->no_wali` dengan `$throwOnError = false` dan dibungkus `try/catch` terpisah.
- Kegunaan: Menjalankan kebijakan penagihan berjenjang Asri Boarding House: selain mengingatkan penyewa, orang tua atau wali ikut diberi tahu bila tunggakan berlarut-larut.
- Manfaat & Dampak: Pengecekan gabungan dua nama event mencegah wali menerima pesan dobel apabila `KirimNotifikasiWaliJob` (yang memakai event `notifikasi_wali`) sudah lebih dulu sukses mengirim pesan untuk tagihan yang sama. Error eskalasi sengaja tidak dimasukkan ke `$failures` supaya gangguan pada nomor wali tidak menghambat pengiriman email ke penyewa.

#### Baris 635-675: Pengiriman email pengingat jatuh tempo/denda dan pelaporan error
```php
        $nomorKamar = $penyewa->kamar?->nomor_kamar ?? '-';
        $nominalPokok = $tagihan->nominal_pokok ?? 0;
        $nominalDenda = $tagihan->nominal_denda ?? 0;
        $nominalTotal = $tagihan->nominal_total ?? 0;

        // Kirim Email
        $viewData = [
            'type' => $event === 'denda_dikenakan' ? 'denda' : 'reminder',
            'namaPenyewa' => $penyewa->user->nama ?? 'Penyewa',
            'nomorKamar' => $nomorKamar,
            'periodeSewa' => $tagihan->periode_bulan . '/' . $tagihan->periode_tahun,
            'nominalPokokFormatted' => 'Rp ' . number_format($nominalPokok, 0, ',', '.'),
            'nominalDendaFormatted' => 'Rp ' . number_format($nominalDenda, 0, ',', '.'),
            'nominalTotalFormatted' => 'Rp ' . number_format($nominalTotal, 0, ',', '.'),
            'urlTagihan' => rtrim(config('app.url'), '/') . '/penyewa/tagihan',
        ];

        $subject = $event === 'denda_dikenakan' 
            ? "[ALERTI] Denda Keterlambatan Diberlakukan - Tagihan Kost Kamar {$nomorKamar}" 
            : "[PENTING] Pengingat Batas Jatuh Tempo Tagihan Kost Kamar {$nomorKamar}";

        try {
            $this->kirimDanLog(
                $penyewa,
                $tagihan,
                'email',
                $event,
                $message,
                fn($msg) => Mail::to($penyewa->user->email)->send(
                    new NotificationMail($subject, 'emails.tagihan-reminder', $viewData)
                ),
                true
            );
        } catch (\Throwable $e) {
            $failures['email'] = $e->getMessage();
        }

        if ($throwOnError && !empty($failures)) {
            throw new \Exception('Gagal mengirim reminder jatuh tempo: ' . json_encode($failures));
        }
    }
```
- Arti: Merangkai data nominal pokok, denda, dan total ke format rupiah, memilih subjek email sesuai kondisi denda atau reminder, mengirim email lewat `emails.tagihan-reminder`, lalu melempar error jika `$failures` tidak kosong dan `$throwOnError` aktif.
- Fungsi: Variabel `$viewData['type']` bernilai `'denda'` atau `'reminder'` untuk mengatur tampilan warna/teks pada template Blade `emails.tagihan-reminder`. Pengiriman tetap dicatat lewat `kirimDanLog()` dengan event dinamis `$event`.
- Kegunaan: Melengkapi pengingat WhatsApp agar penyewa punya rincian angka pokok, denda 5%, dan total tunggakan yang rapi di email.
- Manfaat & Dampak: Satu view Blade bisa melayani dua jenis email (reminder toleransi dan pemberitahuan denda) berkat parameter `type`. Perhatikan adanya typo kecil di baris 653 pada awalan subjek `"[ALERTI]"` (kemungkinan maksud awalnya `"[ALERT]"` atau `"[PERINGATAN]"`), yang muncul langsung di judul inbox penyewa saat denda dikenakan.

#### Baris 677-703: Pengiriman notifikasi khusus wali secara terpisah
```php
    /**
     * Kirim notifikasi wali (WhatsApp).
     */
    public function kirimNotifikasiWali(Tagihan $tagihan, bool $throwOnError = false): void
    {
        $tagihan->loadMissing(['penyewa.user', 'penyewa.kamar']);
        $penyewa = $tagihan->penyewa;

        if (!$penyewa || empty($penyewa->no_wali)) {
            Log::warning('Gagal mengirim notifikasi wali: Data wali tidak lengkap.', [
                'tagihan_id' => $tagihan->id,
            ]);
            return;
        }

        $message = $this->templateNotifikasiWali($tagihan, $penyewa);

        $this->kirimDanLog(
            $penyewa,
            $tagihan,
            'whatsapp',
            'notifikasi_wali',
            $message,
            fn($msg) => $this->fonnte->kirimPesan($penyewa->no_wali, $msg),
            $throwOnError
        );
    }
```
- Arti: Method terdedikasi untuk mengirim pesan WhatsApp pemberitahuan tunggakan langsung ke nomor HP wali penyewa.
- Fungsi: Memuat relasi `penyewa.user` dan `penyewa.kamar`, memeriksa apakah `$penyewa->no_wali` terisi, lalu menyusun teks dari `templateNotifikasiWali()` dan mengirimnya melalui `kirimDanLog()` dengan event `'notifikasi_wali'`.
- Kegunaan: Dipanggil langsung oleh `KirimNotifikasiWaliJob` (dengan `$throwOnError = true`) ketika jadwal penagihan atau admin memicu notifikasi wali secara mandiri.
- Manfaat & Dampak: Karena hanya ada satu kanal (WhatsApp) dan `$throwOnError` langsung diteruskan ke `kirimDanLog()`, kegagalan pengiriman ke Fonnte langsung memicu retry di antrean queue. Tidak adanya nomor wali ditangani santun lewat `Log::warning` dan `return` dini tanpa membuat job gagal terus-menerus.

#### Baris 705-727: Pengiriman status reservasi ke calon penyewa (dibayar atau dikonfirmasi)
```php
    /**
     * Kirim notifikasi status reservasi ke calon penyewa.
     */
    public function kirimNotifikasiUserReservasi(Reservasi $reservasi, string $type): void
    {
        try {
            $user = $reservasi->user;
            if (!$user || !$user->no_hp) {
                return;
            }

            $message = $type === 'dikonfirmasi' 
                ? $this->templateReservasiDikonfirmasi($reservasi) 
                : $this->templateReservasiDibayar($reservasi);

            $this->fonnte->kirimPesan($user->no_hp, $message);
        } catch (\Throwable $e) {
            Log::error("Gagal mengirim notifikasi status reservasi ke penyewa via Fonnte: " . $e->getMessage(), [
                'reservasi_id' => $reservasi->id,
                'type' => $type,
            ]);
        }
    }
```
- Arti: Mengirim pembaruan status reservasi lewat WhatsApp ke calon penyewa, dengan isi pesan menyesuaikan parameter `$type` (`'dikonfirmasi'` atau fallback ke pesan `'dibayar'`).
- Fungsi: Mengambil `$reservasi->user`, mengecek keberadaan `no_hp`, memilih template lewat operator ternary, lalu menembak Fonnte secara langsung di dalam `try/catch`.
- Kegunaan: Dipanggil oleh `KirimNotifikasiUserReservasiJob` ketika pembayaran reservasi masuk maupun saat admin menyetujui reservasi tersebut.
- Manfaat & Dampak: Satu method menangani dua jenis status reservasi sekaligus sehingga job tidak perlu dipecah-pecah. Namun karena pemilihannya memakai ternary tunggal (`$type === 'dikonfirmasi' ? ... : ...`), nilai `$type` lain yang tidak dikenal (misalnya typo `'dibatalkan'`) akan diam-diam mengirim template `'dibayar'`, bukan menolak atau mencatat peringatan.

#### Baris 729-770: Pengiriman broadcast kustom mode queue (lempar error saat gagal)
```php
    /**
     * Kirim notifikasi kustom/manual (WhatsApp & Email) dan throw exception jika gagal (untuk queue job).
     */
    public function kirimNotifikasiKustomDirect(Penyewa $penyewa, string $channel, string $pesan, string $subject = 'Pengumuman Asri Boarding House'): void
    {
        $penyewa->loadMissing('user');
        if (!$penyewa->user) {
            throw new \Exception('Data user untuk penyewa tidak lengkap.');
        }

        if ($channel === 'whatsapp') {
            $this->kirimDanLog(
                $penyewa,
                null,
                'whatsapp',
                'broadcast_admin',
                $pesan,
                fn($msg) => $this->fonnte->kirimPesan($penyewa->user->no_hp, $msg),
                true // throwOnError
            );
        } elseif ($channel === 'email') {
            $viewData = [
                'namaPenyewa' => $penyewa->user->nama ?? 'Penyewa',
                'pesan' => $pesan,
                'subject' => $subject,
                'urlDashboard' => rtrim(config('app.url'), '/') . '/login',
            ];
            $this->kirimDanLog(
                $penyewa,
                null,
                'email',
                'broadcast_admin',
                $pesan,
                fn($msg) => Mail::to($penyewa->user->email)->send(
                    new NotificationMail($subject, 'emails.broadcast-kustom', $viewData)
                ),
                true // throwOnError
            );
        } else {
            throw new \Exception("Channel notifikasi '{$channel}' tidak valid.");
        }
    }
```
- Arti: Mengirim pesan pengumuman bebas dari admin ke satu penyewa lewat kanal `whatsapp` atau `email` dengan perilaku melempar exception bila data user kurang, kanal tidak valid, atau pengiriman gagal.
- Fungsi: Memuat `user`, memvalidasi `$channel`, lalu meneruskan ke `kirimDanLog()` dengan event `'broadcast_admin'` dan `$throwOnError = true`. Untuk email, method memakai view `emails.broadcast-kustom` dengan tautan menuju `/login`.
- Kegunaan: Dipanggil oleh `KirimNotifikasiKustomJob` ketika admin mengirim broadcast massal secara asinkron lewat antrean queue.
- Manfaat & Dampak: Exception eksplisit mendorong job yang gagal masuk daftar retry atau failed jobs. Di balik itu, ada jebakan cukup serius karena method ini memanggil `kirimDanLog()` dengan `$tagihan = null` dan event tetap `'broadcast_admin'`: broadcast kedua yang dikirim admin ke penyewa yang sama di lain hari akan terdeteksi sebagai duplikat di baris 306-320 lalu dilewati tanpa terkirim.

#### Baris 772-803: Pengiriman broadcast kustom mode sinkron (mengembalikan boolean)
```php
    /**
     * Kirim notifikasi kustom/manual (WhatsApp & Email) dari admin panel.
     */
    public function kirimNotifikasiKustom(Penyewa $penyewa, string $channel, string $pesan, string $subject = 'Pengumuman Asri Boarding House'): bool
    {
        $penyewa->loadMissing('user');
        if (!$penyewa->user) {
            return false;
        }

        if ($channel === 'whatsapp') {
            return $this->kirimDanLogKustom($penyewa, 'whatsapp', 'broadcast_admin', $pesan, function() use ($penyewa, $pesan) {
                return $this->fonnte->kirimPesan($penyewa->user->no_hp, $pesan);
            });
        }

        if ($channel === 'email') {
            $viewData = [
                'namaPenyewa' => $penyewa->user->nama ?? 'Penyewa',
                'pesan' => $pesan,
                'subject' => $subject,
                'urlDashboard' => rtrim(config('app.url'), '/') . '/login',
            ];
            return $this->kirimDanLogKustom($penyewa, 'email', 'broadcast_admin', $pesan, function() use ($penyewa, $subject, $viewData) {
                return Mail::to($penyewa->user->email)->send(
                    new NotificationMail($subject, 'emails.broadcast-kustom', $viewData)
                );
            });
        }

        return false;
    }
```
- Arti: Versi sinkron dari pengiriman broadcast admin yang mengembalikan `true` bila sukses dan `false` bila gagal tanpa melempar exception.
- Fungsi: Setelah mengecek `$penyewa->user`, method mengeksekusi pengiriman WhatsApp atau Email lewat helper khusus `kirimDanLogKustom()` alih-alih `kirimDanLog()`. Jika `$channel` bukan keduanya, method mengembalikan `false`.
- Kegunaan: Dipakai untuk pengiriman pengumuman langsung dari controller atau test ketika pemanggil butuh hasil sukses/gagal secara instan untuk menghitung jumlah terkirim.
- Manfaat & Dampak: Pemakaian `kirimDanLogKustom()` di sini bebas dari bug blokir duplikat `broadcast_admin`, sehingga admin bisa mengirim pengumuman manual berulang kali ke penyewa yang sama tanpa ada pesan yang hilang diam-diam.

#### Baris 805-834: Helper `kirimDanLogKustom()` tanpa cek duplikat
```php
    /**
     * Helper untuk eksekusi callback pengiriman kustom dan rekam log audit.
     */
    protected function kirimDanLogKustom(Penyewa $penyewa, string $channel, string $event, string $pesan, callable $fn): bool
    {
        $errorMsg = null;
        $status = 'sukses';
        try {
            $result = $fn();
            if ($result === false) {
                $status = 'gagal';
                $errorMsg = 'Callback returned false';
            }
        } catch (\Throwable $e) {
            $status = 'gagal';
            $errorMsg = $e->getMessage();
        }

        LogNotifikasi::create([
            'penyewa_id' => $penyewa->id,
            'tagihan_id' => null,
            'channel'    => $channel,
            'event'      => $event,
            'status'     => $status,
            'pesan'      => $pesan,
            'error_msg'  => $errorMsg,
        ]);

        return $status === 'sukses';
    }
```
- Arti: Helper internal untuk mengeksekusi closure pengiriman pesan kustom, menangkap kegagalan baik berupa `false` maupun exception, menyimpan log ke `log_notifikasi`, lalu mengembalikan boolean status sukses.
- Fungsi: Berbeda dengan `kirimDanLog()`, method ini sengaja tidak mengecek apakah kombinasi `penyewa_id + channel + event` sudah pernah terkirim sukses sebelumnya. Setiap pemanggilan selalu mencoba kirim dan selalu membuat baris log baru.
- Kegunaan: Menopang `kirimNotifikasiKustom()` agar pesan pengumuman manual dari admin tidak pernah dianggap duplikat oleh sistem.
- Manfaat & Dampak: Kode jadi ringkas dan perilaku return boolean mudah diolah di loop controller. Kekurangannya, kegagalan di sini hanya masuk ke kolom `error_msg` di database tanpa ditulis ke file `storage/logs/laravel.log` karena tidak ada pemanggilan `Log::error()`.

#### Baris 836-855: Validasi dan pengiriman ulang (retry) kanal WhatsApp
```php
    /**
     * Kirim ulang notifikasi yang gagal dan perbarui status log aslinya.
     */
    public function kirimUlangNotifikasi(LogNotifikasi $log, string $pesan): bool
    {
        $penyewa = $log->penyewa;
        if (!$penyewa || !$penyewa->user) {
            return false;
        }

        $errorMsg = null;
        $status = 'sukses';
        try {
            if ($log->channel === 'whatsapp') {
                $result = $this->fonnte->kirimPesan($penyewa->user->no_hp, $pesan);
                if ($result === false) {
                    $status = 'gagal';
                    $errorMsg = 'Callback returned false';
                }
```
- Arti: Memulai proses kirim ulang dari sebuah baris `LogNotifikasi` yang sebelumnya gagal, diawali pemeriksaan kelengkapan relasi penyewa/user lalu mengeksekusi ulang pengiriman WhatsApp bila kanalnya `'whatsapp'`.
- Fungsi: Mengakses `$log->penyewa` dan memastikan `$penyewa->user` ada. Pada cabang `whatsapp`, kode langsung memanggil `$this->fonnte->kirimPesan($penyewa->user->no_hp, $pesan)` dan mengubah `$status` menjadi `'gagal'` jika Fonnte mengembalikan `false`.
- Kegunaan: Dipanggil dari `Admin\NotifikasiController` saat admin mengklik tombol "Kirim Ulang" pada entri log notifikasi yang berstatus gagal.
- Manfaat & Dampak: Tujuan nomor HP di baris 850 punya celah bug karena selalu menembak `$penyewa->user->no_hp` tanpa melihat `$log->event`. Jika log yang dikirim ulang adalah `notifikasi_wali`, `notifikasi_wali_eskalasi`, atau `keluhan_baru`, pesan kirim ulang malah terkirim ke HP penyewa, alih-alih ke nomor wali atau nomor WA admin.

#### Baris 856-890: Pengiriman ulang kanal Email, penanganan error, dan pembaruan record log
```php
            } elseif ($log->channel === 'email') {
                $subject = $log->event === 'pembayaran_sukses'
                    ? 'Konfirmasi Pembayaran Berhasil - Asri Boarding House'
                    : ($log->event === 'denda_dikenakan'
                        ? 'Peringatan Denda Keterlambatan Tagihan - Asri Boarding House'
                        : ($log->event === 'reminder_penyewa'
                            ? 'Peringatan Jatuh Tempo Tagihan - Asri Boarding House'
                            : 'Pengumuman Asri Boarding House'));

                $viewData = [
                    'namaPenyewa' => $penyewa->user->nama ?? 'Penyewa',
                    'pesan' => $pesan,
                    'subject' => $subject,
                    'urlDashboard' => rtrim(config('app.url'), '/') . '/login',
                ];

                Mail::to($penyewa->user->email)->send(
                    new NotificationMail($subject, 'emails.broadcast-kustom', $viewData)
                );
            } else {
                $status = 'gagal';
                $errorMsg = 'Unknown channel';
            }
        } catch (\Throwable $e) {
            $status = 'gagal';
            $errorMsg = $e->getMessage();
        }

        $log->update([
            'status' => $status,
            'pesan' => $pesan,
            'error_msg' => $errorMsg,
        ]);

        return $status === 'sukses';
    }
```
- Arti: Menangani kirim ulang untuk kanal Email memakai subjek yang disesuaikan dengan `$log->event` dan template generik `emails.broadcast-kustom`, menangani kanal tak dikenal maupun exception, lalu memperbarui baris `$log` yang sama di database.
- Fungsi: Ternary bertingkat menentukan subjek email berdasarkan `pembayaran_sukses`, `denda_dikenakan`, `reminder_penyewa`, atau default `'Pengumuman Asri Boarding House'`. Setelah percobaan kirim selesai, `$log->update(...)` menimpa kolom `status`, `pesan`, dan `error_msg` pada record asli alih-alih membuat baris baru.
- Kegunaan: Membuat daftar log gagal di panel admin langsung berubah status menjadi hijau (`sukses`) ketika retry berhasil tanpa menumpuk baris log duplikat.
- Manfaat & Dampak: Pembaruan in-place menjaga tabel audit tetap bersih dan langsung memuaskan cek idempotensi pada percobaan selanjutnya. Catatan: seluruh email hasil kirim ulang memakai template teks polos `emails.broadcast-kustom` dengan isi string `$pesan` (format WA), sehingga tampilan visual email khusus seperti `TagihanBulanMail` atau `emails.pembayaran-sukses` tidak dirender ulang saat retry.

#### Baris 892-921: Pencarian penyewa habis kontrak H-14 dan H-7 dalam batch
```php
    /**
     * Eksekusi pencarian penyewa yang kontraknya berakhir dalam 7 atau 14 hari
     * dan kirim notifikasi WhatsApp serta Email (Idempotent).
     */
    public function prosesReminderHabisKontrak(): void
    {
        $targetDays = [14, 7];

        foreach ($targetDays as $days) {
            $targetDate = \Illuminate\Support\Carbon::today()->addDays($days)->toDateString();

            Penyewa::where('status', 'aktif')
                ->whereNotNull('tanggal_keluar_seharusnya')
                ->whereDate('tanggal_keluar_seharusnya', $targetDate)
                ->with(['user', 'kamar'])
                ->chunkById(100, function ($penyewaList) use ($days) {
                    foreach ($penyewaList as $penyewa) {
                        try {
                            $event = "reminder_kontrak_{$days}";

                            // Cek jika sudah pernah dikirim agar tidak spam (Idempotency)
                            $sudahKirim = LogNotifikasi::where('penyewa_id', $penyewa->id)
                                ->where('event', $event)
                                ->where('status', 'sukses')
                                ->exists();

                            if ($sudahKirim) {
                                continue;
                            }
```
- Arti: Mencari seluruh penyewa aktif yang tanggal berakhir kontraknya tepat 14 hari atau 7 hari dari hari ini dalam potongan 100 data per batch, lalu mengecek apakah pengingat `reminder_kontrak_14` atau `reminder_kontrak_7` sudah pernah terkirim sukses.
- Fungsi: Menggunakan `Carbon::today()->addDays($days)->toDateString()` untuk menentukan tanggal target eksak, memuat eager relasi `user` dan `kamar`, dan memakai `chunkById(100)` agar pemakaian memori tetap stabil walau jumlah penyewa besar. Cek `$sudahKirim` melewati penyewa yang sudah punya log sukses dengan event tersebut.
- Kegunaan: Dipanggil harian oleh command Artisan `ReminderHabisKontrakCommand` lewat Laravel Scheduler agar penghuni sempat memutuskan perpanjang sewa atau bersiap checkout.
- Manfaat & Dampak: `chunkById(100)` jauh lebih aman untuk memori dan konsistensi pagination dibanding `get()`. Namun perhatikan dua detail penting di cek `$sudahKirim` (baris 913-916): query tidak memfilter `channel` maupun periode tanggal kontrak. Akibatnya, jika pada run pertama WA sukses lalu Email gagal, run ulang akan menganggap sudah terkirim dan tidak mencoba mengirim Email lagi; selain itu, jika penyewa memperpanjang kontrak dan di masa depan kembali jatuh di H-14, event `reminder_kontrak_14` dari kontrak lama membuat pengingat periode baru ikut dilewati.

#### Baris 922-965: Eksekusi kirim WA dan Email pengingat habis kontrak per penyewa
```php
                            $pesan = $this->templateReminderHabisKontrak($penyewa, $days);

                            // 1. Kirim WA
                            if ($penyewa->user && $penyewa->user->no_hp) {
                                $this->kirimDanLog(
                                    $penyewa,
                                    null,
                                    'whatsapp',
                                    $event,
                                    $pesan,
                                    fn($msg) => $this->fonnte->kirimPesan($penyewa->user->no_hp, $msg),
                                    false
                                );
                            }

                            // 2. Kirim Email
                            if ($penyewa->user && $penyewa->user->email) {
                                $subject = "[PENGINGAT] Masa Kontrak Kost Kamar " . ($penyewa->kamar?->nomor_kamar ?? '-') . " Berakhir {$days} Hari Lagi";
                                $viewData = [
                                    'namaPenyewa' => $penyewa->user->nama ?? 'Penyewa',
                                    'pesan' => "Masa kontrak kost Anda akan berakhir dalam {$days} hari lagi pada " . ($penyewa->tanggal_keluar_seharusnya ? $penyewa->tanggal_keluar_seharusnya->format('d-m-Y') : '-') . ". Harap lakukan konfirmasi perpanjangan atau persiapan checkout.",
                                    'subject' => $subject,
                                    'urlDashboard' => rtrim(config('app.url'), '/') . '/login',
                                ];

                                $this->kirimDanLog(
                                    $penyewa,
                                    null,
                                    'email',
                                    $event,
                                    $pesan,
                                    fn($msg) => \Illuminate\Support\Facades\Mail::to($penyewa->user->email)->send(
                                        new \App\Mail\NotificationMail($subject, 'emails.broadcast-kustom', $viewData)
                                    ),
                                    false
                                );
                            }
                        } catch (\Exception $e) {
                            \Illuminate\Support\Facades\Log::error("Gagal mengirim reminder habis kontrak H-{$days} untuk Penyewa ID {$penyewa->id}: " . $e->getMessage());
                        }
                    }
                });
        }
    }
```
- Arti: Merangkai teks pengingat habis kontrak, mengirimkannya ke WhatsApp (jika punya `no_hp`) dan Email (jika punya `email`) melalui `kirimDanLog()` dengan `$throwOnError = false`, sambil mengisolasi error tiap penyewa dalam `try/catch`.
- Fungsi: WhatsApp menggunakan hasil penuh `templateReminderHabisKontrak($penyewa, $days)`. Email memakai view `emails.broadcast-kustom` dengan paragraf ringkas berisi tanggal `tanggal_keluar_seharusnya` berformat `d-m-Y`. Jika satu penyewa menimbulkan `\Exception`, blok `catch` mencatat ID penyewa ke log lalu loop tetap melanjutkan ke penyewa berikutnya.
- Kegunaan: Menjaga pekerjaan cron harian selesai tuntas untuk seluruh daftar penghuni meskipun ada satu akun bermasalah.
- Manfaat & Dampak: Isolasi error per iterasi membuat cron tidak berhenti di tengah jalan. Catatan kecil: blok `catch` menangkap `\Exception` (bukan `\Throwable`), sehingga error level `TypeError` PHP tetap bisa menghentikan batch bila misalnya properti tanggal tidak berupa instance Carbon.

#### Baris 967-996: Pembentukan ulang pesan log yang kosong (`formatLogMessage`) dan penutup class
```php
    /**
     * Format pesan log notifikasi jika kolom pesan masih kosong.
     */
    public function formatLogMessage(LogNotifikasi $log, Penyewa $penyewa): string
    {
        $tagihan = $log->tagihan;
        if ($tagihan) {
            if ($log->event === 'tagihan_baru') {
                return $this->templateTagihanBaru($tagihan, $penyewa);
            } elseif ($log->event === 'denda_dikenakan') {
                return $this->templateDenda($tagihan, $penyewa);
            } elseif ($log->event === 'reminder_penyewa') {
                return $this->templateReminderJatuhTempo($tagihan, $penyewa);
            } elseif ($log->event === 'notifikasi_wali') {
                return $this->templateNotifikasiWali($tagihan, $penyewa);
            } elseif ($log->event === 'pembayaran_sukses') {
                $pembayaran = $tagihan->pembayaran->sortByDesc('created_at')->first();
                if ($pembayaran) {
                    return $this->templatePembayaranBerhasil($pembayaran);
                }
            }
        } elseif ($log->event === 'welcome_penyewa') {
            return $this->templateWelcomePenyewa($penyewa);
        }

        return $log->pesan ?? '';
    }
}
```
- Arti: Merekonstruksi teks pesan notifikasi secara dinamis berdasarkan `event` dan relasi `tagihan` untuk log lama yang kolom `pesan`-nya masih kosong, lalu kembali ke `$log->pesan ?? ''` jika tidak ada cabang yang cocok.
- Fungsi: Jika `$log->tagihan` ada, kode mencocokkan lima jenis event tagihan/pembayaran dan memanggil method `template*` yang bersesuaian; khusus `pembayaran_sukses`, kode mengambil pembayaran terbaru dari koleksi `$tagihan->pembayaran->sortByDesc('created_at')->first()`. Bila tanpa tagihan dan event-nya `welcome_penyewa`, kode memanggil `templateWelcomePenyewa()`.
- Kegunaan: Dipanggil oleh `App\Http\Controllers\Penyewa\NotifikasiController` (baris 40) saat menampilkan riwayat pesan pada portal penyewa agar entri log lama yang belum menyimpan kolom `pesan` tetap tampil rapi terbaca.
- Manfaat & Dampak: Menghindari tampilan kotak pesan kosong pada data historis sebelum kolom `pesan` selalu diisi penuh. Di sisi lain, baris 983 (`$tagihan->pembayaran`) akan memicu lazy loading per baris jika controller belum melakukan eager load `tagihan.pembayaran`, dan bila `$log->pesan` sebenarnya sudah terisi tetapi event cocok dengan salah satu `if`, teks yang dikembalikan memakai data tagihan terbaru saat ini (misalnya nominal setelah kena denda), bukannya isi historis saat notifikasi pertama kali dikirim.

**Catatan Baris Kritis**
- Baris 306-320 (`kirimDanLog`): Pengecekan duplikat untuk notifikasi tanpa `$tagihan` hanya memfilter `penyewa_id`, `channel`, `event`, dan `status = 'sukses'`. Ini aman untuk event satu kali seumur hidup seperti `welcome_penyewa` atau `transisi_aktif`, tetapi berisiko memblokir pengiriman kedua dan seterusnya pada event berulang seperti `keluhan_baru`, `keluhan_ditanggapi`, dan `broadcast_admin` (via `kirimNotifikasiKustomDirect`).
- Baris 131-147 dan 266-282: Blok `catch (\Throwable $e)` pada pengiriman email welcome dan transisi hanya mencatat `Log::error` tanpa melempar ulang `$e`, sehingga parameter `$throwOnError = true` dari `KirimWelcomeMessageJob` tidak akan memicu retry queue ketika SMTP gagal.
- Baris 653: Ada salah ketik `[ALERTI]` pada subjek email pemberitahuan denda (`[ALERTI] Denda Keterlambatan Diberlakukan...`) yang tampil langsung ke penyewa.
- Baris 849-854 (`kirimUlangNotifikasi`): Pengiriman ulang WhatsApp selalu mengirim ke `$penyewa->user->no_hp`, padahal log bisa berasal dari event `notifikasi_wali`, `notifikasi_wali_eskalasi`, atau `keluhan_baru` yang penerima aslinya adalah nomor wali atau nomor WA admin.
- Baris 913-916 (`prosesReminderHabisKontrak`): Cek `$sudahKirim` tidak memfilter `channel` maupun periode kontrak (`created_at`), sehingga jika penyewa memperpanjang kontrak untuk periode baru, reminder H-14 dan H-7 di siklus kontrak berikutnya akan dilewati karena record sukses lama masih ada di `log_notifikasi`.

---

## `app/Services/Notifications/NotificationTemplateBuilder.php` (243 baris)

**Konteks File**
Class ini bertugas menyusun seluruh teks pesan WhatsApp berformat Markdown WhatsApp (tanda bintang untuk teks tebal, emoji, dan tautan portal) agar tidak menumpuk di dalam `NotifikasiService`. Satu-satunya pemanggil langsungnya di proyek adalah `App\Services\NotifikasiService` melalui sepuluh method wrapper `template*`, sementara data yang diformat berasal dari model `Tagihan`, `Penyewa`, `Pembayaran`, dan `Reservasi`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, import model domain, dan deklarasi class
```php
<?php

namespace App\Services\Notifications;

use App\Models\Tagihan;
use App\Models\Penyewa;
use App\Models\Pembayaran;
use App\Models\Reservasi;
use App\Models\Keluhan;

class NotificationTemplateBuilder
{
```
- Arti: Menempatkan class di sub-namespace `App\Services\Notifications`, mengimpor lima model Eloquent, lalu membuka deklarasi `NotificationTemplateBuilder`.
- Fungsi: Menyediakan type-hint model untuk seluruh method `build*` di bawahnya. Tidak ada properti state atau constructor di class ini, sehingga setiap method bekerja murni berdasarkan argumen yang diterima plus konfigurasi `config('app.url')`.
- Kegunaan: Memisahkan tanggung jawab penyusunan redaksi pesan WhatsApp dari logika pengiriman dan logging di `NotifikasiService`.
- Manfaat & Dampak: Tim bisa merevisi redaksi, format rupiah, atau jalur URL pesan tanpa menyentuh kode koneksi API Fonnte maupun transaksi database `LogNotifikasi`. Import `use App\Models\Keluhan;` di baris 9 saat ini tidak terpakai karena template keluhan masih ditulis langsung di `NotifikasiService` (baris 166 dan 204), meskipun tidak menimbulkan error runtime di PHP.

#### Baris 13-42: Template WhatsApp penerbitan tagihan baru (`buildTagihanBaru`)
```php
    /**
     * Template WhatsApp: Tagihan Baru
     */
    public function buildTagihanBaru(Tagihan $tagihan, Penyewa $penyewa): string
    {
        $nama = $penyewa->user?->nama ?? 'Penyewa';
        $periode = $tagihan->periode_bulan . '/' . $tagihan->periode_tahun;
        $nomorKamar = $penyewa->kamar?->nomor_kamar ?? '-';
        $nominalTotal = number_format($tagihan->nominal_total ?? 0, 0, ',', '.');

        $tanggalJatuhTempo = '-';
        if ($tagihan->tanggal_jatuh_tempo instanceof \Carbon\Carbon) {
            $tanggalJatuhTempo = $tagihan->tanggal_jatuh_tempo->format('Y-m-d');
        } elseif (is_string($tagihan->tanggal_jatuh_tempo)) {
            $tanggalJatuhTempo = date('Y-m-d', strtotime($tagihan->tanggal_jatuh_tempo));
        }

        $appUrl = rtrim(config('app.url'), '/');

        return "🔔 *TAGIHAN BARU DITERBITKAN* 🔔\n\n" .
               "Halo *{$nama}*,\n\n" .
               "Tagihan sewa Anda untuk periode bulan *{$periode}* telah diterbitkan. Berikut rinciannya:\n\n" .
               "🏠 *Kamar:* Kamar {$nomorKamar}\n" .
               "💰 *Total Tagihan:* Rp {$nominalTotal}\n" .
               "📅 *Jatuh Tempo:* {$tanggalJatuhTempo}\n\n" .
               "Silakan lakukan pembayaran sebelum jatuh tempo melalui portal penyewa berikut:\n" .
               "🔗 {$appUrl}/penyewa/tagihan\n\n" .
               "Terima kasih atas kerja samanya.\n" .
               "— *Manajemen Asri Boarding House*";
    }
```
- Arti: Merangkai pesan WhatsApp pemberitahuan tagihan bulanan baru lengkap dengan nama penyewa, periode bulan/tahun, nomor kamar, total rupiah, tanggal jatuh tempo, dan tautan portal pembayaran.
- Fungsi: Null-safe operator (`?->`) dan null-coalescing (`??`) menjaga kode tidak error saat relasi `user` atau `kamar` kosong. Pengecekan tipe `tanggal_jatuh_tempo` (baris 24-28) menangani baik objek `\Carbon\Carbon` hasil casting Eloquent maupun string tanggal mentah dari fixture/test sebelum memformatnya ke `Y-m-d`. `rtrim(config('app.url'), '/')` menghapus trailing slash supaya tautan tidak menjadi `//penyewa/tagihan`.
- Kegunaan: Dipanggil oleh `NotifikasiService::templateTagihanBaru()` saat penagihan bulanan dibuat atau ketika admin melihat/mengirim ulang log tagihan baru.
- Manfaat & Dampak: Penanganan dua tipe tanggal (Carbon dan string) membuat method ini tahan banting dipakai pada unit test yang memakai objek model sederhana tanpa cast lengkap. Jika `APP_URL` di `.env` tidak disetel dengan benar (masih `http://localhost`), tautan yang diterima penghuni di WhatsApp tidak bisa dibuka dari ponsel mereka.

#### Baris 44-63: Template WhatsApp konfirmasi pembayaran berhasil (`buildPembayaranBerhasil`)
```php
    /**
     * Template WhatsApp: Pembayaran Berhasil
     */
    public function buildPembayaranBerhasil(Pembayaran $pembayaran): string
    {
        $pembayaran->loadMissing(['tagihan.penyewa.user']);
        $periode = $pembayaran->tagihan ? $pembayaran->tagihan->periode_bulan . '/' . $pembayaran->tagihan->periode_tahun : '-/-';
        $paymentType = $pembayaran->payment_type ?? '-';
        $nominal = number_format($pembayaran->nominal ?? 0, 0, ',', '.');
        $linkNota = rtrim(config('app.url'), '/') . '/penyewa/nota/' . $pembayaran->id . '/download';

        return "✅ *PEMBAYARAN DIKONFIRMASI* ✅\n\n" .
               "Halo, pembayaran sewa Anda untuk periode *{$periode}* telah diterima dan dikonfirmasi.\n\n" .
               "💰 *Jumlah:* Rp {$nominal}\n" .
               "💳 *Metode:* {$paymentType}\n\n" .
               "Nota resmi (PDF) dapat diunduh pada tautan berikut:\n" .
               "🔗 {$linkNota}\n\n" .
               "Terima kasih atas kepercayaan Anda.\n" .
               "— *Manajemen Asri Boarding House*";
    }
```
- Arti: Menyusun teks tanda terima pembayaran lunas lewat WhatsApp yang mencantumkan periode sewa, jumlah bayar, metode pembayaran Midtrans/manual, serta tautan unduh nota PDF.
- Fungsi: Baris 49 menjalankan `loadMissing(['tagihan.penyewa.user'])` agar data tagihan tersedia meski pemanggil hanya mengoper instance `Pembayaran` polos. Nominal diformat dengan pemisah ribuan titik (`number_format(..., 0, ',', '.')`), lalu URL nota dirangkai ke `/penyewa/nota/{id}/download`.
- Kegunaan: Dipanggil saat `kirimNotifikasiPembayaran()`, retry log pembayaran di panel admin, dan `formatLogMessage()` di portal penyewa.
- Manfaat & Dampak: Penyewa bisa langsung mengklik tautan dari chat WhatsApp untuk mengunduh kuitansi PDF resmi tanpa mencari-cari menu di web. Perhatikan bahwa baris 49 tetap melakukan query database (side-effect ringan) bila relasi belum dimuat, sedangkan relasi `tagihan.penyewa.user` yang dimuat sebenarnya belum dipakai teks namanya di dalam string return (sapaan hanya `"Halo,"`).

#### Baris 65-85: Template WhatsApp pengingat habis kontrak (`buildReminderHabisKontrak`)
```php
    /**
     * Template WhatsApp: Reminder Habis Kontrak
     */
    public function buildReminderHabisKontrak(Penyewa $penyewa, int $sisaHari): string
    {
        $nama = $penyewa->user?->nama ?? 'Penyewa';
        $nomorKamar = $penyewa->kamar?->nomor_kamar ?? '-';
        $tanggalKeluar = $penyewa->tanggal_keluar_seharusnya ? $penyewa->tanggal_keluar_seharusnya->format('d-m-Y') : '-';
        $appUrl = rtrim(config('app.url'), '/');

        return "⚠️ *PENGINGAT MASA KONTRAK SEGERA BERAKHIR* ⚠️\n\n" .
               "Halo *{$nama}*,\n\n" .
               "Kami menginformasikan bahwa masa sewa Anda untuk *Kamar {$nomorKamar}* akan berakhir dalam waktu *{$sisaHari} hari* lagi, tepatnya pada tanggal *{$tanggalKeluar}*.\n\n" .
               "Mohon segera lakukan konfirmasi ke admin apakah Anda ingin:\n" .
               "1. *Memperpanjang sewa kost* untuk bulan berikutnya.\n" .
               "2. *Mengakhiri sewa kost* (Checkout) sesuai tanggal berakhir sewa.\n\n" .
               "Silakan hubungi WhatsApp Admin Kost atau akses portal penyewa untuk informasi lebih lanjut:\n" .
               "🔗 {$appUrl}/penyewa/dashboard\n\n" .
               "Terima kasih atas perhatian Anda.\n" .
               "— *Manajemen Asri Boarding House*";
    }
```
- Arti: Membuat pesan pengingat bahwa masa sewa kamar akan habis dalam `$sisaHari` hari (14 atau 7 hari), menampilkan tanggal keluar dalam format `d-m-Y`, dan meminta penyewa memilih perpanjangan atau checkout.
- Fungsi: Membaca properti `user->nama`, `kamar->nomor_kamar`, dan `tanggal_keluar_seharusnya` (diasumsikan sudah di-cast ke Carbon oleh model `Penyewa`) untuk menyusun pesan yang dinamis sesuai argumen `$sisaHari`.
- Kegunaan: Dipakai oleh `NotifikasiService::prosesReminderHabisKontrak()` yang berjalan setiap hari melalui cron command `ReminderHabisKontrakCommand`.
- Manfaat & Dampak: Memberi admin kepastian okupansi kamar lebih awal sebelum tanggal berakhir kontrak tiba. Karena baris 72 langsung memanggil `->format('d-m-Y')` tanpa cek `instanceof Carbon`, perubahan cast pada model `Penyewa` bisa memicu fatal error `Call to a member function format() on string`.

#### Baris 87-104: Template WhatsApp pengingat jatuh tempo masa toleransi (`buildReminderJatuhTempo`)
```php
    /**
     * Template WhatsApp: Reminder Jatuh Tempo
     */
    public function buildReminderJatuhTempo(Tagihan $tagihan, Penyewa $penyewa): string
    {
        $nama_penyewa = $penyewa->user?->nama ?? 'Penyewa';
        $nomor_kamar = $penyewa->kamar?->nomor_kamar ?? '-';
        $periode_bulan = $tagihan->periode_bulan;
        $periode_tahun = $tagihan->periode_tahun;
        $nominal_pokok = number_format($tagihan->nominal_pokok, 0, ',', '.');
        $link_pembayaran = rtrim(config('app.url'), '/') . '/penyewa/tagihan';

        return "Halo *{$nama_penyewa}*,\n\n" .
               "Mengingatkan bahwa tagihan kost Anda untuk Kamar *{$nomor_kamar}* periode *{$periode_bulan}/{$periode_tahun}* telah melewati batas jatuh tempo (Tanggal 10).\n\n" .
               "Saat ini Anda berada dalam *Masa Keringanan (Toleransi)*. Anda masih dapat melakukan pembayaran sebesar *Rp {$nominal_pokok}* tanpa dikenakan denda sama sekali hingga akhir bulan ini.\n\n" .
               "⚠️ *PENTING:* Jika pembayaran belum diselesaikan hingga berganti bulan, sistem akan otomatis memberlakukan denda keterlambatan 5% pada tagihan ini.\n\n" .
               "Tautan bayar resmi: {$link_pembayaran}";
    }
```
- Arti: Menyusun pesan pengingat halus bagi penghuni yang telat melewati tanggal 10 tetapi masih berada di bulan yang sama (masa toleransi), lengkap dengan peringatan denda otomatis 5% bila melewati pergantian bulan.
- Fungsi: Memformat `$tagihan->nominal_pokok` ke rupiah dan menempelkan tautan `/penyewa/tagihan`. Nilai jatuh tempo `(Tanggal 10)` dan persentase denda `5%` ditulis langsung di dalam teks template.
- Kegunaan: Dipanggil oleh `kirimReminderJatuhTempo()` saat `$tagihan->nominal_denda <= 0`.
- Manfaat & Dampak: Penghuni mendapat kejelasan aturan masa keringanan sehingga terdorong melunasi sebelum akhir bulan. Jika suatu saat kebijakan kos mengubah tanggal jatuh tempo atau persentase denda di `BillingService`, teks statis di baris 100 dan 102 harus ikut disesuaikan manual supaya angka di pesan tidak bentrok dengan perhitungan sistem.

#### Baris 106-131: Template WhatsApp eskalasi tunggakan ke wali (`buildNotifikasiWali`)
```php
    /**
     * Template WhatsApp: Notifikasi Wali
     */
    public function buildNotifikasiWali(Tagihan $tagihan, Penyewa $penyewa): string
    {
        $nama_wali = $penyewa->nama_wali ?? 'Wali';
        $nama_penyewa = $penyewa->user?->nama ?? 'Penyewa';
        $nomor_kamar = $penyewa->kamar?->nomor_kamar ?? '-';
        $periode_bulan = $tagihan->periode_bulan;
        $periode_tahun = $tagihan->periode_tahun;
        $nominal_pokok = number_format($tagihan->nominal_pokok, 0, ',', '.');
        $nominal_denda = number_format($tagihan->nominal_denda, 0, ',', '.');
        $nominal_total = number_format($tagihan->nominal_total, 0, ',', '.');
        $link_pembayaran = rtrim(config('app.url'), '/') . '/penyewa/tagihan';

        return "Yth. Bapak/Ibu *{$nama_wali}*,\n" .
               "Wali dari *{$nama_penyewa}*,\n\n" .
               "Kami dari Manajemen Asri Boarding House menginformasikan bahwa tagihan sewa kost Putra/Putri Anda untuk Kamar *{$nomor_kamar}* periode *{$periode_bulan}/{$periode_tahun}* belum diselesaikan hingga melewati batas akhir bulan kalender berjalan.\n\n" .
               "Masa keringanan telah berakhir dan sistem otomatis memberlakukan denda keterlambatan 5%.\n\n" .
               "Rincian tunggakan wajib bayar:\n" .
               "- Pokok Kost: Rp {$nominal_pokok}\n" .
               "- Denda: Rp {$nominal_denda}\n" .
               "- *Total Akhir: Rp {$nominal_total}*\n\n" .
               "Mohon bantuan Bapak/Ibu untuk mengingatkan atau membantu Putra/Putri Anda agar dapat segera melakukan pelunasan via tautan resmi Midtrans berikut:\n" .
               "🔗 {$link_pembayaran}";
    }
```
- Arti: Merangkai surat pemberitahuan formal lewat WhatsApp yang ditujukan kepada orang tua atau wali penyewa ketika tunggakan telah melewati masa toleransi dan dikenakan denda.
- Fungsi: Mengambil `$penyewa->nama_wali` (fallback `'Wali'`), nama penyewa, nomor kamar, periode, serta tiga komponen angka (`nominal_pokok`, `nominal_denda`, `nominal_total`) yang masing-masing diformat rupiah, lalu menyisipkan tautan portal tagihan.
- Kegunaan: Dipakai baik pada pengiriman khusus wali (`kirimNotifikasiWali`) maupun eskalasi otomatis pada `kirimReminderJatuhTempo` saat keterlambatan melebihi 1 bulan.
- Manfaat & Dampak: Rincian pokok, denda, dan total akhir yang terpisah meminimalkan salah paham dengan wali mengenai asal-usul nominal tagihan. Seperti halnya `buildReminderJatuhTempo`, argumen `number_format($tagihan->nominal_pokok, ...)` belum memakai fallback `?? 0`, sehingga jika kolom nominal bernilai `null`, PHP 8.1+ akan memunculkan deprecation warning saat passing `null` ke parameter float.

#### Baris 133-156: Template WhatsApp pemberitahuan denda keterlambatan (`buildDenda`)
```php
    /**
     * Template WhatsApp: Denda
     */
    public function buildDenda(Tagihan $tagihan, Penyewa $penyewa): string
    {
        $nama_penyewa = $penyewa->user?->nama ?? 'Penyewa';
        $nomor_kamar = $penyewa->kamar?->nomor_kamar ?? '-';
        $periode_bulan = $tagihan->periode_bulan;
        $periode_tahun = $tagihan->periode_tahun;
        $nominal_pokok = number_format($tagihan->nominal_pokok, 0, ',', '.');
        $nominal_denda = number_format($tagihan->nominal_denda, 0, ',', '.');
        $nominal_total = number_format($tagihan->nominal_total, 0, ',', '.');
        $link_pembayaran = rtrim(config('app.url'), '/') . '/penyewa/tagihan';

        return "⚠️ *PEMBERITAHUAN DENDA KETERLAMBATAN* ⚠️\n\n" .
               "Halo *{$nama_penyewa}*,\n\n" .
               "Kami menginformasikan bahwa tagihan kost Kamar *{$nomor_kamar}* untuk periode *{$periode_bulan}/{$periode_tahun}* belum diselesaikan hingga melewati batas akhir bulan berjalan. Masa keringanan Anda telah berakhir dan sistem memberlakukan *Denda Keterlambatan 5%*.\n\n" .
               "Rincian tunggakan:\n" .
               "- Pokok: Rp {$nominal_pokok}\n" .
               "- Denda: Rp {$nominal_denda}\n" .
               "- *Total Wajib Bayar: Rp {$nominal_total}*\n\n" .
               "Mohon segera melunasi via tautan resmi berikut untuk menghindari eskalasi pemberitahuan ke wali:\n" .
               "🔗 {$link_pembayaran}";
    }
```
- Arti: Menyusun pesan peringatan resmi ke penyewa ketika denda 5% sudah diberlakukan pada tagihan yang melewati akhir bulan, disertai rincian angka dan peringatan bahwa keterlambatan lanjutan akan dieskalasi ke wali.
- Fungsi: Memformat tiga nilai nominal tagihan dan tautan bayar `/penyewa/tagihan` menjadi teks WhatsApp berstruktur daftar.
- Kegunaan: Dipilih otomatis oleh `NotifikasiService::kirimReminderJatuhTempo()` begitu `$tagihan->nominal_denda > 0`.
- Manfaat & Dampak: Memberi peringatan jelas satu tahap sebelum atau bersamaan dengan eskalasi ke wali sehingga penyewa memahami alasan kenaikan nominal tagihan di portalnya.

#### Baris 158-180: Template WhatsApp welcome penyewa baru beserta kredensial awal (`buildWelcomePenyewa`)
```php
    /**
     * Template WhatsApp: Welcome Penyewa Baru
     */
    public function buildWelcomePenyewa(Penyewa $penyewa): string
    {
        $nomorKamar = $penyewa->kamar?->nomor_kamar ?? '-';
        $tipe = $penyewa->kamar?->tipe ?? '-';
        $hargaBulan = number_format($penyewa->harga_sewa ?? ($penyewa->kamar?->harga_bulan ?? 0), 0, ',', '.');
        $appUrl = rtrim(config('app.url'), '/');
        $email = $penyewa->user?->email ?? '-';
        $noHp = $penyewa->user?->no_hp ?? '-';

        return "🏠 *SELAMAT DATANG DI ASRI BOARDING HOUSE* 🏠\n\n" .
               "Halo, selamat bergabung! Berikut rincian kamar dan kredensial akun portal Anda:\n\n" .
               "🚪 *Kamar:* Kamar {$nomorKamar} ({$tipe})\n" .
               "💵 *Sewa:* Rp {$hargaBulan}/bulan\n\n" .
               "Silakan masuk ke Portal Penyewa untuk memantau tagihan dan fasilitas:\n" .
               "🔗 *Login:* {$appUrl}/penyewa/login\n" .
               "📧 *Email:* {$email}\n" .
               "🔑 *Password:* {$noHp} (segera ganti demi keamanan)\n\n" .
               "Selamat beristirahat!\n" .
               "— *Manajemen Asri Boarding House*";
    }
```
- Arti: Merangkai pesan selamat datang bagi penyewa yang akunnya dibuatkan oleh admin, berisi nomor kamar, tipe kamar, tarif bulanan, tautan `/penyewa/login`, alamat email, dan password bawaan berupa nomor HP penyewa.
- Fungsi: Prioritas harga sewa di baris 165 mengambil `$penyewa->harga_sewa` lebih dulu (jika ada tarif khusus penyewa) lalu jatuh ke `$penyewa->kamar?->harga_bulan`, kemudian nol. Kredensial awal mencetak `$email` dan `$noHp` langsung ke badan pesan.
- Kegunaan: Dipanggil lewat `NotifikasiService::kirimNotifikasiWelcomePenyewa()` setelah admin mendaftarkan penghuni baru secara manual dari panel admin.
- Manfaat & Dampak: Penyewa langsung tahu cara login pertama kali tanpa perlu bertanya manual ke admin, dan diarahkan mengganti password segera (yang juga ditegakkan oleh middleware `ensure.password.changed`). Sisi sensitifnya: teks pesan ini mencantumkan password awal dalam bentuk plaintext ke WhatsApp sekaligus tersimpan apa adanya di kolom `pesan` tabel `log_notifikasi`.

#### Baris 182-205: Template WhatsApp laporan reservasi baru untuk admin (`buildReservasiDibuat`)
```php
    /**
     * Template WhatsApp: Reservasi Dibuat
     */
    public function buildReservasiDibuat(Reservasi $reservasi): string
    {
        $namaUser = $reservasi->user?->nama ?? '-';
        $nomorKamar = $reservasi->kamar?->nomor_kamar ?? '-';
        $tipeSewa = $reservasi->tipe_sewa;
        $durasi = $reservasi->durasi;
        $tanggalMulai = $reservasi->tanggal_mulai;
        $totalHarga = number_format($reservasi->total_harga ?? 0, 0, ',', '.');
        $appUrl = rtrim(config('app.url'), '/');

        return "🔔 *RESERVASI BARU MASUK* 🔔\n\n" .
               "Halo Admin, terdapat reservasi baru melalui website:\n\n" .
               "👤 *Nama:* {$namaUser}\n" .
               "🏠 *Kamar:* Kamar {$nomorKamar}\n" .
               "⏱️ *Durasi:* {$durasi} ({$tipeSewa})\n" .
               "📅 *Tanggal Masuk:* {$tanggalMulai}\n" .
               "💰 *Total:* Rp {$totalHarga}\n\n" .
               "Harap periksa dan verifikasi di admin panel:\n" .
               "🔗 {$appUrl}/admin/reservasi/{$reservasi->id}\n\n" .
               "— *Sistem Asri Boarding House*";
    }
```
- Arti: Merangkai ringkasan booking kamar baru dari situs web untuk dikirim ke nomor WhatsApp admin, lengkap dengan durasi, tipe sewa, tanggal mulai, total harga, dan tautan langsung ke detail reservasi di panel admin.
- Fungsi: Membaca properti `user?->nama`, `kamar?->nomor_kamar`, `tipe_sewa`, `durasi`, `tanggal_mulai`, dan `total_harga`, lalu membangun tautan `/admin/reservasi/{id}`.
- Kegunaan: Dipakai oleh `NotifikasiService::kirimNotifikasiReservasiBaru()` yang dipicu oleh `KirimNotifikasiAdminReservasiJob`.
- Manfaat & Dampak: Admin tidak perlu mengecek dashboard terus-menerus untuk mengetahui ada booking masuk dan bisa langsung mengetuk tautan detail dari ponsel.

#### Baris 207-222: Template WhatsApp bukti pembayaran reservasi diterima (`buildReservasiDibayar`)
```php
    /**
     * Template WhatsApp: Reservasi Dibayar
     */
    public function buildReservasiDibayar(Reservasi $reservasi): string
    {
        $nama = $reservasi->user?->nama ?? '-';
        $nomorKamar = $reservasi->kamar?->nomor_kamar ?? '-';
        $nominal = $reservasi->is_dp ? ($reservasi->nominal_dp ?? 0) : ($reservasi->total_harga ?? 0);
        $nominalStr = number_format($nominal, 0, ',', '.');

        return "✅ Pembayaran Reservasi DITERIMA!\n\n" .
               "Halo *{$nama}*, pembayaran booking untuk *Kamar {$nomorKamar}* telah dikonfirmasi oleh sistem.\n\n" .
               "💰 *Jumlah Dibayar:* Rp {$nominalStr}\n\n" .
               "Tim admin kami akan segera menghubungi Anda untuk langkah selanjutnya.\n" .
               "— *Manajemen Asri Boarding House*";
    }
```
- Arti: Menyusun pesan konfirmasi untuk calon penyewa begitu pembayaran booking (baik DP maupun bayar penuh) berhasil diverifikasi sistem.
- Fungsi: Baris 214 memilih nominal yang ditampilkan berdasarkan flag `$reservasi->is_dp`: jika pembayaran berupa uang muka (DP), yang dicetak adalah `nominal_dp`, sedangkan jika pelunasan penuh, yang dicetak adalah `total_harga`.
- Kegunaan: Dipanggil oleh `kirimNotifikasiPembayaranReservasi()` dan `kirimNotifikasiUserReservasi()` (saat `$type !== 'dikonfirmasi'`).
- Manfaat & Dampak: Menampilkan nominal DP secara tepat menghindarkan kebingungan calon penyewa yang baru membayar uang muka tetapi malah melihat angka total sewa penuh di pesan konfirmasi.

#### Baris 224-243: Template WhatsApp reservasi disetujui admin (`buildReservasiDikonfirmasi`) dan penutup class
```php
    /**
     * Template WhatsApp: Reservasi Dikonfirmasi
     */
    public function buildReservasiDikonfirmasi(Reservasi $reservasi): string
    {
        $nama = $reservasi->user?->nama ?? '-';
        $nomorKamar = $reservasi->kamar?->nomor_kamar ?? '-';
        $tanggalMulai = $reservasi->tanggal_mulai;
        $appUrl = rtrim(config('app.url'), '/');

        return "🏠 *RESERVASI DIKONFIRMASI* 🏠\n\n" .
               "Selamat Datang di Asri Boarding House!\n\n" .
               "Halo *{$nama}*, reservasi Anda untuk *Kamar {$nomorKamar}* telah disetujui.\n" .
               "📅 *Mulai Masuk:* {$tanggalMulai}\n\n" .
               "Silakan masuk ke portal penyewa menggunakan akun Anda:\n" .
               "🔗 {$appUrl}/penyewa/dashboard\n\n" .
               "Sampai jumpa di kost!\n" .
               "— *Manajemen Asri Boarding House*";
    }
}
```
- Arti: Membuat pesan persetujuan reservasi oleh admin berisi nomor kamar, tanggal mulai masuk, dan tautan masuk ke dashboard portal penyewa.
- Fungsi: Membaca nama user, nomor kamar, dan `tanggal_mulai` dari `$reservasi`, lalu menggabungkannya dengan tautan `/penyewa/dashboard` berbasis `config('app.url')`.
- Kegunaan: Dipanggil lewat `NotifikasiService::kirimNotifikasiUserReservasi($reservasi, 'dikonfirmasi')` setelah admin menyetujui reservasi calon penghuni.
- Manfaat & Dampak: Menjadi penutup alur pemesanan kamar yang memberi tahu calon penyewa bahwa mereka sudah siap masuk kos pada tanggal yang disepakati dan bisa mengakses portal penghuni.

**Catatan Baris Kritis**
- Baris 177 (`buildWelcomePenyewa`): Mencantumkan kredensial password awal (`$noHp`) secara plaintext di isi pesan WhatsApp. Karena hasil string ini juga disimpan ke tabel `log_notifikasi.pesan`, siapa pun yang punya akses baca ke log database atau panel log notifikasi dapat melihat password awal penyewa jika penyewa belum menggantinya (beruntung ada middleware `ensure.password.changed` yang memaksa ganti password saat login pertama).
- Baris 30, 53, 73, 97, 119, 145, 166, 193, 232: Seluruh tautan di pesan bergantung pada `config('app.url')`. Jika konfigurasi `APP_URL` di lingkungan produksi salah atau masih memakai `http://localhost`, semua link pembayaran dan unduh nota yang dikirim ke WhatsApp penghuni akan rusak.
- Baris 96, 116-118, 142-144: Pemanggilan `number_format($tagihan->nominal_pokok, ...)` tidak memakai null-coalescing `?? 0` (berbeda dengan baris 21 dan 52). Jika nilai nominal di objek `Tagihan` bernilai `null`, PHP 8.1+ akan melempar deprecation warning.

---

## `app/Services/Auth/PortalRedirectResolver.php` (111 baris)

**Konteks File**
File ini mengatur arah pengalihan otomatis untuk tiga portal berbeda di `asri-boarding-house` (Admin, Penyewa Aktif, dan Reservasi/Publik) saat middleware autentikasi Laravel (`auth` maupun `guest`) bekerja. Dua method publiknya dipanggil langsung dari `bootstrap/app.php` (baris 25 dan 29) lewat `redirectGuestsTo()` dan `redirectUsersTo()`, sehingga setiap request tamu ke halaman terproteksi atau user login yang membuka halaman login pasti melewati class ini.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Namespace, import, deklarasi class, dan injeksi `AuthFactory`
```php
<?php

namespace App\Services\Auth;

use App\Models\User;
use Illuminate\Contracts\Auth\Factory as AuthFactory;
use Illuminate\Http\Request;

class PortalRedirectResolver
{
    /**
     * Inject AuthFactory to enforce Dependency Inversion Principle (D in SOLID).
     */
    public function __construct(
        private readonly AuthFactory $auth
    ) {}
```
- Arti: Mendefinisikan class `PortalRedirectResolver` di namespace `App\Services\Auth` dengan satu dependensi constructor `AuthFactory` berstatus `private readonly`.
- Fungsi: Laravel Container menyuntikkan implementasi kontrak `Illuminate\Contracts\Auth\Factory` (yaitu `AuthManager`) saat `app(PortalRedirectResolver::class)` dipanggil dari `bootstrap/app.php`. Pemakaian interface kontrak alih-alih facade statis `Auth::logout()` membuat class ini mudah diuji terisolasi dengan mock.
- Kegunaan: Menyediakan akses logout guard secara terkontrol ketika user yang sudah login mencoba masuk ke halaman login portal milik role lain.
- Manfaat & Dampak: Properti `readonly` menjamin dependensi autentikasi tidak berubah sepanjang siklus objek. Jika binding `AuthFactory` hilang atau constructor diubah tanpa parameter default, setiap panggilan `app(PortalRedirectResolver::class)` pada middleware redirect akan gagal resolusi.

#### Baris 18-32: Penentuan halaman login bagi tamu (`resolveGuestRedirect`)
```php
    /**
     * Resolves guest redirection target route.
     */
    public function resolveGuestRedirect(Request $request): string
    {
        if ($request->is(['admin', 'admin/*'])) {
            return route('admin.login');
        }

        if ($request->is(['penyewa', 'penyewa/*'])) {
            return route('penyewa.login');
        }

        return route('reservasi.login');
    }
```
- Arti: Mengarahkan pengunjung yang belum login ke halaman login yang cocok dengan awalan URL yang sedang coba mereka akses.
- Fungsi: `$request->is(...)` mencocokkan path URI menggunakan wildcard. Akses ke `/admin` atau `/admin/*` diarahkan ke rute bernama `admin.login`; akses ke `/penyewa` atau `/penyewa/*` diarahkan ke `penyewa.login`; sisanya jatuh ke `reservasi.login`.
- Kegunaan: Didaftarkan pada `$middleware->redirectGuestsTo(...)` di `bootstrap/app.php` supaya admin yang sesinya habis langsung mendarat di login admin, penghuni aktif ke login penyewa, dan calon penyewa ke login reservasi.
- Manfaat & Dampak: Tanpa pemisahan ini, Laravel secara bawaan hanya mengarahkan semua tamu ke satu rute `login`, yang membingungkan karena proyek ini memiliki tiga gerbang masuk terpisah. Jika nama rute `admin.login`, `penyewa.login`, atau `reservasi.login` di `routes/web.php` diubah tanpa menyamakan file ini, setiap akses tamu ke halaman terproteksi akan melempar `RouteNotFoundException`.

#### Baris 34-50: Penanganan user login yang mengakses portal admin (`resolveAuthenticatedRedirect` bagian 1)
```php
    /**
     * Resolves authenticated user redirection target route or URL.
     */
    public function resolveAuthenticatedRedirect(Request $request): string
    {
        $user = $request->user();

        if (!$user) {
            return route('landing.index');
        }

        // 1. If accessing Admin login portal, check if user is admin
        if ($request->is(['admin', 'admin/login'])) {
            return $user->isAdmin()
                ? route('admin.dashboard')
                : $this->logoutAndGetRedirectUrl($request);
        }
```
- Arti: Memeriksa user yang sudah login saat mengenai middleware `guest`; jika tidak ada user, kembalikan ke landing, dan jika user membuka `/admin` atau `/admin/login`, arahkan ke dashboard admin bila ia admin atau paksa logout bila bukan admin.
- Fungsi: `$request->user()` mengambil akun aktif pada sesi sekarang. Saat user non-admin (misalnya penyewa yang masih login di browser yang sama) sengaja mengetik `/admin/login`, cabang ternary memanggil `logoutAndGetRedirectUrl($request)` yang menghapus sesi penyewa dan mengembalikan URL `/admin/login` itu sendiri supaya form login admin muncul bersih.
- Kegunaan: Memungkinkan perpindahan akun antar-portal di satu browser (contohnya admin menguji akun penyewa lalu membuka `/admin/login` lagi) tanpa harus mencari tombol logout penyewa terlebih dulu.
- Manfaat & Dampak: Mencegah jebakan redirect loop antara halaman login admin dan dashboard penyewa sekaligus melindungi jalur admin agar tidak dicampuri sesi penyewa.

#### Baris 52-69: Penanganan akses portal penyewa, rute reservasi, dan fallback (`resolveAuthenticatedRedirect` bagian 2)
```php
        // 2. If accessing Tenant login portal, check if user is active tenant
        if ($request->is(['penyewa', 'penyewa/login'])) {
            return $this->isUserActiveTenant($user)
                ? route('penyewa.dashboard')
                : $this->logoutAndGetRedirectUrl($request);
        }

        // 3. If accessing Reservation login/register/forgot-password/google
        if ($this->isReservationRoute($request)) {
            if ($user->isAdmin()) {
                return $this->logoutAndGetRedirectUrl($request);
            }
            return route('landing.index');
        }

        // Fallback default redirects
        return $this->resolveFallbackRoute($user);
    }
```
- Arti: Melanjutkan aturan lintas portal: pada `/penyewa` atau `/penyewa/login` hanya penyewa aktif yang masuk ke `penyewa.dashboard` (selain itu di-logout), pada rute reservasi/auth publik hanya admin yang di-logout sedangkan user biasa dialihkan ke `landing.index`, dan rute lain diserahkan ke `resolveFallbackRoute()`.
- Fungsi: Untuk portal penyewa, pengecekan memakai `$this->isUserActiveTenant($user)` agar calon penyewa (yang belum aktif) maupun admin yang membuka `/penyewa/login` otomatis dibersihkan sesinya. Untuk rute reservasi (`reservasi/login`, `reservasi/register`, `forgot-password`, `reset-password/*`, `auth/google`), sesi admin diputus supaya tidak bentrok dengan alur booking tamu, sementara user biasa yang sudah login cukup diarahkan kembali ke beranda.
- Kegunaan: Didaftarkan di `$middleware->redirectUsersTo(...)` pada `bootstrap/app.php` untuk menangani semua rute bermiddleware `guest`.
- Manfaat & Dampak: Aturan ini menjaga isolasi sesi antar-role secara rapi di level framework sebelum masuk ke controller mana pun. Bila syarat `isUserActiveTenant($user)` dilonggarkan menjadi sekadar cek role penyewa tanpa cek status aktif, calon penyewa yang masih `pending` akan terlempar ke `penyewa.dashboard` lalu ditolak balik oleh middleware `ensure.tenant.active` sehingga berisiko memicu loop redirect.

#### Baris 71-85: Helper pemeriksaan penyewa aktif dan pencocokan rute reservasi
```php
    private function isUserActiveTenant(User $user): bool
    {
        return $user->role === User::ROLE_PENYEWA && $user->isActiveTenant();
    }

    private function isReservationRoute(Request $request): bool
    {
        return $request->is([
            'reservasi/login',
            'reservasi/register',
            'forgot-password',
            'reset-password/*',
            'auth/google',
        ]);
    }
```
- Arti: Dua helper privat untuk memverifikasi status penyewa aktif secara ganda (role dan record penyewa aktif) serta mendeteksi apakah URL saat ini termasuk kelompok rute autentikasi reservasi/publik.
- Fungsi: `isUserActiveTenant()` memastikan `$user->role === User::ROLE_PENYEWA` sekaligus `$user->isActiveTenant()` bernilai `true`. `isReservationRoute()` memeriksa lima pola path autentikasi non-admin memakai `$request->is()`.
- Kegunaan: Mengurangi duplikasi syarat yang dipakai berulang di `resolveAuthenticatedRedirect()` dan `resolveFallbackRoute()`.
- Manfaat & Dampak: Daftar path di `isReservationRoute()` menjadi satu tempat acuan ketika proyek menambah halaman auth publik baru (misalnya jalur OAuth lain). Jika ada rute login/reset baru yang memakai middleware `guest` tetapi lupa ditambahkan di sini, admin yang mengaksesnya tidak otomatis di-logout melainkan akan terpental ke `admin.dashboard` lewat fallback.

#### Baris 87-98: Helper penentuan rute fallback berdasarkan role (`resolveFallbackRoute`)
```php
    private function resolveFallbackRoute(User $user): string
    {
        if ($user->isAdmin()) {
            return route('admin.dashboard');
        }

        if ($this->isUserActiveTenant($user)) {
            return route('penyewa.dashboard');
        }

        return route('landing.index');
    }
```
- Arti: Menentukan halaman rumah default bagi user yang sudah login ketika URL yang diakses tidak cocok dengan tiga pola portal di atas.
- Fungsi: Memeriksa hierarki tiga kondisi: admin diarahkan ke `admin.dashboard`, penyewa aktif ke `penyewa.dashboard`, dan akun lainnya (calon penyewa, penyewa non-aktif) ke `landing.index`.
- Kegunaan: Menjadi jaring pengaman terakhir di `resolveAuthenticatedRedirect()` agar setiap user terautentikasi selalu mendapat tujuan redirect yang valid sesuai hak aksesnya.
- Manfaat & Dampak: Mencegah fallback generik ke `/home` yang tidak ada di proyek ini.

#### Baris 100-111: Pemutusan sesi lintas portal dan regenerasi CSRF (`logoutAndGetRedirectUrl`)
```php
    private function logoutAndGetRedirectUrl(Request $request): string
    {
        $this->auth->guard()->logout();

        if ($request->hasSession()) {
            $request->session()->invalidate();
            $request->session()->regenerateToken();
        }

        return $request->fullUrl();
    }
}
```
- Arti: Mengeluarkan user dari guard default, membatalkan sesi lama serta membuat token CSRF baru bila sesi tersedia, lalu mengembalikan URL lengkap halaman yang tadinya diminta.
- Fungsi: `$this->auth->guard()->logout()` menghapus identitas user dari autentikasi. Jika request memiliki sesi HTTP, `invalidate()` menghancurkan data sesi lama dan membuat session ID baru (mencegah session fixation), lalu `regenerateToken()` menyegarkan token CSRF. Akhirnya `$request->fullUrl()` mengarahkan browser kembali ke halaman login tujuan (lengkap dengan query string jika ada) dalam keadaan sudah tamu.
- Kegunaan: Dipakai setiap kali user dengan role berbeda membuka form login portal lain agar perpindahan sesi berlangsung bersih.
- Manfaat & Dampak: Menjaga keamanan sesi dengan memutus session ID lama dan CSRF token lama saat pindah portal. Perhatikan bahwa `$request->fullUrl()` tetap aman di sini karena hanya memantulkan URL permintaan saat ini yang sudah diverifikasi masuk ke pola rute login internal (`admin/login`, `penyewa/login`, atau rute reservasi).

**Catatan Baris Kritis**
- Baris 100-109 (`logoutAndGetRedirectUrl`): Memanggil `logout()`, `session()->invalidate()`, dan `session()->regenerateToken()` langsung saat request `GET` ke halaman login lintas portal. Efek sampingnya sah untuk isolasi role, tetapi semua flash message atau data sesi sebelumnya (termasuk `url.intended`) ikut terhapus bersih saat user berpindah portal.
- Baris 23-31 dan 46-65: Seluruh kecocokan path memakai hardcode string URI (`admin/*`, `penyewa/*`, `reservasi/login`, dll.) dan nama rute (`admin.login`, `penyewa.login`, `reservasi.login`, `admin.dashboard`, `penyewa.dashboard`, `landing.index`). Setiap perubahan prefix URL di `routes/web.php` wajib disinkronkan dengan file ini agar tidak memicu loop redirect atau `RouteNotFoundException`.

---

## `app/Services/AuthRedirectService.php` (84 baris)

**Konteks File**
Jika `PortalRedirectResolver` bekerja di level middleware *sebelum* masuk ke controller, `AuthRedirectService` bekerja *sesudah* proses login atau registrasi calon penyewa/Google OAuth berhasil di dalam controller. Dua controller yang menyuntikkan service ini adalah `App\Http\Controllers\Auth\ReservasiAuthController` dan `App\Http\Controllers\Auth\SocialiteController` untuk memutuskan ke mana user harus mendarat setelah autentikasi selesai.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace, import, dan deklarasi class
```php
<?php

namespace App\Services;

use App\Models\User;
use App\Models\Reservasi;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Str;

class AuthRedirectService
{
```
- Arti: Menempatkan `AuthRedirectService` di `App\Services` dan mengimpor model `User`, model `Reservasi`, tipe respons `RedirectResponse`, serta helper string `Str`.
- Fungsi: Menyiapkan kelas utilitas yang memisahkan logika murni penentuan tujuan (`resolvePostAuthDestination`) dari pembuatan HTTP response (`resolvePostAuthRedirect`).
- Kegunaan: Memusatkan aturan pengalihan pasca-login agar login email/password reservasi dan login Google Socialite memiliki perilaku pengalihan yang identik.
- Manfaat & Dampak: Tidak ada duplikasi percabangan `if/else` redirect di dua controller berbeda, dan penentuan tujuan dalam bentuk array `['type' => ..., 'target' => ...]` bisa dites secara unit tanpa perlu membongkar `RedirectResponse`.

#### Baris 12-27: Pemeriksaan kelengkapan nomor HP dan status penyewa aktif (`resolvePostAuthDestination` bagian 1)
```php
    /**
     * Resolves the target route or URL destination after successful authentication.
     *
     * @param User $user
     * @param string|null $intended
     * @return array{type: 'route'|'url', target: string}
     */
    public function resolvePostAuthDestination(User $user, ?string $intended = null): array
    {
        // 1. Validasi Kelengkapan Profil (Menghindari kegagalan WhatsApp/Fonnte delivery)
        if (empty($user->no_hp) || Str::startsWith($user->no_hp, 'temp_')) {
            return ['type' => 'route', 'target' => 'profil.complete'];
        }

        $isActiveTenant = $user->penyewa && ($user->penyewa->status === 'aktif');
```
- Arti: Prioritas pertama setelah login adalah mengecek apakah nomor HP user kosong atau masih placeholder `temp_` (khas pendaftar Google OAuth); jika iya, langsung arahkan ke rute `profil.complete`. Jika sudah lengkap, cek apakah user berstatus penyewa aktif.
- Fungsi: `empty($user->no_hp) || Str::startsWith($user->no_hp, 'temp_')` menangkap akun yang belum melengkapi nomor WhatsApp valid. Baris 26 mengevaluasi relasi `$user->penyewa` dan mengecek `status === 'aktif'` untuk disimpan di boolean `$isActiveTenant`.
- Kegunaan: Memaksa pengguna baru dari login Google mengisi nomor WhatsApp asli terlebih dahulu agar notifikasi Fonnte untuk reservasi maupun tagihan tidak gagal terkirim.
- Manfaat & Dampak: Mencegah pendaftar baru lolos ke halaman booking kamar dengan nomor `temp_...` yang merusak komunikasi dengan admin.

#### Baris 28-48: Penyaringan `intended` URL dan injeksi parameter reservasi dari sesi (`resolvePostAuthDestination` bagian 2)
```php
        // 2. Tangani Intended URL jika ada di sesi
        if ($intended) {
            $isAdminRoute = Str::contains($intended, '/admin');
            $isActiveTenantRoute = Str::contains($intended, '/penyewa') && !Str::contains($intended, '/penyewa/reservasi') && !Str::contains($intended, '/penyewa/profile');

            if (!$isAdminRoute) {
                if ($isActiveTenantRoute) {
                    if ($isActiveTenant) {
                        return ['type' => 'url', 'target' => $intended];
                    }
                } else {
                    if (session()->has('reservasi_tipe_sewa') && session()->has('reservasi_durasi')) {
                        $tipeSewa = session()->pull('reservasi_tipe_sewa');
                        $durasi = session()->pull('reservasi_durasi');
                        $symbol = str_contains($intended, '?') ? '&' : '?';
                        $intended .= $symbol . 'tipe_sewa=' . urlencode($tipeSewa) . '&durasi=' . urlencode($durasi);
                    }
                    return ['type' => 'url', 'target' => $intended];
                }
            }
        }
```
- Arti: Jika sebelum login pengguna punya tujuan awal (`$intended`), kode menyaring apakah URL itu mengarah ke area `/admin` atau area khusus penghuni aktif `/penyewa`, lalu memulihkan pilihan `tipe_sewa` dan `durasi` reservasi dari sesi ke query string URL jika ada.
- Fungsi: URL yang mengandung `/admin` selalu ditolak (jatuh ke langkah fallback) karena service ini khusus alur non-admin. URL `/penyewa` di luar `/penyewa/reservasi` dan `/penyewa/profile` hanya diizinkan bila `$isActiveTenant` bernilai `true`. Untuk URL lainnya (seperti halaman formulir reservasi kamar), `session()->pull(...)` mengambil sekaligus menghapus `reservasi_tipe_sewa` dan `reservasi_durasi`, menyusun penghubung `?` atau `&`, melakukan `urlencode()`, lalu menempelkannya ke `$intended`.
- Kegunaan: Menjaga pengalaman calon penyewa yang memilih paket sewa (bulanan/harian beserta durasi) di halaman kamar sebelum login, lalu setelah login via form atau Google langsung kembali ke formulir reservasi dengan pilihan paketnya tetap terisi.
- Manfaat & Dampak: Penyaringan lintas portal menghindarkan error `403 Forbidden` sesaat setelah login ketika di sesi browser sebelumnya masih tersisa `url.intended` milik halaman `/admin` atau `/penyewa/tagihan`. Pemakaian `urlencode()` juga mencegah query string rusak akibat karakter spesial.

#### Baris 50-68: Tiga tingkat fallback tujuan setelah login (`resolvePostAuthDestination` bagian 3)
```php
        // 3. Fallback: Cek apakah pengguna adalah Penyewa Aktif
        if ($isActiveTenant) {
            return ['type' => 'route', 'target' => 'penyewa.dashboard'];
        }

        // 4. Fallback: Cek apakah pengguna memiliki reservasi yang masih dalam proses pembayaran (pending/dp) atau menunggu konfirmasi admin (lunas)
        // Status 'dikonfirmasi' tidak dihitung karena berarti reservasi sudah selesai/sudah jadi penyewa aktif
        $pendingReservasi = Reservasi::where('user_id', $user->id)
            ->whereIn('status', ['pending', 'dp', 'lunas'])
            ->latest()
            ->first();

        if ($pendingReservasi) {
            return ['type' => 'route', 'target' => 'penyewa.reservasi.dashboard'];
        }

        // 5. Fallback utama ke Halaman Utama (Landing)
        return ['type' => 'route', 'target' => 'landing.index'];
    }
```
- Arti: Jika tidak ada `$intended` yang valid, arahkan user berdasarkan statusnya saat ini: penyewa aktif ke `penyewa.dashboard`, user yang masih punya reservasi berjalan (`pending`, `dp`, atau `lunas`) ke `penyewa.reservasi.dashboard`, dan selain itu ke `landing.index`.
- Fungsi: Query `Reservasi::where('user_id', $user->id)->whereIn('status', ['pending', 'dp', 'lunas'])->latest()->first()` mengecek apakah user punya booking aktif yang belum selesai dikonfirmasi. Status `'dikonfirmasi'` sengaja dikecualikan agar mantan penyewa yang reservasi lamanya sudah selesai tidak terus-terusan diarahkan ke dashboard reservasi.
- Kegunaan: Membuat calon penyewa yang kembali login untuk melunasi DP atau memantau status verifikasi langsung mendarat di dashboard reservasi tanpa perlu mencari menu lagi.
- Manfaat & Dampak: Urutan prioritas (profil belum lengkap -> intended -> penyewa aktif -> reservasi berjalan -> landing) selaras dengan perjalanan nyata pengguna kos dari tamu hingga menjadi penghuni aktif.

#### Baris 70-84: Pembungkus HTTP `RedirectResponse` (`resolvePostAuthRedirect`) dan penutup class
```php
    /**
     * Menentukan rute pengalihan yang sesuai setelah otentikasi berhasil (HTTP Redirect wrapper).
     */
    public function resolvePostAuthRedirect(User $user): RedirectResponse
    {
        $intended = session()->pull('url.intended');
        $destination = $this->resolvePostAuthDestination($user, $intended);

        if ($destination['type'] === 'url') {
            return redirect()->to($destination['target']);
        }

        return redirect()->route($destination['target']);
    }
}
```
- Arti: Mengambil dan menghapus `url.intended` dari sesi, memanggil `resolvePostAuthDestination()`, lalu mengubah hasil array menjadi `RedirectResponse` Laravel (`redirect()->to()` untuk URL penuh atau `redirect()->route()` untuk nama rute).
- Fungsi: `session()->pull('url.intended')` memastikan URL intended hanya dipakai sekali agar tidak menempel ke login berikutnya. Cabang `if` membedakan pengalihan berbasis URL mentah dan pengalihan berbasis nama rute.
- Kegunaan: Dipanggil sebagai nilai `return` akhir di method login/register `ReservasiAuthController` dan callback Google di `SocialiteController`.
- Manfaat & Dampak: Controller autentikasi cukup menulis satu baris `return $this->redirectService->resolvePostAuthRedirect($user);` sehingga tetap tipis dan konsisten.

**Catatan Baris Kritis**
- Baris 29-48 dan 79 (`$intended` -> `redirect()->to()`): Nilai `$intended` tidak diperiksa kesamaan host/origin-nya terhadap `config('app.url')`. Selama `url.intended` hanya ditulis oleh middleware `auth` bawaan Laravel hal ini aman, tetapi bila ada fitur lain yang mengisi sesi `url.intended` dari parameter query pengguna, baris 79 dapat berubah menjadi celah open redirect.
- Baris 30-31: Pengecekan `/admin` dan `/penyewa` memakai `Str::contains()` terhadap seluruh string URL (bukan hanya `parse_url($intended, PHP_URL_PATH)`), sehingga URL publik yang kebetulan memuat `/admin` di query string bisa ikut tertolak.
- Baris 22: Syarat `empty($user->no_hp) || Str::startsWith($user->no_hp, 'temp_')` menjadi pengaman utama agar user OAuth wajib mengisi nomor HP sebelum bisa lanjut ke alur transaksi atau reservasi.

---

## `app/Services/PenyewaAuthService.php` (75 baris)

**Konteks File**
Class ini membantu proses login penyewa di `App\Http\Controllers\Auth\PenyewaLoginController` (baris 23) khusus untuk satu kasus nyata di lapangan: admin mendaftarkan penyewa dengan password awal berupa nomor HP (`08...` atau `62...`), lalu penyewa mencoba login mengetik format awalan yang berbeda (misalnya di DB tersimpan hash `62812...` tetapi penyewa mengetik `0812...`, atau sebaliknya). Service ini berkolaborasi langsung dengan `App\Helpers\PhoneNumberHelper` dan facade `Hash`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace, import helper dan facade, serta deklarasi class
```php
<?php

namespace App\Services;

use App\Helpers\PhoneNumberHelper;
use App\Models\User;
use Illuminate\Support\Facades\Hash;

class PenyewaAuthService
{
```
- Arti: Mendeklarasikan class `PenyewaAuthService` di `App\Services` dan mengimpor `PhoneNumberHelper`, model `User`, serta facade `Hash`.
- Fungsi: Menyediakan akses ke normalisasi variasi nomor telepon (`08...` <-> `62...`) dan verifikasi hash password Laravel (`Hash::check`).
- Kegunaan: Menjadi komponen pendukung autentikasi login portal penyewa.
- Manfaat & Dampak: Memisahkan logika fallback password awal dari `PenyewaLoginController` sehingga controller login tetap bersih dan alur fallback ini mudah diuji secara unit untuk berbagai variasi format nomor telepon Indonesia.

#### Baris 11-38: Verifikasi fallback password awal berbasis variasi nomor HP (`attemptInitialPasswordFallback`)
```php
    /**
     * Memverifikasi apakah input password cocok dengan format nomor HP alternatif (08... vs 62...)
     * khusus ketika penyewa masih menggunakan password awal berbasis nomor HP.
     *
     * @param User $user User model yang akan divalidasi
     * @param string $passwordInput Password yang diinput oleh pengguna saat login
     * @return bool True jika password cocok dengan format alternatif nomor HP
     */
    public function attemptInitialPasswordFallback(User $user, string $passwordInput): bool
    {
        $inputAlternatives = $this->getAllPhoneVariations($passwordInput);
        if (empty($inputAlternatives)) {
            return false;
        }

        $rawPasswordInDb = $user->getRawOriginal('password') ?? $user->password;

        // Keamanan: Hanya berlaku jika flag require_password_change = true
        // ATAU jika password yang tersimpan di DB memang cocok dengan salah satu format nomor HP milik user.
        $isDefaultPassword = $user->require_password_change ||
            (!empty($user->no_hp) && $this->checkAnyHashMatch($this->getAllPhoneVariations($user->no_hp), $rawPasswordInDb));

        if (!$isDefaultPassword) {
            return false;
        }

        return $this->checkAnyHashMatch($inputAlternatives, $rawPasswordInDb);
    }
```
- Arti: Mengecek apakah password yang diketik penyewa saat login cocok dengan hash di database dalam format variasi nomor HP (`08...` vs `62...`), dengan syarat akun tersebut memang masih memakai password awal.
- Fungsi: Baris 21 mengubah `$passwordInput` menjadi daftar variasi digit murni lewat `getAllPhoneVariations()`; jika bukan angka (kosong), langsung `return false`. Baris 26 mengambil hash mentah asli dari kolom DB via `$user->getRawOriginal('password') ?? $user->password`. Baris 30-35 memverifikasi kondisi pengaman `$isDefaultPassword`: bernilai `true` hanya apabila flag `require_password_change` masih aktif ATAU hash di DB memang cocok dengan variasi `$user->no_hp`. Jika lolos, baris 37 memeriksa apakah salah satu variasi input cocok dengan hash DB.
- Kegunaan: Dipanggil oleh `PenyewaLoginController::login()` saat `Auth::attempt()` standar gagal, supaya penghuni baru tidak gagal login gara-gara beda menulis awalan `08` atau `62` (atau menyertakan spasi/tanda strip saat mengetik nomor HP-nya sendiri).
- Manfaat & Dampak: Pengalaman login pertama kali jadi jauh lebih ramah bagi penghuni tanpa melemahkan keamanan akun yang sudah mengganti password-nya sendiri. Jika guard `$isDefaultPassword` di baris 30-35 dihapus, pengguna yang sudah mengganti password ke angka tertentu (misalnya `08123456`) secara tidak sengaja juga bisa dibuka dengan `628123456` atau dengan tanda hubung.

#### Baris 40-60: Dua method delegasi pembangkit variasi nomor HP
```php
    /**
     * Mengembalikan seluruh variasi format nomor HP yang valid (08... dan 62...).
     *
     * @param string $phone
     * @return array<int, string>
     */
    public function getAllPhoneVariations(string $phone): array
    {
        return PhoneNumberHelper::getPhoneVariations($phone);
    }

    /**
     * Menghasilkan variasi format nomor HP alternatif untuk pencocokan password default.
     *
     * @param string $input
     * @return array<int, string>
     */
    public function generatePhoneNumberPasswordAlternatives(string $input): array
    {
        return PhoneNumberHelper::getPhoneVariations($input);
    }
```
- Arti: Dua method publik tipis yang sama-sama memanggil `PhoneNumberHelper::getPhoneVariations()` untuk membersihkan karakter non-angka dan menghasilkan array berisi bentuk lokal `0...` serta internasional `62...`.
- Fungsi: Keduanya meneruskan string telepon ke helper terpusat yang menghapus spasi, tanda `+`, tanda `-`, lalu menambahkan pasangan konversi `0` <-> `62` unik.
- Kegunaan: `getAllPhoneVariations()` dipakai di dalam `attemptInitialPasswordFallback()`, sedangkan `generatePhoneNumberPasswordAlternatives()` dipertahankan sebagai alias publik untuk kompatibilitas pemanggil atau unit test yang memakai nama method tersebut.
- Manfaat & Dampak: Menyatukan algoritma normalisasi ke `PhoneNumberHelper` mencegah perbedaan aturan antara saat pendaftaran penyewa dan saat login fallback.

#### Baris 62-75: Helper pencocokan hash password (`checkAnyHashMatch`) dan penutup class
```php
    /**
     * Helper privat untuk mengecek apakah salah satu string kandidat cocok dengan hash password.
     */
    private function checkAnyHashMatch(array $candidates, string $hash): bool
    {
        foreach ($candidates as $candidate) {
            if (Hash::check($candidate, $hash)) {
                return true;
            }
        }

        return false;
    }
}
```
- Arti: Melakukan perulangan pada array kandidat string password dan mengembalikan `true` begitu ada satu kandidat yang cocok dengan `$hash` memakai `Hash::check()`.
- Fungsi: Memanggil algoritma verifikasi hash timing-safe Laravel (bcrypt/argon2) untuk tiap elemen `$candidates`, dan berhenti cepat (short-circuit `return true`) pada kecocokan pertama.
- Kegunaan: Dipakai dua kali di `attemptInitialPasswordFallback()`: pertama untuk memverifikasi apakah hash DB adalah nomor HP milik user, kedua untuk mencocokkan variasi input login dengan hash DB.
- Manfaat & Dampak: Karena `PhoneNumberHelper::getPhoneVariations()` paling banyak mengembalikan 2 string (`0...` dan `62...`), jumlah eksekusi `Hash::check()` per login dibatasi maksimal 4 kali pada skenario terburuk, sehingga beban CPU tetap terkendali.

**Catatan Baris Kritis**
- Baris 26: Memakai `$user->getRawOriginal('password') ?? $user->password` untuk mengambil hash mentah langsung dari database agar tidak terpengaruh cast atau mutator pada model `User`.
- Baris 30-35: Pengecekan `$isDefaultPassword` adalah pembatas keamanan utama file ini. Perhatikan bahwa ketika `$user->require_password_change` bernilai `true`, variasi input berbasis `preg_replace('/[^0-9]/', '', $passwordInput)` di `PhoneNumberHelper` berarti password `0812-3456` dan `628123456` dianggap setara; hal ini disengaja hanya sampai user menyelesaikan kewajiban ganti password di middleware `ensure.password.changed`.
- Baris 65-74: Setiap pemanggilan `Hash::check()` memerlukan biaya komputasi bcrypt/argon2, sehingga route login yang memanggil service ini tetap harus dilindungi rate limiting / throttle agar tidak disalahgunakan untuk membebani CPU server.

---

## `app/Services/CalendarStyleHelper.php` (44 baris)

**Konteks File**
File utilitas statis ini memetakan jenis agenda dan status tagihan pada kalender operasional admin ke kelas utilitas warna Tailwind CSS. Satu-satunya pemanggilnya adalah `App\Http\Controllers\Admin\AdminCalendarController` (baris 63, 87, 111, dan 144) saat menyusun payload JSON/array event untuk tampilan kalender bulanan admin (survey kamar, check-in, check-out, dan jatuh tempo tagihan).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace, deklarasi class, dan signature `getColorClasses()`
```php
<?php

namespace App\Services;

class CalendarStyleHelper
{
    /**
     * Map event type and status to Tailwind CSS classes.
     */
    public static function getColorClasses(string $type, ?string $status = null, int $lateMonths = 0): string
    {
```
- Arti: Membuka class `CalendarStyleHelper` dengan satu method statis `getColorClasses` yang menerima jenis event wajib (`$type`) serta dua parameter opsional: `$status` tagihan dan jumlah bulan keterlambatan `$lateMonths`.
- Fungsi: Menjadi pemeta murni (pure function) tanpa state maupun dependensi database yang selalu mengembalikan string kelas Tailwind untuk background, warna teks, dan warna border badge kalender.
- Kegunaan: Menjaga konsistensi kode warna legenda kalender di panel admin tanpa menyebar logika `if/switch` tampilan di controller atau Blade.
- Manfaat & Dampak: Karena bersifat statis dan murni, method ini bisa dipanggil di dalam loop pembentukan puluhan event kalender dengan biaya eksekusi hampir nol dan sangat mudah diuji dengan unit test.

#### Baris 11-21: Pemetaan warna untuk agenda survey, check-in, dan check-out
```php
        switch ($type) {
            case 'survey':
                return 'bg-amber-200 text-amber-900 border-amber-400';
            
            case 'check-in':
                return 'bg-blue-200 text-blue-900 border-blue-400';
            
            case 'check-out':
                return 'bg-purple-200 text-purple-900 border-purple-400';
```
- Arti: Mengembalikan kombinasi kelas warna Tailwind yang berbeda untuk tiga jenis agenda hunian: kuning amber untuk `survey`, biru untuk `check-in`, dan ungu untuk `check-out`.
- Fungsi: `switch ($type)` mencocokkan string tipe event secara langsung dan segera mengembalikan tiga kelas utilitas warna yang kontras (background terang `200`, teks gelap `900`, border `400`).
- Kegunaan: Memudahkan admin membedakan jadwal kedatangan tamu survei, penghuni baru masuk, dan penghuni habis kontrak hanya dari sekilas melihat grid kalender.
- Manfaat & Dampak: Pasangan tingkat kecerahan `200`/`900` menjaga teks tetap terbaca jelas di atas latar warna lembut. Jika nama tipe di `AdminCalendarController` berubah (misalnya `checkin` tanpa tanda hubung), event akan jatuh ke cabang `default` berwarna abu-abu `slate`.

#### Baris 22-44: Pemetaan warna bertingkat untuk tagihan serta cabang default
```php
            case 'tagihan':
                if ($status === 'lunas') {
                    return 'bg-slate-100 text-slate-600 border-slate-300 line-through opacity-70';
                }

                if ($status === 'terlambat' || $lateMonths > 0) {
                    if ($lateMonths === 2) {
                        return 'bg-yellow-300 text-yellow-900 border-yellow-500';
                    }
                    if ($lateMonths >= 3) {
                        return 'bg-red-400 text-red-900 border-red-600';
                    }
                    return 'bg-green-300 text-green-900 border-green-500';
                }

                // Default pending / normal tagihan
                return 'bg-slate-200 text-slate-900 border-slate-400';

            default:
                return 'bg-slate-200 text-slate-900 border-slate-400';
        }
    }
}
```
- Arti: Menentukan warna badge khusus tipe `tagihan` berdasarkan status lunas atau tingkat keterlambatan bulannya, lalu memberi warna abu-abu netral (`slate-200`) untuk tagihan normal/pending maupun tipe lain yang tidak dikenali.
- Fungsi: Tagihan berstatus `'lunas'` diberi gaya pudar dan dicoret (`line-through opacity-70`). Tagihan terlambat (`$status === 'terlambat'` atau `$lateMonths > 0`) dibagi tiga level eskalasi visual: hijau (`green-300`) untuk keterlambatan awal/bulan ke-1, kuning (`yellow-300`) untuk bulan ke-2 (`$lateMonths === 2`), dan merah (`red-400`) untuk 3 bulan atau lebih (`$lateMonths >= 3`).
- Kegunaan: Memberi indikator visual cepat di kalender admin agar tagihan yang sudah menunggak 2-3 bulan langsung mencolok dibanding tagihan yang masih berjalan normal atau sudah dibayar.
- Manfaat & Dampak: Gradasi warna (abu-abu -> hijau -> kuning -> merah, dan abu-abu dicoret untuk lunas) membantu admin memprioritaskan penagihan harian. Pastikan konfigurasi build Tailwind CSS proyek tetap memindai folder `app/` (atau memasukkan kelas-kelas warna ini ke safelist), karena kelas yang hanya tertulis di file PHP akan hilang dari bundle CSS produksi jika tidak ikut dipindai oleh Vite/Tailwind.

**Catatan Baris Kritis**
- File ini murni pemeta string kelas CSS datar tanpa akses database, sesi, atau jalur keamanan kritis; hal yang perlu dijaga hanya sinkronisasi daftar kelas Tailwind di file ini dengan konfigurasi content scan Tailwind (`tailwind.config.js` / `@source` di `app.css`) agar warna badge tidak hilang saat kompilasi produksi.

---

## `app/Services/SanitizerService.php` (49 baris)

**Konteks File**
Class utilitas ini dipakai untuk membersihkan kode HTML embed `<iframe>` Google Maps yang diinput admin di halaman pengaturan situs sebelum disimpan atau ditampilkan di halaman publik. Satu-satunya pemanggil langsungnya di proyek adalah model `App\Models\Setting` (baris 116) yang mendelegasikan sanitasi peta Google Maps ke `SanitizerService::sanitizeGoogleMapsEmbed()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, import `DOMDocument`, dan guard input kosong
```php
<?php

namespace App\Services;

use DOMDocument;

class SanitizerService
{
    /**
     * Sanitasi tag iframe Google Maps agar aman dan responsif.
     */
    public static function sanitizeGoogleMapsEmbed(string $value): string
    {
        $trimmed = trim($value);
        if (empty($trimmed)) {
            return '';
        }
```
- Arti: Mengimpor class bawaan PHP `DOMDocument`, mendeklarasikan method statis `sanitizeGoogleMapsEmbed()`, lalu memangkas spasi pinggir dan langsung mengembalikan string kosong bila input kosong.
- Fungsi: `trim($value)` membuang spasi, tab, atau baris baru di awal dan akhir string. Jika hasilnya kosong (termasuk `'0'` menurut aturan `empty()`), eksekusi langsung selesai tanpa membebani parser DOM.
- Kegunaan: Menangani kasus ketika admin mengosongkan kolom embed peta di form pengaturan kos.
- Manfaat & Dampak: Mencegah `DOMDocument::loadHTML()` menerima string kosong (yang di PHP dapat memicu `ValueError` pada PHP 8+ jika langsung dipanggil tanpa tag pembungkus).

#### Baris 19-25: Parsing HTML dengan `DOMDocument` dan pencarian tag `iframe`
```php
        $dom = new DOMDocument();
        libxml_use_internal_errors(true);
        $dom->loadHTML('<meta http-equiv="Content-Type" content="text/html; charset=utf-8">' . $trimmed, LIBXML_HTML_NOIMPLIED | LIBXML_HTML_NODEFDTD);
        libxml_clear_errors();
        
        $iframes = $dom->getElementsByTagName('iframe');
        if ($iframes->length === 1) {
```
- Arti: Mem-parsing potongan HTML input menggunakan `DOMDocument` dengan mode kesalahan internal libxml dan dekode UTF-8, lalu memeriksa apakah terdapat tepat satu elemen `<iframe>`.
- Fungsi: `libxml_use_internal_errors(true)` membungkam warning PHP saat HTML yang ditempel admin tidak terstruktur sempurna (seperti atribut HTML5 tanpa nilai), lalu `libxml_clear_errors()` membersihkan buffer error libxml sesudahnya. Prefix `<meta http-equiv="Content-Type" content="text/html; charset=utf-8">` memaksa libxml membaca teks sebagai UTF-8 agar karakter non-ASCII tidak rusak. Flag `LIBXML_HTML_NOIMPLIED | LIBXML_HTML_NODEFDTD` mencegah DOMDocument membungkus output secara otomatis dengan tag `<html><body>` atau `<!DOCTYPE>`.
- Kegunaan: Membedah struktur HTML embed salinan dari tombol "Share -> Embed a map" Google Maps secara aman menggunakan parser DOM asli alih-alih regex rapuh.
- Manfaat & Dampak: Parsing DOM jauh lebih akurat untuk memanipulasi atribut dibanding regex. Syarat `$iframes->length === 1` memastikan hanya satu tag peta yang diproses ke blok pembersihan.

#### Baris 26-45: Normalisasi atribut responsif, penyaringan whitelist, dan serialisasi ulang `iframe`
```php
            $iframe = $iframes->item(0);
            $iframe->setAttribute('width', '100%');
            $iframe->setAttribute('height', '100%');
            $iframe->setAttribute('loading', 'lazy');
            $iframe->setAttribute('style', 'border:0;');
            $iframe->setAttribute('class', 'w-full h-full');
            
            $allowed = ['src', 'width', 'height', 'style', 'class', 'allowfullscreen', 'loading', 'referrerpolicy', 'title'];
            $attrsToRemove = [];
            foreach ($iframe->attributes as $attr) {
                if (!in_array(strtolower($attr->nodeName), $allowed, true)) {
                    $attrsToRemove[] = $attr->nodeName;
                }
            }
            foreach ($attrsToRemove as $attrName) {
                $iframe->removeAttribute($attrName);
            }

            return $dom->saveHTML($iframe);
        }
```
- Arti: Menimpa ukuran dan gaya `<iframe>` agar responsif penuh (`100%`, `w-full h-full`, `loading="lazy"`, `border:0;`), membuang seluruh atribut yang tidak ada di daftar izin `$allowed`, lalu mengembalikan HTML khusus elemen `<iframe>` itu saja.
- Fungsi: Baris 27-31 memaksa lima atribut tampilan standar sehingga embed peta dari Google Maps (yang bawaannya memakai `width="600" height="450"`) otomatis menyesuaikan kontainer grid halaman landing. Baris 33-42 mengumpulkan nama atribut terlarang (seperti `onload`, `onerror`, `onclick`, `srcdoc`) ke `$attrsToRemove` dulu baru menghapusnya pada loop kedua agar iterator `DOMNamedNodeMap` tidak bergeser saat penghapusan berlangsung. Terakhir, `$dom->saveHTML($iframe)` hanya mengekspor node `<iframe>` tersebut, sehingga elemen luar lain yang mungkin menempel di sekitar `<iframe>` otomatis ikut terbuang.
- Kegunaan: Menjaga tampilan peta lokasi Asri Boarding House tetap rapi di layar ponsel maupun desktop, memuat peta secara malas (`lazy`) agar skor performa halaman landing lebih ringan, dan menyingkirkan atribut event handler berbahaya pada tag `<iframe>`.
- Manfaat & Dampak: Menghapus atribut di luar loop pertama adalah pola standar DOM PHP untuk mencegah elemen terlewat akibat mutasi koleksi saat iterasi. Kalau loop penghapusan langsung memanggil `removeAttribute()` di dalam loop `foreach ($iframe->attributes as $attr)`, separuh atribut berbahaya berisiko lolos dari pembersihan.

#### Baris 46-49: Fallback pengembalian nilai mentah dan penutup class
```php
        return $value;
    }
}
```
- Arti: Jika input tidak mengandung tepat satu elemen `<iframe>`, method mengembalikan string `$value` asli tanpa perubahan apa pun.
- Fungsi: Menjadi jalur keluar saat `$iframes->length` bernilai `0` (misalnya admin hanya memasukkan URL mentah Google Maps, bukan tag `<iframe>`) atau lebih dari `1`.
- Kegunaan: Mempertahankan input yang bukan tag `<iframe>` tunggal agar tidak langsung hilang begitu saja saat melewati mutator/helper di model `Setting`.
- Manfaat & Dampak: Meskipun praktis untuk kasus admin menempel URL mentah, jalur fallback ini merupakan celah keamanan serius jika output `Setting` dirender di Blade memakai `{!! !!}`: input berisi tag `<script>` tanpa `<iframe>` atau HTML berisi dua `<iframe>` diselingi skrip berbahaya akan lolos utuh karena melewati blok `if ($iframes->length === 1)`.

**Catatan Baris Kritis**
- Baris 47 (`return $value;`): Mengembalikan input mentah apa adanya saat jumlah `<iframe>` bukan 1 (`0` atau `>= 2`). Jika hasil method ini ditampilkan di halaman publik dengan Blade unescaped `{!! !!}`, payload HTML/XSS tanpa `<iframe>` (atau dengan dua `<iframe>`) tidak akan disanitasi sama sekali; idealnya fallback ini hanya mengembalikan string kosong atau memvalidasi URL aman.
- Baris 33-36 (`$allowed` menyertakan `'src'`): Method mengizinkan atribut `src` tanpa memvalidasi skema URL (`https://`) maupun host (`www.google.com/maps/embed`) sehingga `src="javascript:..."` atau `src` ke domain phishing tidak dicegah di sini. Pastikan akses ubah `Setting` tetap dikunci ketat khusus role admin dan tambahkan validasi domain URL di request/controller.
- Baris 20-22 (`libxml_use_internal_errors(true)`): Menyimpan status error libxml tetap `true` tanpa memulihkan nilai sebelumnya (dengan `libxml_use_internal_errors($prev)`), yang dalam beberapa kasus dapat memengaruhi kode XML lain pada request PHP yang sama bila mengharapkan warning libxml aktif.
