[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode folder `app/` - Klaster 04: Mail, Notifications, Console Commands, View Composer, dan View Components

Klaster ini mencakup 19 file dengan total 1.234 baris kode di `asri-boarding-house` yang mengurus pengiriman email antrean, notifikasi reset password per peran, otomasi tugas latar belakang lewat Artisan CLI, penyuntikan konfigurasi situs ke template Blade, serta komponen layout utama aplikasi. Sebagian besar kelas di sini berjalan di luar alur HTTP biasa (lewat queue worker dan cron scheduler di `routes/console.php`), sementara tiga file terakhir bekerja setiap kali halaman web dirender.

## `app/Mail/NotificationMail.php` (82 baris)

**Konteks File**
File ini adalah kelas Mailable generik berbasis antrean (`ShouldQueue`) untuk mengirim berbagai email notifikasi di `asri-boarding-house` tanpa harus bikin kelas Mailable terpisah untuk setiap template. Penelepon utamanya adalah `App\Services\NotifikasiService`, yang memakai kelas ini untuk email sambutan penyewa baru (`emails.welcome-penyewa`), konfirmasi pembayaran berhasil (`emails.pembayaran-sukses`), pengingat tagihan (`emails.tagihan-reminder`), sampai pesan broadcast kustom dari admin (`emails.broadcast-kustom`).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace dan import kelas Mailable serta Queue
```php
<?php

namespace App\Mail;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Mail\Mailables\Envelope;
use Illuminate\Queue\SerializesModels;
```
- Arti: Membuka skrip PHP di namespace `App\Mail` lalu memuat komponen bawaan Laravel untuk membangun email modern (API `Envelope` dan `Content`) beserta fitur antrean.
- Fungsi: Mendaftarkan kelas `Mailable`, antarmuka `ShouldQueue`, trait `Queueable` dan `SerializesModels`, serta value object `Envelope` dan `Content` agar bisa dipanggil langsung tanpa menulis nama namespace penuh.
- Kegunaan: Menjadi fondasi kelas pengiriman email asinkron yang bisa langsung didaftarkan ke queue driver (database/Redis) di proyek kost ini.
- Manfaat & Dampak: Memakai value object `Envelope` dan `Content` mengikuti standar Laravel terbaru sehingga struktur subjek dan isi email terpisah rapi. Kalau salah satu import dihapus, PHP akan langsung melempar fatal error kelas tidak ditemukan saat `NotifikasiService` mencoba membuat instance email.

#### Baris 12-18: Deklarasi kelas asinkron dan konfigurasi retry antrean
```php
class NotificationMail extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    public int $tries = 3;
    public int $backoff = 30;
```
- Arti: Mendefinisikan `NotificationMail` sebagai turunan `Mailable` yang otomatis masuk antrean kerja, dengan batas percobaan ulang 3 kali dan jeda tunggu 30 detik antar percobaan.
- Fungsi: Antarmuka `ShouldQueue` memaksa Laravel memasukkan email ke tabel antrean setiap kali `Mail::to(...)->send(...)` dipanggil, bukan menembak server SMTP secara sinkron di tengah HTTP request. Trait `SerializesModels` menserialisasi model Eloquent (jika ada di properti) menjadi referensi ID saja saat masuk queue, sedangkan `$tries` dan `$backoff` dibaca queue worker saat pengiriman gagal.
- Kegunaan: Menjaga halaman web (seperti konfirmasi reservasi atau broadcast massal oleh admin) tetap responsif walau server SMTP sedang lambat atau sempat putus koneksi sementara.
- Manfaat & Dampak: Jeda 30 detik memberi waktu bagi server SMTP yang terkena rate limit sementara agar pulih sebelum worker mencoba ulang. Menghapus `implements ShouldQueue` akan membuat browser admin/penyewa nge-hang menunggu respon SMTP, dan menghapus `$tries` membuat worker memakai default global yang kadang terlalu cepat menyerah atau malah retry tanpa henti.

#### Baris 19-30: Constructor property promotion untuk subjek, nama view, dan data view
```php
    /**
     * Create a new message instance using PHP 8 Constructor Promotion.
     *
     * @param string $mailSubject
     * @param string $viewName
     * @param array $viewData
     */
    public function __construct(
        protected string $mailSubject,
        protected string $viewName,
        public $viewData = []
    ) {}
```
- Arti: Menerima subjek email, nama template Blade, dan array data yang akan dioper ke template, lalu langsung menyimpannya sebagai properti kelas memakai fitur Constructor Property Promotion PHP 8.
- Fungsi: Saat `new NotificationMail($subject, $view, $data)` dipanggil, PHP otomatis mengisi `$this->mailSubject`, `$this->viewName`, dan `$this->viewData` (default array kosong). Karena `$viewData` diset `public`, Laravel juga tetap mengeksposnya langsung ke view di samping pengiriman eksplisit lewat `Content`.
- Kegunaan: Memungkinkan satu kelas dipakai lintas fitur di `NotifikasiService` hanya dengan menukar nama view dan payload array-nya.
- Manfaat & Dampak: Mengurangi duplikasi kode Mailable untuk notifikasi yang polanya sama (teks + template Blade tanpa logika kalkulasi rumit). Perhatikan bahwa `$viewData` tidak diberi type hint `array` di signature parameter walau di docblock tertulis `@param array`; jika pemanggil tidak sengaja mengirim tipe non-array, error baru muncul di method `content()` atau `getViewData()` yang bertipe balik `array`.

#### Baris 32-40: Definisi envelope email dengan subjek dinamis
```php
    /**
     * Get the message envelope.
     */
    public function envelope(): Envelope
    {
        return new Envelope(
            subject: $this->mailSubject,
        );
    }
```
- Arti: Menentukan amplop (metadata header) email yang saat ini mengisi baris subjek dari properti `$this->mailSubject`.
- Fungsi: Laravel Mailer memanggil method ini saat merakit pesan sebelum dikirim ke transport SMTP/log, lalu menyalin string `$this->mailSubject` ke header `Subject:`. Pengirim (`From`) tetap mengikuti default `config/mail.php`.
- Kegunaan: Menampilkan judul email yang berbeda-beda sesuai konteks, misalnya ucapan selamat datang atau peringatan jatuh tempo sewa.
- Manfaat & Dampak: Subjek email bisa diatur fleksibel dari service tanpa hardcode di dalam kelas Mailable. Bila return value ini diubah menjadi string kosong atau dihilangkan, email terkirim memakai nama kelas (`Notification Mail`) sebagai subjek bawaan Laravel yang tampak janggal di inbox penyewa.

#### Baris 42-51: Definisi konten Blade dan penyuntikan data view
```php
    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: $this->viewName,
            with: $this->viewData,
        );
    }
```
- Arti: Memberitahu Laravel file Blade HTML mana yang harus dirender menjadi badan email beserta variabel yang dibawa ke dalamnya.
- Fungsi: Mengembalikan objek `Content` dengan argumen bernama `view` menunjuk path template (seperti `'emails.pembayaran-sukses'`) dan `with` berisi pasangan key-value variabel yang langsung bisa dipakai sebagai `$namaVariabel` di dalam Blade.
- Kegunaan: Merender desain email HTML kost yang berbeda-beda untuk tiap jenis pemberitahuan.
- Manfaat & Dampak: Pemisahan `with: $this->viewData` menjaga kontrak data tetap eksplisit dibanding hanya mengandalkan properti publik. Jika nama `$this->viewName` salah ketik atau file Blade-nya terhapus, job di antrean akan gagal dengan `InvalidArgumentException: View [...] not found` dan masuk ke `failed_jobs` setelah 3 kali retry.

#### Baris 53-61: Daftar lampiran email kosong
```php
    /**
     * Get the attachments for the message.
     *
     * @return array<int, \Illuminate\Mail\Mailables\Attachment>
     */
    public function attachments(): array
    {
        return [];
    }
```
- Arti: Mendeklarasikan bahwa email notifikasi generik ini tidak menyertakan file lampiran apa pun.
- Fungsi: Mengembalikan array kosong ketika mailer memeriksa apakah ada dokumen (PDF, gambar, atau file lain) yang perlu di-attach ke MIME email.
- Kegunaan: Menjaga ukuran email notifikasi biasa tetap ringan dan cepat diproses oleh server SMTP.
- Manfaat & Dampak: Tetap mempertahankan kerangka standar Mailable Laravel sehingga kalau suatu hari butuh lampiran struk atau brosur, pengembang tinggal menambahkan `Attachment::fromPath(...)` di sini tanpa merombak struktur kelas.

#### Baris 63-82: Method getter untuk pengujian unit dan enkapsulasi data
```php
    /**
     * Getters untuk mendukung kebutuhan Unit Testing dan enkapsulasi data.
     */
    public function getMailSubject(): string
    {
        return $this->mailSubject;
    }

    public function getViewName(): string
    {
        return $this->viewName;
    }

    public function getViewData(): array
    {
        return $this->viewData;
    }
}
```
- Arti: Tiga method pembaca (getter) untuk mengambil isi properti `$mailSubject`, `$viewName`, dan `$viewData` dari luar kelas, lalu ditutup dengan tanda kurung kurawal akhir kelas (diikuti dua baris kosong pada baris 81-82).
- Fungsi: Memberi akses baca terkontrol terhadap dua properti `protected` (`$mailSubject` dan `$viewName`) serta properti publik `$viewData` saat kode luar atau test perlu memverifikasi isi Mailable.
- Kegunaan: Dipakai di suite pengujian `Mail::fake()` dan `Mail::assertQueued(NotificationMail::class, ...)` untuk memastikan `NotifikasiService` mengirim subjek, template, dan data yang tepat.
- Manfaat & Dampak: Dengan getter ini, test tidak perlu mengintip properti lewat Reflection atau memaksa semua properti jadi `public` yang rawan termodifikasi sembarangan. Jika dihapus, unit test yang memanggil `getMailSubject()` atau `getViewName()` akan langsung gagal.

**Catatan Baris Kritis**
- Baris 12, 16-17: Implementasi `ShouldQueue` beserta `$tries = 3` dan `$backoff = 30` menentukan reliabilitas pengiriman email. Bila queue worker tidak dijalankan di server produksi, semua email dari `NotificationMail` hanya akan menumpuk di tabel `jobs` tanpa pernah terkirim.
- Baris 26-30 dan 48: Properti `$viewName` dan `$viewData` diterima langsung dari pemanggil tanpa sanitasi internal di kelas ini. Pastikan pemanggil tidak pernah mengoper input mentah user sebagai `$viewName` (risiko render view tak terduga) dan hindari memasukkan objek berat yang tidak bisa diserialisasi (seperti Closure atau resource file) ke `$viewData` karena serialisasi queue akan meledak.

## `app/Mail/TagihanBulanMail.php` (123 baris)

**Konteks File**
Berbeda dari `NotificationMail` yang serbaguna, `TagihanBulanMail` dibuat khusus untuk satu kebutuhan: mengirim rincian tagihan sewa kost bulanan ke penyewa menggunakan template `emails.tagihan-baru`. Kelas ini dipanggil oleh `App\Services\NotifikasiService` pada baris 75 ketika tagihan baru terbit (baik dari cron bulanan `tagihan:generate-bulanan` maupun pemicu billing lain), dan tugasnya merangkum nominal pokok, deposit, denda, total, sampai format tanggal jatuh tempo secara mandiri sebelum template dirender.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace dan import model Tagihan, Carbon, serta Mailable
```php
<?php

namespace App\Mail;

use App\Models\Tagihan;
use Carbon\CarbonInterface;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Mail\Mailables\Envelope;
use Illuminate\Queue\SerializesModels;
use Illuminate\Support\Carbon;
```
- Arti: Memuat model `Tagihan`, utilitas tanggal Carbon (`CarbonInterface` dan `Carbon`), serta seluruh kelas dasar Mailable dan antrean Laravel.
- Fungsi: Menyediakan referensi tipe untuk injeksi model Eloquent `Tagihan` di constructor dan pengecekan tipe objek tanggal saat memformat tanggal jatuh tempo.
- Kegunaan: Memastikan email tagihan bulanan bisa bekerja langsung dari satu objek `Tagihan` tanpa mengharuskan pemanggil memformat angka Rupiah dan tanggal secara manual di luar.
- Manfaat & Dampak: Mengimpor `CarbonInterface` (bukan hanya `Carbon`) membuat pengecekan tanggal di helper `formatTanggal()` tetap kompatibel untuk `Carbon` maupun `CarbonImmutable`. Menghapus import `Tagihan` akan mematahkan type-hint constructor dan getter.

#### Baris 15-20: Deklarasi kelas antrean dan konfigurasi percobaan ulang
```php
class TagihanBulanMail extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    public int $tries = 3;
    public int $backoff = 30;
```
- Arti: Menjadikan email tagihan bulanan berjalan di antrean background, dengan maksimal 3 kali percobaan dan jeda 30 detik bila terjadi kegagalan kirim.
- Fungsi: `ShouldQueue` memindahkan proses render dan pengiriman SMTP ke queue worker; `SerializesModels` menyimpan primary key `Tagihan` di payload antrean lalu mengambil ulang data segarnya dari database ketika job dieksekusi worker.
- Kegunaan: Sangat membantu saat tanggal 1 ketika cron `tagihan:generate-bulanan` menerbitkan puluhan atau ratusan tagihan sekaligus, sehingga proses generate tidak terhenti atau timeout gara-gara menunggu kirim email satu per satu.
- Manfaat & Dampak: Karena `SerializesModels` me-reload model dari database saat job diproses, jika record `Tagihan` ternyata sudah dihapus permanen sebelum worker sempat mengambil job, job akan gagal dengan `ModelNotFoundException` kecuali ditangani di level queue.

#### Baris 22-27: Constructor untuk menyuntikkan model Tagihan
```php
    /**
     * Create a new message instance using PHP 8 Property Promotion.
     */
    public function __construct(
        protected Tagihan $tagihan
    ) {}
```
- Arti: Menerima satu objek `Tagihan` dan menyimpannya ke properti `protected $tagihan`.
- Fungsi: Mengikat data tagihan tertentu ke instance email sehingga seluruh method (`envelope()`, `content()`, `getTagihan()`) merujuk pada entitas yang sama.
- Kegunaan: Memudahkan `NotifikasiService` cukup melempar `new TagihanBulanMail($tagihan)` tanpa perlu merangkai array 13 key secara manual.
- Manfaat & Dampak: Enkapsulasi ini mencegah ketidakkonsistenan perhitungan nominal di berbagai titik pemanggilan email tagihan. Bila visibility diubah atau type-hint `Tagihan` dihilangkan, keamanan tipe data tagihan akan hilang.

#### Baris 29-39: Definisi envelope email dengan order ID tagihan
```php
    /**
     * Get the message envelope.
     */
    public function envelope(): Envelope
    {
        return new Envelope(
            subject: __('Tagihan Sewa Kost Bulan Berjalan - :orderId', [
                'orderId' => $this->tagihan->order_id ?? '-'
            ]),
        );
    }
```
- Arti: Menyusun judul email berformat `Tagihan Sewa Kost Bulan Berjalan - <orderId>`, dengan fallback tanda hubung `-` kalau `order_id` kosong.
- Fungsi: Memanggil helper translasi `__()` milik Laravel untuk menyisipkan placeholder `:orderId` ke subjek email di dalam objek `Envelope`.
- Kegunaan: Membantu penyewa langsung mengenali nomor referensi tagihan dari kotak masuk email tanpa membuka isi pesan terlebih dahulu, serta mencegah klien email seperti Gmail menggabungkan semua tagihan lintas bulan ke satu thread yang sama.
- Manfaat & Dampak: Operator null-coalescing `?? '-'` melindungi dari nilai null saat pengujian memakai instance `Tagihan` mentah. Jika `:orderId` dihapus dari subjek, penyewa akan kesulitan mencari email tagihan bulan tertentu di riwayat inbox mereka.

#### Baris 41-59: Memuat relasi yang hilang dan menghitung rincian nominal tagihan
```php
    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        // Pastikan relasi penting dimuat saat di-dequeue oleh Queue Worker hanya jika model tersimpan di database
        if ($this->tagihan->exists) {
            $this->tagihan->loadMissing(['penyewa.user', 'penyewa.kamar']);
        }

        $penyewa = $this->tagihan->penyewa;
        
        $nominalPokok = (float) ($this->tagihan->nominal_pokok ?? 0);
        $nominalDenda = (float) ($this->tagihan->nominal_denda ?? 0);
        $nominalTotal = (float) ($this->tagihan->nominal_total ?? 0);
        
        // Kalkulasi nominal deposit secara terisolasi dengan garansi batas bawah nol (non-negative)
        $nominalDeposit = max(0.0, $nominalTotal - $nominalPokok - $nominalDenda);
```
- Arti: Mengecek apakah model `Tagihan` sudah tersimpan di database untuk memuat relasi penyewa, user, dan kamar secara efisien, lalu mengonversi nominal pokok, denda, dan total ke angka desimal (`float`) sambil menghitung selisihnya sebagai deposit.
- Fungsi: `loadMissing(['penyewa.user', 'penyewa.kamar'])` hanya menjalankan query relasi jika belum pernah di-eager-load sebelumnya, dan blok `if ($this->tagihan->exists)` mencegah query error saat unit test membuat model `new Tagihan([...])` di memori tanpa menyimpannya ke database. Rumus `max(0.0, $nominalTotal - $nominalPokok - $nominalDenda)` mengambil selisih total terhadap pokok dan denda, lalu mengunci batas bawah di `0.0` agar tidak pernah menampilkan deposit minus.
- Kegunaan: Menyediakan data nama penyewa, nomor kamar, dan rincian biaya lengkap (termasuk komponen deposit jika ada) saat email dirender oleh queue worker.
- Manfaat & Dampak: Tanpa `loadMissing`, serialisasi model di queue hanya membawa model induk `Tagihan` sehingga relasi `penyewa`, `user`, dan `kamar` akan memicu lazy-loading terpisah atau malah error jika lazy loading dimatikan. Rumus `max(0.0, ...)` juga mencegah angka negatif aneh tampil di email apabila ada potongan/diskon yang membuat `nominal_total` lebih kecil dari `nominal_pokok + nominal_denda`, meski di sisi lain kalau ada biaya tambahan non-deposit di masa depan, rumus selisih ini akan otomatis melabelinya sebagai deposit.

#### Baris 60-78: Menyusun payload data untuk template `emails.tagihan-baru`
```php
        return new Content(
            view: 'emails.tagihan-baru',
            with: [
                'namaPenyewa' => $penyewa?->user?->nama ?? 'Penyewa',
                'periodeSewa' => sprintf('%02d/%d', $this->tagihan->periode_bulan ?? 0, $this->tagihan->periode_tahun ?? 0),
                'orderId' => $this->tagihan->order_id ?? '-',
                'nomorKamar' => $penyewa?->kamar?->nomor_kamar ?? '-',
                'nominalPokok' => $nominalPokok,
                'nominalPokokFormatted' => $this->formatRupiah($nominalPokok),
                'nominalDeposit' => $nominalDeposit,
                'nominalDepositFormatted' => $this->formatRupiah($nominalDeposit),
                'nominalDenda' => $nominalDenda,
                'nominalDendaFormatted' => $this->formatRupiah($nominalDenda),
                'nominalTotalFormatted' => $this->formatRupiah($nominalTotal),
                'tanggalJatuhTempoFormatted' => $this->formatTanggal($this->tagihan->tanggal_jatuh_tempo),
                'urlLoginPenyewa' => route('penyewa.login'),
            ],
        );
    }
```
- Arti: Merender view `emails.tagihan-baru` dengan 13 variabel yang sudah siap tampil, lengkap dengan angka mentah (untuk logika kondisional di Blade) dan versi terformat Rupiah, periode dua digit bulan, serta tautan login portal penyewa.
- Fungsi: Operator null-safe `?->` mencegah fatal error ketika relasi `penyewa`, `user`, atau `kamar` bernilai null (misalnya kamar sudah terhapus). `sprintf('%02d/%d', ...)` memformat bulan 1-9 menjadi `01/2026`, sedangkan `route('penyewa.login')` menghasilkan URL penuh login penyewa berdasarkan `APP_URL`.
- Kegunaan: Memberi penyewa informasi tagihan yang rapi dan tombol langsung menuju halaman login penyewa untuk membayar lewat Midtrans.
- Manfaat & Dampak: Mengirim nilai mentah (`$nominalDeposit`, `$nominalDenda`) bersama nilai terformat memudahkan template Blade menyembunyikan baris denda/deposit jika nilainya 0 (`@if($nominalDenda > 0)`). Karena kelas ini jalan di queue worker, `route('penyewa.login')` bergantung penuh pada `APP_URL` di `.env`; jika `APP_URL` masih `http://localhost`, tautan di email produksi akan mengarah ke localhost.

#### Baris 80-86: Helper privat pemformat mata uang Rupiah
```php
    /**
     * Helper privat untuk memformat nominal ke mata uang Rupiah.
     */
    private function formatRupiah(float $amount): string
    {
        return 'Rp ' . number_format($amount, 0, ',', '.');
    }
```
- Arti: Fungsi pembantu internal untuk mengubah angka float menjadi string format Rupiah Indonesia tanpa angka di belakang koma (contoh: `1500000` menjadi `Rp 1.500.000`).
- Fungsi: Memanggil `number_format($amount, 0, ',', '.')` dengan pemisah ribuan titik dan tanpa desimal, lalu menempelkan prefiks `'Rp '`.
- Kegunaan: Dipakai empat kali di method `content()` untuk memformat pokok, deposit, denda, dan total tagihan agar konsisten.
- Manfaat & Dampak: Memusatkan format mata uang di satu helper mencegah perbedaan penulisan (seperti `Rp.` vs `Rp ` atau pemisah koma vs titik) antar baris rincian. Kalau tagihan kost suatu saat butuh pecahan sen, parameter `0` di sini harus diubah.

#### Baris 88-102: Helper privat pemformat tanggal jatuh tempo yang aman
```php
    /**
     * Helper privat untuk memformat tanggal jatuh tempo secara aman.
     */
    private function formatTanggal(mixed $date): string
    {
        if ($date instanceof CarbonInterface) {
            return $date->format('d M Y');
        }

        if (is_string($date) && filled($date)) {
            return Carbon::parse($date)->format('d M Y');
        }

        return '-';
    }
```
- Arti: Memformat nilai tanggal jatuh tempo menjadi bentuk `dd Mon YYYY` (misalnya `10 Apr 2026`) baik saat inputnya sudah berupa objek Carbon maupun masih string mentah, dan mengembalikan `'-'` jika kosong.
- Fungsi: Memeriksa dulu apakah `$date` mengimplementasikan `CarbonInterface`; jika ya, langsung panggil `->format('d M Y')`. Jika berupa string non-kosong (`filled($date)`), parsing dulu lewat `Carbon::parse($date)` baru diformat. Selain dua kondisi itu (null, string kosong, tipe lain), langsung return `'-'`.
- Kegunaan: Menangani kolom `tanggal_jatuh_tempo` dari model `Tagihan` dengan aman baik saat sudah di-cast oleh Eloquent maupun ketika diisi string biasa di unit test.
- Manfaat & Dampak: Mencegah crash `Call to a member function format() on string/null`. Satu catatan: jika `$date` berupa string acak yang tidak bisa diparse tanggal (bukan format tanggal valid), `Carbon::parse()` akan melempar `InvalidFormatException` karena tidak ada `try/catch` di sini.

#### Baris 104-123: Method lampiran, getter pengujian unit, dan penutup kelas
```php
    /**
     * Get the attachments for the message.
     *
     * @return array<int, \Illuminate\Mail\Mailables\Attachment>
     */
    public function attachments(): array
    {
        return [];
    }

    /**
     * Getter untuk memudahkan pengujian unit (Testability).
     */
    public function getTagihan(): Tagihan
    {
        return $this->tagihan;
    }
}
```
- Arti: Mengembalikan array kosong untuk lampiran dan menyediakan getter `getTagihan()` untuk membaca model `Tagihan` yang tersimpan di properti `protected`, ditutup oleh penutup kelas dan dua baris kosong di akhir file (baris 122-123).
- Fungsi: `attachments()` menandakan email tagihan bulanan dikirim tanpa file lampiran, sedangkan `getTagihan()` membuka akses baca ke `$this->tagihan` bagi test suite.
- Kegunaan: Memungkinkan unit test memverifikasi bahwa `TagihanBulanMail` yang masuk antrean memang membawa ID tagihan yang benar.
- Manfaat & Dampak: Menjaga properti `$tagihan` tetap `protected` tanpa menghalangi pengujian otomatis. Menghapus `getTagihan()` akan mematahkan assertion pada test billing/notifikasi yang mengecek objek tagihan di dalam Mailable.

**Catatan Baris Kritis**
- Baris 58: Perhitungan `$nominalDeposit = max(0.0, $nominalTotal - $nominalPokok - $nominalDenda)` menurunkan nilai deposit secara tidak langsung dari selisih kolom. Apabila skema tagihan ditambah komponen biaya lain (misalnya listrik atau kebersihan) tanpa kolom khusus, biaya baru itu akan tampil keliru sebagai deposit di email penyewa.
- Baris 75: `route('penyewa.login')` dieksekusi di konteks queue worker (CLI), bukan HTTP request, sehingga host URL sepenuhnya mengambil nilai `APP_URL` dari `.env`. Jika `APP_URL` salah konfigurasi di server produksi, link login di semua email tagihan otomatis menjadi rusak.

## `app/Notifications/BaseResetPasswordNotification.php` (83 baris)

**Konteks File**
Kelas abstrak ini adalah tulang punggung pengiriman email reset password di `asri-boarding-house`, mewarisi `Illuminate\Auth\Notifications\ResetPassword` bawaan Laravel lalu memodifikasinya agar berjalan asinkron via antrean dan memakai template Blade kustom `emails.reset-password`. Kelas ini tidak pernah diinstansiasi langsung; dua subkelas konkretnya (`AdminResetPasswordNotification` dan `PenyewaResetPasswordNotification`) yang dipanggil dari method `User::sendPasswordResetNotification($token)` pada `app/Models/User.php` baris 147 dan 149.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import kelas dasar ResetPassword serta MailMessage
```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Auth\Notifications\ResetPassword as ResetPasswordNotification;
use Illuminate\Notifications\Messages\MailMessage;
```
- Arti: Menentukan namespace `App\Notifications` dan mengimpor kelas `ResetPassword` bawaan Laravel (diberi alias `ResetPasswordNotification`), `MailMessage`, `ShouldQueue`, serta trait `Queueable`.
- Fungsi: Menyiapkan kelas induk notifikasi reset password Laravel (yang sudah membawa properti `$token`, `$createUrlCallback`, dan `via()`) agar bisa diperluas dengan dukungan queue dan tampilan email kustom.
- Kegunaan: Menghindari penulisan ulang logika dasar notifikasi reset password bawaan Laravel, cukup menimpa bagian URL dan tampilan emailnya.
- Manfaat & Dampak: Alias `ResetPasswordNotification` menjaga kode mudah dibaca karena jelas merujuk ke notifikasi auth bawaan framework.

#### Baris 10-18: Deklarasi kelas abstrak antrean dan konstanta template Blade
```php
/**
 * Abstract Base Notification for Reset Password using the Template Method Pattern.
 * Supports asynchronous queued delivery out-of-the-box.
 */
abstract class BaseResetPasswordNotification extends ResetPasswordNotification implements ShouldQueue
{
    use Queueable;

    public const VIEW_TEMPLATE = 'emails.reset-password';
```
- Arti: Mendefinisikan kelas abstrak berbasis pola Template Method yang otomatis diantrekan (`ShouldQueue`) dan menyimpan nama template Blade `emails.reset-password` dalam satu konstanta publik.
- Fungsi: Setiap subkelas yang mewarisi kelas ini otomatis mewarisi perilaku antrean (`Queueable` + `ShouldQueue`) serta path template email yang sama tanpa perlu mendeklarasikan ulang.
- Kegunaan: Menyeragamkan desain dan mekanisme pengiriman email lupa password untuk portal admin maupun portal penyewa.
- Manfaat & Dampak: Dengan `VIEW_TEMPLATE` sebagai konstanta, perubahan lokasi file Blade email reset password cukup diubah di satu baris ini dan langsung terpakai juga oleh unit test yang mereferensikan `BaseResetPasswordNotification::VIEW_TEMPLATE`. Kelas ini juga tidak menyetel `$tries` atau `$backoff` sendiri, sehingga percobaan ulangnya mengikuti konfigurasi default worker.

#### Baris 20-38: Kontrak method abstrak peran/rute dan default broker password
```php
    /**
     * Get the role title/label for the notification.
     */
    abstract protected function getRoleName(): string;

    /**
     * Resolve the route name for password reset.
     *
     * @param  mixed  $notifiable
     */
    abstract protected function resolveRouteName(mixed $notifiable): string;

    /**
     * Get the auth password broker name (default: 'users').
     */
    protected function getBrokerName(): string
    {
        return 'users';
    }
```
- Arti: Mewajibkan setiap subkelas mengimplementasikan `getRoleName()` dan `resolveRouteName($notifiable)`, sambil menyediakan method `getBrokerName()` dengan nilai bawaan `'users'` yang boleh ditimpa bila diperlukan.
- Fungsi: Dua method `abstract` ini memaksa PHP menolak kompilasi subkelas jika lupa menentukan label peran atau rute reset password-nya. Sementara `getBrokerName()` mengembalikan kunci broker di `config/auth.php` untuk membaca masa berlaku token.
- Kegunaan: Memisahkan perbedaan antara reset password Admin dan Penyewa (beda label subjek dan beda halaman form reset) sambil menjaga alur utama tetap identik.
- Manfaat & Dampak: Bila nanti ada peran baru (misalnya penjaga kost atau pemilik), pengembang cukup membuat subkelas baru yang mengisi dua method pendek ini. Kalau broker di `config/auth.php` pernah diganti dari `'users'` ke nama lain, lupa menimpa `getBrokerName()` akan membuat angka menit kedaluwarsa di email tidak cocok dengan aturan asli token.

#### Baris 40-56: Pembentukan URL reset password dengan dukungan callback statis
```php
    /**
     * Get the reset URL for the given notifiable.
     *
     * @param  mixed  $notifiable
     * @return string
     */
    protected function resetUrl($notifiable): string
    {
        if (static::$createUrlCallback) {
            return call_user_func(static::$createUrlCallback, $notifiable, $this->token);
        }

        return route($this->resolveRouteName($notifiable), [
            'token' => $this->token,
            'email' => $notifiable->getEmailForPasswordReset(),
        ], true);
    }
```
- Arti: Menimpa method `resetUrl()` bawaan Laravel supaya URL reset password dibentuk dari nama rute yang ditentukan subkelas (`resolveRouteName`), sambil tetap menghormati override global `static::$createUrlCallback` bila terpasang.
- Fungsi: Jika ada callback statis (`ResetPassword::createUrlUsing(...)`), fungsi itu langsung dipanggil dan hasilnya dikembalikan. Jika tidak ada, Laravel membangkitkan URL absolut (`absolute: true`) untuk nama rute hasil `resolveRouteName($notifiable)` dengan parameter `token` (dari properti induk) dan query `email` (dari `getEmailForPasswordReset()`).
- Kegunaan: Mengarahkan admin ke portal reset admin (`admin.password.reset`), penyewa aktif ke portal penyewa (`penyewa.password.reset`), dan calon penyewa/non-aktif ke rute standar (`password.reset`).
- Manfaat & Dampak: Parameter ketiga `true` pada `route()` menjamin tautan yang dikirim ke email selalu berupa URL lengkap beserta skema dan domain (`https://...`), bukan path relatif yang tidak bisa diklik dari aplikasi email. Jika `resolveRouteName()` mengembalikan nama rute yang tidak terdaftar di `routes/web.php`, pengiriman notifikasi di worker akan gagal dengan `RouteNotFoundException`.

#### Baris 58-83: Menyusun representasi email reset password pada `toMail`
```php
    /**
     * Get the mail representation of the notification.
     *
     * @param  mixed  $notifiable
     * @return \Illuminate\Notifications\Messages\MailMessage
     */
    public function toMail($notifiable): MailMessage
    {
        $url = $this->resetUrl($notifiable);
        $roleName = $this->getRoleName();
        $nama = $notifiable->nama ?? $roleName;
        $appName = config('app.name', 'Asri Boarding House');
        $broker = $this->getBrokerName();
        $expireMinutes = (int) config("auth.passwords.{$broker}.expire", 60);

        return (new MailMessage)
            ->subject("Reset Password {$roleName} - {$appName}")
            ->view(self::VIEW_TEMPLATE, [
                'urlReset' => $url,
                'namaPenyewa' => $nama, // Key 'namaPenyewa' dipertahankan demi kompatibilitas Blade view
                'roleName' => $roleName,
                'expireMinutes' => $expireMinutes,
            ]);
    }
}
```
- Arti: Merangkai pesan email lengkap berisi subjek sesuai peran, URL reset bertoken, nama penerima, dan lama berlaku tautan dalam menit, lalu merendernya lewat view `emails.reset-password` (ditutup baris kosong akhir file pada baris 83).
- Fungsi: Mengambil URL dari `resetUrl()`, membaca nama user dari kolom `$notifiable->nama` (dengan fallback ke `$roleName` bila kosong), membaca nama aplikasi dari `config('app.name')`, dan membaca batas kedaluwarsa token dari `config("auth.passwords.{$broker}.expire", 60)`. Semua data itu disuntikkan ke `MailMessage::view(...)`.
- Kegunaan: Mengirim email instruksi lupa password beridentitas Asri Boarding House dengan informasi batas waktu token yang akurat sesuai konfigurasi auth.
- Manfaat & Dampak: Komentar di baris 77 memberi petunjuk penting: key `'namaPenyewa'` sengaja dipertahankan walau penerimanya adalah Admin agar tidak merusak template Blade `emails.reset-password` yang sudah telanjur membaca `$namaPenyewa`. Kalau ada yang iseng mengganti nama key ini jadi `'nama'` tanpa menyinkronkan file Blade-nya, sapaan nama di email akan kosong atau memicu error undefined variable.

**Catatan Baris Kritis**
- Baris 52-55: URL reset membawa `$this->token` rahasia dan alamat email user. Pastikan `APP_URL` di lingkungan produksi menggunakan HTTPS agar token reset password yang diklik user tidak dikirim lewat koneksi polos.
- Baris 77: Key `'namaPenyewa'` dipakai lintas peran (termasuk Admin) demi kompatibilitas Blade `emails.reset-password`. Mengubah nama key ini akan memecahkan render email untuk seluruh peran.

## `app/Notifications/AdminResetPasswordNotification.php` (25 baris)

**Konteks File**
Subkelas konkret dari `BaseResetPasswordNotification` khusus untuk akun dengan peran admin. Kelas ini dipanggil oleh `App\Models\User::sendPasswordResetNotification($token)` pada baris 149 ketika akun non-penyewa (admin) mengajukan permintaan lupa password dari portal admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Namespace, pewarisan kelas abstrak, dan konstanta rute admin
```php
<?php

namespace App\Notifications;

class AdminResetPasswordNotification extends BaseResetPasswordNotification
{
    public const ROUTE_NAME = 'admin.password.reset';
```
- Arti: Mendefinisikan notifikasi reset password admin sebagai turunan `BaseResetPasswordNotification` dan menyimpan nama rute target `'admin.password.reset'` dalam konstanta `ROUTE_NAME`.
- Fungsi: Mewarisi seluruh alur antrean, pembuatan `MailMessage`, pembacaan broker, dan template email dari kelas induk, sambil mematok satu sumber kebenaran untuk nama rute reset admin.
- Kegunaan: Memisahkan alur pemulihan akun admin dari halaman reset publik atau penyewa.
- Manfaat & Dampak: Menyimpan nama rute di konstanta memudahkan pengujian unit mengecek rute tanpa menyalin string mentah ke banyak tempat.

#### Baris 9-25: Implementasi label peran `Admin` dan resolusi nama rute reset
```php
    /**
     * {@inheritdoc}
     */
    protected function getRoleName(): string
    {
        return 'Admin';
    }

    /**
     * {@inheritdoc}
     */
    protected function resolveRouteName(mixed $notifiable): string
    {
        return self::ROUTE_NAME;
    }
}
```
- Arti: Memenuhi dua kontrak abstrak dari kelas induk dengan mengembalikan label `'Admin'` dan nama rute `'admin.password.reset'` (diikuti satu baris kosong di baris 25).
- Fungsi: Saat `toMail()` di kelas induk berjalan, `getRoleName()` mengisi subjek email menjadi `"Reset Password Admin - Asri Boarding House"`, dan `resolveRouteName()` mengarahkan tautan tombol reset ke rute bernama `admin.password.reset` tanpa percabangan tambahan.
- Kegunaan: Memastikan admin yang lupa password selalu mendarat di form reset password portal admin, bukan terlempar ke form login penyewa.
- Manfaat & Dampak: Implementasinya sangat ramping dan fokus karena seluruh logika berat tinggal di kelas induk. Bila nama rute `admin.password.reset` suatu saat diganti di `routes/web.php` tanpa memperbarui `ROUTE_NAME` di baris 7, email lupa password admin akan langsung gagal terbentuk dengan `RouteNotFoundException`.

**Catatan Baris Kritis**
- Baris 7 dan 20-23: Nama rute `'admin.password.reset'` harus selalu sinkron dengan definisi rute di `routes/web.php`. Jika rute tersebut berubah nama atau dihapus, semua admin yang lupa password tidak akan bisa menerima tautan reset.

## `app/Notifications/PenyewaResetPasswordNotification.php` (30 baris)

**Konteks File**
Subkelas konkret dari `BaseResetPasswordNotification` untuk akun dengan peran penyewa, dipanggil dari `App\Models\User::sendPasswordResetNotification($token)` pada baris 147. Keunikannya dibanding versi admin ada pada resolusi rute dinamis: kelas ini membedakan tujuan halaman reset antara penyewa yang status kontraknya sedang aktif dan pengguna penyewa yang belum atau sudah tidak aktif.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, pewarisan kelas abstrak, dan dua konstanta rute penyewa
```php
<?php

namespace App\Notifications;

class PenyewaResetPasswordNotification extends BaseResetPasswordNotification
{
    public const ROUTE_ACTIVE = 'penyewa.password.reset';
    public const ROUTE_INACTIVE = 'password.reset';
```
- Arti: Mendeklarasikan notifikasi reset password untuk penyewa yang mewarisi `BaseResetPasswordNotification`, dengan dua konstanta rute: `ROUTE_ACTIVE` (`penyewa.password.reset`) dan `ROUTE_INACTIVE` (`password.reset`).
- Fungsi: Menyediakan dua target rute berbeda untuk memisahkan portal penyewa aktif (penghuni kost berjalan) dari portal akun tamu/calon penyewa atau eks penyewa.
- Kegunaan: Mengarahkan penerima email tepat ke halaman reset yang sesuai dengan portal login yang biasa mereka pakai di `asri-boarding-house`.
- Manfaat & Dampak: Dua konstanta ini membuat niat pemisahan portal langsung terbaca jelas dan mencegah typo string nama rute.

#### Baris 10-30: Implementasi label peran `Penyewa` dan cabang rute berdasarkan status aktif
```php
    /**
     * {@inheritdoc}
     */
    protected function getRoleName(): string
    {
        return 'Penyewa';
    }

    /**
     * {@inheritdoc}
     */
    protected function resolveRouteName(mixed $notifiable): string
    {
        $isActive = method_exists($notifiable, 'isActiveTenant')
            ? (bool) $notifiable->isActiveTenant()
            : false;

        return $isActive ? self::ROUTE_ACTIVE : self::ROUTE_INACTIVE;
    }
}
```
- Arti: Mengembalikan label `'Penyewa'` untuk subjek email, lalu memeriksa apakah objek `$notifiable` memiliki method `isActiveTenant()` dan bernilai `true` untuk memilih rute aktif atau non-aktif (diakhiri baris kosong pada baris 30).
- Fungsi: `method_exists($notifiable, 'isActiveTenant')` menjaga kode tetap defensif bila notifikasi pernah dikirim ke objek notifiable selain model `User` (misalnya stub/mock di test). Jika `$notifiable->isActiveTenant()` mengembalikan truthy, hasilnya `'penyewa.password.reset'`; jika tidak aktif atau method-nya tidak ada, hasilnya `'password.reset'`.
- Kegunaan: Penyewa kost yang sedang aktif menempati kamar akan membuka form reset password khusus portal penyewa, sementara pendaftar reservasi baru atau mantan penyewa diarahkan ke halaman reset password umum.
- Manfaat & Dampak: Pengecekan defensif `method_exists` dan casting `(bool)` mencegah crash bila ada mock object sederhana pada pengujian atau nilai balik non-boolean. Saat notifikasi ini jalan di antrean (`ShouldQueue`), status `isActiveTenant()` dievaluasi pada waktu job diproses worker (bukan saat tombol lupa password diklik), sehingga perubahan status penyewa di sela-sela waktu tunggu antrean langsung ikut menentukan rute yang dipakai.

**Catatan Baris Kritis**
- Baris 23-27: Keputusan rute bergantung pada method `User::isActiveTenant()`. Jika method tersebut diubah namanya tanpa menyesuaikan baris 23, `method_exists()` akan diam-diam mengembalikan `false` dan semua penyewa aktif bakal selalu dilempar ke rute `password.reset` alih-alih `penyewa.password.reset` tanpa menimbulkan error apa pun.

## `app/Console/Commands/AbhPurgeTrash.php` (120 baris)

**Konteks File**
Command Artisan ini bertugas menyapu bersih data soft-delete (sampah) yang usianya sudah melewati masa retensi (bawaan 90 hari) secara permanen dari empat tabel utama: `Reservasi`, `Penyewa`, `User`, dan `Kamar`. Jadwal otomatisnya dipasang bulanan (`->monthly()`) di `routes/console.php` baris 73-77 dengan timezone `Asia/Jakarta` dan proteksi `withoutOverlapping()`, namun admin juga bisa menjalankannya manual dari terminal sambil menimpa opsi `--days`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import kelas Command, lima model, serta Facade DB dan Log
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\LogNotifikasi;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
```
- Arti: Memuat kelas induk `Command`, lima model Eloquent yang terlibat dalam pembersihan data (`Kamar`, `Penyewa`, `User`, `Reservasi`, `LogNotifikasi`), serta Facade `DB` untuk transaksi dan `Log` untuk pencatatan aktivitas.
- Fungsi: Menyediakan semua referensi kelas yang akan dipakai saat menyaring record di trash, menghapus relasi anak secara eksplisit, membungkus penghapusan dalam transaksi database, dan menulis rekam jejak ke log Laravel.
- Kegunaan: Menyiapkan perkakas kerja command pembersihan sampah rutin bulanan di `asri-boarding-house`.
- Manfaat & Dampak: Semua dependensi tercantum terang di atas file sehingga mudah ditelusuri tabel mana saja yang disentuh command ini. Menghapus import `DB` atau salah satu model akan langsung menyebabkan error fatal ketika cron bulanan menyala.

#### Baris 14-32: Deklarasi command `abh:purge-trash`, opsi `--days`, deskripsi, dan konstanta ukuran chunk
```php
class AbhPurgeTrash extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'abh:purge-trash {--days=90 : Jumlah hari retensi data sampah}';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Permanently purge soft-deleted records older than specified retention days for Kamar, Penyewa, User, and Reservasi.';

    // Configuration for chunk size
    private const CHUNK_SIZE = 100;
```
- Arti: Mendaftarkan perintah CLI `php artisan abh:purge-trash` dengan opsi opsional `--days` yang default-nya 90 hari, lengkap dengan teks deskripsi untuk `php artisan list` dan ukuran batch 100 baris per transaksi.
- Fungsi: Laravel membaca `$signature` untuk mendaftarkan nama command beserta parser argumen/opsinya, sedangkan `CHUNK_SIZE = 100` membatasi berapa banyak model Eloquent yang dimuat ke RAM pada satu putaran `chunkById()`.
- Kegunaan: Memberi fleksibilitas saat pengujian atau kebutuhan operasional khusus (misalnya `php artisan abh:purge-trash --days=30`) sekaligus menjaga konsumsi memori server tetap datar walau data sampah menumpuk ribuan baris.
- Manfaat & Dampak: Mengubah `$signature` tanpa ikut mengubah jadwal di `routes/console.php` baris 73 akan bikin cron bulanan gagal dengan error `Command "abh:purge-trash" is not defined`. Sementara memperbesar `CHUNK_SIZE` terlalu tinggi bisa memperlama lock transaksi database.

#### Baris 33-49: Inisialisasi retensi, pencatatan log awal, dan empat penghitung data terhapus
```php
    /**
     * Execute the console command.
     */
    public function handle(): int
    {
        try {
            $days = (int) ($this->option('days') ?? 90);
            $threshold = now()->subDays($days);

            Log::info("Proses pembersihan data sampah (abh:purge-trash) dimulai untuk data > {$days} hari.");
            $this->info("Memulai pembersihan data sampah yang berusia lebih dari {$days} hari...");

            $purgedReservasi = 0;
            $purgedPenyewa = 0;
            $purgedUser = 0;
            $purgedKamar = 0;
```
- Arti: Memulai eksekusi command dalam blok `try`, menghitung batas tanggal mundur sebanyak `$days` hari dari sekarang, mencatat pesan pembuka ke log maupun terminal, lalu menyetel empat variabel penghitung mulai dari nol.
- Fungsi: Mengonversi nilai opsi `--days` menjadi integer (fallback 90 bila null) dan membentuk objek Carbon `$threshold` lewat `now()->subDays($days)`. Keempat counter nantinya dilewatkan by-reference (`&$purged...`) ke dalam closure `chunkById` dan `DB::transaction`.
- Kegunaan: Menentukan garis potong umur data yang berhak dihapus permanen sekaligus menyiapkan angka statistik yang akan dilaporkan di akhir eksekusi.
- Manfaat & Dampak: Pengecekan nilai `$days` di sini langsung di-cast `(int)` tanpa batas minimum, jadi kalau operator mengetik `--days=0` atau angka negatif, `$threshold` bergeser ke saat ini atau ke masa depan dan seluruh isi trash akan langsung habis tersapu.

#### Baris 50-62: Penghapusan permanen `Reservasi` berserta riwayat chat per 100 baris dalam transaksi
```php
            // 1. Purge Reservasi (Chunking to prevent memory bloat)
            Reservasi::onlyTrashed()
                ->where('deleted_at', '<', $threshold)
                ->chunkById(self::CHUNK_SIZE, function ($reservasiList) use (&$purgedReservasi) {
                    DB::transaction(function () use ($reservasiList, &$purgedReservasi) {
                        foreach ($reservasiList as $reservasi) {
                            // Cascade delete related chat messages
                            $reservasi->chatMessages()->delete();
                            $reservasi->forceDelete();
                            $purgedReservasi++;
                        }
                    });
                });
```
- Arti: Mengambil semua data `Reservasi` yang sudah di-soft-delete sebelum `$threshold` dalam potongan 100 baris berdasarkan ID, lalu di dalam transaksi database menghapus semua `chatMessages` miliknya sebelum menghapus permanen baris reservasinya.
- Fungsi: `onlyTrashed()` memfilter hanya baris dengan `deleted_at IS NOT NULL`, `chunkById()` mengiterasi aman pakai `id > last_id` (tidak meloncat-loncat meski baris dihapus di tengah jalan, beda dengan `chunk()` biasa yang memakai offset), lalu `$reservasi->chatMessages()->delete()` membuang baris chat terkait sebelum `forceDelete()` menjalankan `DELETE` fisik di database.
- Kegunaan: Membersihkan data reservasi lawas dan pesan chat di dalamnya lebih dulu sebelum menyentuh tabel induk `User` dan `Kamar`.
- Manfaat & Dampak: Memakai `chunkById` di sini menghindarkan bug klasik pagination bergeser saat record sedang dihapus. Membungkus tiap chunk dalam `DB::transaction` membuat penghapusan chat dan reservasi atomik, sehingga tidak ada chat yatim atau reservasi gagal hapus separuh jalan kalau koneksi database mendadak putus.

#### Baris 64-77: Penghapusan permanen `Penyewa` tanpa tagihan berserta `LogNotifikasi` terkait
```php
            // 2. Purge Penyewa (Filter billing existence directly in database level)
            Penyewa::onlyTrashed()
                ->where('deleted_at', '<', $threshold)
                ->whereDoesntHave('tagihan')
                ->chunkById(self::CHUNK_SIZE, function ($penyewaList) use (&$purgedPenyewa) {
                    DB::transaction(function () use ($penyewaList, &$purgedPenyewa) {
                        foreach ($penyewaList as $penyewa) {
                            // Cascade delete related log notifications
                            LogNotifikasi::where('penyewa_id', $penyewa->id)->delete();
                            $penyewa->forceDelete();
                            $purgedPenyewa++;
                        }
                    });
                });
```
- Arti: Mencari record `Penyewa` di trash yang berumur lebih dari `$days` hari dan tidak memiliki satu pun catatan `tagihan`, kemudian menghapus seluruh `LogNotifikasi` milik penyewa itu sebelum melakukan `forceDelete()`.
- Fungsi: Klausul `whereDoesntHave('tagihan')` menerjemahkan filter langsung menjadi subquery `NOT EXISTS` di level SQL sehingga record penyewa yang pernah punya riwayat billing tidak ikut terbawa ke PHP. Di dalam transaksi, `LogNotifikasi` yang merujuk `penyewa_id` dibersihkan dulu agar tidak melanggar foreign key atau menyisakan log tanpa pemilik.
- Kegunaan: Melindungi integritas jejak audit keuangan kost karena data penyewa yang punya tagihan tetap dipertahankan walau sudah di-soft-delete.
- Manfaat & Dampak: Filter di level database jauh lebih hemat memori dibanding memuat semua penyewa lalu mengecek relasi tagihannya satu per satu di PHP. Jika baris `whereDoesntHave('tagihan')` dihapus, penghapusan penyewa bisa merusak laporan keuangan historis atau memicu kegagalan foreign key pada tabel `tagihan`.

#### Baris 79-91: Penghapusan permanen `User` yang tidak lagi punya relasi penyewa maupun reservasi
```php
            // 3. Purge User (Filter relational constraints in database level)
            User::onlyTrashed()
                ->where('deleted_at', '<', $threshold)
                ->whereDoesntHave('penyewa')
                ->whereDoesntHave('reservasi')
                ->chunkById(self::CHUNK_SIZE, function ($userList) use (&$purgedUser) {
                    DB::transaction(function () use ($userList, &$purgedUser) {
                        foreach ($userList as $user) {
                            $user->forceDelete();
                            $purgedUser++;
                        }
                    });
                });
```
- Arti: Menghapus permanen akun `User` di trash yang sudah melewati retensi, dengan syarat akun tersebut tidak lagi terhubung ke data `penyewa` ataupun `reservasi`.
- Fungsi: Menjalankan dua filter `NOT EXISTS` (`whereDoesntHave('penyewa')` dan `whereDoesntHave('reservasi')`), lalu mengeksekusi `$user->forceDelete()` secara bertahap per 100 baris di dalam transaksi.
- Kegunaan: Membersihkan akun pengguna lama yang sudah tidak terpakai setelah data reservasi dan penyewa miliknya lebih dulu dibersihkan pada tahap 1 dan 2.
- Manfaat & Dampak: Urutan tahap 3 sesudah tahap 1 dan 2 membuat akun user yang seluruh reservasi dan data penyewanya baru saja dibersihkan di eksekusi yang sama bisa langsung ikut terhapus tanpa menunggu bulan berikutnya. Karena `Penyewa` dan `Reservasi` memakai `SoftDeletes`, `whereDoesntHave` di Eloquent secara default hanya memeriksa baris yang belum di-soft-delete; kalau ada baris anak di trash yang usianya belum 90 hari, foreign key `RESTRICT` di level DB masih bisa menolak penghapusan `User` ini.

#### Baris 93-106: Penghapusan permanen `Kamar` tanpa relasi sekaligus melepas pivot fasilitas
```php
            // 4. Purge Kamar (Filter relational constraints in database level)
            Kamar::onlyTrashed()
                ->where('deleted_at', '<', $threshold)
                ->whereDoesntHave('penyewa')
                ->whereDoesntHave('reservasi')
                ->chunkById(self::CHUNK_SIZE, function ($kamarList) use (&$purgedKamar) {
                    DB::transaction(function () use ($kamarList, &$purgedKamar) {
                        foreach ($kamarList as $kamar) {
                            $kamar->fasilitas()->detach();
                            $kamar->forceDelete();
                            $purgedKamar++;
                        }
                    });
                });
```
- Arti: Menghapus permanen data `Kamar` di trash yang lebih tua dari `$threshold` dan tidak lagi memiliki relasi `penyewa` maupun `reservasi`, dengan memutus hubungan tabel pivot `fasilitas` terlebih dahulu.
- Fungsi: Memanggil `$kamar->fasilitas()->detach()` untuk menghapus seluruh baris relasi many-to-many kamar tersebut di tabel pivot sebelum `forceDelete()` menghapus baris kamar dari tabel `kamar`.
- Kegunaan: Membereskan master data kamar yang sudah dihapus permanen oleh admin (misalnya renovasi/penggabungan kamar) tanpa merusak riwayat penyewa atau reservasi yang masih mengacu ke kamar tersebut.
- Manfaat & Dampak: Memanggil `detach()` lebih dulu mencegah baris yatim di tabel pivot fasilitas maupun error constraint foreign key saat kamar dihapus. Bila `whereDoesntHave('penyewa')` dan `whereDoesntHave('reservasi')` dihilangkan, data hunian atau histori reservasi bisa kehilangan referensi kamar.

#### Baris 108-120: Ringkasan hasil pembersihan, status sukses, dan blok penanganan error
```php
            $summary = "Pembersihan selesai! Reservasi: {$purgedReservasi}, Penyewa: {$purgedPenyewa}, User: {$purgedUser}, Kamar: {$purgedKamar} berhasil dihapus permanen.";
            Log::info($summary);
            $this->info($summary);

            return Command::SUCCESS;
        } catch (\Exception $e) {
            Log::error('Gagal menjalankan pembersihan data sampah: ' . $e->getMessage());
            $this->error('Gagal menjalankan pembersihan data sampah: ' . $e->getMessage());

            return Command::FAILURE;
        }
    }
}
```
- Arti: Menyusun string rekap jumlah record terhapus dari keempat tabel, menuliskannya ke file log dan stdout terminal, lalu mengembalikan kode keluar sukses (`0`); jika terjadi exception di tahap mana pun, pesan error dicatat lalu command keluar dengan kode gagal (`1`).
- Fungsi: Memberi visibilitas operasional ke file `storage/logs/laravel.log` dan layar operator, serta mengembalikan exit code POSIX standar (`Command::SUCCESS` / `Command::FAILURE`) untuk scheduler atau sistem monitoring.
- Kegunaan: Memudahkan admin memverifikasi hasil kerja cron bulanan dan langsung tahu bila ada kegagalan constraint database saat pembersihan berjalan.
- Manfaat & Dampak: Menangkap `\Exception` di tingkat terluar membuat kegagalan di tahap 3 tidak memuntahkan stack trace mentah tak terkontrol ke console, walau ingat bahwa transaksi hanya membungkus per chunk 100 baris sehingga chunk yang sudah selesai sebelum error tetap ter-commit.

**Catatan Baris Kritis**
- Baris 39-40: Input `--days` langsung di-cast ke integer tanpa validasi batas minimal (misalnya `>= 1`). Menjalankan `php artisan abh:purge-trash --days=0` atau angka negatif akan menghapus permanen seluruh isi trash tanpa menyisakan masa tenggang pemulihan.
- Baris 58, 73, 87, 102: Pemanggilan `forceDelete()` bersifat permanen dan tidak bisa dikembalikan lewat aplikasi. Perhatikan juga bahwa `whereDoesntHave('penyewa')` dan `whereDoesntHave('reservasi')` pada baris 82-83 dan 96-97 tidak menyertakan `withTrashed()`; bila masih ada anak yang baru di-soft-delete kemarin, database berpotensi melempar foreign key constraint error di tahap 3 atau 4.

## `app/Console/Commands/CancelExpiredReservations.php` (68 baris)

**Konteks File**
Command ini bertugas membatalkan otomatis reservasi berstatus `pending` yang tidak kunjung dibayar hingga melewati batas waktu kadaluarsa. Penjadwalannya diatur berjalan setiap jam (`->hourly()`) di `routes/console.php` baris 41-45, dan bekerja sama langsung dengan event `booted()` pada model `App\Models\Reservasi` untuk membersihkan cache status kamar/chat begitu sebuah reservasi berubah menjadi `batal`.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace dan import Command, Log, Carbon, serta model Reservasi
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Carbon;
use App\Models\Reservasi;
```
- Arti: Memuat kelas induk `Command`, Facade `Log`, kelas waktu `Carbon`, dan model `Reservasi`.
- Fungsi: Menyediakan utilitas penghitung waktu mundur berbasis jam, akses query ke tabel `reservasi`, dan pencatatan log.
- Kegunaan: Mendukung otomatisasi pelepasan kamar dari reservasi pending yang ditinggalkan calon penyewa.
- Manfaat & Dampak: Import-nya ramping karena seluruh logika pembatalan cukup menyentuh satu model `Reservasi` beserta event model bawaannya.

#### Baris 10-27: Deklarasi command `reservasi:cancel-expired`, deskripsi, dan ukuran chunk 100
```php
class CancelExpiredReservations extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'reservasi:cancel-expired';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Membatalkan reservasi pending yang melewati batas waktu kadaluarsa';

    private const CHUNK_SIZE = 100;
```
- Arti: Mendaftarkan perintah Artisan `reservasi:cancel-expired` tanpa argumen, dengan deskripsi singkat dan konstanta pemrosesan 100 baris per batch.
- Fungsi: Mendaftarkan signature yang dipanggil oleh scheduler `routes/console.php` baris 41 setiap jam serta menetapkan ukuran chunk untuk pengambilan model Eloquent.
- Kegunaan: Memastikan kamar yang sedang di-hold oleh reservasi `pending` tidak terkunci selamanya bila calon penyewa batal transfer.
- Manfaat & Dampak: Pengaturan `CHUNK_SIZE = 100` menjaga memori tetap terkendali walau suatu saat terjadi lonjakan ratusan reservasi spam yang semuanya kadaluarsa bersamaan.

#### Baris 28-40: Membaca batas jam kedaluwarsa dari config dan menyiapkan penghitung pembatalan
```php
    /**
     * Execute the console command.
     */
    public function handle(): int
    {
        try {
            $expireHours = (int) config('reservasi.expire_hours', 24);
            $threshold = Carbon::now()->subHours($expireHours);

            Log::info('Proses pembatalan reservasi kadaluarsa dimulai.');

            $cancelledCount = 0;
```
- Arti: Mengambil durasi batas waktu bayar dari `config('reservasi.expire_hours', 24)` (bawaan 24 jam), menghitung timestamp batas kadaluarsa, mencatat awal proses di log, dan menginisialisasi counter `$cancelledCount`.
- Fungsi: `Carbon::now()->subHours($expireHours)` menghasilkan titik waktu pembanding: semua reservasi `pending` yang dibuat sebelum waktu itu dianggap sudah kedaluwarsa.
- Kegunaan: Menjaga kebijakan batas waktu pembayaran reservasi terpusat di file konfigurasi `config/reservasi.php` (bukan di-hardcode di dalam command).
- Manfaat & Dampak: Bila pemilik kost ingin memperpendek batas waktu bayar dari 24 jam menjadi 6 jam, cukup ubah konfigurasi/env tanpa menyentuh file command ini. Casting `(int)` menjaga agar nilai string dari `.env` aman dipakai oleh `subHours()`.

#### Baris 41-51: Chunking reservasi pending kedaluwarsa dan pembaruan status lewat Eloquent agar event cache terpanggil
```php
            // CLEAN LOGIC: Ambil data via chunking Eloquent lalu update agar booted event
            // di model Reservasi terpanggil untuk menghapus cache status tanpa menghabiskan memori.
            Reservasi::where('status', 'pending')
                ->where('created_at', '<', $threshold)
                ->chunkById(self::CHUNK_SIZE, function ($expiredReservations) use (&$cancelledCount) {
                    foreach ($expiredReservations as $reservasi) {
                        // Memperbarui status memicu event "updated" dan membersihkan cache
                        $reservasi->update(['status' => 'batal']);
                        $cancelledCount++;
                    }
                });
```
- Arti: Mencari semua reservasi berstatus `'pending'` yang `created_at`-nya lebih tua dari `$threshold` secara bertahap per 100 baris, lalu mengubah status masing-masing menjadi `'batal'` lewat method `$reservasi->update(...)`.
- Fungsi: Alih-alih memakai mass update SQL (`Reservasi::where(...)->update(['status' => 'batal'])`), kode ini sengaja meloop instance model Eloquent satu per satu agar event `static::updated` di `Reservasi::booted()` terpanggil dan otomatis membersihkan kunci cache `reservasi_status_{id}` serta `reservasi_chat_closed_{id}`.
- Kegunaan: Begitu status berubah jadi `'batal'`, kamar kembali tersedia untuk dipesan orang lain dan status chat reservasi di sisi frontend langsung ikut tertutup tanpa menunggu cache expired.
- Manfaat & Dampak: Pilihan ini menukar sedikit tambahan query `UPDATE` per baris demi konsistensi cache yang akurat. Kalau ada developer yang "mengoptimasi" blok ini menjadi mass query `->update(...)`, cache status reservasi dan status chat tidak akan terhapus sehingga pengguna masih bisa mengirim pesan pada reservasi yang sebenarnya sudah batal.

#### Baris 53-68: Pencatatan ringkasan hasil pembatalan dan penanganan pengecualian
```php
            if ($cancelledCount > 0) {
                Log::info("Berhasil membatalkan {$cancelledCount} reservasi yang kadaluarsa.");
                $this->info("Berhasil membatalkan {$cancelledCount} reservasi yang kadaluarsa.");
            } else {
                $this->info("Tidak ada reservasi pending yang kadaluarsa.");
            }

            return Command::SUCCESS;
        } catch (\Exception $e) {
            Log::error('Gagal membatalkan reservasi kadaluarsa: ' . $e->getMessage());
            $this->error('Gagal membatalkan reservasi kadaluarsa: ' . $e->getMessage());

            return Command::FAILURE;
        }
    }
}
```
- Arti: Mencatat jumlah reservasi yang dibatalkan ke log dan console hanya bila ada minimal satu yang dibatalkan; kalau nol, cukup menampilkan pesan di console tanpa memenuhi file log, lalu mengembalikan kode sukses atau gagal saat terjadi exception.
- Fungsi: Mengurangi kebisingan file log (karena command ini jalan 24 kali sehari) ketika tidak ada reservasi yang perlu dibatalkan, sambil tetap mencetak pesan jelas saat dijalankan manual lewat CLI.
- Kegunaan: Memberi laporan ringkas bagi admin atau sistem monitoring ketika terjadi pembatalan otomatis maupun saat ada kendala database/cache.
- Manfaat & Dampak: Catatan kecil, baris 37 (`Log::info('Proses pembatalan reservasi kadaluarsa dimulai.')`) tetap tertulis setiap jam meskipun `$cancelledCount === 0`, jadi kalau file log ingin lebih bersih lagi, baris 37 itulah yang sebenarnya paling sering mengisi log harian.

**Catatan Baris Kritis**
- Baris 43-50: Hanya reservasi berstatus `'pending'` yang boleh disentuh. Reservasi dengan status `'dp'` atau `'lunas'` sengaja tidak masuk kriteria karena calon penyewa sudah menyetor uang. Selain itu, metode per-model `$reservasi->update(['status' => 'batal'])` di baris 48 tidak boleh diganti ke bulk `Query Builder::update()` karena akan melewatkan `Reservasi::booted()` dan menyisakan cache `reservasi_status_*` dan `reservasi_chat_closed_*` yang basi.
- Baris 48 juga tidak memakai optimistic locking atau transaksi dengan webhook pembayaran Midtrans; bila webhook pembayaran masuk tepat di milidetik yang sama dengan cron jam ke-24, ada celah kecil race condition antara pembatalan dan pelunasan.

## `app/Console/Commands/CheckSystemHealthCommand.php` (124 baris)

**Konteks File**
Command diagnostik terminal `abh:check-status` yang dibuat untuk membantu developer maupun admin mengecek cepat kesehatan konfigurasi aplikasi setelah deploy atau saat debugging lokal. Perintah ini tidak dijadwalkan di `routes/console.php`, melainkan dijalankan manual lewat CLI (`php artisan abh:check-status`) untuk memeriksa tiga hal: status cache config dan rute terhadap environment aktif, jumlah file Blade terkompilasi, serta uji simulasi tabrakan rute ekspor penyewa terhadap rute wildcard resource.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import Command, File, serta Route
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Route;
```
- Arti: Mendeklarasikan namespace `App\Console\Commands` dan mengimpor `Command`, Facade `File`, dan Facade `Route`.
- Fungsi: `Route` dipakai untuk mencocokkan request simulasi terhadap tabel routing Laravel, sedangkan `File` terimpor di sini namun sebenarnya tidak digunakan di dalam isi kelas (pencarian file view di baris 36 memakai fungsi native PHP `glob()`).
- Kegunaan: Menyiapkan dependensi untuk alat pengecekan kesehatan sistem berbasis terminal.
- Manfaat & Dampak: Menghapus `use Illuminate\Support\Facades\File;` yang tidak terpakai tidak akan merusak apa pun, sementara menghapus `Route` akan mematahkan method `isRouteResolutionCorrect()`.

#### Baris 9-24: Deklarasi command `abh:check-status` dan deskripsi pemeriksaan sistem
```php
class CheckSystemHealthCommand extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'abh:check-status';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Validasi real-time status cache, storage views, dan integritas rute ekspor.';
```
- Arti: Mendefinisikan nama perintah `abh:check-status` beserta deskripsinya di daftar perintah Artisan.
- Fungsi: Memberi satu pintu diagnostik cepat tanpa argumen tambahan bagi developer atau operator server.
- Kegunaan: Memeriksa secara cepat apakah server produksi sudah di-cache dengan benar dan apakah rute ekspor PDF/CSV penyewa tidak tertimpa rute `/admin/penyewa/{penyewa}`.
- Manfaat & Dampak: Mempermudah verifikasi pasca-deploy cukup dengan satu perintah ketimbang mengecek folder `bootstrap/cache`, `storage/framework/views`, dan `route:list` satu per satu secara manual.

#### Baris 25-38: Pengecekan status cache konfigurasi, cache rute, dan jumlah file view Blade terkompilasi
```php
    /**
     * Execute the console command.
     */
    public function handle(): int
    {
        // 1. VALIDASI CACHE FISIK (Membaca status cache bawaan Laravel)
        $isConfigCached = app()->configurationIsCached();
        $isRouteCached = app()->routesAreCached();

        // 2. VALIDASI STORAGE VIEWS (Kompilasi Blade)
        $viewsPath = storage_path('framework/views');
        $viewFiles = glob($viewsPath . '/*.php');
        $viewCount = is_array($viewFiles) ? count($viewFiles) : 0;
```
- Arti: Membaca status apakah file cache config dan cache route sedang aktif di container Laravel, lalu menghitung berapa banyak file `.php` hasil kompilasi Blade di folder `storage/framework/views`.
- Fungsi: `app()->configurationIsCached()` dan `app()->routesAreCached()` memeriksa keberadaan file fisik `bootstrap/cache/config.php` dan `bootstrap/cache/routes-v7.php`. Fungsi `glob()` mencari seluruh file `.php` kompilasi Blade, lalu dicek `is_array()` karena `glob()` dapat mengembalikan `false` pada sistem tertentu jika direktori gagal dibaca.
- Kegunaan: Mendeteksi masalah umum developer Laravel, seperti lupa menjalankan `config:clear` di lokal sehingga perubahan `.env` tidak berefek, atau lupa menjalankan `optimize` di produksi.
- Manfaat & Dampak: Pengecekan `is_array($viewFiles)` melindungi fungsi `count()` dari TypeError PHP 8 ketika folder `storage/framework/views` belum ada atau tidak bisa diakses.

#### Baris 39-49: Simulasi resolusi rute ekspor PDF dan CSV untuk deteksi tabrakan wildcard
```php
        // 3. VERIFIKASI INTEGRITAS RUTE EKSPOR (Simulasi pencocokan rute riil)
        $exportPdfSafe = $this->isRouteResolutionCorrect('/admin/penyewa/export-pdf', 'admin.penyewa.exportPdf')
            || $this->isRouteResolutionCorrect('/admin/penyewa/exportPdf', 'admin.penyewa.exportPdf');
        $exportCsvSafe = $this->isRouteResolutionCorrect('/admin/penyewa/export-csv', 'admin.penyewa.exportCsv')
            || $this->isRouteResolutionCorrect('/admin/penyewa/exportCsv', 'admin.penyewa.exportCsv');

        $integrityPassed = $exportPdfSafe && $exportCsvSafe;
        $integrityMessage = $integrityPassed 
            ? "<fg=green>✔ INTEGRITY: Rute Ekspor Penyewa berada di posisi aman (Anti-Wildcard Collision Check Passed)</>"
            : "<fg=red>❌ COLLISION: Rute Ekspor Penyewa terancam bertabrakan dengan wildcard resource atau tidak terdaftar!</>";
```
- Arti: Menguji secara langsung apakah router Laravel benar-benar memetakan URI ekspor PDF dan CSV penyewa ke nama rute yang semestinya (mendukung variasi kebab-case `/export-pdf` maupun camelCase `/exportPdf`), lalu menyusun pesan status hijau atau merah.
- Fungsi: Memanggil helper `isRouteResolutionCorrect()` untuk keempat kandidat URI, menggabungkan hasilnya lewat operator logika `||` dan `&&`, lalu memformat pesan keluaran Symfony Console bertag warna `<fg=green>` atau `<fg=red>`.
- Kegunaan: Di Laravel, jika seseorang menaruh `Route::resource('penyewa', ...)` DI ATAS definisi rute `/penyewa/export-pdf`, maka URL `/admin/penyewa/export-pdf` akan tertelan oleh rute show `/admin/penyewa/{penyewa}` (wildcard collision) sehingga selalu menghasilkan 404. Blok ini menangkap regresi urutan rute tersebut secara otomatis.
- Manfaat & Dampak: Pendekatan simulasi router riil jauh lebih akurat daripada sekadar mengecek `Route::has('admin.penyewa.exportPdf')`, karena `Route::has()` tetap bernilai `true` meski posisinya salah dan tertimpa wildcard.

#### Baris 50-85: Cetak banner header dan Panel 1 status cache sesuai lingkungan (`local` vs `production`)
```php
        // 4. OUTPUT DASHBOARD TERMINAL DEKORATIF
        $this->line("");
        $this->line(" <fg=cyan;options=bold>========================================================================</>");
        $this->line(" <fg=white;options=bold>               ASRI BOARDING HOUSE - SYSTEM HEALTH CHECK                </>");
        $this->line(" <fg=cyan;options=bold>========================================================================</>");
        
        // Panel 1: Validasi Cache Fisik (Melihat lingkungan saat ini)
        $env = strtoupper(app()->environment());
        $this->line(" <fg=yellow;options=bold>[1] VALIDASI STATUS CACHE SISTEM (Env: {$env})</>");
        $this->line(" ------------------------------------------------------------------------");
        
        if ($isConfigCached) {
            $status = app()->environment('local') 
                ? "<fg=yellow>⚠ WARNING: Cache konfigurasi aktif di lokal (Perubahan .env mungkin terabaikan!)</>"
                : "<fg=green>✔ OPTIMIZED: Cache konfigurasi aktif (Sesuai anjuran produksi)</>";
            $this->line("  {$status}");
        } else {
            $status = app()->environment('production')
                ? "<fg=yellow>⚠ WARNING: Cache konfigurasi mati di produksi (Performa suboptimal)</>"
                : "<fg=green>✔ CLEAN: Lapisan cache konfigurasi bersih (Membaca Live Code/Env)</>";
            $this->line("  {$status}");
        }

        if ($isRouteCached) {
            $status = app()->environment('local')
                ? "<fg=yellow>⚠ WARNING: Cache rute aktif di lokal (Perubahan rute web.php mungkin terabaikan!)</>"
                : "<fg=green>✔ OPTIMIZED: Cache rute aktif (Sesuai anjuran produksi)</>";
            $this->line("  {$status}");
        } else {
            $status = app()->environment('production')
                ? "<fg=yellow>⚠ WARNING: Cache rute mati di produksi (Performa suboptimal)</>"
                : "<fg=green>✔ CLEAN: Lapisan cache rute bersih (Membaca Live routes/web.php)</>";
            $this->line("  {$status}");
        }
        $this->line("");
```
- Arti: Menampilkan judul dashboard terminal berwarna lalu mencetak penilaian kontekstual untuk cache konfigurasi dan cache rute berdasarkan environment yang sedang berjalan (`local`, `production`, atau lainnya).
- Fungsi: Mengevaluasi empat kombinasi status cache terhadap `app()->environment('local')` dan `app()->environment('production')`: di `local` cache aktif dianggap peringatan (karena mengganggu pengembangan), sebaliknya di `production` cache mati dianggap peringatan (karena performa lebih lambat).
- Kegunaan: Memberi panduan instan yang relevan bagi developer yang bekerja di localhost maupun sysadmin di server produksi tanpa salah tafsir.
- Manfaat & Dampak: Pengecekan berbasis environment menghindarkan pesan warning palsu. Pada environment `staging` atau `testing`, kedua kondisi (cached maupun uncached) sama-sama dianggap hijau (tidak memberi warning).

#### Baris 86-105: Cetak Panel 2 storage views, Panel 3 integritas rute ekspor, dan pengembalian `Command::SUCCESS`
```php
        // Panel 2: Validasi Storage Views
        $this->line(" <fg=yellow;options=bold>[2] VALIDASI STORAGE VIEWS (Kompilasi Blade)</>");
        $this->line(" ------------------------------------------------------------------------");
        if ($viewCount > 0) {
            $this->line("  <fg=blue>ℹ INFO: Terdapat {$viewCount} file render Blade di dalam storage views</>");
        } else {
            $this->line("  <fg=green>✔ CLEAN: Storage views kosong bersih</>");
        }
        $this->line("");

        // Panel 3: Verifikasi Integritas Rute Ekspor
        $this->line(" <fg=yellow;options=bold>[3] VERIFIKASI INTEGRITAS RUTE EKSPOR (Simulasi Pencocokan URL)</>");
        $this->line(" ------------------------------------------------------------------------");
        $this->line("  {$integrityMessage}");
        
        $this->line(" <fg=cyan;options=bold>========================================================================</>");
        $this->line("");

        return Command::SUCCESS;
    }
```
- Arti: Mencetak jumlah file view Blade terkompilasi, menampilkan pesan hasil uji tabrakan rute ekspor, menutup bingkai terminal, lalu mengembalikan `Command::SUCCESS`.
- Fungsi: Menampilkan informasi visual untuk panel 2 dan panel 3, kemudian selalu mengakhiri proses CLI dengan exit code `0`.
- Kegunaan: Memudahkan pemeriksaan apakah `php artisan view:clear` sudah membersihkan kompilasi view dan apakah rute ekspor aman dipakai.
- Manfaat & Dampak: Karena baris 104 selalu mengembalikan `Command::SUCCESS` walau `$integrityPassed` bernilai `false`, command ini hanya cocok untuk pembacaan manusia di terminal. Bila ingin dipasang sebagai gate otomatis di pipeline CI/CD, baris 104 harus diubah menjadi `return $integrityPassed ? Command::SUCCESS : Command::FAILURE;`.

#### Baris 107-124: Helper privat `isRouteResolutionCorrect()` dan komentar penutup file
```php
    /**
     * Memverifikasi apakah router benar-benar mengarahkan URI ke nama rute yang benar.
     */
    private function isRouteResolutionCorrect(string $uri, string $expectedRouteName): bool
    {
        try {
            $request = app('request')->create($uri, 'GET');
            $route = Route::getRoutes()->match($request);
            return $route->getName() === $expectedRouteName;
        } catch (\Symfony\Component\HttpKernel\Exception\NotFoundHttpException $e) {
            return false;
        } catch (\Exception $e) {
            return false;
        }
    }
}

// Health Check: Monitor disk storage, database connectivity, and queue daemon liveness.
```
- Arti: Membuat HTTP GET request tiruan di memori untuk URI tertentu, mencocokkannya dengan koleksi rute Laravel, lalu membandingkan nama rute hasil pencocokan dengan `$expectedRouteName`; ditutup komentar satu baris di luar kurung kelas pada baris 124.
- Fungsi: `app('request')->create($uri, 'GET')` membangun objek `Request` sintetis, lalu `Route::getRoutes()->match($request)` mengeksekusi algoritma routing Laravel sesungguhnya. Jika URI tidak cocok rute mana pun (`NotFoundHttpException`) atau memicu error metode HTTP/exception lain, method dengan aman mengembalikan `false`.
- Kegunaan: Menguji integritas rute ekspor secara nyata tanpa perlu menembak server HTTP sungguhan lewat cURL.
- Manfaat & Dampak: Menangkap `NotFoundHttpException` maupun `\Exception` menjaga tampilan dashboard tetap selesai utuh walau rute belum terdaftar. Sebagai catatan atas komentar baris 124, isi command ini sebenarnya belum memeriksa kapasitas disk, koneksi database, maupun status daemon queue seperti deskripsi komentarnya, jadi jangan mengandalkan command ini untuk memantau hidup-matinya MySQL atau queue worker.

**Catatan Baris Kritis**
- Baris 104: `return Command::SUCCESS;` tetap mengembalikan exit code `0` meskipun pengecekan `$integrityPassed` gagal (rute ekspor bertabrakan dengan wildcard). Jika dipakai di skrip otomatisasi deployment, pipeline akan mengira pemeriksaan lulus padahal teks terminal mencetak error merah.
- Baris 124: Komentar penutup mengklaim monitoring disk, database, dan queue daemon, namun implementasinya hanya memeriksa cache, compiled Blade views, dan resolusi dua rute ekspor.

## `app/Console/Commands/ClearOldNotificationLogs.php` (51 baris)

**Konteks File**
Command pemeliharaan ringan untuk memangkas tabel `log_notifikasi` yang terus tumbuh setiap kali sistem mengirim pesan WhatsApp atau email ke penyewa. Di `routes/console.php` baris 48-52, perintah ini dijadwalkan jalan setiap hari pukul `02:00` WIB secara otomatis di background dengan `withoutOverlapping()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import Command, model `LogNotifikasi`, serta Facade Log
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\LogNotifikasi;
use Illuminate\Support\Facades\Log;
```
- Arti: Membuka file command di namespace `App\Console\Commands` dan mengimpor kelas dasar `Command`, model `LogNotifikasi`, serta `Log`.
- Fungsi: Memungkinkan command berinteraksi langsung dengan tabel `log_notifikasi` dan mencatat laporan hasil pemangkasan ke log sistem.
- Kegunaan: Menjaga ukuran tabel log notifikasi tetap terkendali sepanjang masa operasional kost.
- Manfaat & Dampak: Struktur import minimalis karena perintah ini hanya mengeksekusi satu query `DELETE` berbasis tanggal.

#### Baris 9-26: Deklarasi command `log-notifikasi:clear`, deskripsi, dan konstanta retensi 90 hari
```php
class ClearOldNotificationLogs extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'log-notifikasi:clear';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Menghapus data log_notifikasi yang berusia lebih dari 90 hari';

    private const RETENTION_DAYS = 90;
```
- Arti: Mendaftarkan perintah `php artisan log-notifikasi:clear` tanpa opsi tambahan, dengan retensi tetap 90 hari dalam konstanta privat `RETENTION_DAYS`.
- Fungsi: Menjadi target pemanggilan scheduler harian di `routes/console.php` dan menyimpan batas usia log dalam satu konstanta agar tidak berupa magic number di dalam query.
- Kegunaan: Menyimpan riwayat pengiriman WA/email maksimal 3 bulan terakhir untuk kebutuhan audit dan troubleshooting, sementara data yang lebih tua dibuang otomatis.
- Manfaat & Dampak: Berbeda dengan `abh:purge-trash`, retensi di sini belum dibuka sebagai opsi CLI (`--days`), sehingga kalau ingin mengubah masa simpan jadi 180 hari harus mengedit kode konstanta ini lalu deploy ulang.

#### Baris 27-51: Eksekusi penghapusan massal log notifikasi lama dan blok `try/catch`
```php
    /**
     * Execute the console command.
     */
    public function handle(): int
    {
        try {
            $threshold = now()->subDays(self::RETENTION_DAYS);

            Log::info('Proses pembersihan log_notifikasi dimulai.');
            $this->info('Memulai pembersihan log_notifikasi yang lebih tua dari 90 hari...');

            $deletedCount = LogNotifikasi::where('created_at', '<', $threshold)->delete();

            Log::info("Pembersihan log_notifikasi selesai. Jumlah baris terhapus: {$deletedCount}");
            $this->info("Pembersihan selesai! {$deletedCount} log notifikasi berhasil dihapus.");

            return Command::SUCCESS;
        } catch (\Exception $e) {
            Log::error('Gagal membersihkan log_notifikasi: ' . $e->getMessage());
            $this->error('Gagal membersihkan log_notifikasi: ' . $e->getMessage());

            return Command::FAILURE;
        }
    }
}
```
- Arti: Menghitung tanggal 90 hari lalu, menghapus semua baris `log_notifikasi` yang `created_at`-nya lebih lama dari batas tersebut dalam satu query massal, mencatat jumlah baris yang terhapus, dan menangkap error bila terjadi masalah database.
- Fungsi: `LogNotifikasi::where('created_at', '<', $threshold)->delete()` langsung mengirim satu perintah SQL `DELETE FROM log_notifikasi WHERE created_at < ?` dan mengembalikan jumlah baris terdampak ke `$deletedCount`. Jika berhasil, command mengembalikan `Command::SUCCESS`; bila gagal, error dicatat lalu mengembalikan `Command::FAILURE`.
- Kegunaan: Menjalankan pembersihan harian cepat pada dini hari saat trafik aplikasi paling sepi.
- Manfaat & Dampak: Karena memakai satu query `DELETE` langsung (tanpa memuat model ke memori PHP), eksekusinya sangat cepat untuk skala ratusan sampai ribuan baris. Satu catatan untuk skala besar: kalau suatu hari tabel `log_notifikasi` sempat tidak dibersihkan berbulan-bulan hingga menumpuk jutaan baris, satu query `DELETE` besar tanpa chunking/limit bisa mengunci tabel agak lama; memastikan kolom `created_at` terindeks di database juga membantu query ini tetap gesit.

**Catatan Baris Kritis**
- Baris 38: `LogNotifikasi::where('created_at', '<', $threshold)->delete()` menghapus permanen secara langsung (hard delete jika model tidak memakai `SoftDeletes`). Pastikan kebijakan retensi 90 hari sesuai dengan kebutuhan audit riwayat pengiriman notifikasi sebelum membiarkan scheduler berjalan di produksi.

## `app/Console/Commands/DatabaseSessionCleanup.php` (53 baris)

**Konteks File**
Command ini membersihkan baris sesi login yang sudah kedaluwarsa pada tabel `sessions` ketika aplikasi memakai driver sesi `database` (yang merupakan default standar di Laravel 12). Perintah ini dijadwalkan setiap hari pukul `01:30` WIB di `routes/console.php` baris 60-65 sebagai pelapis tambahan di luar mekanisme lottery garbage collection bawaan sesi PHP/Laravel.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import Command, Log, serta DB
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\DB;
```
- Arti: Memuat kelas induk `Command`, Facade `Log`, dan Facade `DB`.
- Fungsi: Memberi akses Query Builder langsung lewat `DB::table(...)` karena tabel sesi bawaan Laravel memang tidak memiliki model Eloquent khusus.
- Kegunaan: Memungkinkan command menyapu baris sesi mati langsung di database tanpa overhead ORM.
- Manfaat & Dampak: Menggunakan `DB::table` menjaga dependensi tetap tipis dan selaras dengan cara Laravel sendiri menyimpan sesi ke database.

#### Baris 9-24: Deklarasi command `session:cleanup` dan deskripsi pembersihan session database
```php
class DatabaseSessionCleanup extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'session:cleanup';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Pembersihan session database kedaluwarsa jika menggunakan driver database';
```
- Arti: Mendefinisikan nama perintah `session:cleanup` tanpa argumen, beserta deskripsinya.
- Fungsi: Mendaftarkan perintah ke kernel Artisan agar dapat dipanggil dari jadwal `Schedule::command('session:cleanup')` di `routes/console.php`.
- Kegunaan: Menjaga tabel `sessions` tidak membengkak oleh ribuan sesi tamu dan sesi login lama yang tidak pernah klik tombol logout.
- Manfaat & Dampak: Jika tabel `sessions` dibiarkan membengkak jutaan baris tanpa dibersihkan rutin, pembacaan sesi pada setiap HTTP request akan ikut melambat.

#### Baris 25-45: Validasi driver session database, perhitungan batas `last_activity`, dan penghapusan sesi kedaluwarsa
```php
    /**
     * Execute the console command.
     */
    public function handle(): int
    {
        try {
            if (config('session.driver') === 'database') {
                Log::info('Memulai pembersihan session database...');
                
                $lifetime = config('session.lifetime') * 60;
                $deleted = DB::table(config('session.table', 'sessions'))
                    ->where('last_activity', '<', time() - $lifetime)
                    ->delete();
                
                Log::info("Pembersihan session database selesai. Jumlah terhapus: {$deleted}");
                $this->info("Pembersihan session database selesai. Jumlah terhapus: {$deleted}");
            } else {
                $this->info("Session driver bukan database (" . config('session.driver') . "). Tidak ada tindakan.");
            }

            return Command::SUCCESS;
        } catch (\Exception $e) {
```
- Arti: Mengecek apakah `config('session.driver')` bernilai `'database'`; jika ya, mengubah durasi `session.lifetime` dari menit ke detik, menghapus semua baris pada tabel sesi yang kolom `last_activity`-nya lebih tua dari waktu sekarang dikurangi `$lifetime`, lalu melaporkan jumlah baris terhapus. Jika driver bukan `'database'` (misalnya `file`, `redis`, atau `array` saat testing), command cukup mencetak info dan langsung selesai dengan sukses.
- Fungsi: `config('session.table', 'sessions')` menghormati nama tabel kustom bila diubah di `config/session.php`. Kolom `last_activity` di Laravel menyimpan UNIX timestamp integer dalam detik, sehingga pembanding `time() - $lifetime` cocok persis dengan format datanya.
- Kegunaan: Mengosongkan sesi kedaluwarsa secara deterministik setiap malam alih-alih hanya berharap pada probabilitas garbage collection (`session.lottery` default 2 dari 100 request).
- Manfaat & Dampak: Guard `if (config('session.driver') === 'database')` mencegah error `Table 'sessions' doesn't exist` ketika aplikasi di-deploy ulang dengan Redis atau dijalankan pada environment testing berdriver `array`. Perhatikan juga jika suatu saat `config('session.connection')` diarahkan ke koneksi database terpisah dari koneksi default, `DB::table(...)` di baris 35 akan menyasar koneksi default kecuali ditambahkan `DB::connection(config('session.connection'))`.

#### Baris 46-53: Penanganan exception dan pengembalian `Command::FAILURE`
```php
        } catch (\Exception $e) {
            Log::error('Gagal membersihkan session database: ' . $e->getMessage());
            $this->error('Gagal membersihkan session database: ' . $e->getMessage());

            return Command::FAILURE;
        }
    }
}
```
- Arti: Menangkap segala kegagalan runtime (misalnya koneksi DB putus atau tabel belum dimigrasi), mencatat pesan kesalahannya ke log dan output error terminal, lalu mengakhiri command dengan kode kegagalan `1`.
- Fungsi: Mengamankan proses scheduler agar kegagalan pembersihan sesi tercatat rapi dan dilaporkan lewat status exit non-zero.
- Kegunaan: Membantu admin langsung mendeteksi masalah koneksi atau tabel sesi saat meninjau log harian.
- Manfaat & Dampak: Tanpa blok ini, error SQL akan menghentikan proses secara kasar tanpa pesan konteks bahasa Indonesia yang konsisten dengan command pemeliharaan lain di proyek ini.

**Catatan Baris Kritis**
- Baris 34-37: Nilai `config('session.lifetime')` diasumsikan numerik positif (dalam menit). Jika di `.env` nilai `SESSION_LIFETIME` terisi `0` atau kosong, `$lifetime` menjadi `0` dan baris 36 (`last_activity < time()`) akan langsung memutus sesi seluruh admin dan penyewa yang sedang aktif login.
- Baris 35: `DB::table(...)` memakai koneksi database default, tidak membaca `config('session.connection')`. Bila aplikasi suatu hari memindahkan penyimpanan sesi ke database terpisah, baris ini wajib diperbarui agar tidak membersihkan tabel yang salah.

## `app/Console/Commands/GenerateBulananTagihan.php` (58 baris)

**Konteks File**
Command pemicu penerbitan tagihan sewa bulanan otomatis untuk seluruh penyewa aktif setiap tanggal 1. Di `routes/console.php` baris 19-24, command ini dijadwalkan jalan setiap bulan pada tanggal 1 pukul `00:05` WIB (`->monthlyOn(1, '00:05')`), dan seluruh logika bisnis pembuatan tagihan (perhitungan nominal, cek duplikasi periode, pengiriman notifikasi) didelegasikan ke `App\Services\BillingService::generateTagihanBulanan()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import Command, `BillingService`, serta Log
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Services\BillingService;
use Illuminate\Support\Facades\Log;
```
- Arti: Mengimpor `Command`, service inti penagihan `BillingService`, dan Facade `Log`.
- Fungsi: Menyiapkan type-hint `BillingService` agar service container Laravel bisa menyuntikkannya secara otomatis (method injection) ke `handle()`.
- Kegunaan: Menjaga lapisan CLI tetap tipis (hanya orkestrasi, validasi tanggal, dan logging), sementara aturan bisnis billing terkonsentrasi di `BillingService`.
- Manfaat & Dampak: Pemisahan ini memudahkan unit testing command dengan mocking `BillingService` tanpa perlu men-seed data kamar dan penyewa asli, sekaligus menghindari duplikasi logika jika nanti ada tombol "Generate Tagihan Manual" di panel admin.

#### Baris 9-24: Deklarasi command `tagihan:generate-bulanan`, opsi `--force`, dan deskripsi
```php
class GenerateBulananTagihan extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'tagihan:generate-bulanan {--force : Jalankan pembuatan tagihan meskipun bukan tanggal 1}';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Generate otomatis tagihan bulanan penyewa aktif setiap tanggal 1';
```
- Arti: Mendaftarkan perintah `php artisan tagihan:generate-bulanan` beserta flag boolean opsional `--force` dan deskripsi penggunaannya.
- Fungsi: Menjadi pintu masuk resmi baik bagi scheduler bulanan maupun operator yang butuh menjalankan ulang penerbitan tagihan di luar tanggal 1 (misalnya karena server sempat mati pada tanggal 1 dini hari).
- Kegunaan: Mengotomatiskan penerbitan invoice sewa rutin kost tanpa campur tangan manual admin setiap awal bulan.
- Manfaat & Dampak: Flag `--force` memberi jalan keluar darurat yang aman saat terjadi downtime tanggal 1 tanpa harus mengubah jam sistem server atau mengedit kode sementara.

#### Baris 25-39: Dependency injection `BillingService` dan pengaman tanggal 1 bulan berjalan
```php
    /**
     * Execute the console command.
     */
    public function handle(BillingService $billingService): int
    {
        try {
            $isFirstDayOfMonth = now()->day === 1;

            if (!$isFirstDayOfMonth && !$this->option('force')) {
                $msg = 'Batal generate tagihan: Pembuatan tagihan bulanan hanya dapat berjalan pada tanggal 1. Gunakan opsi --force untuk memaksa jalan.';
                Log::warning($msg);
                $this->warn($msg);
                return Command::FAILURE;
            }
```
- Arti: Menyuntikkan `BillingService`, lalu mengecek apakah hari ini tanggal 1; kalau bukan tanggal 1 dan user tidak menyertakan `--force`, command langsung membatalkan eksekusi, mencatat peringatan ke log dan terminal, serta keluar dengan status `Command::FAILURE`.
- Fungsi: Bertindak sebagai safety guard (sabuk pengaman) agar operator yang tidak sengaja menjalankan `php artisan tagihan:generate-bulanan` pada pertengahan bulan tidak memicu proses billing di luar jadwal.
- Kegunaan: Mencegah penerbitan tagihan secara tidak sengaja akibat kesalahan eksekusi CLI atau salah konfigurasi cron di server.
- Manfaat & Dampak: Guard ini membaca `now()->day` yang mengikuti timezone `config('app.timezone')`. Pastikan `APP_TIMEZONE` di server sudah sesuai `Asia/Jakarta` (selaras dengan `->timezone('Asia/Jakarta')` di `routes/console.php` baris 21); kalau `APP_TIMEZONE` masih `UTC`, maka saat cron berjalan tanggal 1 pukul `00:05` WIB (yang masih tanggal 30/31 pukul `17:05` UTC), `now()->day` akan bernilai 30 atau 31 sehingga guard ini akan MENOLAK eksekusi cron bulanan!

#### Baris 40-58: Pemanggilan `generateTagihanBulanan()`, blok penanganan error, dan komentar penutup
```php
            Log::info('Proses pembuatan tagihan bulanan dimulai.');
            $this->info('Memulai pembuatan tagihan bulanan...');

            $billingService->generateTagihanBulanan();

            Log::info('Pembuatan tagihan bulanan selesai.');
            $this->info('Pembuatan tagihan bulanan berhasil diselesaikan.');

            return Command::SUCCESS;
        } catch (\Exception $e) {
            Log::error('Gagal generate otomatis tagihan bulanan: ' . $e->getMessage());
            $this->error('Gagal generate otomatis tagihan bulanan: ' . $e->getMessage());

            return Command::FAILURE;
        }
    }
}

// Cron Command: Automated invoice generator scheduled via Laravel task runner.
```
- Arti: Mencatat dimulainya proses, memanggil `$billingService->generateTagihanBulanan()`, mencatat selesainya proses, dan mengembalikan `Command::SUCCESS`, dengan penanganan `\Exception` untuk mencatat kegagalan dan keluar sebagai `Command::FAILURE`; diakhiri komentar ringkas pada baris 58.
- Fungsi: Menjalankan inti proses billing dan memastikan status berhasil/gagalnya tersampaikan balik ke scheduler Laravel (termasuk callback `->onSuccess(...)` di `routes/console.php` baris 24).
- Kegunaan: Menjadi titik eksekusi tunggal penerbitan tagihan bulanan yang terpantau jelas di log produksi.
- Manfaat & Dampak: Karena seluruh logika keuangan dibungkus di `BillingService`, perubahan aturan diskon, pro-rata, atau denda tidak perlu menyentuh file command ini.

**Catatan Baris Kritis**
- Baris 31-38: Pengecekan `$isFirstDayOfMonth = now()->day === 1` sangat sensitif terhadap sinkronisasi `APP_TIMEZONE` dengan timezone scheduler (`Asia/Jakarta`). Jika `APP_TIMEZONE` tertinggal di `UTC` sementara scheduler menembak pada `00:05` WIB tanggal 1, `now()->day` masih membaca tanggal akhir bulan sebelumnya dan tagihan bulanan akan gagal terbit secara otomatis.
- Baris 43: Keamanan menjalankan opsi `--force` beberapa kali di bulan yang sama sepenuhnya bergantung pada idempotensi pengecekan duplikat di dalam `BillingService::generateTagihanBulanan()`.

## `app/Console/Commands/ProsesKeterlambatanCommand.php` (34 baris)

**Konteks File**
Command alias yang sudah berstatus `@deprecated` untuk nama perintah lawas `abh:proses-keterlambatan`. Kelas ini tidak lagi dijadwalkan di `routes/console.php`, tetapi tetap dipertahankan demi kompatibilitas mundur apabila masih ada skrip cron eksternal, dokumentasi lama, atau kebiasaan admin mengetik nama perintah lama di terminal.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Namespace dan import Command serta Facade Log
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Log;
```
- Arti: Menentukan namespace command dan mengimpor kelas dasar `Command` beserta Facade `Log`.
- Fungsi: Menyediakan kelas induk Artisan Command; Facade `Log` pada baris 6 saat ini sudah tidak dipanggil di dalam method `handle()` (sisa sebelum logika dipindahkan ke `ProsesKeterlambatanTagihan`).
- Kegunaan: Menjadi pembungkus tipis untuk command terdepresiasi.
- Manfaat & Dampak: Import `Log` yang tidak terpakai bisa dibersihkan sewaktu-waktu tanpa mengubah perilaku apa pun.

#### Baris 8-23: Deklarasi command lawas `abh:proses-keterlambatan` dan deskripsi delegasi
```php
class ProsesKeterlambatanCommand extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'abh:proses-keterlambatan';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Memeriksa tagihan pending yang melewati jatuh tempo tanggal 10 (Delegasi ke tagihan:proses-keterlambatan)';
```
- Arti: Mempertahankan signature `abh:proses-keterlambatan` dengan penjelasan terang di `$description` bahwa perintah ini hanya meneruskan pekerjaan ke `tagihan:proses-keterlambatan`.
- Fungsi: Menjaga perintah lama tetap dikenali oleh Artisan sehingga cron lama di server tidak mendadak rusak dengan error command tidak ditemukan.
- Kegunaan: Masa transisi migrasi penamaan command dari prefiks `abh:*` ke domain `tagihan:*`.
- Manfaat & Dampak: Menghapus file ini terlalu dini sebelum memastikan semua crontab server sudah pindah ke `tagihan:proses-keterlambatan` bisa membuat denda keterlambatan berhenti berjalan tanpa disadari.

#### Baris 24-34: Peringatan deprecate dan penerusan eksekusi ke `tagihan:proses-keterlambatan`
```php
    /**
     * Execute the console command.
     * 
     * @deprecated Gunakan command tagihan:proses-keterlambatan secara langsung.
     */
    public function handle(): int
    {
        $this->warn('Warning: Command ini telah didepresiasi. Mengalihkan eksekusi ke tagihan:proses-keterlambatan.');
        return $this->call('tagihan:proses-keterlambatan');
    }
}
```
- Arti: Menampilkan pesan peringatan kuning di terminal bahwa perintah sudah didepresiasi, lalu langsung memanggil command `tagihan:proses-keterlambatan` lewat `$this->call(...)` dan meneruskan kode status kembaliannya apa adanya.
- Fungsi: `$this->call('tagihan:proses-keterlambatan')` menjalankan command tujuan di dalam proses Artisan yang sama (output terminal ikut tercetak) lalu mengembalikan integer exit code (`0` atau `1`) dari command tujuan tersebut sebagai hasil `handle()`.
- Kegunaan: Menjamin tidak ada dua implementasi berbeda untuk logika denda keterlambatan (single source of truth tetap di `ProsesKeterlambatanTagihan`).
- Manfaat & Dampak: Meneruskan return value dari `$this->call(...)` menjaga exit code tetap akurat: jika proses denda gagal, pemanggil wrapper ini tetap menerima `Command::FAILURE`. Mengganti atau menghapus signature `tagihan:proses-keterlambatan` akan langsung mematahkan baris 32 ini.

**Catatan Baris Kritis**
- Baris 32: Ketergantungan keras pada string nama command `'tagihan:proses-keterlambatan'`. Tidak ada jalur keamanan kritis di file ini karena murni wrapper delegasi yang akan pensiun setelah semua cron lama dipastikan bermigrasi.

## `app/Console/Commands/ProsesKeterlambatanTagihan.php` (47 baris)

**Konteks File**
Command resmi untuk pemeriksaan keterlambatan pembayaran tagihan harian dan kalkulasi denda bertahap. Perintah ini dijadwalkan berjalan setiap hari pukul `01:00` WIB di `routes/console.php` baris 26-32 (lengkap dengan callback `onSuccess` dan `onFailure`), sekaligus menjadi target delegasi dari command lawas `abh:proses-keterlambatan`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import Command, `BillingService`, serta Log
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Services\BillingService;
use Illuminate\Support\Facades\Log;
```
- Arti: Mengimpor `Command`, `BillingService`, dan Facade `Log`.
- Fungsi: Menyiapkan kelas layanan billing yang menyimpan aturan perhitungan denda keterlambatan serta sarana logging eksekusi harian.
- Kegunaan: Menghubungkan penjadwalan CLI harian dengan mesin penghitung denda di `BillingService`.
- Manfaat & Dampak: Sama seperti `GenerateBulananTagihan`, pola thin command ini menjaga agar logika uang dan denda tidak tercecer di lapisan console.

#### Baris 9-24: Deklarasi command `tagihan:proses-keterlambatan` dan deskripsi pengecekan denda harian
```php
class ProsesKeterlambatanTagihan extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'tagihan:proses-keterlambatan';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Proses harian untuk mengecek keterlambatan tagihan dan mengkalkulasi denda bertahap';
```
- Arti: Mendaftarkan perintah `php artisan tagihan:proses-keterlambatan` beserta deskripsi tugas hariannya.
- Fungsi: Mengikat nama command yang dipanggil baik dari `routes/console.php` baris 26 maupun dari wrapper `ProsesKeterlambatanCommand`.
- Kegunaan: Menjalankan evaluasi rutin setiap dini hari terhadap tagihan belum lunas yang sudah lewat tanggal jatuh tempo.
- Manfaat & Dampak: Mengubah `$signature` di sini akan mematahkan dua titik sekaligus: scheduler harian di `routes/console.php` dan delegasi di `ProsesKeterlambatanCommand`.

#### Baris 25-47: Injeksi `BillingService`, eksekusi `prosesKeterlambatan()`, pencatatan log, dan `try/catch`
```php
    /**
     * Execute the console command.
     */
    public function handle(BillingService $billingService): int
    {
        try {
            Log::info('Proses pengecekan keterlambatan tagihan harian dimulai.');
            $this->info('Memulai pengecekan keterlambatan tagihan...');

            $billingService->prosesKeterlambatan();

            Log::info('Pengecekan keterlambatan tagihan harian berhasil diselesaikan.');
            $this->info('Pengecekan keterlambatan tagihan berhasil diselesaikan.');

            return Command::SUCCESS;
        } catch (\Exception $e) {
            Log::error('Gagal mengecek keterlambatan tagihan harian: ' . $e->getMessage());
            $this->error('Gagal mengecek keterlambatan tagihan harian: ' . $e->getMessage());

            return Command::FAILURE;
        }
    }
}
```
- Arti: Menerima instance `BillingService` lewat dependency injection, mencatat log pembuka, memanggil `$billingService->prosesKeterlambatan()`, lalu mencatat log sukses dan mengembalikan `Command::SUCCESS`; bila terjadi exception, error dicatat ke log dan console lalu mengembalikan `Command::FAILURE`.
- Fungsi: Menjalankan seluruh rangkaian pengecekan status jatuh tempo, kalkulasi denda bertahap, pembaruan nominal total tagihan, dan pemicu notifikasi keterlambatan yang berada di dalam `BillingService::prosesKeterlambatan()`.
- Kegunaan: Mengotomatiskan penegakan aturan denda keterlambatan sewa tanpa admin harus memeriksa status bayar satu per satu setiap tanggal lewat jatuh tempo.
- Manfaat & Dampak: Pengembalian `Command::FAILURE` pada blok `catch` sangat berguna karena memicu hook `->onFailure(...)` yang sudah dipasang di `routes/console.php` baris 32. Tidak adanya filter tanggal di command ini memang disengaja karena kalkulasi denda bertahap perlu mengevaluasi keterlambatan setiap hari (bukan cuma di tanggal 10).

**Catatan Baris Kritis**
- Baris 34: Pemanggilan `$billingService->prosesKeterlambatan()` mengubah data keuangan (`nominal_denda`, `nominal_total`, status keterlambatan) pada tagihan penyewa. Karena command ini bisa juga dijalankan manual lewat CLI oleh operator lebih dari sekali dalam sehari, keamanan agar denda tidak terhitung ganda sepenuhnya bergantung pada idempotensi logika di dalam `BillingService::prosesKeterlambatan()`.

## `app/Console/Commands/PruneClosedGuestChats.php` (53 baris)

**Konteks File**
Command pemeliharaan yang menghapus thread obrolan tamu (live chat di landing page) yang sudah ditutup (`status = 'closed'`) dan tidak disentuh lagi selama lebih dari 90 hari. Di `routes/console.php` baris 54-58, perintah ini dijadwalkan jalan otomatis setiap dini hari pukul `03:00` WIB di background, mengandalkan constraint `cascadeOnDelete()` pada tabel `guest_chat_messages` (migrasi `2026_06_12_000000_create_guest_chats_tables.php`) untuk ikut menghapus seluruh isi pesan dalam thread yang dipangkas.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import Command, Log, serta model `GuestChatThread`
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Log;
use App\Models\GuestChatThread;
```
- Arti: Memuat kelas dasar `Command`, Facade `Log`, dan model `GuestChatThread`.
- Fungsi: Menyiapkan akses query ke tabel `guest_chat_threads` serta pencatatan hasil pembersihan ke file log Laravel.
- Kegunaan: Membatasi pertumbuhan data obrolan tamu anonim di landing page yang biasanya banyak berisi pertanyaan singkat sekali pakai.
- Manfaat & Dampak: Tidak perlu mengimpor `GuestChatMessage` karena penghapusan pesan di dalam thread sudah ditangani otomatis oleh foreign key cascade di database.

#### Baris 9-26: Deklarasi command `chat-guest:prune`, deskripsi, dan konstanta retensi 90 hari
```php
class PruneClosedGuestChats extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'chat-guest:prune';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Pembersihan otomatis data obrolan dari thread guest yang sudah ditutup dan melewati retensi 90 hari';

    private const RETENTION_DAYS = 90;
```
- Arti: Mendaftarkan perintah `php artisan chat-guest:prune`, deskripsinya, dan konstanta masa simpan `RETENTION_DAYS = 90`.
- Fungsi: Menyediakan nama perintah yang dicocokkan oleh `Schedule::command('chat-guest:prune')` pada `routes/console.php` baris 54 sekaligus menyimpan angka retensi di konstanta kelas.
- Kegunaan: Memastikan percakapan lama yang sudah selesai ditangani admin tidak menumpuk terus di database.
- Manfaat & Dampak: Menyimpan angka 90 dalam konstanta membuat kebijakan retensi terbaca di bagian atas kelas dan mudah disesuaikan tanpa mencari angka mentah di tengah query.

#### Baris 27-53: Penghapusan thread chat tamu berstatus `closed` yang lewat 90 hari dan blok `try/catch`
```php
    /**
     * Execute the console command.
     */
    public function handle(): int
    {
        try {
            $threshold = now()->subDays(self::RETENTION_DAYS);

            Log::info('Proses pembersihan thread guest chat dimulai.');
            $this->info('Memulai pembersihan thread guest chat yang ditutup dan lebih tua dari 90 hari...');

            $deletedCount = GuestChatThread::where('status', 'closed')
                ->where('updated_at', '<', $threshold)
                ->delete();

            Log::info("Pembersihan thread guest chat selesai. Jumlah thread terhapus: {$deletedCount}");
            $this->info("Pembersihan selesai! {$deletedCount} thread guest chat berhasil dihapus.");

            return Command::SUCCESS;
        } catch (\Exception $e) {
            Log::error('Gagal membersihkan thread guest chat: ' . $e->getMessage());
            $this->error('Gagal membersihkan thread guest chat: ' . $e->getMessage());

            return Command::FAILURE;
        }
    }
}
```
- Arti: Menghitung batas tanggal 90 hari mundur, lalu menghapus seluruh thread guest chat yang berstatus `'closed'` dan `updated_at`-nya lebih lama dari batas tersebut dalam satu query, mencatat jumlah thread yang terhapus, dan menangani exception bila gagal.
- Fungsi: Menjalankan query `DELETE FROM guest_chat_threads WHERE status = 'closed' AND updated_at < ?`. Database otomatis menyapu seluruh baris anak di `guest_chat_messages` lewat `ON DELETE CASCADE`, lalu `$deletedCount` menampung jumlah thread induk yang berhasil dihapus.
- Kegunaan: Melindungi percakapan tamu yang masih terbuka (`open`) agar tidak pernah ikut terhapus, dan hanya memangkas thread yang sudah benar-benar ditutup admin lebih dari 3 bulan lalu (mengukur dari `updated_at`, bukan `created_at`, sehingga thread lama yang baru ditutup minggu lalu tetap aman).
- Manfaat & Dampak: Pemilihan `updated_at` alih-alih `created_at` jauh lebih tepat untuk obrolan karena sebuah thread bisa dimulai 4 bulan lalu namun baru ditutup kemarin. Jika filter `where('status', 'closed')` sampai terhapus atau typo, percakapan aktif yang belum dibalas admin bisa mendadak lenyap.

**Catatan Baris Kritis**
- Baris 38-40: Penghapusan memakai bulk `->delete()` langsung yang melewati Eloquent model events dan mengandalkan `cascadeOnDelete()` di skema database (`guest_chat_messages.guest_chat_thread_id`). Bila di lingkungan SQLite testing pengaturan `PRAGMA foreign_keys = ON` tidak aktif, baris anak di `guest_chat_messages` bisa tertinggal sebagai data yatim.

## `app/Console/Commands/ReminderHabisKontrakCommand.php` (47 baris)

**Konteks File**
Command terjadwal yang memicu pengiriman pengingat otomatis (via WhatsApp dan Email) kepada penyewa aktif yang masa kontrak sewanya mendekati habis (H-14 dan H-7). Jadwalnya terpasang di `routes/console.php` baris 35-39 untuk berjalan setiap pagi pukul `08:00` WIB (jam kerja wajar agar pesan WhatsApp tidak mengganggu penyewa di tengah malam), dan seluruh eksekusi bisnisnya diarahkan ke `App\Services\NotifikasiService::prosesReminderHabisKontrak()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import Command, `NotifikasiService`, serta Log
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Services\NotifikasiService;
use Illuminate\Support\Facades\Log;
```
- Arti: Memuat kelas dasar `Command`, layanan pengiriman notifikasi `NotifikasiService`, dan Facade `Log`.
- Fungsi: Memungkinkan dependency injection `NotifikasiService` pada method `handle()` serta penulisan log mulai, selesai, dan error.
- Kegunaan: Menjadi jembatan antara cron pagi Laravel dengan sistem notifikasi multi-kanal (WhatsApp gateway + antrean Email) di `NotifikasiService`.
- Manfaat & Dampak: Semua aturan pencarian kontrak H-14/H-7, pencegahan kirim ulang (deduplikasi), dan format pesan tetap terpusat di `NotifikasiService`.

#### Baris 9-24: Deklarasi command `kontrak:reminder-habis` dan deskripsi pengingat H-14 serta H-7
```php
class ReminderHabisKontrakCommand extends Command
{
    /**
     * Nama dan signature dari Artisan Command.
     *
     * @var string
     */
    protected $signature = 'kontrak:reminder-habis';

    /**
     * Deskripsi fungsional dari Artisan Command.
     *
     * @var string
     */
    protected $description = 'Kirim otomatis WhatsApp & Email pengingat masa kontrak sewa berakhir (H-14 dan H-7)';
```
- Arti: Mendefinisikan nama perintah `kontrak:reminder-habis` dan teks deskripsi yang merangkum dua kanal pengiriman (WhatsApp dan Email) beserta jadwal pengingat H-14 dan H-7.
- Fungsi: Didaftarkan ke daftar Artisan CLI dan dipanggil scheduler setiap hari pukul `08:00` WIB lewat `routes/console.php` baris 35.
- Kegunaan: Memberi penyewa cukup waktu untuk memutuskan perpanjangan sewa atau persiapan keluar kamar, sekaligus membantu pemilik kost memprediksi ketersediaan kamar dua minggu sebelumnya.
- Manfaat & Dampak: Mengubah `$signature` akan memutus jadwal di `routes/console.php`, sehingga penyewa tidak lagi menerima pengingat habis kontrak.

#### Baris 25-47: Injeksi `NotifikasiService`, eksekusi `prosesReminderHabisKontrak()`, dan penanganan error
```php
    /**
     * Eksekusi Command.
     */
    public function handle(NotifikasiService $notifikasiService): int
    {
        try {
            Log::info('Proses pengingat masa kontrak sewa berakhir dimulai.');
            $this->info('Memulai pengecekan masa kontrak...');

            $notifikasiService->prosesReminderHabisKontrak();

            Log::info('Proses pengingat masa kontrak sewa berakhir selesai.');
            $this->info('Pengecekan masa kontrak berhasil diselesaikan.');

            return Command::SUCCESS;
        } catch (\Exception $e) {
            Log::error('Gagal mengecek dan mengirim reminder kontrak berakhir: ' . $e->getMessage());
            $this->error('Gagal menjalankan pengingat kontrak berakhir: ' . $e->getMessage());

            return Command::FAILURE;
        }
    }
}
```
- Arti: Menerima instance `NotifikasiService`, menulis log awal, menjalankan `$notifikasiService->prosesReminderHabisKontrak()`, lalu menulis log selesai dan mengembalikan `Command::SUCCESS`; bila terjadi error, pesan ditulis ke log dan stderr lalu keluar dengan `Command::FAILURE`.
- Fungsi: Memicu pemindaian kontrak yang tanggal berakhirnya cocok dengan H-14 atau H-7 lalu mengirim pesan pengingat sesuai kanal yang aktif.
- Kegunaan: Menjaga komunikasi perpanjangan kontrak berjalan tepat waktu setiap pagi tanpa admin harus mengecek kalender kontrak satu per satu.
- Manfaat & Dampak: Seperti `ProsesKeterlambatanTagihan`, command ini tidak memakai pengaman tanggal di level CLI karena memang harus memeriksa kontrak setiap hari. Kalau operator menjalankan perintah ini manual dua kali di hari yang sama, anti-spam (supaya penyewa tidak menerima WA dobel) bergantung sepenuhnya pada pengecekan log di dalam `NotifikasiService::prosesReminderHabisKontrak()`.

**Catatan Baris Kritis**
- Baris 34: Pemanggilan `$notifikasiService->prosesReminderHabisKontrak()` memicu pengiriman ke layanan eksternal (WhatsApp gateway dan Email). Jika gateway WA sedang timeout atau melempar exception yang tidak ditangani per-penyewa di dalam service, blok `catch` baris 40 akan menghentikan proses dan bisa membuat sisa penyewa di antrean loop tidak terkirim pada hari itu.

## `app/Console/Commands/TruncateLogFile.php` (54 baris)

**Konteks File**
Command utilitas untuk mengosongkan isi file log di dalam `storage/logs` tanpa menghapus file fisiknya (sehingga kepemilikan file, permission Linux, dan file descriptor yang sedang dipegang proses tetap aman). Di `routes/console.php` baris 67-71, perintah ini dijadwalkan jalan mingguan (`->weekly()`) tanpa argumen sehingga otomatis mengosongkan `laravel.log`, namun admin juga bisa memanggilnya manual untuk nama file log lain seperti `php artisan log:truncate worker.log`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan import Command, File, serta Log
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Log;
```
- Arti: Memuat kelas induk `Command`, Facade `File` untuk operasi baca/tulis sistem berkas, dan Facade `Log`.
- Fungsi: `File::exists()` dan `File::put()` dipakai untuk memverifikasi keberadaan file lalu menimpanya dengan string kosong, sementara `Log` mencatat jejak bahwa file log baru saja dikosongkan.
- Kegunaan: Mencegah file `storage/logs/laravel.log` membengkak hingga ratusan megabyte dan menghabiskan kapasitas disk server.
- Manfaat & Dampak: Operasi `File::put($logPath, '')` jauh lebih aman dibanding menghapus file (`unlink`) di server Linux karena mempertahankan permission file yang sudah diatur untuk user web server (`www-data`).

#### Baris 9-24: Deklarasi command `log:truncate`, argumen `filename`, dan deskripsi
```php
class TruncateLogFile extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'log:truncate {filename=laravel.log : Nama file log di dalam storage/logs}';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Mengosongkan isi berkas log tanpa menghapus file fisiknya';
```
- Arti: Mendaftarkan perintah `php artisan log:truncate` dengan satu argumen opsional `filename` yang nilai bawaannya `'laravel.log'`.
- Fungsi: Membolehkan scheduler mingguan memanggil `log:truncate` tanpa argumen apa pun untuk mengosongkan log utama Laravel, sambil tetap memberi kebebasan bagi admin menentukan file log lain di direktori `storage/logs`.
- Kegunaan: Pemeliharaan rutin ukuran file log pada server dengan kapasitas disk terbatas (seperti VPS kecil atau shared hosting).
- Manfaat & Dampak: Memberi default `laravel.log` langsung di `$signature` menghilangkan kebutuhan pengecekan `?? 'laravel.log'` di dalam method `handle()`.

#### Baris 25-39: Sanitasi nama file dengan `basename()` dan proteksi path traversal lewat `realpath()`
```php
    /**
     * Execute the console command.
     */
    public function handle(): int
    {
        $filename = basename($this->argument('filename'));
        $logsDir = storage_path('logs');
        $logPath = $logsDir . DIRECTORY_SEPARATOR . $filename;

        try {
            if (!File::exists($logPath) || strpos(realpath($logPath) ?: '', realpath($logsDir) ?: '') !== 0) {
                $this->warn("Berkas log '{$filename}' tidak valid atau tidak ditemukan di direktori storage/logs.");
                return Command::FAILURE;
            }
```
- Arti: Mengambil nama berkas mentah dari argumen lalu membuang seluruh komponen direktori dengan `basename()`, menggabungkannya dengan path `storage/logs`, lalu memastikan file itu memang ada dan lokasi kanonis (`realpath`) berada di bawah direktori `storage/logs`; jika tidak lolos, cetak peringatan dan hentikan proses dengan `Command::FAILURE`.
- Fungsi: Dua lapis pertahanan terhadap serangan path traversal: pertama `basename('../../.env')` langsung memotongnya menjadi `'.env'`, dan kedua perbandingan `strpos(realpath($logPath), realpath($logsDir)) !== 0` memblokir symlink di dalam `storage/logs` yang mengarah ke file sensitif di luar folder log.
- Kegunaan: Mencegah kesalahan ketik atau penyalahgunaan argumen CLI yang tidak sengaja mengosongkan file penting aplikasi seperti `.env` atau `composer.json`.
- Manfaat & Dampak: Memakai `DIRECTORY_SEPARATOR` membuat kode portabel di Windows (XAMPP) maupun Linux (server produksi). Satu celah halus pada baris 35: `realpath($logsDir)` belum diberi akhiran `DIRECTORY_SEPARATOR`, jadi secara teoretis bila ada symlink menunjuk ke folder saudara yang prefiks namanya mirip (misalnya `storage/logs-backup/file.log`), `strpos` masih mengembalikan `0`. Selain itu, jika `laravel.log` sedang belum ada (misalnya baru selesai deploy bersih), command akan mengembalikan `Command::FAILURE` (exit code 1) setiap minggu sampai ada minimal satu baris log terbentuk.

#### Baris 40-54: Pengosongan isi file log, pencatatan info log baru, dan blok `try/catch`
```php
            File::put($logPath, '');
            $msg = "Berkas log '{$filename}' berhasil dikosongkan.";
            Log::info($msg);
            $this->info($msg);

            return Command::SUCCESS;
        } catch (\Exception $e) {
            $errorMsg = "Gagal mengosongkan berkas log '{$filename}': " . $e->getMessage();
            Log::error($errorMsg);
            $this->error($errorMsg);

            return Command::FAILURE;
        }
    }
}
```
- Arti: Menimpa isi file target dengan string kosong (`''`), menyusun pesan sukses, mencatatnya kembali lewat `Log::info($msg)` dan terminal, lalu keluar dengan `Command::SUCCESS`; bila penulisan gagal (misalnya terkendala permission file), error dicatat dan command keluar dengan `Command::FAILURE`.
- Fungsi: `File::put($logPath, '')` memotong ukuran file menjadi 0 byte, lalu baris 42 langsung menulis satu baris audit baru ke channel log default. Jadi khusus untuk `laravel.log`, hasil akhirnya bukan 0 byte kosong melompong, melainkan berisi satu baris pertama yang mencatat kapan terakhir kali log dikosongkan.
- Kegunaan: Menjaga disk tetap lega setiap minggu sambil tetap memberi petunjuk waktu truncate terakhir saat admin membuka `laravel.log` di hari berikutnya.
- Manfaat & Dampak: Jika pada server produksi file `storage/logs/laravel.log` dimiliki oleh `www-data` sementara cron jalan sebagai user lain tanpa izin tulis, `File::put` akan melempar exception dan tertangkap rapi di baris 46. Satu sisi lain yang perlu diingat: cron mingguan di `routes/console.php` tidak mengarsipkan (rotate/compress) log sebelum mengosongkannya, sehingga jejak error minggu sebelumnya akan hilang permanen saat pergantian minggu.

**Catatan Baris Kritis**
- Baris 30 dan 35: Sanitasi `basename()` bersama pengecekan `realpath()` mengamankan command dari path traversal, tetapi baris 35 akan lebih ketat lagi bila menambahkan `DIRECTORY_SEPARATOR` di akhir `realpath($logsDir)` (contoh: `rtrim(realpath($logsDir), DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR`) agar kebal terhadap symlink ke direktori berprefiks mirip.
- Baris 40: Pengosongan bersifat destruktif tanpa backup atau rotasi log. Jika terjadi insiden produksi pada Sabtu malam dan jadwal `->weekly()` mengeksekusi truncate pada Minggu pukul `00:00`, seluruh jejak error sebelum tengah malam akan terhapus.

## `app/Http/View/Composers/LayoutSettingComposer.php` (57 baris)

**Konteks File**
View Composer ini menyuntikkan 18 variabel konfigurasi situs (nomor WhatsApp admin, teks/ikon logo, konten hero, alamat, embed Google Maps, profil visi-misi, dan judul promo) secara otomatis ke tampilan Blade tanpa harus mengoper variabel-variabel itu dari setiap controller. Pendaftarannya dilakukan di `App\Providers\AppServiceProvider::registerViewComposers()` baris 113-129 untuk 9 pola view (`layouts.landing`, `layouts.navigation-landing`, `layouts.guest`, `layouts.navigation`, `layouts.app`, `layouts.admin-sidebar`, `landing.*`, `penyewa.*`, dan `auth.*`), sedangkan pembersihan cache internalnya dipanggil oleh `App\Observers\SettingObserver` baris 18 dan 39 setiap kali admin mengubah data pengaturan.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Namespace dan import model `Setting` serta `Illuminate\View\View`
```php
<?php

namespace App\Http\View\Composers;

use App\Models\Setting;
use Illuminate\View\View;
```
- Arti: Mendeklarasikan namespace `App\Http\View\Composers` lalu mengimpor model `Setting` dan kelas `View` milik Laravel.
- Fungsi: `Setting` menyediakan method statis `Setting::get()` dan `Setting::formatWhatsapp()`, sedangkan `View` dipakai sebagai type-hint parameter pada method `compose(View $view)`.
- Kegunaan: Menjadi jembatan antara tabel pengaturan (`settings`) di database/cache dengan seluruh template layout antarmuka.
- Manfaat & Dampak: Ketergantungan file ini hanya pada satu model `Setting` dan kelas `View`, sehingga mudah diuji terpisah tanpa perlu membangkitkan controller lengkap.

#### Baris 8-14: Deklarasi kelas dan properti cache statis `$cachedSettings`
```php
class LayoutSettingComposer
{
    /**
     * Cache internal untuk memastikan query Setting hanya berjalan 1x per request lifecycle.
     */
    private static ?array $cachedSettings = null;
```
- Arti: Menyimpan hasil rakitan array 18 setting pada properti statis bernilai awal `null` agar pemanggilan berulang dalam satu siklus HTTP request tidak merakit ulang seluruh nilai setting.
- Fungsi: Ketika satu halaman merender beberapa template yang sama-sama terdaftar di composer (misalnya `landing.index` yang membungkus `layouts.landing` dan `layouts.navigation-landing`), pemanggilan `compose()` pertama mengisi `self::$cachedSettings`, sementara pemanggilan kedua dan ketiga langsung memakai array yang sudah jadi di memori.
- Kegunaan: Menghemat pemanggilan berulang ke `Setting::get()` dan `Setting::formatWhatsapp()` pada halaman dengan banyak partial atau nested layout.
- Manfaat & Dampak: Pada runtime PHP-FPM biasa, memori statis otomatis bersih di akhir request. Namun pada pengujian PHPUnit/Pest (beberapa HTTP request berjalan dalam satu proses PHP) atau jika suatu saat proyek memakai Laravel Octane, properti statis ini akan mempertahankan data lama lintas request kecuali `resetCache()` dipanggil secara eksplisit.

#### Baris 15-48: Method `compose()` untuk memuat 18 konfigurasi tampilan dengan fallback berlapis dan menyuntikkannya ke view
```php
    /**
     * Inject data settings ke view layout.
     */
    public function compose(View $view): void
    {
        if (self::$cachedSettings === null) {
            $rawWa = Setting::get('contact_whatsapp') 
                ?? config('reservasi.admin_wa') 
                ?? config('settings.defaults.contact_whatsapp');

            self::$cachedSettings = [
                'waNumber' => Setting::formatWhatsapp((string) $rawWa),
                'logoText' => Setting::get('logo_text') ?: config('settings.defaults.logo_text', 'Asri Boarding House'),
                'logoIcon' => Setting::get('logo_icon') ?: config('settings.defaults.logo_icon', '🏡'),
                'heroTagline' => Setting::get('hero_tagline') ?: config('settings.defaults.hero_tagline', 'DIGITAL BOARDING HOUSE'),
                'heroTitle' => Setting::get('hero_title') ?: config('settings.defaults.hero_title', 'HUNIAN KOST EXCLUSIVE & MODERN'),
                'heroDescription' => Setting::get('hero_description') ?: config('settings.defaults.hero_description', 'Nikmati fasilitas sewa kamar kost eksklusif dengan sistem reservasi digital 24 jam.'),
                'heroImage' => Setting::get('hero_image') ?: config('settings.defaults.hero_image'),
                'contactAddress' => Setting::get('contact_address') ?: config('settings.defaults.contact_address', 'Jl. Maera Sari No.1/no.12, Tembalang, Kec. Tembalang, Kota Semarang, Jawa Tengah 50275'),
                'googleMapsEmbed' => Setting::get('google_maps_embed') ?: config('settings.defaults.google_maps_embed'),
                'aboutTitle' => Setting::get('about_title') ?: config('settings.defaults.about_title', 'Tentang Kami'),
                'aboutDescription' => Setting::get('about_description') ?: config('settings.defaults.about_description', 'Kost Asri Boarding House adalah hunian eksklusif modern yang didesain secara khusus untuk memenuhi kebutuhan tempat tinggal mahasiswa dan profesional muda di kawasan Semarang.'),
                'aboutVisi' => Setting::get('about_visi') ?: config('settings.defaults.about_visi', 'Menjadi pelopor hunian kost modern terintegrasi yang paling tepercaya.'),
                'aboutMisi1' => Setting::get('about_misi_1') ?: config('settings.defaults.about_misi_1', 'Menyediakan fasilitas kamar yang bersih, rapi, dan modern.'),
                'aboutMisi2' => Setting::get('about_misi_2') ?: config('settings.defaults.about_misi_2', 'Memberikan pelayanan reservasi digital yang cepat, transparan, dan aman.'),
                'aboutMisi3' => Setting::get('about_misi_3') ?: config('settings.defaults.about_misi_3', 'Menjaga keamanan dan ketertiban lingkungan tempat tinggal 24/7.'),
                'aboutMisi4' => Setting::get('about_misi_4') ?: config('settings.defaults.about_misi_4', 'Membangun suasana kekeluargaan yang hangat antapenyewa.'),
                'promoSectionTitle' => Setting::get('promo_section_title') ?: config('settings.defaults.promo_section_title', 'Paket Promo Spesial'),
                'promoSectionSubtitle' => Setting::get('promo_section_subtitle') ?: config('settings.defaults.promo_section_subtitle', 'Pilih paket sewa terbaik untuk hemat lebih banyak!'),
            ];
        }

        $view->with(self::$cachedSettings);
    }
```
- Arti: Bila cache statis masih kosong, blok ini mengambil nomor WhatsApp melalui tiga lapis fallback lalu menormalisasinya lewat `Setting::formatWhatsapp()`, kemudian merakit 17 variabel konten situs lain dengan operator Elvis (`?:`) yang jatuh ke `config/settings.php` dan string cadangan, sebelum akhirnya menyuntikkan seluruh array ke objek `$view` lewat `$view->with(...)`.
- Fungsi: Laravel otomatis memanggil `compose()` sesaat sebelum setiap view target dirender. Nomor WhatsApp memakai `??` (null coalescing) dari tabel `settings` -> `config('reservasi.admin_wa')` -> `config('settings.defaults.contact_whatsapp')`, sedangkan 17 item lain memakai `?:` sehingga string kosong (`''`) dari database pun tetap jatuh ke nilai default.
- Kegunaan: Memastikan semua teks branding, kontak WhatsApp, peta lokasi, dan visi-misi kost selalu tersedia sebagai variabel Blade (`$waNumber`, `$logoText`, `$heroTitle`, dan seterusnya) tanpa risiko tampilan kosong melompong saat instalasi baru belum memiliki baris di tabel `settings`.
- Manfaat & Dampak: Karena view composer ini menyasar `layouts.app`, `penyewa.*`, dan `auth.*` sekaligus, 18 key ini (termasuk teks visi-misi dan hero landing page) ikut dimuat bahkan ketika user membuka halaman login atau dashboard penyewa, walau biaya query-nya sudah diredam oleh cache 24 jam di `Setting::get()` dan cache statis di baris 13. Satu detail kecil di baris 41: string cadangan `aboutMisi4` mengandung salah ketik `'antapenyewa'` (kurang huruf `r` pada "antarpenyewa") yang akan tampil jika database dan config sama-sama kosong.

#### Baris 50-57: Method statis `resetCache()` untuk mereset cache internal saat testing dan perubahan data setting
```php
    /**
     * Reset cache internal (berguna saat Unit Testing).
     */
    public static function resetCache(): void
    {
        self::$cachedSettings = null;
    }
}
```
- Arti: Mengembalikan nilai `self::$cachedSettings` menjadi `null` sehingga pemanggilan `compose()` berikutnya terpaksa membaca data segar lagi dari `Setting::get()`.
- Fungsi: Dipanggil oleh `SettingObserver` tiap kali record `Setting` disimpan atau dihapus, dan juga bisa dipanggil di suite pengujian agar state statis dari satu skenario test tidak bocor ke test berikutnya.
- Kegunaan: Menjaga perubahan pengaturan yang baru disimpan admin (misalnya ganti nomor WhatsApp atau judul hero) langsung terlihat tanpa tertahan oleh array statis lama.
- Manfaat & Dampak: Bila method ini dihapus atau tidak dipanggil dari `SettingObserver`, pengujian feature yang mengubah setting lalu langsung memuat halaman landing di test yang sama akan melihat nilai lama dan gagal secara membingungkan.

**Catatan Baris Kritis**
- Baris 13 dan 20: Cache statis `private static ?array $cachedSettings` aman di PHP-FPM, tetapi akan menyimpan data basi lintas request jika aplikasi kelak dijalankan di atas server long-lived seperti Laravel Octane (kecuali `resetCache()` didaftarkan ke listener `RequestTerminated`).
- Baris 34: Nilai `googleMapsEmbed` datang dari tabel `settings` yang diisi admin dan biasanya dirender sebagai HTML/iframe di view. Pastikan sanitasi atau validasi URL embed dijaga ketat di sisi controller admin agar tidak menjadi celah Stored XSS apabila akun admin disusupi.

## `app/View/Components/AppLayout.php` (83 baris)

**Konteks File**
Kelas komponen Blade `<x-app-layout>` yang merender kerangka utama `resources/views/layouts/app.blade.php` untuk halaman pengguna yang sudah login, seperti `dashboard.blade.php`, `penyewa.blade.php`, `chat.blade.php`, dan `dashboard-pending.blade.php`. Tugas utamanya menentukan apakah header halaman perlu memakai gaya visual "brutalist" lewat variabel `$isBrutalistHeader` berdasarkan tiga aturan prioritas: override atribut komponen, pola nama rute aktif, atau status penyewa non-aktif.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace dan import model `User`, Facade `Auth`, `Component`, serta `View`
```php
<?php

namespace App\View\Components;

use App\Models\User;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\Component;
use Illuminate\View\View;
```
- Arti: Memuat kelas dasar `Component` dan `View` milik Blade, Facade `Auth` untuk memeriksa user yang sedang login, serta model `User` untuk anotasi PHPDoc tipe objek.
- Fungsi: Memberi komponen layout akses ke sesi autentikasi pengguna tanpa harus meminta setiap view mengoper objek `$user` secara manual ke tag `<x-app-layout>`.
- Kegunaan: Memungkinkan komponen layout mengambil keputusan tampilan berdasarkan identitas dan status keaktifan penyewa yang sedang membuka halaman.
- Manfaat & Dampak: Mengisolasi logika pemilihan gaya header di kelas komponen menjaga file Blade `layouts/app.blade.php` tetap bersih dari kueri model dan percabangan peran yang rumit.

#### Baris 10-25: Deklarasi kelas, konstanta `BRUTALIST_ROUTE_PATTERNS`, dan properti override `$brutalist`
```php
class AppLayout extends Component
{
    /**
     * Route patterns that mandate brutalist header styling.
     */
    public const BRUTALIST_ROUTE_PATTERNS = [
        'reservasi.*',
        'penyewa.*',
        'admin.*',
        'profile.*',
    ];

    /**
     * Explicit override for brutalist layout header.
     */
    public ?bool $brutalist;
```
- Arti: Mendefinisikan daftar 4 prefiks wildcard nama rute (`reservasi.*`, `penyewa.*`, `admin.*`, `profile.*`) yang secara otomatis memakai header brutalist, serta properti publik nullable boolean `$brutalist` untuk memaksa nyala/mati dari tag Blade.
- Fungsi: Konstanta publik ini menjadi daftar rujukan tunggal bagi method `shouldUseBrutalistHeader()` maupun unit test, sedangkan properti publik `$brutalist` otomatis terekspos ke template Blade dan dapat diisi lewat atribut `<x-app-layout :brutalist="true">` atau `:brutalist="false"`.
- Kegunaan: Menjaga konsistensi tampilan header khusus di seluruh area reservasi, portal penyewa, panel admin, dan profil pengguna.
- Manfaat & Dampak: Mengelompokkan wildcard rute dalam satu konstanta membuat penambahan modul baru (misalnya `pembayaran.*`) cukup dilakukan di satu baris ini.

#### Baris 27-43: Constructor penerimaan override boolean dan method `render()` ke view `layouts.app`
```php
    /**
     * Create a new component instance.
     */
    public function __construct(?bool $brutalist = null)
    {
        $this->brutalist = $brutalist;
    }

    /**
     * Get the view / contents that represents the component.
     */
    public function render(): View
    {
        return view('layouts.app', [
            'isBrutalistHeader' => $this->shouldUseBrutalistHeader(),
        ]);
    }
```
- Arti: Menerima argumen opsional `$brutalist` (bawaan `null` artinya serahkan keputusan ke deteksi otomatis) lalu merender view `layouts.app` sambil menyuntikkan boolean `$isBrutalistHeader` hasil evaluasi `shouldUseBrutalistHeader()`.
- Fungsi: Saat Blade menemukan `<x-app-layout>`, Laravel menginstansiasi kelas ini, mengoper atribut `brutalist` jika ditulis, lalu memanggil `render()` untuk menghasilkan tampilan layout final.
- Kegunaan: Membungkus konten slot halaman dengan header yang tepat sesuai konteks halaman dan status pengguna.
- Manfaat & Dampak: Parameter nullable `?bool = null` sangat pas karena membedakan tiga keadaan: `true` (paksa pakai brutalist), `false` (paksa matikan brutalist meski di rute `admin.*`), dan `null` (ikut aturan otomatis). Bila tipe default diubah jadi `false`, aturan deteksi rute dan penyewa non-aktif di bawahnya tidak akan pernah tercapai.

#### Baris 45-63: Logika prioritas 3 lapis pada `shouldUseBrutalistHeader()`
```php
    /**
     * Determine if the layout should use a brutalist header based on explicit override,
     * route pattern match, or active user session conditions (tenant role & active status).
     */
    public function shouldUseBrutalistHeader(): bool
    {
        // 1. Prioritize explicit boolean override if provided
        if (is_bool($this->brutalist)) {
            return $this->brutalist;
        }

        // 2. Check if current route matches brutalist route patterns
        if (request()->routeIs(self::BRUTALIST_ROUTE_PATTERNS)) {
            return true;
        }

        // 3. Fallback: check if active user is an inactive tenant
        return $this->isInactiveTenantUser();
    }
```
- Arti: Menentukan boolean header brutalist secara berurutan dengan short-circuit: cek dulu apakah `$this->brutalist` diisi boolean eksplisit; kalau masih `null`, cek apakah rute saat ini cocok dengan salah satu dari 4 pola di `BRUTALIST_ROUTE_PATTERNS`; kalau masih tidak cocok, jalankan pengecekan `isInactiveTenantUser()`.
- Fungsi: Urutan evaluasi ini mengutamakan keputusan paling murah secara komputasi lebih dulu: pengecekan properti di memori (`is_bool`), lalu pencocokan nama rute (`request()->routeIs`), dan baru di urutan terakhir mengakses user login dan relasi database-nya.
- Kegunaan: Halaman di rute netral seperti `/dashboard` atau halaman umum bagi user yang login tetap bisa menampilkan header brutalist jika yang membukanya adalah penyewa yang statusnya belum/tidak aktif (misalnya masih menunggu konfirmasi reservasi), sekaligus tetap memberi kebebasan penuh pada halaman tertentu untuk menimpa gaya lewat `:brutalist="false"`.
- Manfaat & Dampak: Short-circuit di langkah 1 dan 2 menghindari query relasi `$user->penyewa` yang tidak perlu pada seluruh rute `admin.*`, `penyewa.*`, `reservasi.*`, dan `profile.*`. Menukar urutan langkah 2 dan 3 akan menambah query ekstra pada hampir setiap halaman portal.

#### Baris 65-83: Helper privat `isInactiveTenantUser()` untuk mengecek penyewa non-aktif
```php
    /**
     * Determine if the authenticated user is a tenant with a non-active status.
     */
    private function isInactiveTenantUser(): bool
    {
        /** @var User|null $user */
        $user = Auth::user();

        if (! $user || $user->role !== 'penyewa') {
            return false;
        }

        // Check if penyewa relationship exists and status is not 'aktif'
        $penyewa = $user->penyewa;

        return ! $penyewa || $penyewa->status !== 'aktif';
    }
}
```
- Arti: Mengambil user yang sedang login lewat `Auth::user()`; jika tidak ada user login atau perannya bukan `'penyewa'`, langsung kembalikan `false`; sebaliknya, memuat relasi `$user->penyewa` lalu mengembalikan `true` bila record penyewa belum ada atau statusnya bukan `'aktif'` (diikuti baris kosong penutup file pada baris 83).
- Fungsi: Membedakan akun penyewa yang sudah menempati kamar secara aktif (`status === 'aktif'`) dari akun penyewa baru (yang baru daftar akun / menunggu persetujuan reservasi) atau eks penyewa (`nonaktif`/`keluar`).
- Kegunaan: Memberikan gaya header yang konsisten dengan alur reservasi/pending bagi penyewa non-aktif yang membuka halaman umum berbasis `<x-app-layout>`.
- Manfaat & Dampak: Pengecekan `! $penyewa || $penyewa->status !== 'aktif'` aman dari error null pointer karena memakai short-circuit OR saat akun penyewa belum memiliki baris di tabel `penyewa`. Satu hal operasional: baris 78 (`$user->penyewa`) memicu 1 query lazy-load ke tabel `penyewa` apabila relasi tersebut belum di-load oleh controller halaman yang bersangkutan.

**Catatan Baris Kritis**
- Baris 73 dan 80: String peran `'penyewa'` dan status `'aktif'` di-hardcode di sini. Jika suatu saat nilai enum/kolom status di tabel `penyewa` atau `users` berubah (misalnya jadi huruf besar atau konstanta baru), pengecekan header akan diam-diam selalu jatuh ke `true` atau `false` tanpa memunculkan error. Tidak ada jalur otorisasi akses di file ini karena komponen hanya mengatur gaya visual header.

## `app/View/Components/GuestLayout.php` (42 baris)

**Konteks File**
Kelas komponen Blade `<x-guest-layout>` yang membungkus halaman autentikasi dan halaman tamu terpusat melalui template `resources/views/layouts/guest.blade.php`. Komponen ini dipakai secara luas di 17 halaman auth (antara lain `login.blade.php`, `admin-login.blade.php`, `penyewa-login.blade.php`, `register.blade.php`, halaman lupa/reset password, `complete-profile.blade.php`, `confirm-password.blade.php`, dan `verify-email.blade.php`), dengan fitur pengaturan lebar container card melalui atribut `size`.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Namespace dan import `Component` serta `View`
```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;
```
- Arti: Membuka namespace `App\View\Components` dan mengimpor kelas dasar `Component` serta tipe balik `View`.
- Fungsi: Menyiapkan kerangka minimum kelas komponen Blade tanpa ketergantungan ke model, database, ataupun sesi user.
- Kegunaan: Menopang kerangka visual halaman tamu yang ringan dan cepat dirender.
- Manfaat & Dampak: Tidak adanya dependensi eksternal membuat komponen ini murni deterministik dan sangat cepat dieksekusi maupun diuji.

#### Baris 8-19: Deklarasi kelas, konstanta `ALLOWED_SIZES`, dan properti `$size`
```php
class GuestLayout extends Component
{
    /**
     * Standard layout container sizes supported by the UI design system.
     */
    public const ALLOWED_SIZES = ['sm', 'md', 'lg', 'xl', 'full'];

    /**
     * The layout container size (e.g., 'md', 'lg').
     */
    public string $size;
```
- Arti: Mendefinisikan daftar putih 5 ukuran container standar sistem desain (`'sm'`, `'md'`, `'lg'`, `'xl'`, `'full'`) dan properti publik string `$size` yang menampung ukuran terpilih.
- Fungsi: Konstanta `ALLOWED_SIZES` membatasi nilai `size` yang boleh mengalir ke template Blade `layouts/guest.blade.php` agar sesuai dengan mapping class lebar Tailwind CSS yang tersedia.
- Kegunaan: Memberi fleksibilitas lebar form auth (misalnya `<x-guest-layout>` default `'md'` untuk verifikasi email/konfirmasi password, dan `<x-guest-layout size="lg">` untuk form login dan registrasi yang lebih lebar).
- Manfaat & Dampak: Menaruh daftar ukuran di konstanta publik mempermudah sinkronisasi antara kelas PHP, view Blade, dan pengujian unit. Jika ukuran baru seperti `'2xl'` ditambahkan di `layouts/guest.blade.php` tanpa dimasukkan ke `ALLOWED_SIZES`, nilai `'2xl'` akan diam-diam ditolak dan dikembalikan ke `'md'`.

#### Baris 20-30: Constructor dengan normalisasi string dan whitelist ukuran container
```php
    /**
     * Create a new component instance with size validation fallback.
     */
    public function __construct(string $size = 'md')
    {
        $normalizedSize = strtolower(trim($size));

        $this->size = in_array($normalizedSize, self::ALLOWED_SIZES, true)
            ? $normalizedSize
            : 'md';
    }
```
- Arti: Menerima string `$size` dengan default `'md'`, memotong spasi tepi lalu mengubahnya menjadi huruf kecil (`strtolower(trim($size))`), kemudian memvalidasinya secara ketat (`strict = true`) terhadap `ALLOWED_SIZES`; jika tidak valid, langsung jatuh kembali ke `'md'`.
- Fungsi: Melakukan sanitasi dan fallback deterministik sehingga `<x-guest-layout size=" LG ">` tetap diterima sebagai `'lg'`, sementara input salah ketik seperti `<x-guest-layout size="besar">` tidak memecahkan tata letak halaman melainkan aman memakai `'md'`.
- Kegunaan: Menjaga kestabilan tampilan semua halaman autentikasi dari typo atribut di file Blade.
- Manfaat & Dampak: Validasi whitelist dengan perbandingan ketat (`true` pada argumen ketiga `in_array`) mencegah nilai aneh lolos ke template. Bila suatu hari atribut `$size` pernah diisi dari parameter query (walau saat ini semuanya statis di Blade), whitelist ini juga otomatis mencegah injeksi class CSS sembarangan.

#### Baris 32-42: Method `render()` untuk mengembalikan view `layouts.guest`
```php
    /**
     * Get the view / contents that represents the component.
     */
    public function render(): View
    {
        return view('layouts.guest', [
            'size' => $this->size,
        ]);
    }
}
```
- Arti: Mengembalikan view `resources/views/layouts/guest.blade.php` dengan meneruskan variabel `'size'` hasil validasi constructor (ditutup baris kosong akhir file pada baris 42).
- Fungsi: Menghubungkan kelas komponen dengan template Blade pembungkus form login/registrasi/reset password yang memakai `$size` untuk memilih class lebar Tailwind container-nya.
- Kegunaan: Merender seluruh halaman tamu dan autentikasi dengan lebar kartu yang rapi dan konsisten.
- Manfaat & Dampak: Mengoper `'size' => $this->size` secara eksplisit di array `view()` memperjelas kontrak variabel yang diterima `layouts.guest` meskipun properti `$size` sendiri sudah bersifat `public`.

**Catatan Baris Kritis**
- File ini murni komponen presentasi datar dengan validasi whitelist statis dan tidak menyentuh jalur keamanan, database, maupun sesi autentikasi kritis.
