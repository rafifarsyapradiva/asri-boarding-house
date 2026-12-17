[Kembali ke indeks master app/](../kode-app.md)

# Klaster 09: Controllers API dan Penyewa (`app/Http/Controllers/Api` & `app/Http/Controllers/Penyewa`)

Dokumen ini membedah 10 controller yang menangani lalu lintas API (webhook pembayaran Midtrans, penerbitan Snap Token, chat reservasi, dan chat tamu publik) serta seluruh portal penyewa (dashboard, reservasi, tagihan, keluhan, dan riwayat notifikasi). Fokus bedahan meliputi validasi kriptografi signature Midtrans, idempotensi webhook di bawah row lock, penjagaan anti-IDOR lewat Policy, hingga mekanisme hashing token chat tamu.

---

## `app/Http/Controllers/Api/MidtransCallbackController.php` (208 baris)

**Konteks File**
Controller ini berdiri sebagai penerima webhook server-to-server dari Midtrans khusus untuk pembayaran tagihan sewa bulanan (`Tagihan`). Endpoint-nya terdaftar di `routes/api.php` pada `POST /api/midtrans/callback` (`api.midtrans.callback`) di balik middleware `VerifyMidtransSignature`, dan URL-nya juga dikirim lewat header `X-Override-Notification` oleh `MidtransService::createSnapToken()`. Saat pembayaran dinyatakan lunas, controller ini memperbarui tabel `tagihan`, menyimpan log di tabel `pembayaran`, lalu melempar event `App\Events\PembayaranBerhasil`.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, import, dan deklarasi class
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

class MidtransCallbackController extends Controller
{
```
- Arti: Mendefinisikan class `MidtransCallbackController` di bawah namespace `App\Http\Controllers\Api` serta mengimpor model Eloquent (`Tagihan`, `Pembayaran`), tipe HTTP Laravel (`Request`, `JsonResponse`), dan facade `DB` serta `Log`.
- Fungsi: Menyiapkan dependensi agar class bisa mengakses transaksi database, mencatat peringatan atau error ke file log, dan mengembalikan respons JSON standar HTTP.
- Kegunaan: Menjadi titik masuk khusus untuk webhook pembayaran tagihan rutin bulanan, terpisah dari webhook reservasi kamar baru supaya aturan bisnis keduanya tidak bercampur.
- Manfaat & Dampak: Pemisahan namespace `Api` memudahkan penataan route stateless yang tidak memakai sesi login maupun CSRF token. Jika import `DB` atau `Log` terhapus, seluruh proses transaksi atomik dan pencatatan audit kegagalan akan langsung melempar fatal error `Class not found`.

#### Baris 15-40: Signature method handle dan verifikasi SHA-512 anti timing attack
```php
    /**
     * Menangani webhook callback server-to-server dari Midtrans.
     */
    public function handle(Request $request): JsonResponse
    {
        $orderId = (string) $request->input('order_id');
        $statusCode = (string) $request->input('status_code');
        $grossAmount = $request->input('gross_amount');
        $serverKey = (string) config('midtrans.server_key');
        $signatureKey = (string) $request->input('signature_key');

        $grossAmountFormatted = is_numeric($grossAmount)
            ? number_format((float)$grossAmount, 2, '.', '')
            : $grossAmount;

        $validSignature1 = hash("sha512", $orderId . $statusCode . $grossAmountFormatted . $serverKey);
        $validSignature2 = hash("sha512", $orderId . $statusCode . $grossAmount . $serverKey);

        // Validasi keaslian callback via Signature Key Midtrans (SHA512 dengan perlindungan Timing Attack)
        if (!hash_equals($validSignature1, $signatureKey) && !hash_equals($validSignature2, $signatureKey)) {
            Log::warning('Midtrans callback invalid signature key attempt', [
                'order_id' => $orderId,
                'ip' => $request->ip(),
            ]);
            return response()->json(['message' => 'Invalid signature key'], 403);
        }
```
- Arti: Membaca empat komponen utama dari payload JSON Midtrans (`order_id`, `status_code`, `gross_amount`, `signature_key`), menggabungkannya dengan `midtrans.server_key` milik server, lalu menghitung hash SHA-512 dan membandingkannya dengan `hash_equals()`.
- Fungsi: Memverifikasi secara kriptografis bahwa request benar-benar berasal dari server Midtrans dan isinya tidak diubah di tengah jalan. Dua variasi hash dihitung sekaligus (`$validSignature1` memakai format dua angka desimal seperti `"1500000.00"`, sedangkan `$validSignature2` memakai nilai mentah) untuk mengakomodasi perbedaan format angka di webhook Midtrans atau simulasi pengujian.
- Kegunaan: Mencegah penyerang memalsukan request POST ke `/api/midtrans/callback` agar tagihan berubah jadi lunas tanpa transfer uang sepeser pun. Meski rute ini sudah dibungkus middleware `VerifyMidtransSignature`, validasi ulang di dalam controller bertindak sebagai lapisan pertahanan kedua (defense in depth) seandainya rute suatu saat dipanggil atau diuji langsung tanpa middleware.
- Manfaat & Dampak: Pemakaian `hash_equals()` menjaga waktu eksekusi perbandingan tetap konstan sehingga celah timing attack tertutup, dan casting `(string)` mencegah error tipe data bila payload dikirim sebagai `null` atau array. Kalau blok ini dihapus atau diganti dengan operator `!==`, endpoint pembayaran terbuka lebar terhadap spoofing dan serangan pengukuran waktu komputasi hash.

#### Baris 42-45: Penanganan ping Test Notification URL dari dashboard Midtrans
```php
        // Tangani ping testing dari dashboard Midtrans (Test Notification URL)
        if (str_starts_with($orderId, 'payment_notif_test_') || str_starts_with($orderId, 'test_') || str_contains($orderId, 'notif_test')) {
            return response()->json(['message' => 'Test notification received successfully'], 200);
        }
```
- Arti: Mengecek apakah `$orderId` diawali `payment_notif_test_`, diawali `test_`, atau mengandung kata `notif_test`; jika cocok, langsung membalas HTTP 200.
- Fungsi: Menjawab request ping uji coba dari tombol "Test Notification URL" di dashboard Midtrans tanpa mencari data di tabel `tagihan`.
- Kegunaan: Membantu admin atau developer memverifikasi konektivitas URL webhook di portal Midtrans tanpa memicu error 404 atau mengotori tabel pembayaran.
- Manfaat & Dampak: Di alur produksi, ping test sebenarnya sudah dicegat lebih dulu oleh middleware `VerifyMidtransSignature` sebelum mencapai controller (karena dummy signature Midtrans tidak cocok dengan server key aplikasi). Namun adanya blok ini di controller tetap berguna saat unit test memanggil method `handle()` langsung dengan signature buatan sendiri yang valid. Perhatikan agar pola penamaan `order_id` tagihan asli (misalnya `TGH-...`) tidak pernah mengandung substring `notif_test` atau prefix `test_`, sebab kalau sampai cocok maka pembayaran asli akan diabaikan begitu saja dengan status 200.

#### Baris 47-53: Fast-path idempotency check sebelum lock database
```php
        $transactionId = $request->input('transaction_id');

        // Fast-path IDEMPOTENCY CHECK (tanpa lock, untuk request biasa/lambat)
        $existingPembayaran = Pembayaran::where('transaction_id', $transactionId)->first();
        if ($existingPembayaran && in_array($existingPembayaran->status_midtrans, ['settlement', 'capture'])) {
            return response()->json(['message' => 'Already processed'], 200);
        }
```
- Arti: Mengambil `transaction_id` dari payload lalu mengecek ke tabel `pembayaran` apakah transaksi tersebut sudah tercatat dengan status `settlement` atau `capture`.
- Fungsi: Menghentikan pemrosesan lebih awal dengan kode 200 tanpa membuka transaksi database atau mengunci baris jika webhook duplikat datang secara berurutan (tidak bersamaan).
- Kegunaan: Midtrans menerapkan kebijakan retry webhook otomatis apabila respons server dianggap lambat atau sempat putus koneksi, sehingga satu transaksi yang sudah lunas bisa dikirim ulang beberapa kali.
- Manfaat & Dampak: Menghemat beban lock MySQL saat menangani webhook ulangan. Kode HTTP 200 wajib dikembalikan di sini agar Midtrans tahu notifikasi sudah diterima dan berhenti mengirim ulang; mengembalikan 4xx atau 5xx justru memancing Midtrans melakukan retry terus-menerus.

#### Baris 55-68: Ekstraksi timestamp token Snap, parsing baseOrderId, dan pencarian tagihan
```php
        // Ekstrak timestamp pembuatan token Snap dari order_id (misal: TGH-123-202607-1721445700)
        $timestamp = null;
        if (preg_match('/-(\d{10,})$/', $orderId, $matches)) {
            $timestamp = (int)$matches[1];
        }

        // Gunakan regex untuk menghapus suffix timestamp dinamis (10 digit numerik) di akhir order_id
        $baseOrderId = preg_replace('/-\d{10,}$/', '', $orderId);
        $tagihan = Tagihan::where('order_id', $baseOrderId)->first();

        if (!$tagihan) {
            Log::warning('Midtrans callback tagihan not found', ['order_id' => $orderId, 'base_order_id' => $baseOrderId]);
            return response()->json(['message' => 'Tagihan not found'], 404);
        }
```
- Arti: Memisahkan angka Unix timestamp minimal 10 digit di bagian paling belakang `$orderId`, menyimpannya ke `$timestamp`, lalu membuang akhiran `-<timestamp>` tersebut untuk mendapatkan `$baseOrderId` yang dicocokkan ke kolom `tagihan.order_id`.
- Fungsi: Menemukan record `Tagihan` asli di database walaupun `MidtransService::createSnapToken()` menempelkan `-` plus `time()` di ujung `order_id` setiap kali token Snap dibuat ulang.
- Kegunaan: Di Midtrans, satu `order_id` tidak boleh dipakai ulang untuk transaksi baru, sehingga aplikasi menambahkan suffix timestamp dinamis agar penyewa bisa mencoba bayar ulang kalau sesi sebelumnya kedaluwarsa. Nilai `$timestamp` sendiri nanti dipakai untuk mengecek kapan token dibuat saat verifikasi waiving denda.
- Manfaat & Dampak: Jika regex ini salah atau dihapus, pencarian `Tagihan::where('order_id', ...)` akan selalu gagal menemukan baris tagihan karena di database tidak ada suffix timestamp-nya, mengakibatkan semua pembayaran sah tertolak 404 dan penyewa terlanjur keluar uang tapi status tagihannya tetap belum lunas.

#### Baris 70-82: Pemetaan transaction_status Midtrans ke status internal tagihan
```php
        $transactionStatus = $request->input('transaction_status');

        // Mappings status Midtrans ke status tagihan kost Asri Boarding House
        $statusMap = [
            'capture' => 'lunas',
            'settlement' => 'lunas',
            'pending' => 'pending',
            'deny' => 'gagal',
            'expire' => 'pending',
            'cancel' => 'pending',
        ];

        $tagihanStatus = $statusMap[$transactionStatus] ?? 'pending';
```
- Arti: Menerjemahkan istilah status bawaan Midtrans ke kosakata status kolom `tagihan.status` milik Asri Boarding House, dengan nilai bawaan `'pending'` jika status tidak dikenal.
- Fungsi: Mengubah `capture` dan `settlement` menjadi `'lunas'`, `deny` menjadi `'gagal'`, sedangkan `pending`, `expire`, dan `cancel` dipetakan kembali ke `'pending'`.
- Kegunaan: Menjaga agar tagihan bulanan yang sesi VA atau QRIS-nya kedaluwarsa (`expire`) atau dibatalkan (`cancel`) tetap bisa dibayar ulang oleh penyewa dengan Snap Token baru, tidak langsung dimatikan permanen.
- Manfaat & Dampak: Pemetaan ini menjaga konsistensi nilai enum di database dan tampilan Blade. Kalau `expire` dipetakan ke `'kadaluarsa'` atau `'batal'`, penyewa tidak akan bisa memicu ulang tombol bayar pada tagihan bulanan yang masih menjadi kewajibannya.

#### Baris 84-103: Transaksi DB dengan row lock pesimistik dan idempotency check berlapis
```php
        $result = DB::transaction(function () use ($tagihan, $tagihanStatus, $grossAmount, $request, $timestamp, $transactionId, $transactionStatus) {
            // Lock data menggunakan lockForUpdate untuk mengantisipasi race condition
            $lockedTagihan = Tagihan::where('id', $tagihan->id)->lockForUpdate()->first();

            if (!$lockedTagihan) {
                return ['status' => 404, 'message' => 'Tagihan not found'];
            }

            // IDEMPOTENCY LOCK: Cek pembayaran di bawah protection lock pesimistik
            $lockedPembayaran = Pembayaran::where('transaction_id', $transactionId)
                ->lockForUpdate()
                ->first();

            if ($lockedPembayaran && in_array($lockedPembayaran->status_midtrans, ['settlement', 'capture'])) {
                return ['status' => 200, 'message' => 'Already processed'];
            }

            if ($lockedTagihan->status === 'lunas') {
                return ['status' => 200, 'message' => 'Already processed'];
            }
```
- Arti: Memulai transaksi database atomik, mengunci baris `tagihan` dan baris `pembayaran` dengan `SELECT ... FOR UPDATE`, lalu memeriksa ulang apakah pembayaran atau tagihan sudah berstatus selesai.
- Fungsi: Memaksa request webhook yang datang persis di milidetik yang sama (concurrent requests) untuk antre satu per satu. Request kedua baru akan membaca data setelah request pertama selesai commit, sehingga cek `$lockedTagihan->status === 'lunas'` langsung mendeteksi bahwa tagihan sudah diproses.
- Kegunaan: Menutup celah race condition yang tidak bisa ditangani oleh fast-path check di baris 50-53, misalnya ketika Midtrans menembak dua callback paralel atau saat admin mengonfirmasi bayar tunai di detik yang sama dengan webhook masuk.
- Manfaat & Dampak: Mencegah duplikasi pencatatan pembayaran dan mencegah event `PembayaranBerhasil` (beserta notifikasi WA/Email) terkirim dua kali ke penyewa. Tanpa `lockForUpdate()`, dua worker PHP bisa sama-sama lolos pengecekan `status !== 'lunas'` dan menimpa data satu sama lain.

#### Baris 105-139: Validasi nominal finansial gross_amount dan aturan waiving denda terbatas
```php
            // VALIDASI KEAMANAN FINANSIAL DI DALAM TRANSAKSI
            if ((int) $grossAmount !== (int) $lockedTagihan->nominal_total) {
                // Skenario Waiving Denda: Jika grossAmount sama dengan nominal_pokok dan ada denda,
                // hapus denda secara otomatis agar pembayaran Midtrans Snap yang terlanjur terbit tetap sukses.
                // KEAMANAN KRITIS: Hanya ijinkan waiving jika token dibuat pada bulan/periode kalender yang sama dengan saat ini.
                $tokenCreatedMonth = $timestamp ? (int)date('n', $timestamp) : null;
                $tokenCreatedYear = $timestamp ? (int)date('Y', $timestamp) : null;
                
                $isSameMonth = $tokenCreatedMonth && $tokenCreatedYear &&
                    ($tokenCreatedMonth === (int)date('n') && $tokenCreatedYear === (int)date('Y'));

                if ($lockedTagihan->nominal_denda > 0 && 
                    (int) $grossAmount === (int) $lockedTagihan->nominal_pokok && 
                    $isSameMonth) {
                    
                    Log::info('Midtrans callback matching nominal_pokok. Waiving denda since it was applied after snap token generation within the same month.', [
                        'tagihan_id' => $lockedTagihan->id,
                        'gross_amount' => $grossAmount,
                        'original_denda' => $lockedTagihan->nominal_denda
                    ]);
                    $lockedTagihan->update([
                        'nominal_denda' => 0,
                        'nominal_total' => $lockedTagihan->nominal_pokok,
                    ]);
                } else {
                    Log::error('Midtrans callback gross_amount mismatch with tagihan nominal_total inside transaction', [
                        'order_id' => $request->input('order_id'),
                        'received_gross_amount' => $grossAmount,
                        'expected_nominal_total' => $lockedTagihan->nominal_total,
                        'token_time' => $timestamp ? date('Y-m-d H:i:s', $timestamp) : 'N/A',
                        'is_same_month' => $isSameMonth ? 'Yes' : 'No',
                    ]);
                    return ['status' => 400, 'message' => 'Gross amount mismatch'];
                }
            }
```
- Arti: Membandingkan nilai integer `gross_amount` dari Midtrans dengan `nominal_total` terbaru di baris tagihan yang sedang dikunci. Jika beda, sistem memberi satu pengecualian sempit (waiving denda) selama nominal bayar persis sama dengan `nominal_pokok`, tagihan memang punya `nominal_denda > 0`, dan `$timestamp` token berasal dari bulan serta tahun kalender yang sama dengan hari ini. Di luar kondisi itu, callback ditolak dengan HTTP 400.
- Fungsi: Melindungi integritas pembukuan agar pembayaran yang kurang bayar (underpayment) tidak pernah melunasi tagihan, sekaligus mencegah bug operasional ketika cron denda berjalan tepat di antara waktu penyewa membuka popup Snap dan waktu ia menyelesaikan transfer di mobile banking.
- Kegunaan: Mengakomodasi skenario nyata di Asri Boarding House: penyewa meng-klik bayar sebelum cron keterlambatan menambahkan denda, sehingga nominal VA yang terbit di Midtrans sebesar `nominal_pokok`. Begitu transfer selesai beberapa jam kemudian di bulan yang sama, denda otomatis dihapus (`nominal_denda => 0`) agar status lunas tetap cocok dengan uang yang masuk.
- Manfaat & Dampak: Pembatasan `$isSameMonth` menutup celah eksploitasi di mana penyewa sengaja menyimpan Snap Token lama dari bulan sebelumnya untuk menghindari denda lintas bulan. Pengecekan dilakukan di dalam `DB::transaction` setelah `lockForUpdate()` agar pembacaan `nominal_total` dan `nominal_denda` bebas dari race condition terhadap cron denda.

#### Baris 141-151: Proteksi status regression dan pembaruan status tagihan
```php
            // Mencegah Status Regression: Jangan menurunkan status dari 'terlambat' kembali ke 'pending'
            $newStatus = $tagihanStatus;
            if ($lockedTagihan->status === 'terlambat' && $tagihanStatus === 'pending') {
                $newStatus = 'terlambat';
            }

            // Update status tagihan
            $lockedTagihan->update([
                'status' => $newStatus,
                'metode_pembayaran' => 'midtrans',
            ]);
```
- Arti: Menentukan `$newStatus` sebelum menyimpan ke tabel `tagihan`, dengan aturan bahwa tagihan yang sudah berstatus `'terlambat'` tidak boleh turun kembali menjadi `'pending'`, lalu menulis status baru beserta `metode_pembayaran => 'midtrans'`.
- Fungsi: Mempertahankan status keterlambatan tagihan ketika penyewa hanya baru membuka metode bayar (Midtrans mengirim webhook `pending`) atau membiarkan VA kedaluwarsa (`expire` yang dipetakan ke `pending`).
- Kegunaan: Menjaga akurasi penagihan dan cron denda bulanan agar tagihan terlambat tidak "seolah-olah" jadi normal kembali hanya karena penyewa klik tombol bayar lalu membatalkannya.
- Manfaat & Dampak: Jika tiga baris pelindung ini dihilangkan, penyewa yang telat bayar bisa memancing webhook `pending` atau `cancel` untuk menghapus status `'terlambat'` pada dashboard dan laporan tunggakan admin.

#### Baris 153-176: Parsing detail metode pembayaran, updateOrCreate pembayaran, dan pemicuan event
```php
            // Ekstrak bank & va_number jika ada
            [$bank, $vaNumber] = $this->parsePaymentDetails($request);

            // Simpan / update record pembayaran
            $pembayaran = Pembayaran::updateOrCreate([
                'transaction_id' => $transactionId,
            ], [
                'tagihan_id' => $lockedTagihan->id,
                'payment_type' => $request->input('payment_type'),
                'bank' => $bank,
                'va_number' => $vaNumber,
                'nominal' => $grossAmount,
                'status_midtrans' => $transactionStatus,
                'signature_key' => $request->input('signature_key'),
                'response_json' => $request->all(),
                'tanggal_bayar' => $request->input('settlement_time') ?? $request->input('transaction_time'),
            ]);

            if ($tagihanStatus === 'lunas') {
                event(new \App\Events\PembayaranBerhasil($pembayaran));
            }

            return ['status' => 200, 'message' => 'Callback handled successfully'];
        });
```
- Arti: Memanggil helper privat `parsePaymentDetails()` untuk mengambil nama bank dan nomor VA, menyimpan atau memperbarui baris `Pembayaran` berdasar kunci unik `transaction_id`, menyimpan salinan penuh payload JSON untuk jejak audit, lalu menembakkan event `PembayaranBerhasil` bila status akhirnya `'lunas'`.
- Fungsi: Mengonsolidasikan satu baris riwayat pembayaran per `transaction_id` (misalnya berubah dari `pending` ke `settlement` pada baris yang sama, bukan membuat dua baris terpisah) dan memicu listener pasca-bayar (seperti pengiriman notifikasi kuitansi ke penyewa).
- Kegunaan: Data `$pembayaran` yang tersimpan dipakai langsung pada halaman detail tagihan, riwayat pembayaran, dan pencetakan nota PDF oleh `Penyewa\TagihanController::cetakNota()`.
- Manfaat & Dampak: Menyimpan `response_json` secara utuh sangat membantu investigasi jika suatu saat terjadi sengketa pembayaran dengan payment gateway. Namun ada satu hal yang patut dicermati: `event(new PembayaranBerhasil($pembayaran))` dipanggil masih di dalam closure `DB::transaction`. Jika listener di belakangnya berjalan secara asynchronous (antrean queue) sebelum commit selesai, worker queue berisiko membaca data lama kecuali listener mengimplementasikan `ShouldHandleEventsAfterCommit` atau konfigurasi `after_commit` diaktifkan.

#### Baris 178-179: Pengembalian respons JSON ke server Midtrans
```php
        return response()->json(['message' => $result['message']], $result['status']);
    }
```
- Arti: Membungkus pesan dan kode HTTP yang dikembalikan dari closure `DB::transaction` menjadi objek `JsonResponse`.
- Fungsi: Mengirim sinyal akhir ke server Midtrans (`200` jika beres atau sudah diproses, `400` jika nominal tidak cocok, `404` jika tagihan hilang).
- Kegunaan: Memisahkan pengembalian array dari dalam transaksi database dengan pembentukan respons HTTP di luar transaksi.
- Manfaat & Dampak: Menjamin respons baru dikirim setelah transaksi database benar-benar selesai di-commit (atau di-rollback jika terjadi exception).

#### Baris 181-208: Helper privat parsePaymentDetails untuk normalisasi bank dan nomor VA
```php
    /**
     * Helper privat untuk mengekstrak informasi Bank dan VA Number dari Request Midtrans.
     */
    private function parsePaymentDetails(Request $request): array
    {
        if ($request->has('va_numbers') && is_array($request->input('va_numbers')) && !empty($request->input('va_numbers'))) {
            $vaNumbers = $request->input('va_numbers');
            return [
                $vaNumbers[0]['bank'] ?? null,
                $vaNumbers[0]['va_number'] ?? null,
            ];
        }

        if ($request->has('permata_va_number')) {
            return ['permata', $request->input('permata_va_number')];
        }

        if ($request->input('payment_type') === 'echannel') {
            return ['mandiri', $request->input('bill_key')];
        }

        if ($request->input('payment_type') === 'cstore') {
            return [$request->input('store') ?? 'cstore', $request->input('payment_code')];
        }

        return [$request->input('payment_type'), null];
    }
}
```
- Arti: Memeriksa struktur payload khas tiap kanal pembayaran Midtrans dan mengembalikannya dalam format seragam 2 elemen: `[$bank, $vaNumber]`.
- Fungsi: Menangani empat format berbeda milik Midtrans: array `va_numbers` (BCA, BNI, BRI, CIMB), field khusus `permata_va_number` (Bank Permata), `echannel` dengan `bill_key` (Mandiri Bill Payment), `cstore` dengan `store` dan `payment_code` (Alfamart/Indomaret), serta fallback ke `payment_type` untuk e-wallet seperti GoPay/QRIS/ShopeePay.
- Kegunaan: Menyajikan nama kanal bayar dan nomor referensi pembayaran yang rapi di nota cetak maupun riwayat pembayaran admin dan penyewa.
- Manfaat & Dampak: Tanpa normalisasi ini, informasi VA Mandiri, Permata, dan gerai retail akan kosong di kolom `bank` dan `va_number` karena struktur JSON Midtrans memang berbeda-beda antar bank.

**Catatan Baris Kritis**
- Baris 26-40: Inti pertahanan anti-spoofing webhook memakai SHA-512 dan `hash_equals()`. Perubahan kecil pada urutan konkatenasi (`order_id . status_code . gross_amount . server_key`) akan membuat semua webhook valid dari Midtrans ditolak dengan 403.
- Baris 43-45: Pencocokan substring `str_contains($orderId, 'notif_test')` dan prefix `test_` mengembalikan 200 tanpa memproses transaksi. Pastikan generator `order_id` tagihan tidak pernah memakai kata tersebut.
- Baris 57-62: Regex `/-(\d{10,})$/` mengasumsikan `order_id` asli di tabel `tagihan` tidak pernah diakhiri tanda minus diikuti 10 digit angka atau lebih. Jika format `order_id` di `Tagihan` diubah mengikuti pola tersebut, `$baseOrderId` akan terpotong salah.
- Baris 86-103: `lockForUpdate()` wajib dipertahankan berpasangan di dalam `DB::transaction` untuk menjaga idempotensi saat ada concurrent webhook; jangan pernah memindahkan cek `$lockedTagihan->status === 'lunas'` keluar dari lock.
- Baris 106-138: Logika waiving denda sangat sensitif secara finansial. Pengecekan `(int) $grossAmount === (int) $lockedTagihan->nominal_pokok` dan `$isSameMonth` harus tetap ketat agar tidak bisa disalahgunakan untuk menghindari denda lintas bulan.
- Baris 171-173: `event(new PembayaranBerhasil($pembayaran))` dipicu sebelum transaksi selesai commit; hati-hati bila listener diubah menjadi queued job tanpa `afterCommit`.

---

## `app/Http/Controllers/Api/MidtransReservasiCallbackController.php` (131 baris)

**Konteks File**
Controller ini khusus menangani webhook Midtrans untuk transaksi reservasi kamar oleh calon penyewa (`Reservasi`), baik skema DP maupun pelunasan penuh (Full Payment). Rutenya terdaftar di `routes/api.php` sebagai `POST /api/midtrans/callback-reservasi` (`api.midtrans.callback-reservasi`) di bawah middleware `VerifyMidtransSignature`, dan ditargetkan lewat header `X-Override-Notification` dari `MidtransService::createSnapTokenReservasi()`. Saat pembayaran berhasil tanpa bentrok jadwal, controller memperbarui status reservasi dan melempar event `App\Events\ReservasiDibayar`.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace, import, dan deklarasi class
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Reservasi;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;

class MidtransReservasiCallbackController extends Controller
{
```
- Arti: Mendeklarasikan `MidtransReservasiCallbackController` di namespace `App\Http\Controllers\Api` dengan import model `Reservasi`, `Request`, dan facade `DB`.
- Fungsi: Menyiapkan kerangka controller webhook untuk siklus hidup reservasi kamar baru.
- Kegunaan: Memisahkan alur pemesanan kamar awal (yang punya aturan DP, retry `order_id`, dan proteksi double-booking kamar) dari alur tagihan bulanan penghuni aktif.
- Manfaat & Dampak: Pemisahan ini membuat aturan bisnis kedua jenis transaksi mudah dirawat tanpa saling mengganggu. Perhatikan bahwa facade `Log` tidak di-import di atas, melainkan dipanggil dengan nama penuh `\Illuminate\Support\Facades\Log` di dalam method.

#### Baris 12-37: Method handle dan verifikasi Signature Key SHA-512
```php
    /**
     * Handle the server-to-server webhook callback from Midtrans.
     */
    public function handle(Request $request)
    {
        $orderId = (string) $request->input('order_id');
        $statusCode = (string) $request->input('status_code');
        $grossAmount = $request->input('gross_amount');
        $serverKey = (string) config('midtrans.server_key');
        $signatureKey = (string) $request->input('signature_key');

        $grossAmountFormatted = is_numeric($grossAmount)
            ? number_format((float)$grossAmount, 2, '.', '')
            : $grossAmount;

        $validSignature1 = hash("sha512", $orderId . $statusCode . $grossAmountFormatted . $serverKey);
        $validSignature2 = hash("sha512", $orderId . $statusCode . $grossAmount . $serverKey);

        // Validasi keaslian callback via Signature Key Midtrans (SHA512 dengan perlindungan Timing Attack)
        if (!hash_equals($validSignature1, $signatureKey) && !hash_equals($validSignature2, $signatureKey)) {
            \Illuminate\Support\Facades\Log::warning('Midtrans reservasi callback invalid signature key attempt', [
                'order_id' => $orderId,
                'ip' => $request->ip(),
            ]);
            return response()->json(['message' => 'Invalid signature key'], 403);
        }
```
- Arti: Membentuk dua kandidat tanda tangan SHA-512 (dengan format desimal 2 digit dan nilai mentah `gross_amount`), lalu mencocokkannya terhadap `signature_key` kiriman request memakai `hash_equals()`.
- Fungsi: Menolak langsung setiap request dengan tanda tangan tidak cocok menggunakan kode HTTP 403 dan mencatat alamat IP serta `order_id` ke log peringatan.
- Kegunaan: Menjaga agar tidak ada pihak luar yang bisa mengubah status reservasi kamar dari `pending` menjadi `dp` atau `lunas` tanpa benar-benar membayar melalui Midtrans. Sama seperti `MidtransCallbackController`, validasi ini menjadi pertahanan lapis kedua di belakang middleware `VerifyMidtransSignature`.
- Manfaat & Dampak: Konsisten tahan terhadap timing attack dan melindungi endpoint walaupun suatu saat middleware tidak sengaja terlepas dari definisi route.

#### Baris 39-46: Pengambilan field transaksi dan bypass Test Notification URL
```php
        $transactionStatus = $request->input('transaction_status');
        $paymentType = $request->input('payment_type');
        $transactionId = $request->input('transaction_id');

        // Tangani ping testing dari dashboard Midtrans (Test Notification URL)
        if (str_starts_with($orderId, 'payment_notif_test_') || str_starts_with($orderId, 'test_') || str_contains($orderId, 'notif_test')) {
            return response()->json(['message' => 'Test notification received successfully'], 200);
        }
```
- Arti: Mengekstrak `transaction_status`, `payment_type`, dan `transaction_id` dari payload, lalu mencegat ping testing dari dashboard Midtrans agar langsung mendapat HTTP 200.
- Fungsi: Mempersiapkan data transaksi yang akan dipakai di dalam closure transaksi sekaligus mengembalikan jawaban sukses untuk tes koneksi webhook.
- Kegunaan: Mempermudah pengecekan konfigurasi URL notifikasi di dashboard Midtrans.
- Manfaat & Dampak: Catatan kecil dari pemeriksaan kode: variabel `$paymentType` di baris 40 diteruskan ke `use (...)` pada baris 49, tetapi sebenarnya tidak pernah dipakai lagi di dalam closure karena kolom `metode_pembayaran` selalu diisi konstanta `'midtrans'`. Ini tidak memicu bug, hanya variabel yang tidak terpakai.

#### Baris 48-61: Transaksi DB, row lock Reservasi, dan fallback regex RSV-{id}
```php
        // Logika Database Transaction dengan Row Lock
        $result = DB::transaction(function () use ($orderId, $transactionStatus, $paymentType, $transactionId, $grossAmount) {
            $reservasi = Reservasi::where('order_id', $orderId)->lockForUpdate()->first();

            if (!$reservasi) {
                // Fallback: extract reservation ID from order_id format RSV-{id}-{timestamp}
                if (preg_match('/^RSV-(\d+)/', $orderId, $matches)) {
                    $reservasi = Reservasi::where('id', $matches[1])->lockForUpdate()->first();
                }
            }

            if (!$reservasi) {
                return ['status' => 404, 'message' => 'Reservation not found'];
            }
```
- Arti: Membuka transaksi database, mencari baris `Reservasi` berdasarkan `order_id` persis sambil langsung menguncinya (`lockForUpdate()`). Bila tidak ketemu, sistem mengekstrak angka ID dari pola `RSV-{id}` dan mengunci baris `Reservasi` berdasar primary key `id`.
- Fungsi: Menemukan dan mengunci data reservasi meskipun kolom `order_id` di tabel `reservasi` sudah tertimpa oleh percobaan bayar (retry) yang lebih baru.
- Kegunaan: `MidtransService::createSnapTokenReservasi()` menimpa kolom `reservasi.order_id` dengan `RSV-{$id}-{$timestamp}` setiap kali token baru dibuat. Kalau penyewa sempat membuat 2 token dan melunasi token pertama (atau token pertama baru mengirim webhook `expire` belakangan), pencarian persis `where('order_id', $orderId)` bakal meleset; fallback regex inilah yang tetap berhasil menemukan reservasi aslinya.
- Manfaat & Dampak: Mencegah pembayaran sah yang terjadi di token lama "hilang" dengan respons 404, sekaligus langsung memasang row lock sejak query pertama agar tidak bertabrakan dengan fallback sync di `Penyewa\ReservasiController::syncStatusFromMidtrans()` maupun webhook paralel.

#### Baris 63-77: Idempotency check berstatus final dan validasi strict gross_amount
```php
            // IDEMPOTENCY CHECK (Aturan Wajib) di bawah perlindungan Row Lock
            if (in_array($reservasi->status, ['dp', 'lunas', 'dikonfirmasi'])) {
                return ['status' => 200, 'message' => 'Reservation transaction already handled'];
            }

            // VALIDASI STRICT FINANSIAL: Verifikasi gross_amount cocok dengan tagihan reservasi
            $expectedAmount = $reservasi->is_dp ? $reservasi->nominal_dp : $reservasi->total_harga;
            if (abs((float)$grossAmount - (float)$expectedAmount) > 0.01) {
                \Illuminate\Support\Facades\Log::error('Midtrans reservasi callback gross_amount mismatch', [
                    'order_id' => $orderId,
                    'received_gross_amount' => $grossAmount,
                    'expected_amount' => $expectedAmount,
                ]);
                return ['status' => 400, 'message' => 'Gross amount mismatch'];
            }
```
- Arti: Memastikan reservasi belum berstatus `'dp'`, `'lunas'`, atau `'dikonfirmasi'`, kemudian menghitung nominal yang seharusnya dibayar (`nominal_dp` kalau `is_dp` bernilai true, atau `total_harga` kalau bayar penuh) dan mengecek selisih absolutnya terhadap `$grossAmount` tidak boleh lebih dari `0.01`.
- Fungsi: Menjamin idempotensi penuh di bawah row lock (webhook dobel langsung dibalas 200 tanpa mengubah data atau menembakkan event ulang) sekaligus memvalidasi kecocokan nominal dengan toleransi floating-point satu sen (`0.01`).
- Kegunaan: Melindungi transaksi reservasi dari duplikasi proses serta anomali harga, misalnya apabila harga kamar sempat diubah atau ada ketidaksesuaian nominal DP dengan payload Midtrans.
- Manfaat & Dampak: Pemakaian `abs((float)$grossAmount - (float)$expectedAmount) > 0.01` lebih aman daripada perbandingan `!==` pada tipe float/decimal karena menghindari jebakan representasi floating-point (seperti `100000.00` vs `100000.0`). Berbeda dari tagihan bulanan, reservasi tidak punya mekanisme waiving denda sehingga validasi nominalnya benar-benar ketat.

#### Baris 79-84: Filter callback kegagalan lama saat penyewa sudah melakukan retry
```php
            // FILTER CALLBACK LAMA: Abaikan callback kegagalan/pembatalan jika user sudah melakukan retry (order_id di database sudah diperbarui ke yang lebih baru)
            if (in_array($transactionStatus, ['deny', 'cancel', 'expire'])) {
                if ($reservasi->order_id !== $orderId) {
                    return ['status' => 200, 'message' => 'Ignored old failure callback'];
                }
            }
```
- Arti: Khusus untuk status kegagalan (`deny`, `cancel`, `expire`), mengecek apakah `order_id` yang tersimpan di database masih sama dengan `$orderId` dari webhook. Jika beda, webhook diabaikan dengan respons 200.
- Fungsi: Mencegah status reservasi ikut berubah menjadi `'batal'` hanya gara-gara sesi pembayaran lama kedaluwarsa padahal penyewa sudah membuat token pembayaran baru.
- Kegunaan: Skenario umum di dunia nyata: penyewa bikin token A, gagal atau ganti pikiran lalu tutup popup, kemudian klik bayar lagi dan mendapat token B (`reservasi.order_id` berganti ke B). Beberapa jam kemudian Midtrans mengirim webhook `expire` untuk token A. Tanpa filter ini, reservasi yang sedang menunggu pembayaran token B akan mendadak dibatalkan sepihak!
- Manfaat & Dampak: Menghilangkan bug "pembatalan hantu" yang sangat membingungkan penyewa maupun admin.

#### Baris 86-119: Cabang settlement/capture, proteksi double-booking, update reservasi, dan event
```php
            if (in_array($transactionStatus, ['settlement', 'capture'])) {
                $statusTarget = $reservasi->is_dp ? 'dp' : 'lunas';
                
                // PROTEKSI DOUBLE BOOKING / OVERLAP:
                // Jika reservasi bernilai 'batal' atau 'pending', pastikan kamar tidak di-booking oleh pihak lain pada rentang tanggal yang sama
                $hasDoubleBooking = Reservasi::isKamarTerbooking(
                    $reservasi->kamar_id,
                    $reservasi->tanggal_mulai->toDateString(),
                    $reservasi->tanggal_selesai->toDateString(),
                    $reservasi->id
                );

                if ($hasDoubleBooking) {
                    \Illuminate\Support\Facades\Log::error('Midtrans reservasi callback: Room double-booking detected on payment settlement', [
                        'reservasi_id' => $reservasi->id,
                        'order_id' => $orderId,
                    ]);
                    $reservasi->update([
                        'status' => 'batal',
                        'transaction_id' => $transactionId,
                        'metode_pembayaran' => 'midtrans',
                        'catatan_admin' => 'Double-booking terdeteksi pada saat konfirmasi pembayaran Midtrans. Diperlukan refund atau pemindahan kamar manual oleh admin.',
                    ]);
                    return ['status' => 200, 'message' => 'Double-booking detected. Reservation marked as canceled for refund.'];
                }

                $reservasi->update([
                    'status' => $statusTarget,
                    'transaction_id' => $transactionId,
                    'metode_pembayaran' => 'midtrans',
                    'tanggal_konfirmasi' => now(),
                ]);

                event(new \App\Events\ReservasiDibayar($reservasi));
```
- Arti: Ketika pembayaran sukses (`settlement` atau `capture`), menentukan status tujuan (`'dp'` atau `'lunas'`), memanggil `Reservasi::isKamarTerbooking()` untuk memeriksa bentrok jadwal kamar dengan mengecualikan ID reservasi ini sendiri. Jika terdeteksi bentrok (double-booking), reservasi ditandai `'batal'` dengan `transaction_id` tetap disimpan plus `catatan_admin` untuk proses refund manual. Jika aman, reservasi diperbarui ke `$statusTarget` dan event `ReservasiDibayar` dipicu.
- Fungsi: Menjaga integritas okupansi kamar kost agar satu kamar tidak pernah memiliki dua penyewa sah pada tanggal yang tumpang tindih, bahkan dalam kasus ekstrem di mana reservasi sempat kedaluwarsa (`batal`), kamar dipesan orang lain, lalu pembayaran lama mendadak masuk settlement.
- Kegunaan: Menjadi jaring pengaman terakhir pada alur reservasi online Asri Boarding House. Data `transaction_id` sengaja tetap dicatat meskipun status diset `'batal'` supaya admin punya bukti transaksi Midtrans untuk memproses pengembalian dana atau memindahkan calon penyewa ke kamar lain.
- Manfaat & Dampak: Menghindarkan konflik fisik di lapangan (dua penghuni mengklaim satu kamar yang sama). Respons HTTP tetap `200` pada kasus double-booking agar Midtrans tidak mengulang-ulang webhook yang sudah diketahui keadaannya.

#### Baris 120-131: Cabang pembatalan dan respons JSON penutup
```php
            } elseif (in_array($transactionStatus, ['deny', 'cancel', 'expire'])) {
                $reservasi->update([
                    'status' => 'batal',
                ]);
            }

            return ['status' => 200, 'message' => 'Callback processed successfully'];
        });

        return response()->json(['message' => $result['message']], $result['status']);
    }
}
```
- Arti: Jika status dari Midtrans adalah `deny`, `cancel`, atau `expire` (dan tadi sudah lolos filter callback lama), status reservasi diubah menjadi `'batal'`. Setelah closure transaksi selesai, controller mengembalikan `JsonResponse` dengan kode dan pesan dari `$result`.
- Fungsi: Membebaskan slot kamar yang sebelumnya ditahan oleh reservasi `pending` begitu pembayaran gagal atau kedaluwarsa, lalu memberi konfirmasi HTTP ke Midtrans.
- Kegunaan: Membuat kamar langsung tersedia lagi untuk dipesan calon penyewa lain begitu batas waktu pembayaran habis.
- Manfaat & Dampak: Berbeda dengan tagihan bulanan (yang tetap `'pending'` saat `expire`), reservasi kamar baru memang harus `'batal'` saat `expire` supaya tidak ada calon penyewa yang menahan kamar kosong berhari-hari tanpa membayar.

**Catatan Baris Kritis**
- Baris 23-37: Verifikasi signature SHA-512 memakai `hash_equals()`. Jangan sampai diubah menjadi perbandingan string biasa (`==` atau `!=`) karena rentan timing attack.
- Baris 50-61: Fallback regex `/^RSV-(\d+)/` sangat bergantung pada konvensi penamaan di `MidtransService::createSnapTokenReservasi()`. Jika prefix `RSV-` diubah, fallback tidak akan cocok dan pembayaran token lama akan gagal 404.
- Baris 64-66: Idempotency check harus berada setelah `lockForUpdate()`. Perhatikan juga bahwa jika status reservasi sudah `'batal'` (misalnya karena cron expire), blok ini tidak mencegatnya, sehingga pembayaran terlambat dari Midtrans tetap bisa masuk ke pengecekan double-booking di baris 91-110.
- Baris 91-110: Kunci baris (`lockForUpdate()`) di controller ini hanya dilakukan pada baris `Reservasi` saat ini, belum mengunci baris `Kamar` seperti di `SnapTokenController::generateReservasi()`. Jika dua reservasi berbeda untuk kamar yang sama masuk webhook `settlement` di milidetik yang persis sama, secara teoretis kedua transaksi bisa melewati `isKamarTerbooking()` secara serentak; mengunci baris `Kamar` terlebih dulu (urutan lock: Kamar -> Reservasi) adalah peningkatan yang layak dicatat saat audit keamanan konkurensi.
- Baris 119: Sama seperti `MidtransCallbackController`, event `ReservasiDibayar` dilempar sebelum `DB::transaction` selesai commit.

---

## `app/Http/Controllers/Api/SnapTokenController.php` (143 baris)

**Konteks File**
Controller ini menerbitkan Snap Token Midtrans secara dinamis ketika penyewa meng-klik tombol bayar di halaman detail tagihan atau halaman pembayaran reservasi. Walaupun berada di namespace `App\Http\Controllers\Api`, kedua rutenya justru didaftarkan di `routes/web.php` (bukan `routes/api.php`) supaya terlindungi sesi autentikasi web, CSRF token, serta rate limiter `throttle:15,1`: `POST /penyewa/pembayaran/{tagihan}/token` (di balik middleware `ensure.tenant.active`) dan `POST /penyewa/reservasi/{reservasi}/token`. Controller ini bergantung pada `MidtransService` untuk komunikasi HTTP ke Midtrans serta `TagihanPolicy` dan `ReservasiPolicy` untuk otorisasi kepemilikan.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, import, dan dependency injection MidtransService
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Tagihan;
use App\Services\MidtransService;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

class SnapTokenController extends Controller
{
    protected $midtransService;

    public function __construct(MidtransService $midtransService)
    {
        $this->midtransService = $midtransService;
    }
```
- Arti: Mendeklarasikan `SnapTokenController` dan menyuntikkan instance `MidtransService` melalui constructor injection Laravel Service Container.
- Fungsi: Menyimpan `MidtransService` ke properti `$this->midtransService` agar bisa dipakai di kedua method penerbitan token tanpa menginstansiasi ulang secara manual.
- Kegunaan: Menjaga controller tetap tipis sehingga urusan penyusunan payload JSON Midtrans, header `X-Override-Notification`, dan panggilan `Http::withBasicAuth()` terpusat di service layer.
- Manfaat & Dampak: Mudah di-mock saat menulis feature test sehingga pengujian tidak perlu benar-benar menembak server Sandbox Midtrans.

#### Baris 22-36: Method generate, otorisasi anti-IDOR via Policy, dan row lock Tagihan
```php
    /**
     * Generate Snap Token untuk pembayaran tagihan penyewa.
     */
    public function generate(Tagihan $tagihan): JsonResponse
    {
        // Otorisasi IDOR menggunakan Eloquent Policy
        Gate::authorize('pay', $tagihan);

        try {
            // Lock dan reload data tagihan terbaru secara atomik untuk menjamin konsistensi payload finansial
            $result = DB::transaction(function () use ($tagihan) {
                $lockedTagihan = Tagihan::where('id', $tagihan->id)->lockForUpdate()->first();
                if (!$lockedTagihan) {
                    throw new \Exception('Tagihan tidak ditemukan.');
                }
```
- Arti: Menerima model `Tagihan` lewat Route Model Binding, memeriksa izin `'pay'` melalui `Gate::authorize()`, lalu memulai transaksi database dan mengunci ulang baris tagihan memakai `lockForUpdate()`.
- Fungsi: `Gate::authorize('pay', $tagihan)` memanggil `TagihanPolicy::pay()`, yang mengecek `$tagihan->penyewa?->user_id === $user->id`. Jika bukan pemiliknya (termasuk jika user lain mencoba menebak ID tagihan lewat celah IDOR), Laravel langsung membatalkan request dengan 403 Forbidden. Setelah lolos, baris tagihan dimuat ulang sambil dikunci supaya angka nominal yang dibaca adalah kondisi paling mutakhir.
- Kegunaan: Mencegah penyewa A membuat Snap Token untuk tagihan milik penyewa B sekaligus menghindari anomali nominal ketika cron denda sedang memodifikasi baris tagihan yang sama.
- Manfaat & Dampak: Jika `Gate::authorize('pay', $tagihan)` dihapus, siapa pun yang login sebagai penyewa aktif dapat memicu permintaan pembuatan token Midtrans pada ID tagihan orang lain, membocorkan `order_id` serta berpotensi memenuhi kuota API gateway. Perlu dicermati satu celah kecil di sini: berbeda dengan `generateReservasi()`, method `generate()` tidak secara eksplisit mengecek `$lockedTagihan->status === 'lunas'`. Jika tombol bayar dipanggil paksa via API pada tagihan yang sudah lunas, token tetap bisa diterbitkan (meski nantinya ditolak/diabaikan oleh idempotency check di webhook).

#### Baris 38-58: Caching snap_token berdasar nominal_total, pemanggilan Midtrans, dan hitung TTL akhir bulan
```php
                // Gunakan cache untuk menyimpan snap_token agar timer 24 jam tidak terus di-reset.
                // Kunci cache mencakup nominal_total agar token otomatis hangus jika ada perubahan denda/nominal.
                $cacheKey = 'snap_token_tagihan_' . $lockedTagihan->id . '_' . $lockedTagihan->nominal_total;
                $cachedToken = \Illuminate\Support\Facades\Cache::get($cacheKey);
                
                if ($cachedToken) {
                    return $cachedToken;
                }
                
                $tokenResult = $this->midtransService->createSnapToken($lockedTagihan);
                
                // Hitung durasi kedaluwarsa token (mengikuti logika di MidtransService)
                $now = \Illuminate\Support\Carbon::now();
                $hoursUntilEndOfMonth = $now->diffInHours($now->copy()->endOfMonth());
                $duration = $hoursUntilEndOfMonth < 24 ? max(1, $hoursUntilEndOfMonth) : 24;
                
                // Simpan di cache sedikit lebih pendek dari durasi asli (kurangi 5 menit) untuk safety margin
                \Illuminate\Support\Facades\Cache::put($cacheKey, $tokenResult, now()->addHours($duration)->subMinutes(5));
                
                return $tokenResult;
            });
```
- Arti: Membuat kunci cache yang menggabungkan ID tagihan dengan `nominal_total`. Bila token sudah ada di cache, langsung dikembalikan tanpa menghubungi Midtrans. Bila belum ada, controller memanggil `createSnapToken()`, menghitung sisa jam menuju akhir bulan (maksimal 24 jam, minimal 1 jam), lalu menyimpan hasil token ke cache dengan masa berlaku dikurangi 5 menit sebagai margin aman.
- Fungsi: Memakai ulang Snap Token yang masih aktif setiap kali penyewa menutup lalu membuka kembali popup Midtrans, sehingga nomor VA tidak berganti-ganti dan timer kedaluwarsa 24 jam tidak terus di-reset.
- Kegunaan: Menyinkronkan usia cache dengan kebijakan expiry akhir bulan di `MidtransService` (agar token tagihan bulan ini tidak menggantung melewati pergantian bulan dan merusak aturan waiving denda di `MidtransCallbackController`).
- Manfaat & Dampak: Menyertakan `$lockedTagihan->nominal_total` di dalam `$cacheKey` adalah pola cache invalidation otomatis yang cerdas: begitu denda keterlambatan bertambah dan `nominal_total` naik, kunci cache berubah otomatis sehingga token lama tidak dipakai lagi dan sistem segera meminta token baru dengan nominal terbaru. Pengurangan 5 menit mencegah kasus frontend menerima token dari cache yang sebenarnya tinggal beberapa detik lagi kedaluwarsa di sisi Midtrans. Catatan teknis: pemanggilan HTTP ke Midtrans di baris 47 terjadi di dalam `DB::transaction` sambil memegang `lockForUpdate()`. Kalau API Midtrans sedang lambat, baris `tagihan` ikut terkunci selama panggilan HTTP berlangsung.

#### Baris 60-71: Respons JSON sukses dan error handling HTTP 502
```php
            return response()->json($result);
        } catch (\Throwable $e) {
            Log::error('Gagal membuat snap token tagihan: ' . $e->getMessage(), [
                'tagihan_id' => $tagihan->id,
                'exception' => $e
            ]);

            return response()->json([
                'message' => 'Gagal menghubungi gateway pembayaran (Midtrans). Silakan coba lagi beberapa saat lagi.'
            ], 502);
        }
    }
```
- Arti: Mengembalikan payload token (`snap_token` dan `order_id`) sebagai JSON 200 bila sukses, atau menangkap semua `\Throwable`, mencatat detail error lengkap ke log server, lalu membalas pesan aman berkode 502 Bad Gateway ke browser.
- Fungsi: Menyembunyikan pesan error mentah dari API Midtrans atau stack trace internal supaya tidak bocor ke client, sembari memberi tahu frontend dengan kode 502 bahwa layanan upstream sedang bermasalah.
- Kegunaan: Memberi umpan balik yang ramah di popup bayar penyewa apabila koneksi ke Midtrans terputus atau konfigurasi server key bermasalah.
- Manfaat & Dampak: Menangkap `\Throwable` (bukan hanya `\Exception`) ikut menjaring error fatal PHP seperti `TypeError` sehingga respons tetap berupa JSON rapi, bukan halaman HTML error 500 yang bikin parser `response.json()` di JavaScript meledak.

#### Baris 73-84: Method generateReservasi, otorisasi anti-IDOR via Policy, dan cek awal status pending
```php
    /**
     * Generate Snap Token untuk pembayaran reservasi penyewa secara dinamis.
     */
    public function generateReservasi(\App\Models\Reservasi $reservasi): JsonResponse
    {
        // Otorisasi IDOR menggunakan Eloquent Policy
        Gate::authorize('pay', $reservasi);

        // Pastikan hanya reservasi berstatus pending yang bisa di-generate tokennya
        if ($reservasi->status !== 'pending') {
            return response()->json(['message' => 'Reservasi ini tidak dalam status pending.'], 400);
        }
```
- Arti: Menerima model `Reservasi`, menjalankan `Gate::authorize('pay', $reservasi)` yang mengecek `ReservasiPolicy::pay()` (`$user->id === $reservasi->user_id`), lalu langsung menolak dengan HTTP 400 jika status reservasi bukan `'pending'`.
- Fungsi: Menjadi gerbang keamanan anti-IDOR dan validasi cepat sebelum menyentuh transaksi database maupun cache.
- Kegunaan: Memastikan hanya pemilik reservasi itu sendiri yang boleh meminta Snap Token, dan reservasi yang sudah dibayar (`dp`, `lunas`, `dikonfirmasi`) atau sudah dibatalkan (`batal`) tidak bisa diproses bayar lagi.
- Manfaat & Dampak: Cek cepat sebelum transaksi menghemat koneksi dan lock database bila penyewa meng-klik tombol bayar berkali-kali setelah status berubah.

#### Baris 86-113: Transaksi DB dengan urutan lock Kamar -> Reservasi anti-deadlock dan cek overlap jadwal
```php
        try {
            // Lock dan reload data reservasi terbaru secara atomik
            $result = DB::transaction(function () use ($reservasi) {
                // Lock Kamar terlebih dahulu untuk menjaga lock order (Kamar -> Reservasi) guna mencegah deadlock
                $kamar = \App\Models\Kamar::where('id', $reservasi->kamar_id)->lockForUpdate()->first();
                if (!$kamar) {
                    throw new \Exception('Kamar tidak ditemukan.');
                }

                $lockedReservasi = \App\Models\Reservasi::where('id', $reservasi->id)->lockForUpdate()->first();
                if (!$lockedReservasi) {
                    throw new \Exception('Reservasi tidak ditemukan.');
                }
                if ($lockedReservasi->status !== 'pending') {
                    throw new \Exception('Reservasi ini tidak dalam status pending.');
                }

                // Proteksi Tambahan: Re-evaluasi ketersediaan kamar sebelum memicu Midtrans Snap Token
                $hasOverlap = \App\Models\Reservasi::isKamarTerbooking(
                    $kamar->id,
                    $lockedReservasi->tanggal_mulai->toDateString(),
                    $lockedReservasi->tanggal_selesai->toDateString(),
                    $lockedReservasi->id
                );

                if ($hasOverlap) {
                    throw new \Exception('Kamar sudah ter-booking pada rentang tanggal tersebut.');
                }
```
- Arti: Membuka transaksi DB, mengunci baris `Kamar` lebih dulu lalu mengunci baris `Reservasi`, mengecek ulang bahwa status masih `'pending'`, kemudian memanggil `Reservasi::isKamarTerbooking()` untuk memastikan tidak ada reservasi lain atau penghuni aktif yang menempati kamar pada rentang tanggal yang sama.
- Fungsi: Menyeragamkan urutan pengambilan lock (`Kamar` lalu `Reservasi`) agar sejalan dengan service pembuatan reservasi, sehingga menghindari siklus tunggu yang menyebabkan MySQL deadlock saat banyak calon penyewa berebut kamar yang sama.
- Kegunaan: Mencegah skenario di mana penyewa A sudah membuat reservasi beberapa jam lalu, lalu kamar keburu diambil orang lain atau bentrok jadwal, namun penyewa A masih membuka tab lama dan klik bayar. Dengan re-evaluasi di sini, Snap Token tidak diterbitkan untuk kamar yang sudah tidak tersedia.
- Manfaat & Dampak: Memutus risiko double-booking sebelum uang sempat berpindah ke Midtrans, jauh lebih nyaman daripada harus mengurus refund manual setelah terlanjur dibayar.

#### Baris 115-143: Caching snap_token reservasi, pemanggilan Midtrans, respons JSON, dan error handling 502
```php
                $grossAmount = $lockedReservasi->is_dp ? $lockedReservasi->nominal_dp : $lockedReservasi->total_harga;
                $cacheKey = 'snap_token_reservasi_' . $lockedReservasi->id . '_' . $grossAmount;
                $cachedToken = \Illuminate\Support\Facades\Cache::get($cacheKey);
                
                if ($cachedToken) {
                    return $cachedToken;
                }

                $tokenResult = $this->midtransService->createSnapTokenReservasi($lockedReservasi);
                
                // Simpan di cache sedikit lebih pendek dari durasi asli (kurangi 5 menit) untuk safety margin
                \Illuminate\Support\Facades\Cache::put($cacheKey, $tokenResult, now()->addHours(24)->subMinutes(5));
                
                return $tokenResult;
            });

            return response()->json($result);
        } catch (\Throwable $e) {
            Log::error('Gagal membuat snap token reservasi: ' . $e->getMessage(), [
                'reservasi_id' => $reservasi->id,
                'exception' => $e
            ]);

            return response()->json([
                'message' => 'Gagal menghubungi gateway pembayaran (Midtrans). Silakan coba lagi beberapa saat lagi.'
            ], 502);
        }
    }
}
```
- Arti: Menentukan `$grossAmount` sesuai mode DP atau bayar penuh, mencari token di cache dengan kunci `snap_token_reservasi_{id}_{grossAmount}`, memanggil `createSnapTokenReservasi()` bila cache kosong, lalu menyimpannya selama 23 jam 55 menit. Semua exception di dalam blok `try` ditangkap dan dibalas JSON 502.
- Fungsi: Mengembalikan token pembayaran reservasi yang stabil sepanjang durasi 24 jam agar calon penyewa tidak memicu pembuatan `order_id` baru setiap kali me-refresh halaman bayar.
- Kegunaan: Menjaga sinkronisasi kolom `reservasi.order_id` dan `reservasi.snap_token` yang ditulis oleh `MidtransService::createSnapTokenReservasi()`, sehingga peluang bentrok dengan webhook lama berkurang drastis.
- Manfaat & Dampak: Ada satu nuansa UX yang menarik di blok `catch`: ketika `$hasOverlap` bernilai `true` di baris 112 atau status berubah di baris 100, exception bisnis tersebut ikut tertangkap `catch (\Throwable $e)` dan diubah menjadi pesan generik HTTP 502 "Gagal menghubungi gateway pembayaran (Midtrans)". Penyewa jadi tidak melihat pesan asli bahwa kamar sebenarnya sudah ter-booking, meski error aslinya tetap tercatat di log server.

**Catatan Baris Kritis**
- Baris 28 & 79: Dua pagar utama anti-IDOR (`Gate::authorize('pay', ...)`). Jangan pernah menghapusnya atau menggantinya dengan cek status saja tanpa verifikasi kepemilikan user.
- Baris 33-47: Belum ada pengecekan `$lockedTagihan->status === 'lunas'` di dalam `generate()`, dan panggilan HTTP eksternal ke Midtrans dilakukan sambil menahan `lockForUpdate()` di dalam transaksi DB (begitu pula baris 90-123 di `generateReservasi()`). Jika API Midtrans mengalami timeout panjang, baris `Kamar` dan `Reservasi`/`Tagihan` akan terkunci sampai panggilan HTTP selesai.
- Baris 40 & 116: Penyertaan nominal (`nominal_total` dan `$grossAmount`) di kunci cache wajib dipertahankan supaya perubahan denda atau harga otomatis membatalkan token lama.
- Baris 90-95: Urutan lock `Kamar` dulu baru `Reservasi` harus dipertahankan konsisten dengan bagian kode lain yang mengunci kedua tabel ini agar tidak memicu deadlock MySQL.

---

## `app/Http/Controllers/Api/ChatController.php` (135 baris)

**Konteks File**
Controller ini menyediakan endpoint AJAX polling dan pengiriman pesan obrolan antara penyewa dan admin yang terikat pada satu `Reservasi`. Rutenya dipasang di `routes/web.php` di bawah middleware `auth` dengan prefix `/chat-box/{reservasi}`: `GET /` atau `/fetch` (`throttle:120,1`) untuk polling pesan dan `POST /` atau `/send` (`throttle:30,1`) untuk mengirim pesan. Baik penyewa pemilik reservasi maupun admin menggunakan endpoint yang sama, dengan otorisasi diatur oleh `ReservasiPolicy::chat()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, import, dan deklarasi class
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Reservasi;
use App\Models\ChatMessage;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Gate;

class ChatController extends Controller
{
```
- Arti: Mendefinisikan `ChatController` dengan import model `Reservasi` dan `ChatMessage`, tipe `Request` dan `JsonResponse`, serta facade `Auth` dan `Gate`.
- Fungsi: Menyiapkan seluruh alat yang dibutuhkan untuk membaca, menandai terbaca, dan menyimpan pesan chat berbasis autentikasi sesi.
- Kegunaan: Menjadi backend bagi widget/halaman chat reservasi di portal penyewa (`penyewa.chat`) maupun halaman detail reservasi di panel admin.
- Manfaat & Dampak: Karena rutenya diletakkan di `routes/web.php`, semua request ke controller ini otomatis mendapat proteksi session cookie dan CSRF token bawaan Laravel.

#### Baris 15-38: Method fetch, otorisasi Policy chat, dan strategi query polling vs muat awal
```php
    /**
     * Fetch all messages for a specific reservation.
     */
    public function fetch(Request $request, Reservasi $reservasi): JsonResponse
    {
        // Kebijakan Hak Akses (Security Gate) via Policy
        Gate::authorize('chat', $reservasi);

        $query = ChatMessage::where('reservasi_id', $reservasi->id);

        if ($request->has('after') && (int) $request->query('after') > 0) {
            $query->where('id', '>', (int) $request->query('after'));
            $messages = $query->orderBy('id', 'asc')
                ->with('sender:id,nama,role')
                ->get();
        } else {
            // First load: load last 50 messages to keep memory low, sorted chronologically (asc)
            $messages = $query->orderBy('id', 'desc')
                ->limit(50)
                ->with('sender:id,nama,role')
                ->get()
                ->reverse()
                ->values();
        }
```
- Arti: Memverifikasi hak akses `chat` pada `$reservasi`, lalu membedakan dua mode pengambilan data: mode polling incremental (jika query string `after` > 0, ambil pesan yang `id`-nya lebih besar dari `after` urut naik) dan mode muat awal (ambil 50 pesan terakhir dengan `orderBy('id', 'desc')->limit(50)`, lalu balik urutannya dengan `reverse()->values()` agar tampil kronologis dari lama ke baru).
- Fungsi: `Gate::authorize('chat', $reservasi)` memanggil `ReservasiPolicy::chat()`, yang hanya mengizinkan `admin` atau user dengan `$user->id === $reservasi->user_id`. Query memakai eager loading selektif `with('sender:id,nama,role')` untuk mencegah N+1 query sekaligus menghindari memuat kolom sensitif user seperti `password` atau `remember_token`.
- Kegunaan: Menjaga fitur chat tetap ringan saat di-poll setiap beberapa detik oleh browser. Pada polling rutin, database cukup mencari baris dengan `id > last_id` memakai primary key index.
- Manfaat & Dampak: Tanpa `Gate::authorize('chat', $reservasi)`, penyewa bisa mengganti angka `{reservasi}` di URL `/chat-box/12/fetch` untuk mengintip percakapan pribadi penyewa lain (IDOR). Pemakaian `values()` sesudah `reverse()` juga wajib supaya indeks array JSON kembali `0, 1, 2, ...` (array JSON), bukan object JSON dengan key tidak berurutan yang bikin method `.forEach()` di JavaScript gagal.

#### Baris 40-52: Otomatisasi mark-as-read selektif untuk pesan lawan bicara
```php
        // Otomatisasi Status Terbaca (Mark as Read) hanya jika ada pesan baru yang belum dibaca dari lawan bicara
        if ($messages->isNotEmpty()) {
            $hasUnreadFromPartner = $messages->contains(function ($msg) {
                return $msg->sender_id !== Auth::id() && !$msg->is_read;
            });

            if ($hasUnreadFromPartner) {
                ChatMessage::where('reservasi_id', $reservasi->id)
                    ->where('sender_id', '!=', Auth::id())
                    ->where('is_read', false)
                    ->update(['is_read' => true]);
            }
        }
```
- Arti: Mengecek di memori PHP apakah koleksi `$messages` mengandung minimal satu pesan dari orang lain (`sender_id !== Auth::id()`) yang `is_read`-nya masih `false`. Hanya jika benar-benar ada, controller menjalankan query `UPDATE` ke database untuk menandai semua pesan lawan bicara di reservasi itu sebagai sudah dibaca.
- Fungsi: Menghindari eksekusi query `UPDATE` sia-sia di setiap siklus polling (misalnya tiap 3 detik) ketika tidak ada pesan baru yang belum terbaca.
- Kegunaan: Menggerakkan indikator unread badge di halaman daftar chat admin dan riwayat chat penyewa secara otomatis begitu ruang obrolan dibuka.
- Manfaat & Dampak: Mengurangi beban write I/O dan row lock pada tabel `chat_messages` secara drastis saat banyak pengguna sedang membuka halaman chat secara bersamaan.

#### Baris 54-66: Pemetaan struktur pesan JSON untuk frontend
```php
        // Map messages to format expected by the frontend JavaScript
        $formattedMessages = [];
        if ($messages->isNotEmpty()) {
            $formattedMessages = $messages->map(function ($msg) {
                return [
                    'id' => $msg->id,
                    'message' => $msg->message,
                    'created_at' => $msg->created_at ? (is_string($msg->created_at) ? $msg->created_at : $msg->created_at->format('Y-m-d H:i:s')) : '',
                    'sender' => $msg->sender->nama ?? 'Sistem',
                    'is_admin' => ($msg->sender->role ?? '') === 'admin',
                ];
            });
        }
```
- Arti: Mengubah setiap model `ChatMessage` menjadi array ringkas berisi `id`, `message`, `created_at` berformat `Y-m-d H:i:s`, nama pengirim (`sender`, dengan fallback `'Sistem'`), dan flag boolean `is_admin`.
- Fungsi: Menyaring atribut model Eloquent agar hanya field yang memang dipakai oleh frontend JavaScript yang dikirim lewat jaringan, termasuk menjaga format tanggal aman baik berupa Carbon maupun string.
- Kegunaan: Mempermudah JavaScript di halaman chat untuk menentukan posisi gelembung pesan (kiri atau kanan) dan label nama pengirim.
- Manfaat & Dampak: Mencegah kebocoran kolom internal user (seperti email atau nomor HP) di respons JSON, dan menjaga payload polling sekecil mungkin.

#### Baris 68-94: Cache status reservasi 60 detik dan optimasi bandwidth untuk empty polling
```php
        $isPolling = $request->has('after') && (int) $request->query('after') > 0;
        
        // Cache the reservation status for 60 seconds to avoid hitting MySQL database repeatedly during polling
        $status = \Illuminate\Support\Facades\Cache::remember("reservasi_status_{$reservasi->id}", 60, function () use ($reservasi) {
            return $reservasi->status;
        });
        
        $isClosed = !in_array($status, ['pending', 'dp', 'lunas']);

        // Bandwidth Optimization: Only return status & is_closed on first load (after = 0) OR if there are new messages.
        // For empty polling responses, omit redundant global state to save byte payload size.
        if ($isPolling && $messages->isEmpty()) {
            $responsePayload = [
                'messages' => [],
            ];
            if ($isClosed) {
                $responsePayload['is_closed'] = true;
            }
            return response()->json($responsePayload);
        }

        return response()->json([
            'messages' => $formattedMessages,
            'status' => $status,
            'is_closed' => $isClosed,
        ]);
    }
```
- Arti: Menentukan apakah request termasuk polling (`$isPolling`), mengambil status reservasi dari cache `reservasi_status_{id}` selama 60 detik, dan menghitung `$isClosed` (chat dianggap tutup jika status bukan `pending`, `dp`, atau `lunas`). Jika ini polling kosong tanpa pesan baru, respons hanya mengembalikan `['messages' => []]` (ditambah `'is_closed' => true` bila sudah tutup).
- Fungsi: Menghemat ukuran payload respons pada ratusan request polling kosong, sembari tetap segera memberi tahu frontend jika obrolan mendadak ditutup admin.
- Kegunaan: Memberi sinyal ke UI chat agar otomatis menonaktifkan kotak ketik pesan ketika reservasi sudah dikonfirmasi (beralih ke penghuni aktif) atau dibatalkan. Cache kunci `reservasi_status_{id}` sendiri otomatis dibersihkan di hook `Reservasi::booted()` setiap kali model `Reservasi` diubah atau dihapus.
- Manfaat & Dampak: Catatan kecil soal performa: karena route memakai Route Model Binding `Reservasi $reservasi`, Laravel sebenarnya sudah menjalankan 1 query `SELECT * FROM reservasi WHERE id = ?` sebelum masuk method `fetch()`. Jadi `Cache::remember` di sini hanya menyelamatkan query ulang bila kode berubah di masa depan, bukan menghindari query model binding; nilai `$reservasi->status` sudah tersedia di memori.

#### Baris 96-121: Method send, otorisasi Policy, cek status obrolan tutup, validasi, dan sanitasi XSS
```php
    /**
     * Send a new message inside a specific reservation chat thread.
     */
    public function send(Request $request, Reservasi $reservasi): JsonResponse
    {
        // Kebijakan Hak Akses (Security Gate) via Policy
        Gate::authorize('chat', $reservasi);

        $status = \Illuminate\Support\Facades\Cache::remember("reservasi_status_{$reservasi->id}", 60, function () use ($reservasi) {
            return $reservasi->status;
        });

        if (!in_array($status, ['pending', 'dp', 'lunas'])) {
            return response()->json(['message' => 'Obrolan ini telah ditutup secara permanen oleh Admin.'], 403);
        }

        // Validasi input
        $request->validate([
            'message' => ['required', 'string', 'max:1000'],
        ]);

        // Sanitasi input pesan untuk mencegah Stored XSS
        $sanitizedMessage = strip_tags($request->message);
        if (trim($sanitizedMessage) === '' && trim($request->message) !== '') {
            return response()->json(['message' => 'Pesan tidak valid atau hanya berisi tag HTML.'], 422);
        }
```
- Arti: Mengecek hak akses `chat`, memastikan status reservasi masih aktif (`pending`, `dp`, atau `lunas`), memvalidasi bahwa `message` wajib string maksimal 1000 karakter, lalu menghapus semua tag HTML menggunakan `strip_tags()`. Jika setelah tag HTML dibuang pesannya jadi kosong melompong padahal aslinya tidak kosong (berarti isinya murni tag HTML/script), request ditolak dengan 422 Unprocessable Entity.
- Fungsi: Menutup tiga risiko sekaligus: penyusupan obrolan orang lain (IDOR), pengiriman pesan ke thread yang sudah ditutup permanen, dan serangan Stored XSS lewat sisipan tag `<script>` atau HTML berbahaya.
- Kegunaan: Menjaga keamanan isi pesan yang nantinya dirender di browser admin dan penyewa.
- Manfaat & Dampak: Validasi menolak pesan yang hanya berisi tag HTML mencegah gelembung chat kosong muncul di layar lawan bicara. Selain `strip_tags()` di server, frontend tetap idealnya merender teks lewat `textContent` (bukan `innerHTML`) sebagai lapisan pertahanan ganda.

#### Baris 123-135: Penyimpanan ChatMessage, respons JSON sukses, dan komentar penutup file
```php
        // Simpan pesan baru
        $message = ChatMessage::create([
            'reservasi_id' => $reservasi->id,
            'sender_id' => Auth::id(),
            'message' => $sanitizedMessage,
            'is_read' => false,
        ]);

        return response()->json(['success' => true, 'message' => $message]);
    }
}

// Real-time Chat API: Async inquiry polling and message dispatching for active tenants.
```
- Arti: Menyimpan pesan yang sudah disanitasi ke tabel `chat_messages` dengan `sender_id` diambil dari `Auth::id()` (bukan dari input request) dan `is_read` diset `false`, lalu mengembalikan JSON berisi objek pesan baru. Baris 135 adalah komentar penanda fungsi modul.
- Fungsi: Mencatat pesan ke database dan memberi konfirmasi instan ke frontend agar pesan bisa langsung ditampilkan di kotak obrolan.
- Kegunaan: Melengkapi alur kirim pesan satu arah yang segera diambil lawan bicara pada siklus polling `fetch()` berikutnya.
- Manfaat & Dampak: Mengambil `sender_id` langsung dari `Auth::id()` menutup celah spoofing identitas pengirim (user tidak bisa berpura-pura mengirim pesan atas nama admin atau penyewa lain).

**Catatan Baris Kritis**
- Baris 21 & 102: `Gate::authorize('chat', $reservasi)` adalah penjaga anti-IDOR utama untuk baca dan tulis pesan reservasi. Wajib ada di kedua method.
- Baris 104-110: Pengecekan status obrolan bergantung pada cache `reservasi_status_{id}` dengan TTL 60 detik. Karena `Reservasi::booted()` membersihkan cache ini saat model diperbarui via Eloquent, jika status reservasi suatu saat diubah lewat raw SQL/DB query builder (`DB::table('reservasi')->update(...)`), cache bisa basi hingga 60 detik dan chat yang seharusnya tutup masih sempat menerima pesan.
- Baris 118-121: `strip_tags()` membantu mencegah Stored XSS, tetapi perlu diingat `strip_tags()` bisa memotong teks normal yang mengandung tanda `<` dan `>` (misalnya `harga < 1jt > 500rb`) bila tidak hati-hati; pastikan frontend tetap melakukan escaping HTML saat merender.

---

## `app/Http/Controllers/Api/GuestChatApiController.php` (237 baris)

**Konteks File**
Controller ini melayani fitur live chat publik di halaman landing untuk calon penyewa yang belum memiliki akun login (tamu). Semua endpoint-nya dipasang di `routes/api.php` di bawah prefix `/api/guest-chat`: `POST /start` (`throttle:5,1`), `GET /messages` (`throttle:guest_chat_limiter`), dan `POST /send` (`throttle:guest_chat_limiter`). Karena tamu tidak punya sesi login Laravel, kepemilikan percakapan dijaga memakai token rahasia acak (UUID) yang disimpan dalam bentuk hash SHA-256 di database (`guest_chat_threads.session_token`). Di sisi admin, percakapan ini dibalas lewat `Admin\GuestChatController`.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, import, dan deklarasi class
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\GuestChatThread;
use App\Models\GuestChatMessage;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Str;
use Illuminate\Support\Facades\Cookie;
use Illuminate\Support\Facades\Cache;

class GuestChatApiController extends Controller
{
```
- Arti: Mendeklarasikan `GuestChatApiController` serta mengimpor model `GuestChatThread` dan `GuestChatMessage`, helper `Str` (untuk generator UUID), serta facade `Cookie` dan `Cache`.
- Fungsi: Menyiapkan komponen pendukung manajemen sesi chat tanpa autentikasi user.
- Kegunaan: Memungkinkan pengunjung halaman depan menanyakan ketersediaan kamar langsung ke admin tanpa harus mendaftar akun terlebih dulu.
- Manfaat & Dampak: Pemisahan total dari `ChatController` menjaga agar obrolan calon penyewa tidak tercampur dengan tabel `chat_messages` milik penyewa yang sudah punya `reservasi_id`. Catatan kecil: import `Cookie` di baris 11 tidak dipanggil langsung sebagai facade karena pemasangan cookie dilakukan melalui method chaining `->cookie(...)` pada objek respons.

#### Baris 16-24: Helper extractToken untuk ekstraksi token sesi dari tiga sumber
```php
    /**
     * Helper terpusat untuk mengekstrak raw session token dari Cookie, Header, atau Input payload (DRY Principle).
     */
    private function extractToken(Request $request): ?string
    {
        return $request->cookie('guest_chat_token') 
            ?? $request->header('X-Guest-Chat-Token') 
            ?? $request->input('session_token');
    }
```
- Arti: Mencari token mentah milik tamu secara berurutan: pertama dari cookie `guest_chat_token`, kalau tidak ada dari header HTTP `X-Guest-Chat-Token`, dan terakhir dari parameter request `session_token`.
- Fungsi: Memusatkan pembacaan kredensial sesi tamu dalam satu helper privat agar seluruh endpoint (`fetchMessages` dan `sendMessage`) mengikuti prioritas yang seragam.
- Kegunaan: Mendukung berbagai skenario pengiriman token dari browser (cookie otomatis saat same-site, atau header `X-Guest-Chat-Token` yang disimpan di `localStorage` jika browser memblokir cookie tertentu) serta memudahkan pengujian otomatis lewat parameter input.
- Manfaat & Dampak: Prioritas cookie di posisi pertama memberi keuntungan keamanan karena cookie yang diterbitkan memakai flag `httpOnly = true` sehingga tidak bisa dibaca skrip XSS; namun keberadaan fallback header dan input berarti client JS tetap dapat beroperasi lewat token yang dikembalikan pada body JSON saat `startThread()`.

#### Baris 26-46: Helper getThread dengan hashing SHA-256 dan opsi pessimistic row lock
```php
    /**
     * Helper to find a thread by cookie, header, or input token.
     */
    private function getThread(Request $request, bool $lock = false): ?GuestChatThread
    {
        $token = $this->extractToken($request);

        if (!$token) {
            return null;
        }

        // Hash token sebelum dicocokkan ke database
        $hashedToken = hash('sha256', $token);

        $query = GuestChatThread::where('session_token', $hashedToken);
        if ($lock) {
            $query->lockForUpdate();
        }

        return $query->first();
    }
```
- Arti: Mengambil token mentah lewat `extractToken()`, mengembalikan `null` jika kosong, lalu mengubahnya menjadi digest 64 karakter hex dengan `hash('sha256', $token)` sebelum mencocokkannya ke kolom `session_token` di tabel `guest_chat_threads`. Parameter `$lock` yang bernilai `true` menambahkan `lockForUpdate()` ke query.
- Fungsi: Melakukan otentikasi kepemilikan thread secara tidak langsung (bearer-token lookup) tanpa pernah menyimpan atau membandingkan token mentah di database.
- Kegunaan: Melindungi privasi percakapan tamu bila suatu saat isi database bocor (misalnya lewat SQL dump yang tidak sengaja terekspos). Karena kolom `session_token` hanya menyimpan hash SHA-256, penyerang yang memegang isi database tetap tidak bisa membalikkan hash tersebut untuk membajak sesi chat tamu yang sedang aktif.
- Manfaat & Dampak: Opsi `$lock = true` dipakai oleh `sendMessage()` di dalam `DB::transaction` agar penulisan pesan tamu tidak bertabrakan dengan aksi admin yang sedang menutup atau menghapus thread di saat bersamaan. Jika hashing SHA-256 ini dihilangkan atau tidak konsisten antara penyimpanan dan pembacaan, semua sesi chat tamu akan selalu mendapat error 404/403.

#### Baris 48-66: Method startThread, sanitasi nomor HP, dan validasi identitas tamu
```php
    /**
     * Start a new chat thread for a guest.
     */
    public function startThread(Request $request): JsonResponse
    {
        if ($request->has('no_hp') && is_string($request->input('no_hp'))) {
            $request->merge([
                'no_hp' => preg_replace('/[^0-9+]/', '', $request->input('no_hp')),
            ]);
        }

        $request->validate([
            'name' => ['required', 'string', 'max:100'],
            'no_hp' => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{8,13}$/'],
        ], [
            'name.required' => 'Nama Lengkap wajib diisi.',
            'no_hp.required' => 'Nomor WhatsApp wajib diisi.',
            'no_hp.regex' => 'Format nomor WhatsApp tidak valid (gunakan format Indonesia seperti 0812xxx atau 62812xxx).',
        ]);
```
- Arti: Sebelum validasi berjalan, menghapus semua karakter selain angka `0-9` dan tanda `+` dari input `no_hp` (misalnya spasi atau tanda strip `0812-3456-7890` dibersihkan jadi `081234567890`). Lalu memvalidasi bahwa `name` wajib diisi maksimal 100 karakter dan `no_hp` cocok dengan pola nomor seluler Indonesia (`08...`, `628...`, atau `+628...` diikuti 8 sampai 13 digit).
- Fungsi: Menormalisasi input nomor WhatsApp yang sering diketik dengan spasi atau tanda hubung, sekaligus menolak input sampah atau nomor asing palsu sebelum membuat baris baru di database.
- Kegunaan: Memastikan admin mendapat kontak WhatsApp yang benar-benar bisa dihubungi saat menindaklanjuti pertanyaan calon penyewa.
- Manfaat & Dampak: Sanitasi sebelum validasi meningkatkan kenyamanan pengguna karena tamu tidak perlu kesal gagal submit gara-gara mengetik spasi di nomor HP. Karena endpoint ini publik tanpa login, rute `/api/guest-chat/start` dipagari `throttle:5,1` di `routes/api.php` agar bot tidak bisa membanjiri tabel `guest_chat_threads`.

#### Baris 68-85: Pembuatan UUID token, hashing SHA-256 ke database, dan pengiriman token via JSON serta cookie
```php
        // Generate token and create thread
        $token = Str::uuid()->toString();
        $hashedToken = hash('sha256', $token);
        
        $thread = GuestChatThread::create([
            'session_token' => $hashedToken,
            'name' => $request->name,
            'no_hp' => $request->no_hp,
            'status' => 'active',
        ]);

        // Return token both in response and set as a cookie (valid for 30 days, readable by JS)
        return response()->json([
            'success' => true,
            'token' => $token,
            'thread' => $thread,
        ])->cookie('guest_chat_token', $token, 60 * 24 * 30, null, null, null, true); // 30 days, httpOnly = true
    }
```
- Arti: Membangkitkan UUID v4 acak (`$token`), menghitung hash SHA-256 (`$hashedToken`) untuk disimpan ke database bersama nama, nomor HP, dan status `'active'`, lalu mengembalikan `$token` mentah ke browser lewat dua jalur: field `'token'` di body JSON serta cookie `guest_chat_token` yang berlaku 30 hari (`60 * 24 * 30` menit) dengan argumen ke-7 (`$httpOnly`) bernilai `true`.
- Fungsi: Memberikan kunci sesi sekali-tampil (raw token hanya ada di respons pembuatan thread ini, tidak pernah tersimpan utuh di database) sehingga browser dapat melanjutkan percakapan selama 30 hari.
- Kegunaan: Menjaga agar calon penyewa yang menutup browser dan kembali besok masih bisa membaca balasan admin pada widget chat di halaman landing.
- Manfaat & Dampak: Ada dua detail teknis yang layak dicermati saat review kode:
  1. Komentar baris 79 tertulis `readable by JS`, padahal argumen ke-7 di baris 84 adalah `true` (`httpOnly = true`), yang artinya cookie tersebut justru tidak bisa dibaca oleh `document.cookie` di JS (browser hanya mengirimkannya otomatis ke server, sementara JS membaca token dari body JSON `response.token`).
  2. Respons JSON di baris 83 mengembalikan objek `$thread` utuh dari Eloquent. Jika model `GuestChatThread` tidak menyembunyikan kolom `session_token` di properti `$hidden`, maka hash SHA-256 ikut terkirim di respons JSON (meski tidak bisa dipakai langsung untuk login karena server akan meng-hash ulang input yang masuk). Selain itu, argumen ke-6 (`$secure`) diset `null` (mengikuti config session); di produksi HTTPS idealnya dipastikan `SESSION_SECURE_COOKIE=true`.

#### Baris 87-118: Method fetchMessages, hashing token, short-circuit cache 8 detik untuk thread closed, dan lookup DB
```php
    /**
     * Fetch messages for the current guest thread.
     */
    public function fetchMessages(Request $request): JsonResponse
    {
        $token = $this->extractToken($request);

        if (!$token) {
            return response()->json(['messages' => [], 'error' => 'Thread tidak ditemukan.'], 404);
        }

        $hashedToken = hash('sha256', $token);

        // Check short-term cache (TTL 8 seconds) for 'closed' status to avoid any DB queries
        $cachedStatus = Cache::get("guest_chat_closed_status_{$hashedToken}");
        if ($cachedStatus === 'closed') {
            $threadName = Cache::get("guest_chat_thread_name_{$hashedToken}", 'Guest');
            $cachedMessages = Cache::get("guest_chat_messages_{$hashedToken}", []);

            return response()->json([
                'messages' => $cachedMessages,
                'status' => 'closed',
                'thread_name' => $threadName,
            ]);
        }

        // Cache miss: query the DB
        $thread = $this->getThread($request);

        if (!$thread) {
            return response()->json(['messages' => [], 'error' => 'Thread tidak ditemukan.'], 404);
        }
```
- Arti: Mengekstrak token tamu dan meng-hash-nya dengan SHA-256. Sebelum menyentuh database, controller mengecek cache berdurasi 8 detik dengan key `guest_chat_closed_status_{$hashedToken}`. Jika thread tercatat sudah `'closed'`, controller langsung membalas dengan daftar pesan dan nama thread dari cache (0 query database). Jika cache kosong, barulah `getThread()` dipanggil ke MySQL.
- Fungsi: Menahan lonjakan polling dari tab browser pengunjung yang lupa ditutup setelah admin menutup sesi chat, sehingga database tidak terus-menerus dihujani query untuk thread yang sudah tidak akan menerima pesan baru lagi.
- Kegunaan: Mengamankan performa database pada halaman landing publik yang bisa dibuka banyak pengunjung secara bersamaan.
- Manfaat & Dampak: Pemakaian `$hashedToken` (bukan `$token` mentah) sebagai bagian dari key cache mencegah token mentah tamu muncul di log Redis/file cache server. Catatan kecil: ketika terjadi cache miss dan thread `'closed'` dimuat dengan parameter `after` > 0 (polling), `$cachedMessages` yang tersimpan di baris 169 nanti bisa berupa array kosong `[]`, sehingga muat ulang penuh dalam rentang 8 detik berikutnya akan menerima `[]` hingga cache 8 detik itu kedaluwarsa.

#### Baris 120-141: Caching status closed serta query pesan incremental vs 50 pesan terakhir
```php
        // If the thread is closed, cache its status and name
        if ($thread->status === 'closed') {
            Cache::put("guest_chat_closed_status_{$hashedToken}", 'closed', 8);
            Cache::put("guest_chat_thread_name_{$hashedToken}", $thread->name, 8);
        }

        $query = GuestChatMessage::where('guest_chat_thread_id', $thread->id);

        if ($request->has('after') && (int) $request->query('after') > 0) {
            $query->where('id', '>', (int) $request->query('after'));
            $messages = $query->orderBy('id', 'asc')
                ->with('sender:id,nama')
                ->get();
        } else {
            // First load: load last 50 messages to keep memory low, sorted chronologically (asc)
            $messages = $query->orderBy('id', 'desc')
                ->limit(50)
                ->with('sender:id,nama')
                ->get()
                ->reverse()
                ->values();
        }
```
- Arti: Menyimpan status `'closed'` dan nama thread ke cache selama 8 detik apabila thread berstatus tutup, kemudian memuat pesan milik thread tersebut baik secara incremental (`id > after`) maupun 50 pesan terbaru saat muat awal dengan eager loading `sender:id,nama`.
- Fungsi: Membatasi konsumsi memori PHP pada muat awal maksimal 50 baris pesan dan memanfaatkan primary key index pada polling berkala.
- Kegunaan: Menjaga respons API widget chat tetap cepat walau obrolan dengan tamu berlangsung panjang.
- Manfaat & Dampak: Hanya memuat kolom `id` dan `nama` dari relasi `sender` (admin) sehingga email, nomor HP, atau atribut akun admin lain tidak pernah masuk ke memori query.

#### Baris 143-155: Mark-as-read selektif pesan admin saat thread masih aktif
```php
        // Mark admin messages as read (only if active and unread admin messages exist)
        if ($thread->status === 'active') {
            $hasUnreadAdminMsg = $messages->contains(function ($msg) {
                return $msg->sender_type === 'admin' && !$msg->is_read;
            });

            if ($hasUnreadAdminMsg) {
                GuestChatMessage::where('guest_chat_thread_id', $thread->id)
                    ->where('sender_type', 'admin')
                    ->where('is_read', false)
                    ->update(['is_read' => true]);
            }
        }
```
- Arti: Jika thread masih `'active'` dan koleksi pesan yang baru diambil memuat minimal satu pesan dari `'admin'` yang belum terbaca (`is_read === false`), baru dijalankan query `UPDATE` untuk menandai pesan-pesan admin pada thread tersebut sebagai terbaca.
- Fungsi: Menandai keterbacaan balasan admin tanpa membebani database pada siklus polling kosong atau thread yang sudah ditutup.
- Kegunaan: Memberi informasi akurat apakah tamu sudah melihat balasan dari admin kost.
- Manfaat & Dampak: Pola pengecekan di memori sebelum `UPDATE` sama efisiennya dengan yang diterapkan di `ChatController::fetch()`.

#### Baris 157-177: Format pesan JSON, caching hasil akhir untuk thread closed, dan pengembalian respons
```php
        $formattedMessages = $messages->map(function ($msg) {
            return [
                'id' => $msg->id,
                'message' => $msg->message,
                'sender_type' => $msg->sender_type,
                'sender_name' => $msg->sender_type === 'guest' ? 'Anda' : ($msg->sender->nama ?? 'Admin'),
                'created_at' => $msg->created_at ? $msg->created_at->format('Y-m-d H:i:s') : '',
            ];
        })->toArray();

        // If the thread is closed, cache the final formatted messages to completely bypass DB next time
        if ($thread->status === 'closed') {
            Cache::put("guest_chat_messages_{$hashedToken}", $formattedMessages, 8);
        }

        return response()->json([
            'messages' => $formattedMessages,
            'status' => $thread->status,
            'thread_name' => $thread->name,
        ]);
    }
```
- Arti: Memformat setiap pesan menjadi array bersih (`id`, `message`, `sender_type`, `sender_name`, `created_at`), menyimpannya ke cache 8 detik jika thread sudah `'closed'`, lalu mengirimkan JSON respons berisi `messages`, `status`, dan `thread_name`.
- Fungsi: Menyediakan kontrak JSON yang konsisten bagi widget live chat di frontend landing page, menampilkan `'Anda'` untuk pesan tamu sendiri dan nama admin (atau fallback `'Admin'`) untuk balasan staf.
- Kegunaan: Memungkinkan widget chat langsung menampilkan riwayat percakapan beserta status apakah kotak input harus dikunci karena thread ditutup.
- Manfaat & Dampak: Pemanggilan `->toArray()` memastikan nilai yang masuk ke cache adalah array PHP polos, bukan koleksi Eloquent yang boros saat diserialisasi ke driver cache.

#### Baris 179-202: Method sendMessage, validasi panjang pesan, cek token, dan short-circuit cache
```php
    /**
     * Send a message from the guest.
     */
    public function sendMessage(Request $request): JsonResponse
    {
        $request->validate([
            'message' => ['required', 'string', 'max:2000'],
        ]);

        $token = $this->extractToken($request);

        if (!$token) {
            return response()->json(['success' => false, 'message' => 'Sesi chat telah kedaluwarsa atau tidak valid.'], 403);
        }

        $hashedToken = hash('sha256', $token);

        // Check short-term cache for 'closed' status to prevent DB transaction/queries instantly
        if (Cache::get("guest_chat_closed_status_{$hashedToken}") === 'closed') {
            return response()->json([
                'success' => false,
                'message' => 'Obrolan ini telah ditutup secara permanen oleh Admin.'
            ], 403);
        }
```
- Arti: Memvalidasi `message` wajib berupa string maksimal 2000 karakter, mengekstrak dan meng-hash token tamu dengan SHA-256, lalu langsung menolak dengan HTTP 403 jika token tidak ada atau status `'closed'` terdeteksi di cache.
- Fungsi: Memblokir pesan dari sesi tidak sah atau sesi yang baru saja ditutup sebelum sempat membuka transaksi dan row lock di database.
- Kegunaan: Menjaga pintu masuk pengiriman pesan tamu tetap tahan terhadap spam ke thread yang sudah selesai.
- Manfaat & Dampak: Batas `max:2000` mencegah payload raksasa memenuhi kolom database, sementara short-circuit cache mencegah database bekerja keras jika tamu (atau skrip otomatis) tetap memaksa klik kirim pada thread tertutup.

#### Baris 204-237: Transaksi DB dengan lockForUpdate, cek ulang status tutup, simpan pesan, dan komentar penutup
```php
        return \Illuminate\Support\Facades\DB::transaction(function () use ($request, $hashedToken) {
            // Lock the thread row for update to prevent concurrent updates or deletion
            $thread = $this->getThread($request, true);

            if (!$thread) {
                return response()->json(['success' => false, 'message' => 'Sesi chat telah kedaluwarsa atau tidak valid.'], 403);
            }

            if ($thread->status === 'closed') {
                Cache::put("guest_chat_closed_status_{$hashedToken}", 'closed', 8);
                Cache::put("guest_chat_thread_name_{$hashedToken}", $thread->name, 8);

                return response()->json([
                    'success' => false,
                    'message' => 'Obrolan ini telah ditutup secara permanen oleh Admin.'
                ], 403);
            }

            $message = GuestChatMessage::create([
                'guest_chat_thread_id' => $thread->id,
                'sender_type' => 'guest',
                'message' => $request->message,
                'is_read' => false,
            ]);

            return response()->json([
                'success' => true,
                'message' => $message,
            ]);
        });
    }
}

// Guest Inquiry API: Session-based lightweight live chat for prospective boarding tenants.
```
- Arti: Membuka `DB::transaction`, mengunci baris `GuestChatThread` lewat `$this->getThread($request, true)`, memverifikasi ulang bahwa thread masih ada dan belum `'closed'` (sekaligus mengisi cache 8 detik bila ternyata sudah tutup), kemudian memasukkan pesan baru dengan `sender_type => 'guest'` dan `is_read => false`. Baris 237 adalah komentar penanda fungsi file.
- Fungsi: Menjamin atomisitas antara pengecekan status thread dan penyimpanan pesan agar tidak muncul pesan nyasar sesaat setelah admin menekan tombol tutup atau hapus thread.
- Kegunaan: Melengkapi alur kirim pesan tamu yang langsung muncul di antrean inbox `Admin\GuestChatController`.
- Manfaat & Dampak: Perbedaan penting dibanding `ChatController::send()` terlihat jelas di baris 225: `$request->message` disimpan apa adanya tanpa `strip_tags()`. Artinya proteksi terhadap Stored XSS di panel admin maupun widget tamu bergantung penuh pada escaping di lapisan tampilan (Blade `{{ }}` atau `textContent` di JS). Selain itu, baris 74 (`'name' => $request->name`) di `startThread()` juga belum melewati `strip_tags()`.

**Catatan Baris Kritis**
- Baris 38, 70, 98, 194: Mekanisme hashing token memakai `hash('sha256', $token)`. Token mentah UUID (128-bit entropi) tidak pernah disimpan langsung di kolom `session_token` maupun di key cache; ini praktik penyimpanan bearer token yang baik dan jangan diubah ke plaintext.
- Baris 79-84: Terdapat ketidaksesuaian antara komentar (`readable by JS`) dan implementasi (`httpOnly = true`), serta `$thread` dikembalikan utuh di respons JSON. Pastikan atribut `session_token` disembunyikan pada model `GuestChatThread` dan cookie `secure` aktif di produksi HTTPS.
- Baris 206-220: Pemakaian `lockForUpdate()` di dalam transaksi mencegah race condition ketika tamu mengirim pesan bertepatan dengan admin menutup/menghapus thread.
- Baris 225: `$request->message` tidak disanitasi dengan `strip_tags()` seperti di `ChatController::send()`. Pastikan seluruh renderer frontend (khususnya panel admin di `/admin/guest-chats`) tidak pernah merender isi `message` atau `name` menggunakan `innerHTML` atau `{!! !!}` agar tidak memicu Stored XSS ke sesi admin.

---

## `app/Http/Controllers/Penyewa/DashboardController.php` (144 baris)

**Konteks File**
Controller ini merender tiga halaman utama portal penyewa: dashboard utama penyewa aktif (`GET /penyewa/dashboard`, route `penyewa.dashboard`, di balik middleware `ensure.tenant.active`), halaman daftar peraturan kost (`GET /penyewa/peraturan`, route `penyewa.peraturan`), dan dashboard khusus penyewa baru atau yang sedang menunggu konfirmasi reservasi (`GET /penyewa/reservasi-dashboard`, route `penyewa.reservasi.dashboard`). Seluruh data ditarik ketat berdasarkan `Auth::user()` sehingga penyewa hanya pernah melihat statistik, tagihan, dan reservasi miliknya sendiri.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, import, dan deklarasi class
```php
<?php

namespace App\Http\Controllers\Penyewa;

use App\Http\Controllers\Controller;
use App\Models\Tagihan;
use App\Models\Pengumuman;
use App\Models\Peraturan;
use Carbon\Carbon;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;
use Illuminate\Pagination\LengthAwarePaginator;

class DashboardController extends Controller
{
```
- Arti: Mendefinisikan `DashboardController` di namespace `App\Http\Controllers\Penyewa` beserta import model (`Tagihan`, `Pengumuman`, `Peraturan`), `Carbon` untuk manipulasi rentang bulan, facade `Auth`, return type `View`, dan `LengthAwarePaginator` untuk fallback paginasi kosong.
- Fungsi: Menyiapkan seluruh kelas yang diperlukan untuk menghitung metrik ringkas penyewa dan menyuplai data grafik ke template Blade.
- Kegunaan: Menjadi pintu utama informasi sewa kamar, riwayat pengeluaran 12 bulan, dan pengumuman kost bagi penghuni yang login.
- Manfaat & Dampak: Deklarasi return type `: View` pada seluruh method menjaga kontrak controller tetap tegas dan terdeteksi langsung oleh IDE maupun analisis statis jika terjadi salah return.

#### Baris 16-29: Method index, pengambilan user login, dan eager loading relasi kamar
```php
    /**
     * Display the tenant dashboard aligned with the admin dashboard metrics and charts.
     */
    public function index(): View
    {
        $user = Auth::user();
        $penyewa = $user->penyewa;

        if ($penyewa) {
            $penyewa->load(['kamar.fasilitas', 'user']);
        }

        $penyewaId = $penyewa?->id;
```
- Arti: Mengambil objek user yang sedang login, mengakses profil relasi `$user->penyewa`, lalu jika profil penyewa ada, langsung melakukan eager loading pada relasi bersarang `kamar.fasilitas` dan `user`. ID penyewa diambil aman memakai nullsafe operator `?->`.
- Fungsi: Memuat data kamar beserta daftar fasilitasnya dalam jumlah query minimal sebelum dilempar ke Blade view, sekaligus menjaga kode tidak crash bila suatu saat relasi `penyewa` bernilai `null`.
- Kegunaan: Data `kamar` dan `fasilitas` ditampilkan pada kartu informasi hunian penyewa di halaman dashboard.
- Manfaat & Dampak: Tanpa `load(['kamar.fasilitas', 'user'])`, looping daftar fasilitas kamar di Blade akan memicu N+1 query tambahan. Karena `$penyewaId` diturunkan langsung dari `Auth::user()`, tidak ada parameter ID dari URL yang bisa dimanipulasi (bebas IDOR).

#### Baris 30-57: Agregasi 4 metrik tagihan dalam satu kueri SQL, activeTagihan, dan latestTagihan
```php
        if ($penyewaId) {
            // Optimasi: Gabungkan kueri agregat 4 metrik status menjadi 1 kueri SQL tunggal
            $stats = Tagihan::where('penyewa_id', $penyewaId)
                ->selectRaw("
                    SUM(CASE WHEN status IN ('pending', 'terlambat') THEN 1 ELSE 0 END) as belum_lunas_count,
                    SUM(CASE WHEN status = 'lunas' THEN nominal_total ELSE 0 END) as total_paid,
                    SUM(CASE WHEN status = 'lunas' THEN 1 ELSE 0 END) as lunas_count,
                    SUM(CASE WHEN status IN ('kadaluarsa', 'gagal') THEN 1 ELSE 0 END) as gagal_count
                ")->first();

            $tagihanBelumLunas    = (int) ($stats->belum_lunas_count ?? 0);
            $totalPaidAmount      = (float) ($stats->total_paid ?? 0);
            $lunasCount           = (int) ($stats->lunas_count ?? 0);
            $gagalKadaluarsaCount = (int) ($stats->gagal_count ?? 0);

            $activeTagihan = Tagihan::where('penyewa_id', $penyewaId)
                ->whereIn('status', ['pending', 'terlambat', 'gagal'])
                ->first();

            $latestTagihan = Tagihan::where('penyewa_id', $penyewaId)
                ->orderBy('created_at', 'desc')
                ->paginate(10)
                ->withQueryString();
        } else {
            $tagihanBelumLunas = $totalPaidAmount = $lunasCount = $gagalKadaluarsaCount = 0;
            $activeTagihan = null;
            $latestTagihan = new LengthAwarePaginator([], 0, 10);
        }
```
- Arti: Jika `$penyewaId` tersedia, menjalankan satu query agregat SQL dengan empat ekspresi `SUM(CASE WHEN ...)` untuk menghitung jumlah tagihan belum lunas (`pending`/`terlambat`), total nominal yang sudah dibayar (`lunas`), jumlah tagihan lunas, dan jumlah tagihan gagal/kedaluwarsa. Selain itu diambil satu `$activeTagihan` (tagihan berjalan yang butuh aksi bayar) serta daftar `$latestTagihan` berpaginasi 10 baris per halaman. Bila `$penyewaId` kosong, seluruh nilai diset ke nol/null dan `$latestTagihan` diisi `LengthAwarePaginator` kosong.
- Fungsi: Menggantikan empat query `count()`/`sum()` terpisah menjadi satu kali scan indeks `penyewa_id` di MySQL, dan mencegah pemanggilan method seperti `$latestTagihan->links()` di Blade melempar error ketika profil penyewa tidak ada.
- Kegunaan: Memberi angka KPI kartu dashboard, menampilkan banner pengingat tagihan aktif (`$activeTagihan`), serta mengisi tabel riwayat tagihan terbaru di bagian bawah dashboard.
- Manfaat & Dampak: Pemakaian `?? 0` sangat penting karena fungsi `SUM()` di SQL mengembalikan `NULL` (bukan `0`) apabila penyewa belum memiliki satu pun baris di tabel `tagihan`. Catatan kecil pada `$activeTagihan`: query baris 45-47 tidak memakai `orderBy()`, sehingga jika suatu saat penyewa punya lebih dari satu tagihan tertunggak, urutan baris yang diambil bergantung pada default MySQL (biasanya primary key terkecil/paling lama).

#### Baris 59-64: Penyusunan metrik kartu ringkasan kamar dan sewa
```php
        // Summary Cards Metrics
        $nomorKamar    = $penyewa?->kamar?->nomor_kamar ?? '-';
        $lantaiKamar   = $penyewa?->kamar?->lantai ?? '-';
        $tipeKamar     = $penyewa?->kamar?->tipe ?? '-';
        $hargaSewa     = $penyewa ? ($penyewa->harga_sewa ?? ($penyewa->kamar?->harga_bulan ?? 0)) : 0;
        $depositAmount = $penyewa?->deposit ?? 0;
```
- Arti: Menyiapkan lima variabel datar untuk kartu ringkasan kamar (`nomorKamar`, `lantaiKamar`, `tipeKamar`, `hargaSewa`, `depositAmount`) dengan fallback `'-'` untuk teks dan `0` untuk angka.
- Fungsi: Menerapkan prioritas harga sewa: memakai `$penyewa->harga_sewa` (harga kesepakatan khusus/kontrak penyewa) lebih dulu, dan baru jatuh ke `$penyewa->kamar?->harga_bulan` bila harga khusus belum diset.
- Kegunaan: Menampilkan ringkasan kontrak kamar yang akurat meskipun tarif standar kamar di master data sudah naik setelah penyewa masuk.
- Manfaat & Dampak: Chaining nullsafe operator `?->` melindungi halaman dari error `Attempt to read property on null` apabila kamar penyewa sempat terlepas atau di-soft-delete.

#### Baris 66-92: Perhitungan grafik pengeluaran 12 bulan terakhir secara batch
```php
        // Ambil data pengeluaran 12 bulan sekaligus
        $labelsBulan = [];
        $dataPemasukan = []; // Penamaan dipertahankan untuk kompatibilitas Blade view

        if ($penyewaId) {
            $startDate = Carbon::now()->subMonths(11)->startOfMonth();
            $endDate = Carbon::now()->endOfMonth();

            $tagihanBulanan = Tagihan::where('penyewa_id', $penyewaId)
                ->where('status', 'lunas')
                ->whereBetween('tanggal_tagihan', [$startDate, $endDate])
                ->get()
                ->groupBy(fn($item) => Carbon::parse($item->tanggal_tagihan)->format('Y-m'))
                ->map(fn($group) => $group->sum('nominal_total'));

            for ($i = 11; $i >= 0; $i--) {
                $date = Carbon::now()->subMonths($i);
                $key = $date->format('Y-m');
                $labelsBulan[] = $date->format('M Y');
                $dataPemasukan[] = $tagihanBulanan->has($key) ? (float) $tagihanBulanan->get($key) : 0.0;
            }
        } else {
            for ($i = 11; $i >= 0; $i--) {
                $labelsBulan[] = Carbon::now()->subMonths($i)->format('M Y');
                $dataPemasukan[] = 0.0;
            }
        }
```
- Arti: Menarik seluruh tagihan `'lunas'` milik penyewa dalam rentang 12 bulan terakhir (dari awal bulan 11 bulan lalu hingga akhir bulan ini) dalam satu query, mengelompokkannya berdasarkan format `Y-m`, lalu menjumlahkan `nominal_total` tiap bulan. Loop mundur dari `$i = 11` sampai `0` membangun 12 label bulan (`M Y`) dan 12 angka paralel (mengisi `0.0` pada bulan tanpa transaksi).
- Fungsi: Menghindari antipola 12 query terpisah di dalam loop `for`, sekaligus menjamin sumbu X grafik selalu menampilkan 12 bulan utuh tanpa bolong.
- Kegunaan: Menyuplai data seri grafik batang/garis riwayat pembayaran penyewa selama setahun terakhir. Nama variabel `$dataPemasukan` sengaja dipertahankan karena template chart dipakai ulang dengan komponen dashboard admin.
- Manfaat & Dampak: Catatan halus pada `Carbon::now()->subMonths($i)` di baris 82 dan 89: pada tanggal 29, 30, atau 31 (terutama tanggal 31 Maret), `Carbon::now()->subMonths(1)` bisa mengalami month overflow (misalnya 31 Maret dikurangi 1 bulan meloncat ke 3 Maret, bukan Februari) jika tidak memakai `startOfMonth()->subMonths($i)` atau `subMonthsNoOverflow($i)`. Ini adalah jebakan klasik Carbon yang patut diwaspadai saat akhir bulan.

#### Baris 94-121: Aliasing variabel kompatibilitas chart, pengumuman aktif, dan render view
```php
        // Variable Aliasing Kompatibilitas View Chart
        $tersedia    = $lunasCount;
        $terisi      = $tagihanBelumLunas;
        $maintenance = $gagalKadaluarsaCount;

        $pengumuman = Pengumuman::where('is_active', true)->latest()->get();

        return view('penyewa.dashboard', compact(
            'user',
            'penyewa',
            'nomorKamar',
            'lantaiKamar',
            'tipeKamar',
            'hargaSewa',
            'depositAmount',
            'tagihanBelumLunas',
            'totalPaidAmount',
            'lunasCount',
            'labelsBulan',
            'dataPemasukan',
            'tersedia',
            'terisi',
            'maintenance',
            'latestTagihan',
            'activeTagihan',
            'pengumuman'
        ));
    }
```
- Arti: Membuat tiga variabel alias (`$tersedia`, `$terisi`, `$maintenance`) yang masing-masing menampung hitungan tagihan lunas, belum lunas, dan gagal/kedaluwarsa agar selaras dengan skrip chart donat yang berbagi struktur dengan dashboard admin, memuat seluruh `Pengumuman` dengan `is_active = true` urut terbaru, lalu mengirim 18 variabel ke view `penyewa.dashboard`.
- Fungsi: Menyatukan data KPI, grafik 12 bulan, grafik status tagihan, tabel tagihan, dan papan pengumuman kost ke dalam satu halaman Blade.
- Kegunaan: Memberi gambaran cepat kondisi hunian dan informasi penting dari pengelola kost begitu penyewa masuk ke dashboard.
- Manfaat & Dampak: Mengubah atau menghapus alias `$tersedia`, `$terisi`, `$maintenance` tanpa menyesuaikan view `penyewa.dashboard` akan langsung memicu error `Undefined variable` pada script Chart.js di halaman tersebut.

#### Baris 123-129: Method peraturan untuk halaman tata tertib kost
```php
    public function peraturan(): View
    {
        $user = Auth::user();
        $peraturan = Peraturan::orderBy('urutan', 'asc')->get();

        return view('penyewa.peraturan', compact('user', 'peraturan'));
    }
```
- Arti: Mengambil user aktif serta seluruh baris tabel `peraturan` yang diurutkan menaik menurut kolom `urutan`, lalu mengembalikan view `penyewa.peraturan`.
- Fungsi: Menyajikan daftar aturan dan tata tertib Asri Boarding House sesuai urutan prioritas yang diatur admin di panel manajemen peraturan.
- Kegunaan: Bisa diakses baik oleh penyewa aktif maupun penyewa dengan reservasi pending (rutenya berada di luar grup middleware `ensure.tenant.active`).
- Manfaat & Dampak: Query sederhana dan deterministik; jika `orderBy('urutan', 'asc')` dihapus, tata tertib tampil acak sesuai urutan insert sehingga menyulitkan penghuni membaca aturan dari poin pertama.

#### Baris 131-144: Method dashboardPending untuk penyewa belum aktif
```php
    /**
     * Display the dedicated dashboard for tenants with pending/inactive reservations.
     */
    public function dashboardPending(): View
    {
        $user = Auth::user();
        $latestReservasi = $user->reservasi()
            ->whereIn('status', ['pending', 'dp', 'lunas'])
            ->latest()
            ->first();

        return view('penyewa.dashboard-pending', compact('user', 'latestReservasi'));
    }
}
```
- Arti: Mengambil user yang login beserta satu reservasi terbarunya yang masih berstatus dalam proses (`pending`, `dp`, atau `lunas`), lalu merender view `penyewa.dashboard-pending`.
- Fungsi: Menjadi halaman tujuan otomatis bagi akun ber-role `penyewa` yang belum berstatus penghuni aktif (baru mendaftar, sedang menunggu pembayaran/konfirmasi admin, atau baru selesai checkout).
- Kegunaan: Menampilkan status progres reservasi terbaru (tautan lanjut bayar, tombol chat admin, atau ajakan memesan kamar baru bila `$latestReservasi` bernilai `null`).
- Manfaat & Dampak: Memfilter berdasarkan relasi `$user->reservasi()` menjaga isolasi data antar akun tanpa butuh parameter ID di URL.

**Catatan Baris Kritis**
- Baris 21-28 & 136-140: Semua query di controller ini di-scope langsung ke `Auth::user()` tanpa menerima input parameter model atau ID dari request, sehingga secara struktural aman dari IDOR.
- Baris 81-91: Penggunaan `Carbon::now()->subMonths($i)` tanpa `startOfMonth()` atau `subMonthsNoOverflow()` berpotensi menggandakan label bulan pada tanggal 29-31 (misalnya pada 31 Maret, `subMonths(1)` menghasilkan bulan Maret lagi, bukan Februari) dan menyebabkan data pengeluaran bulan Februari terlewat dari grafik.
- Baris 31-38: Ekspresi `selectRaw` hanya berisi string SQL statis tanpa interpolasi variabel input user, sehingga bebas dari risiko SQL injection.

---

## `app/Http/Controllers/Penyewa/ReservasiController.php` (347 baris)

**Konteks File**
Controller ini mengelola seluruh perjalanan reservasi kamar di portal penyewa: melihat daftar pemesanan (`GET /penyewa/reservasi/pemesanan`), mengajukan reservasi baru (`POST /penyewa/reservasi`), membuka halaman pembayaran sekaligus sinkronisasi fallback ke Midtrans (`GET /penyewa/reservasi/{reservasi}` dan `/pembayaran`), membatalkan reservasi (`POST /penyewa/reservasi/{reservasi}/batal`), meninjau riwayat pembayaran gabungan (`GET /penyewa/reservasi/pembayaran`), serta membuka ruang dan riwayat chat reservasi (`GET /penyewa/reservasi/{reservasi}/chat` dan `/riwayat-chat`). Controller ini bekerja sama erat dengan `StoreReservasiRequest`, `ReservasiService`, `ReservasiPolicy`, dan API status transaksi Midtrans.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Namespace, import, dan constructor property promotion ReservasiService
```php
<?php

namespace App\Http\Controllers\Penyewa;

use App\Http\Controllers\Controller;
use App\Http\Requests\StoreReservasiRequest;
use App\Models\Reservasi;
use App\Models\Tagihan;
use App\Services\ReservasiService;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;
use Illuminate\View\View;
use Illuminate\Http\RedirectResponse;
use Illuminate\Pagination\LengthAwarePaginator;

class ReservasiController extends Controller
{
    /**
     * Inject the ReservasiService dependency.
     */
    public function __construct(protected ReservasiService $reservasiService)
    {
    }
```
- Arti: Mendeklarasikan `ReservasiController`, mengimpor `StoreReservasiRequest`, model `Reservasi` dan `Tagihan`, `ReservasiService`, facade `Auth`, `Http`, `Log`, serta menyuntikkan `$reservasiService` melalui sintaks constructor property promotion PHP 8.
- Fungsi: Menyediakan akses ke `ReservasiService` untuk operasi tulis bisnis (pembuatan dan pembatalan reservasi) yang membutuhkan transaksi database dan kalkulasi harga kamar.
- Kegunaan: Memisahkan urusan validasi form serta kalkulasi durasi/DP dari tanggung jawab HTTP controller.
- Manfaat & Dampak: Controller tetap bersih dan service bisa diuji atau dipanggil ulang dari tempat lain tanpa duplikasi logika.

#### Baris 26-57: Method index, agregasi statistik reservasi via selectRaw, dan paginasi
```php
    /**
     * Display a listing of the tenant's reservations.
     */
    public function index(): View
    {
        $user = Auth::user();

        // Hitung statistik langsung via SQL raw select agar hemat memori
        $stats = $user->reservasi()
            ->selectRaw("
                COUNT(*) as total,
                SUM(CASE WHEN status = 'pending' THEN 1 ELSE 0 END) as pending,
                SUM(CASE WHEN status IN ('dp', 'lunas', 'dikonfirmasi') THEN 1 ELSE 0 END) as aktif,
                SUM(CASE WHEN status = 'batal' THEN 1 ELSE 0 END) as batal
            ")
            ->first();

        $totalPemesanan = $stats->total ?? 0;
        $menungguBayar  = $stats->pending ?? 0;
        $pemesananAktif = $stats->aktif ?? 0;
        $pemesananBatal = $stats->batal ?? 0;

        $reservasi = $user->reservasi()->with('kamar')->latest()->paginate(10)->withQueryString();

        return view('reservasi.index', compact(
            'reservasi', 
            'totalPemesanan', 
            'menungguBayar', 
            'pemesananAktif', 
            'pemesananBatal'
        ));
    }
```
- Arti: Menghitung empat angka ringkasan reservasi milik `$user` (`total`, `pending`, `aktif` yang mencakup `dp`/`lunas`/`dikonfirmasi`, serta `batal`) lewat satu kueri `selectRaw()`, lalu mengambil daftar reservasi berpaginasi 10 baris per halaman dengan eager loading `kamar` untuk dikirim ke view `reservasi.index`.
- Fungsi: Memindahkan agregasi hitungan ke level database sehingga PHP tidak perlu menarik ratusan baris reservasi ke RAM hanya untuk menampilkan angka kartu ringkasan.
- Kegunaan: Menampilkan halaman "Daftar Pemesanan" penyewa lengkap dengan statistik cepat di bagian atas tabel.
- Manfaat & Dampak: Seluruh query diikat lewat relasi `$user->reservasi()` (otomatis `WHERE user_id = Auth::id()`), sehingga penyewa mustahil melihat reservasi akun lain. Eager loading `with('kamar')` juga mencegah N+1 query saat merender nomor dan tipe kamar di setiap baris tabel.

#### Baris 59-81: Method store, validasi StoreReservasiRequest, injeksi user_id, dan delegasi ke service
```php
    /**
     * Store a newly created reservation in storage.
     */
    public function store(StoreReservasiRequest $request): RedirectResponse
    {
        $data = $request->validated();
        $data['user_id'] = Auth::id();

        try {
            $reservasi = $this->reservasiService->buatReservasi($data);

            return redirect()
                ->route('penyewa.reservasi.pembayaran', $reservasi->id)
                ->with('success', 'Reservasi berhasil dibuat! Silakan lakukan pembayaran.');
        } catch (\Illuminate\Validation\ValidationException $e) {
            throw $e;
        } catch (\Exception $e) {
            return redirect()
                ->back()
                ->withErrors(['tanggal_mulai' => $e->getMessage()])
                ->withInput();
        }
    }
```
- Arti: Menerima data yang sudah lolos validasi `StoreReservasiRequest` (`kamar_id`, `tipe_sewa`, `tanggal_mulai`, `durasi`, `is_dp`), menyisipkan `$data['user_id'] = Auth::id()` secara paksa dari sesi server, lalu menyerahkannya ke `ReservasiService::buatReservasi()`. Bila berhasil, redirect ke halaman pembayaran reservasi; bila muncul `ValidationException`, dilempar ulang agar ditangani mekanisme validasi Laravel; bila muncul `\Exception` bisnis lain (seperti kamar sudah dibooking), dikembalikan ke form sebelumnya dengan pesan error menempel di field `tanggal_mulai` sambil mempertahankan input lama (`withInput()`).
- Fungsi: Memastikan reservasi baru selalu terbuat atas nama akun yang sedang login dan memberi pesan kesalahan spesifik tanpa melempar halaman 500 ketika bentrok jadwal terjadi.
- Kegunaan: Menjadi endpoint submit formulir booking kamar dari halaman detail kamar publik bagi user yang sudah login.
- Manfaat & Dampak: Mengisi `user_id` langsung dari `Auth::id()` (bukan dari input form) mencegah pemalsuan identitas pemesan. Memisahkan `catch (ValidationException)` sebelum `catch (\Exception)` memastikan error validasi per-field dari service tidak tertelan dan salah alamat ke kolom `tanggal_mulai`.

#### Baris 83-105: Method show, otorisasi anti-IDOR, dan redirect anti-"nyangkut" pasca checkout
```php
    /**
     * Display the reservation payment / detail page.
     * Otomatis sinkronisasi status pembayaran dari Midtrans API jika masih pending,
     * sebagai fallback apabila webhook Midtrans gagal terkirim (misal: ngrok timeout).
     */
    public function show(Reservasi $reservasi): View|RedirectResponse
    {
        $this->authorize('view', $reservasi);

        // Jika penyewa sudah di-checkout oleh admin (status nonaktif) dan reservasi ini
        // bukan lagi dalam proses (bukan pending/dp), arahkan ke dashboard reservasi
        // agar penyewa bisa melakukan reservasi baru. Ini mencegah halaman "nyangkut".
        $user = Auth::user();
        $penyewa = $user->penyewa;
        $isCheckedOut = $penyewa && $penyewa->status === 'nonaktif';
        // 'lunas' adalah status aktif menunggu konfirmasi admin, bukan completed.
        $reservasiIsCompleted = in_array($reservasi->status, ['dikonfirmasi', 'batal', 'gagal', 'selesai']);

        if ($isCheckedOut && $reservasiIsCompleted) {
            return redirect()
                ->route('penyewa.reservasi.dashboard')
                ->with('info', 'Masa sewa Anda telah selesai. Silakan buat reservasi baru untuk menyewa kembali.');
        }
```
- Arti: Memverifikasi kepemilikan reservasi lewat `$this->authorize('view', $reservasi)` (`ReservasiPolicy::view`), lalu memeriksa apakah penyewa sudah berstatus `'nonaktif'` (sudah di-checkout admin) sekaligus reservasi yang dibuka termasuk status selesai (`dikonfirmasi`, `batal`, `gagal`, atau `selesai`). Jika keduanya terpenuhi, user langsung diarahkan ke `penyewa.reservasi.dashboard`.
- Fungsi: Pertama, mencegah IDOR agar penyewa tidak bisa membuka detail atau halaman pembayaran milik reservasi orang lain dengan mengubah angka ID di URL. Kedua, memperbaiki pengalaman pengguna mantan penghuni yang membuka tautan bookmark lama atau redirect login lama ke reservasi terdahulu agar tidak terjebak di halaman mati.
- Kegunaan: Melayani dua rute sekaligus (`penyewa.reservasi.show` dan `penyewa.reservasi.pembayaran`) untuk memantau status serta melanjutkan pembayaran reservasi.
- Manfaat & Dampak: Status `'lunas'` sengaja tidak dimasukkan ke daftar `$reservasiIsCompleted` karena bagi penyewa lama yang memesan kamar lagi (meski profil `penyewa` lamanya masih `'nonaktif'`), reservasi baru berstatus `'lunas'` sedang menunggu konfirmasi admin dan tetap harus bisa dilihat detailnya.

#### Baris 107-126: Pemicuan fallback sync ke Midtrans API dan render reservasi.show
```php
        // FALLBACK: Jika status masih pending dan sudah ada snap_token,
        // cek langsung ke Midtrans API apakah pembayaran sudah berhasil.
        // Bisa dinonaktifkan via MIDTRANS_SYNC_FALLBACK_ENABLED=false di .env
        // untuk keperluan testing webhook secara mandiri.
        if ($reservasi->status === 'pending' && $reservasi->order_id && config('midtrans.sync_fallback_enabled', true)) {
            try {
                $this->syncStatusFromMidtrans($reservasi);
                $reservasi->refresh(); // Reload data terbaru dari database
            } catch (\Exception $e) {
                // Gagal sinkronisasi tidak boleh menghalangi halaman terbuka
                Log::warning('Gagal sinkronisasi status Midtrans saat show: ' . $e->getMessage(), [
                    'reservasi_id' => $reservasi->id,
                ]);
            }
        }

        $clientKey = config('midtrans.client_key');

        return view('reservasi.show', compact('reservasi', 'clientKey'));
    }
```
- Arti: Ketika status reservasi masih `'pending'`, kolom `order_id` sudah terisi, dan konfigurasi `midtrans.sync_fallback_enabled` aktif (default `true`), controller memanggil `$this->syncStatusFromMidtrans($reservasi)` lalu memanggil `$reservasi->refresh()` agar perubahan status dari database langsung terbaca. Jika terjadi error jaringan atau API, error hanya dicatat ke `Log::warning` tanpa merusak render halaman. Terakhir, `midtrans.client_key` (bukan `server_key`) dikirim ke view `reservasi.show`.
- Fungsi: Menjadi jalur penyelamat otomatis apabila webhook Midtrans gagal mencapai server (misalnya saat testing lokal dengan ngrok terputus atau jaringan payment gateway sempat lambat). Begitu penyewa me-refresh halaman setelah transfer, status langsung tersinkron.
- Kegunaan: Memberi kepastian instan kepada penyewa di halaman pembayaran sekaligus tetap mengirim `client_key` publik yang dibutuhkan script Snap.js Midtrans di browser.
- Manfaat & Dampak: Adanya saklar `.env` (`MIDTRANS_SYNC_FALLBACK_ENABLED`) memudahkan QA menguji alur webhook murni tanpa terintervensi sinkronisasi otomatis. Mengirim hanya `client_key` menjaga kerahasiaan `server_key` agar tidak pernah bocor ke HTML browser.

#### Baris 128-165: Method privat syncStatusFromMidtrans, panggilan HTTP Midtrans, dan cabang non-sukses
```php
    /**
     * Sinkronisasi status reservasi dengan mengecek langsung ke Midtrans Transaction Status API.
     * Dipanggil sebagai fallback ketika webhook tidak terkirim (misal: ngrok timeout).
     *
     * Keamanan setara dengan Webhook controller:
     * 1. Validasi Gross Amount — uang yang dibayar harus cocok dengan tagihan
     * 2. Cek Double-Booking — kamar tidak boleh sudah dipesan orang lain pada tanggal yang sama
     * 3. DB Transaction + Row Lock — mencegah race condition jika request masuk secara bersamaan
     */
    private function syncStatusFromMidtrans(Reservasi $reservasi): void
    {
        $orderId   = $reservasi->order_id;
        $serverKey = config('midtrans.server_key');

        $baseUrl = config('midtrans.is_production')
            ? "https://api.midtrans.com/v2/{$orderId}/status"
            : "https://api.sandbox.midtrans.com/v2/{$orderId}/status";

        // Tanya langsung ke Midtrans API dengan timeout ketat (5 detik)
        $response = Http::withBasicAuth($serverKey, '')
            ->timeout(5)
            ->get($baseUrl);

        if (!$response->successful()) {
            return;
        }

        $txStatus    = $response->json('transaction_status');
        $grossAmount = $response->json('gross_amount');
        $transactionId = $response->json('transaction_id');

        // Hanya proses jika Midtrans konfirmasi pembayaran berhasil
        if (!in_array($txStatus, ['settlement', 'capture'])) {
            if (in_array($txStatus, ['deny', 'cancel', 'expire'])) {
                $reservasi->update(['status' => 'batal']);
            }
            return;
        }
```
- Arti: Memilih URL API Midtrans (production atau sandbox), menembak endpoint `GET /v2/{orderId}/status` memakai HTTP Basic Auth dengan `$serverKey` sebagai username dan string kosong sebagai password serta batas waktu 5 detik. Jika respons tidak sukses (misalnya 404 karena user baru membuka popup tapi belum memilih kanal bayar), method langsung berhenti. Jika `transaction_status` adalah `deny`, `cancel`, atau `expire`, status reservasi langsung diubah menjadi `'batal'`; hanya status `settlement` atau `capture` yang lanjut ke blok transaksi database.
- Fungsi: Melakukan pull status langsung ke sumber kebenaran (server Midtrans) dengan keamanan server-to-server sehingga user tidak bisa memanipulasi hasil status pembayaran lewat parameter browser.
- Kegunaan: Memastikan halaman `show()` tidak menggantung terlalu lama saat Midtrans lambat berkat `timeout(5)`.
- Manfaat & Dampak: Ada celah konkurensi kecil di baris 161-163: pembaruan `$reservasi->update(['status' => 'batal'])` dijalankan di luar `DB::transaction` dan tanpa `lockForUpdate()` maupun pengecekan ulang `$reservasi->order_id` atau status terbaru. Jika pada saat bersamaan penyewa sudah membuka tab lain untuk membuat token baru atau webhook sukses baru saja commit, baris 162 berisiko menimpa status reservasi menjadi `'batal'` tanpa lock.

#### Baris 167-195: Transaksi DB dengan lockForUpdate, idempotency check, dan Layer 1 validasi gross_amount
```php
        // Jalankan seluruh validasi & update di dalam DB Transaction dengan Row Lock
        \Illuminate\Support\Facades\DB::transaction(function () use ($reservasi, $grossAmount, $transactionId, $txStatus, $orderId) {
            // LAYER 3: Row Lock — kunci baris di DB agar tidak ada proses lain yang bisa
            // membaca/menulis data reservasi ini secara bersamaan (mencegah race condition)
            $locked = Reservasi::where('id', $reservasi->id)->lockForUpdate()->first();

            if (!$locked) {
                return;
            }

            // IDEMPOTENCY: Jika sudah diproses (misal oleh webhook yang datang terlambat), hentikan
            if (in_array($locked->status, ['dp', 'lunas', 'dikonfirmasi'])) {
                return;
            }

            // LAYER 1: VALIDASI GROSS AMOUNT
            // Uang yang dibayar harus persis sama dengan tagihan yang tersimpan di database.
            // Mencegah bug jika admin mengubah harga kamar SETELAH penyewa sudah klik bayar.
            $expectedAmount = $locked->is_dp ? $locked->nominal_dp : $locked->total_harga;
            if (abs((float) $grossAmount - (float) $expectedAmount) > 0.01) {
                Log::error('Midtrans fallback sync: gross_amount TIDAK COCOK dengan tagihan database', [
                    'reservasi_id'    => $locked->id,
                    'order_id'        => $orderId,
                    'dibayar_midtrans' => $grossAmount,
                    'tagihan_database' => $expectedAmount,
                ]);
                // Jangan update status — biarkan admin menangani secara manual
                return;
            }
```
- Arti: Membuka transaksi database, mengunci baris `Reservasi` memakai `lockForUpdate()`, berhenti seketika bila statusnya sudah `'dp'`, `'lunas'`, atau `'dikonfirmasi'` (idempotency check), lalu mencocokkan `$grossAmount` dari API Midtrans terhadap `nominal_dp` atau `total_harga` dengan toleransi `0.01`. Bila tidak cocok, error dicatat ke log dan proses dihentikan tanpa mengubah status.
- Fungsi: Menyamakan standar keamanan finansial dan konkurensi jalur fallback sync dengan jalur webhook di `MidtransReservasiCallbackController`.
- Kegunaan: Mencegah event `ReservasiDibayar` dan notifikasi jalan dua kali saat webhook Midtrans tiba di detik yang sama dengan penyewa me-refresh halaman pembayaran, sekaligus menolak pelunasan bila ada selisih nominal.
- Manfaat & Dampak: Pemakaian `lockForUpdate()` yang konsisten pada primary key `reservasi.id` membuat jalur fallback dan jalur webhook saling mengantre dengan rapi.

#### Baris 197-238: Layer 2 cek double-booking, update status dp/lunas, dan pemicuan event ReservasiDibayar
```php
            // LAYER 2: CEK DOUBLE-BOOKING
            // Pastikan tidak ada reservasi lain yang sudah 'dikonfirmasi/dp/lunas' untuk
            // kamar yang sama pada rentang tanggal yang tumpang-tindih.
            $hasDoubleBooking = Reservasi::isKamarTerbooking(
                $locked->kamar_id,
                $locked->tanggal_mulai->toDateString(),
                $locked->tanggal_selesai->toDateString(),
                $locked->id // Kecualikan diri sendiri dari pengecekan
            );

            if ($hasDoubleBooking) {
                Log::error('Midtrans fallback sync: Double-booking terdeteksi saat konfirmasi pembayaran', [
                    'reservasi_id' => $locked->id,
                    'order_id'     => $orderId,
                    'kamar_id'     => $locked->kamar_id,
                ]);
                $locked->update([
                    'status'          => 'batal',
                    'transaction_id'  => $transactionId,
                    'catatan_admin'   => 'Double-booking terdeteksi saat sinkronisasi status Midtrans (fallback). Diperlukan refund manual oleh admin.',
                ]);
                return;
            }

            // Semua validasi lolos — update status menjadi dp/lunas
            $statusTarget = $locked->is_dp ? 'dp' : 'lunas';
            $locked->update([
                'status'             => $statusTarget,
                'metode_pembayaran'  => 'midtrans',
                'tanggal_konfirmasi' => now(),
                'transaction_id'     => $transactionId,
            ]);

            event(new \App\Events\ReservasiDibayar($locked));

            Log::info('Midtrans fallback sync: status berhasil diperbarui (dengan validasi penuh)', [
                'reservasi_id' => $locked->id,
                'order_id'     => $orderId,
                'new_status'   => $statusTarget,
            ]);
        });
    }
```
- Arti: Mengecek potensi bentrok jadwal kamar lewat `Reservasi::isKamarTerbooking()`. Bila bentrok, reservasi ditandai `'batal'` dengan `transaction_id` dan `catatan_admin` untuk refund manual; bila aman, status diperbarui ke `'dp'` atau `'lunas'`, `metode_pembayaran`, `tanggal_konfirmasi`, dan `transaction_id` disimpan, lalu event `ReservasiDibayar` dipicu dan keberhasilan sinkronisasi dicatat ke `Log::info`.
- Fungsi: Menyelesaikan konfirmasi pembayaran dari jalur fallback dengan jaminan keamanan dan alur notifikasi yang identik dengan webhook.
- Kegunaan: Memastikan admin tetap menerima notifikasi pembayaran masuk (lewat listener `ReservasiDibayar`) meskipun webhook Midtrans gagal datang.
- Manfaat & Dampak: Catatan audit kecil: seperti di `MidtransReservasiCallbackController`, lock baris hanya diambil pada `Reservasi`, belum pada `Kamar`, dan saat double-booking di baris 213-217 kolom `metode_pembayaran` tidak ikut diisi `'midtrans'` (berbeda sedikit dengan webhook controller yang mengisinya). Selain itu, logika transaksi di method ini nyaris duplikat dengan `MidtransReservasiCallbackController::handle()`, sehingga jika aturan bisnis berubah di satu tempat, tempat satunya wajib ikut diperbarui agar tidak timpang.

#### Baris 240-258: Method batal, otorisasi Policy update, guard status pending, dan pembatalan
```php
    /**
     * Cancel the reservation by the tenant.
     */
    public function batal(Reservasi $reservasi): RedirectResponse
    {
        $this->authorize('update', $reservasi);

        if ($reservasi->status !== 'pending') {
            return redirect()
                ->back()
                ->with('error', 'Hanya reservasi berstatus PENDING yang dapat dibatalkan.');
        }

        $this->reservasiService->batalkanReservasi($reservasi);

        return redirect()
                ->route('landing.index')
                ->with('success', 'Reservasi Anda telah berhasil dibatalkan.');
    }
```
- Arti: Memeriksa hak akses `'update'` melalui `ReservasiPolicy::update()` (`$user->id === $reservasi->user_id`), membatasi pembatalan hanya jika status masih `'pending'`, lalu memanggil `ReservasiService::batalkanReservasi()` dan mengarahkan penyewa kembali ke halaman landing dengan pesan flash sukses.
- Fungsi: Melindungi reservasi milik orang lain dari aksi pembatalan paksa (IDOR) dan mencegah penyewa membatalkan sepihak reservasi yang sudah dibayar (`dp`, `lunas`, atau `dikonfirmasi`).
- Kegunaan: Memungkinkan calon penyewa melepas kamar yang terlanjur dipesan jika berubah pikiran sebelum melakukan pembayaran.
- Manfaat & Dampak: Tanpa guard `$reservasi->status !== 'pending'`, penyewa yang sudah transfer DP bisa membatalkan sendiri reservasi tanpa alur refund admin sehingga catatan keuangan jadi rancu.

#### Baris 260-287: Method riwayatPembayaran (bagian 1): penarikan koleksi dan statistik tanpa double-counting
```php
    /**
     * Display the tenant's payment history.
     */
    public function riwayatPembayaran(): View
    {
        $user = Auth::user();
        $penyewaId = $user->penyewa?->id;

        // 1. Koleksi untuk statistik pembayaran
        $allReservasi = $user->reservasi()->latest()->get();
        $allTagihan = $penyewaId 
            ? Tagihan::where('penyewa_id', $penyewaId)->with('pembayaran')->orderBy('created_at', 'desc')->get()
            : collect();

        // Hitung statistik untuk view
        $totalBookingPaid = $allReservasi->whereIn('status', ['dp', 'lunas', 'dikonfirmasi'])->reduce(function($carry, $item) {
            return $carry + ($item->is_dp ? (float)$item->nominal_dp : (float)$item->total_harga);
        }, 0);

        $totalBillsPaid = $allTagihan->where('status', 'lunas')->reject(function($t) {
            return str_contains($t->keterangan ?? '', 'Full Payment');
        })->sum('nominal_total');

        $successTransCount = $allReservasi->whereIn('status', ['dp', 'lunas', 'dikonfirmasi'])->count() + 
            $allTagihan->where('status', 'lunas')->reject(function($t) {
                return str_contains($t->keterangan ?? '', 'Full Payment');
            })->count();
```
- Arti: Memuat seluruh reservasi milik `$user` dan seluruh tagihan milik `$penyewaId`, lalu menghitung tiga angka statistik di PHP: total uang pembayaran reservasi (`$totalBookingPaid`, memakai `nominal_dp` bila DP atau `total_harga` bila lunas), total uang tagihan bulanan lunas (`$totalBillsPaid`) dengan mengecualikan tagihan yang keterangannya mengandung `'Full Payment'`, serta total jumlah transaksi sukses gabungan (`$successTransCount`).
- Fungsi: Menggabungkan histori keuangan dari dua siklus berbeda (fase reservasi awal dan fase penghuni bulanan) ke dalam satu ringkasan tanpa menghitung ganda pembayaran reservasi Full Payment yang juga dibuatkan entri tagihan lunasnya saat konfirmasi admin.
- Kegunaan: Memberi penyewa total pengeluaran sewa yang akurat sepanjang tinggal di Asri Boarding House.
- Manfaat & Dampak: Pengecualian `str_contains($t->keterangan ?? '', 'Full Payment')` sangat spesifik terhadap teks keterangan yang digenerate sistem saat konfirmasi reservasi; kalau suatu saat redaksi `'Full Payment'` di service diubah, total transaksi di halaman ini akan jadi dua kali lipat. Dari sisi efisiensi, memuat penuh `$allReservasi` dan `$allTagihan` masih aman untuk skala satu penyewa (biasanya belasan sampai puluhan baris), meski tidak sehemat `selectRaw` di `index()`.

#### Baris 288-318: Method riwayatPembayaran (bagian 2): dual-paginator independen dan render view
```php
        // 2. Paginated listings
        $reservasi = $user->reservasi()
            ->with('kamar')
            ->latest()
            ->paginate(10, ['*'], 'page_reservasi')
            ->withQueryString();

        if ($penyewaId) {
            $tagihan = Tagihan::where('penyewa_id', $penyewaId)
                ->with(['penyewa.kamar', 'pembayaran'])
                ->orderBy('created_at', 'desc')
                ->paginate(10, ['*'], 'page_tagihan')
                ->withQueryString();
        } else {
            $tagihan = new LengthAwarePaginator([], 0, 10, 1, [
                'path' => request()->url(),
                'query' => request()->query(),
                'pageName' => 'page_tagihan'
            ]);
        }

        return view('penyewa.riwayat-pembayaran', compact(
            'allReservasi', 
            'allTagihan', 
            'reservasi', 
            'tagihan',
            'totalBookingPaid',
            'totalBillsPaid',
            'successTransCount'
        ));
    }
```
- Arti: Membuat dua paginator terpisah pada halaman yang sama dengan nama parameter query berbeda: `page_reservasi` untuk daftar reservasi dan `page_tagihan` untuk daftar tagihan (beserta fallback `LengthAwarePaginator` kosong jika user belum punya profil `penyewa`), keduanya dilengkapi `withQueryString()`, lalu merender view `penyewa.riwayat-pembayaran`.
- Fungsi: Mencegah tabrakan nomor halaman antara tab/tabel Reservasi dan tab/tabel Tagihan. Ketika penyewa membuka halaman 2 pada tabel Tagihan (`?page_tagihan=2`), posisi halaman tabel Reservasi (`page_reservasi`) tidak ikut berpindah.
- Kegunaan: Menampilkan histori pembayaran lengkap dengan tautan cetak nota dan status pembayaran pada satu halaman terpadu.
- Manfaat & Dampak: Tanpa membedakan `pageName` (`page_reservasi` vs `page_tagihan`), kedua tabel akan sama-sama membaca `?page=` sehingga perpindahan halaman satu tabel mengacaukan tabel lainnya.

#### Baris 320-328: Method chat dengan otorisasi anti-IDOR ReservasiPolicy::chat
```php
    /**
     * Display the dedicated chat page for a reservation.
     */
    public function chat(Reservasi $reservasi): View
    {
        $this->authorize('chat', $reservasi);

        return view('penyewa.chat', compact('reservasi'));
    }
```
- Arti: Mengecek hak akses `'chat'` pada `$reservasi` lewat `ReservasiPolicy::chat()` lalu menampilkan halaman Blade `penyewa.chat`.
- Fungsi: Menjadi halaman antarmuka yang nantinya memanggil endpoint AJAX `ChatController::fetch()` dan `ChatController::send()` di `/chat-box/{reservasi}`.
- Kegunaan: Memberi penyewa ruang tanya jawab privat dengan admin seputar pemesanan kamarnya.
- Manfaat & Dampak: Otorisasi di level halaman HTML ini melengkapi otorisasi di level JSON `ChatController` sehingga pihak yang bukan pemilik bahkan tidak bisa melihat detail header reservasi di halaman chat (403 Forbidden).

#### Baris 330-347: Method riwayatChat dengan eager loading dan hitungan ruang obrolan aktif
```php
    /**
     * Display a listing of all chat rooms (reservations).
     */
    public function riwayatChat(): View
    {
        $user = Auth::user();
        
        $reservasi = $user->reservasi()
            ->with(['kamar', 'latestChatMessage.sender'])
            ->latest()
            ->get();

        $totalChatRooms = $reservasi->count();
        $activeChatRooms = $reservasi->filter(fn($item) => in_array($item->status, ['pending', 'dp', 'lunas']))->count();

        return view('penyewa.riwayat-chat', compact('reservasi', 'totalChatRooms', 'activeChatRooms'));
    }
}
```
- Arti: Mengambil seluruh reservasi milik `$user` sambil melakukan eager loading relasi `kamar` dan `latestChatMessage.sender` (relasi `hasOne()->latestOfMany('id')` pada model `Reservasi`), menghitung total ruang obrolan serta jumlah obrolan yang masih aktif (`pending`, `dp`, atau `lunas`), lalu mengirimkannya ke view `penyewa.riwayat-chat`.
- Fungsi: Menyajikan halaman daftar percakapan (mirip inbox) dengan cuplikan pesan terakhir dan nama pengirimnya tanpa memicu N+1 query di dalam loop Blade.
- Kegunaan: Memudahkan penyewa menemukan kembali obrolan dari reservasi lama maupun reservasi yang sedang berjalan.
- Manfaat & Dampak: Definisi status aktif (`['pending', 'dp', 'lunas']`) di baris 343 selaras penuh dengan kondisi `$isClosed` di `ChatController`, sehingga badge status "Aktif" atau "Ditutup" di daftar inbox selalu cocok dengan kondisi kotak ketik di dalam ruang obrolan.

**Catatan Baris Kritis**
- Baris 65: Penetapan `$data['user_id'] = Auth::id()` wajib dipertahankan agar user tidak dapat menyuntikkan `user_id` orang lain lewat request body.
- Baris 90, 245, 325: Tiga titik pemeriksaan otorisasi anti-IDOR (`$this->authorize('view'|'update'|'chat', $reservasi)`). Jika salah satu dihapus, penyewa lain dapat mengintip detail bayar, membatalkan reservasi, atau membuka halaman chat orang lain hanya dengan menebak ID reservasi.
- Baris 161-163: Pembaruan status menjadi `'batal'` di `syncStatusFromMidtrans()` berjalan tanpa `DB::transaction`, tanpa `lockForUpdate()`, dan tanpa memeriksa ulang apakah `order_id` atau status di database sudah berubah. Berisiko race condition jika berbarengan dengan retry token baru atau webhook masuk.
- Baris 168-237: Logika validasi nominal, pengecekan double-booking, dan event `ReservasiDibayar` di sini merupakan duplikat dari `MidtransReservasiCallbackController::handle()`, dan sama-sama hanya mengunci baris `Reservasi` (belum mengunci `Kamar`). Perubahan aturan pembayaran wajib disinkronkan di kedua file, atau idealnya ditarik ke satu service bersama.
- Baris 279-286: Logika filter string `'Full Payment'` rentan patah diam-diam jika format kalimat `keterangan` tagihan suatu saat berubah di service konfirmasi reservasi.

---

## `app/Http/Controllers/Penyewa/TagihanController.php` (93 baris)

**Konteks File**
Controller ini mengatur tampilan tagihan sewa bulanan dan halaman cetak kuitansi pembayaran di portal penyewa aktif. Ketiga rutenya terdaftar di `routes/web.php` di dalam grup middleware `ensure.tenant.active`: `GET /penyewa/tagihan` (`penyewa.tagihan.index`), `GET /penyewa/tagihan/{tagihan}` (`penyewa.tagihan.show`), dan `GET /penyewa/nota/{pembayaran}/cetak` (`penyewa.nota.cetak`). Otorisasi kepemilikan ditangani lewat `TagihanPolicy` dan `PembayaranPolicy`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import, dan deklarasi class
```php
<?php

namespace App\Http\Controllers\Penyewa;

use App\Http\Controllers\Controller;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Models\Setting;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

class TagihanController extends Controller
{
```
- Arti: Mendeklarasikan `TagihanController` di namespace `App\Http\Controllers\Penyewa` dengan import model `Tagihan`, `Pembayaran`, dan `Setting`, facade `Auth`, serta return type `View`.
- Fungsi: Menyiapkan kelas baca-saja (read-only) untuk menampilkan daftar tagihan, detail satu tagihan beserta tombol bayar Snap Midtrans, dan halaman cetak nota pembayaran.
- Kegunaan: Menjadi pusat pemantauan kewajiban sewa bulanan bagi penghuni kost aktif.
- Manfaat & Dampak: Seluruh aksi mutasi bayar (penerbitan Snap Token dan pembaruan status lunas) dipisah ke `SnapTokenController` dan `MidtransCallbackController`, sehingga controller ini tetap fokus pada penyajian data dan cetak kuitansi.

#### Baris 14-52: Method index, agregasi 4 metrik unpaid/paid via SQL tunggal, dan paginasi
```php
    /**
     * Display a listing of the resource for tenant.
     */
    public function index(): View
    {
        $penyewaId = Auth::user()->penyewa?->id;
        
        if ($penyewaId) {
            // Optimasi: Agregasi langsung via Kueri SQL tanpa memuat seluruh baris ke RAM
            $stats = Tagihan::where('penyewa_id', $penyewaId)
                ->selectRaw("
                    SUM(CASE WHEN status IN ('pending', 'terlambat') THEN 1 ELSE 0 END) as unpaid_count,
                    SUM(CASE WHEN status IN ('pending', 'terlambat') THEN nominal_total ELSE 0 END) as unpaid_nominal,
                    SUM(CASE WHEN status = 'lunas' THEN 1 ELSE 0 END) as paid_count,
                    SUM(CASE WHEN status = 'lunas' THEN nominal_total ELSE 0 END) as paid_nominal
                ")->first();

            $unpaidCount   = (int) ($stats->unpaid_count ?? 0);
            $unpaidNominal = (float) ($stats->unpaid_nominal ?? 0);
            $paidCount     = (int) ($stats->paid_count ?? 0);
            $paidNominal   = (float) ($stats->paid_nominal ?? 0);

            $tagihan = Tagihan::where('penyewa_id', $penyewaId)
                ->orderBy('created_at', 'desc')
                ->paginate(10)
                ->withQueryString();
        } else {
            $tagihan = new \Illuminate\Pagination\LengthAwarePaginator([], 0, 10);
            $unpaidCount = $unpaidNominal = $paidCount = $paidNominal = 0;
        }

        return view('penyewa.tagihan.index', compact(
            'tagihan', 
            'unpaidCount',
            'unpaidNominal',
            'paidCount',
            'paidNominal'
        ));
    }
```
- Arti: Mengambil ID profil penyewa dari user yang login, lalu jika ada, menghitung empat angka ringkasan (jumlah dan total nominal tagihan belum lunas berstatus `'pending'`/`'terlambat'`, serta jumlah dan total nominal tagihan `'lunas'`) dalam satu kueri `selectRaw()`. Diikuti query paginasi 10 baris terbaru per halaman, atau fallback `LengthAwarePaginator` kosong jika `$penyewaId` bernilai `null`.
- Fungsi: Menampilkan halaman daftar tagihan penyewa dengan kartu statistik tunggakan dan riwayat pembayaran secara hemat memori.
- Kegunaan: Memudahkan penghuni melihat berapa total tagihan yang masih harus segera dibayar dibandingkan total yang sudah dilunasi.
- Manfaat & Dampak: Penyaringan `where('penyewa_id', $penyewaId)` langsung dari sesi login memastikan tidak ada data tagihan milik penghuni kamar lain yang ikut terhitung maupun tampil di tabel.

#### Baris 54-64: Method show, otorisasi anti-IDOR via TagihanPolicy, dan eager loading
```php
    /**
     * Display the specified resource for tenant.
     */
    public function show(Tagihan $tagihan): View
    {
        // Refaktor Otorisasi: Menggunakan TagihanPolicy
        $this->authorize('view', $tagihan);

        $tagihan->load(['penyewa.kamar', 'pembayaran']);
        return view('penyewa.tagihan.show', compact('tagihan'));
    }
```
- Arti: Menerima model `Tagihan` dari route parameter `{tagihan}`, memverifikasi izin `'view'` melalui `TagihanPolicy::view()`, memuat relasi `penyewa.kamar` dan `pembayaran`, lalu merender `penyewa.tagihan.show`.
- Fungsi: `TagihanPolicy::view()` hanya meloloskan `admin` atau pemilik sah (`$tagihan->penyewa?->user_id === $user->id`). Siapa pun selain pemilik tagihan langsung ditolak 403 Forbidden.
- Kegunaan: Menampilkan rincian pokok sewa, denda (jika ada), riwayat percobaan pembayaran Midtrans/tunai, serta tombol untuk memanggil `SnapTokenController::generate()`.
- Manfaat & Dampak: Eager loading `load(['penyewa.kamar', 'pembayaran'])` dilakukan sesudah `$this->authorize()` agar server tidak membuang query database tambahan untuk request yang tidak sah.

#### Baris 66-93: Method cetakNota, otorisasi PembayaranPolicy, hitung deposit, dan render nota
```php
    /**
     * Tampilkan halaman cetak nota pembayaran (client-side PDF rendering).
     * PDF di-generate di browser penyewa menggunakan html2pdf.js — zero server load.
     */
    public function cetakNota(Pembayaran $pembayaran): View
    {
        if (!$pembayaran->tagihan) {
            abort(404, 'Data tagihan untuk pembayaran ini tidak ditemukan.');
        }

        // Otorisasi: penyewa hanya bisa cetak nota miliknya sendiri
        $this->authorize('downloadNota', $pembayaran);

        $pembayaran->load(['tagihan.penyewa.user', 'tagihan.penyewa.kamar']);
        $tagihan  = $pembayaran->tagihan;
        $penyewa  = $tagihan->penyewa;

        $nominalDeposit  = $tagihan->nominal_total - $tagihan->nominal_pokok - $tagihan->nominal_denda;
        $appName         = Setting::get('logo_text', 'Asri Boarding House');
        $contactAddress  = Setting::get('contact_address');
        $contactWhatsapp = Setting::get('contact_whatsapp');

        return view('nota.cetak', compact(
            'pembayaran', 'tagihan', 'penyewa',
            'nominalDeposit', 'appName', 'contactAddress', 'contactWhatsapp'
        ));
    }
}
```
- Arti: Memastikan relasi `$pembayaran->tagihan` ada (jika tidak, `abort(404)`), menjalankan `$this->authorize('downloadNota', $pembayaran)` yang memanggil `PembayaranPolicy::downloadNota()`, melakukan eager loading `tagihan.penyewa.user` dan `tagihan.penyewa.kamar`, menghitung selisih `$nominalDeposit`, mengambil metadata brand/kontak dari model `Setting`, lalu merender template `nota.cetak`.
- Fungsi: Menyiapkan tampilan kuitansi siap cetak yang dikonversi menjadi file PDF di browser penyewa memakai `html2pdf.js` tanpa membebani CPU/RAM server dengan DomPDF.
- Kegunaan: Memberi penyewa bukti bayar resmi lengkap dengan nama usaha, alamat, nomor WhatsApp pengelola, rincian pokok, denda, serta komponen deposit.
- Manfaat & Dampak: `PembayaranPolicy::downloadNota()` memeriksa `$pembayaran->tagihan?->penyewa_id === $user->penyewa?->id`, menutup celah IDOR jika penyewa mencoba mengganti `{pembayaran}` di URL `/penyewa/nota/99/cetak` untuk mengunduh kuitansi orang lain (yang berisi nama lengkap, nomor kamar, dan nominal sewa). Perlu diperhatikan baris 83: rumus `$nominalDeposit = $tagihan->nominal_total - $tagihan->nominal_pokok - $tagihan->nominal_denda` mengasumsikan semua kelebihan `nominal_total` di atas `nominal_pokok + nominal_denda` pasti adalah uang deposit. Jika suatu hari ada komponen biaya lain atau diskon yang membuat nilai selisih menjadi negatif atau berbeda dari deposit sebenarnya, angka pada nota bisa meleset.

**Catatan Baris Kritis**
- Baris 60 & 77: Dua pagar utama anti-IDOR di controller ini (`$this->authorize('view', $tagihan)` dan `$this->authorize('downloadNota', $pembayaran)`). Tanpa keduanya, data finansial dan nota pembayaran seluruh penghuni dapat diintip hanya dengan menebak ID berurutan.
- Baris 72-77: Pengecekan `!$pembayaran->tagihan` dijalankan sebelum `authorize()`, sehingga untuk record `Pembayaran` yatim (tanpa tagihan) sistem langsung mengembalikan 404.
- Baris 83: Perhitungan `$nominalDeposit` diturunkan secara aritmetis dari `nominal_total - nominal_pokok - nominal_denda`, bukan dari kolom eksplisit `deposit` pada tagihan; jaga konsistensi pembentuk `nominal_total` saat membuat tagihan awal agar nota tetap akurat.

---

## `app/Http/Controllers/Penyewa/KeluhanController.php` (110 baris)

**Konteks File**
Controller ini menangani fitur pelaporan keluhan atau kerusakan fasilitas kost oleh penyewa: melihat dan mencari riwayat keluhan sendiri (`GET /penyewa/keluhan`), membuka form buat keluhan (`GET /penyewa/keluhan/create`), mengirim keluhan baru beserta lampiran foto bukti (`POST /penyewa/keluhan`), serta melihat detail keluhan dan tanggapan admin (`GET /penyewa/keluhan/{keluhan}`). Rutenya berada di `routes/web.php` di luar `ensure.tenant.active` (sehingga penyewa nonaktif masih bisa melihat riwayat keluhan lamanya), namun aksi pembuatan keluhan baru dijaga ketat agar hanya penyewa berstatus `'aktif'` yang diizinkan.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, import, dan deklarasi class
```php
<?php

namespace App\Http\Controllers\Penyewa;

use App\Http\Controllers\Controller;
use App\Http\Requests\Penyewa\StoreKeluhanRequest;
use App\Models\Keluhan;
use App\Events\KeluhanDibuat;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;
use Illuminate\View\View;

class KeluhanController extends Controller
{
```
- Arti: Mendefinisikan `KeluhanController` beserta import Form Request `StoreKeluhanRequest`, model `Keluhan`, event `KeluhanDibuat`, facade `Auth`, `DB`, `Storage`, dan return type HTTP/View.
- Fungsi: Menyiapkan perangkat untuk pencatatan keluhan, penyimpanan foto bukti ke disk publik, dan pengiriman notifikasi keluhan baru ke admin lewat sistem event Laravel.
- Kegunaan: Menjadi jembatan komunikasi gangguan kamar (air mati, AC bocor, kebersihan, keamanan) dari penghuni ke pengelola kost.
- Manfaat & Dampak: Pemakaian `StoreKeluhanRequest` memisahkan seluruh aturan validasi (panjang judul/deskripsi, whitelist kategori, batas file gambar 2MB, serta sanitasi `strip_tags`) dari logika controller.

#### Baris 18-48: Method index, filter status whitelist, pencarian search terkelompok, dan isolasi penyewa
```php
    /**
     * Display a listing of complaints for the current tenant.
     */
    public function index(Request $request): View
    {
        $status = $request->query('status');
        $search = $request->query('search');

        $penyewaId = Auth::user()->penyewa?->id;
        
        if ($penyewaId) {
            $query = Keluhan::where('penyewa_id', $penyewaId)->orderBy('created_at', 'desc');

            if ($status && in_array($status, ['pending', 'diproses', 'selesai'])) {
                $query->where('status', $status);
            }

            if ($request->filled('search')) {
                $query->where(function ($q) use ($search) {
                    $q->where('judul', 'like', "%{$search}%")
                      ->orWhere('deskripsi', 'like', "%{$search}%");
                });
            }

            $keluhan = $query->paginate(10)->withQueryString();
        } else {
            $keluhan = new \Illuminate\Pagination\LengthAwarePaginator([], 0, 10);
        }

        return view('penyewa.keluhan.index', compact('keluhan', 'status'));
    }
```
- Arti: Membaca filter query string `status` dan `search`, mengambil `$penyewaId` dari user login, membangun query `Keluhan::where('penyewa_id', $penyewaId)` urut terbaru, menyaring status hanya jika cocok dengan whitelist `['pending', 'diproses', 'selesai']`, serta menyaring kata kunci pada `judul` atau `deskripsi` di dalam sub-closure `where(function ($q) ...)`. Hasilnya dipaginasi 10 baris per halaman dengan `withQueryString()`.
- Fungsi: Menyediakan halaman daftar keluhan yang bisa difilter dan dicari tanpa kehilangan parameter pencarian saat penyewa berpindah halaman paginasi.
- Kegunaan: Memudahkan penyewa memantau progres penanganan laporannya (apakah masih `pending`, sedang `diproses`, atau sudah `selesai`).
- Manfaat & Dampak: Pembungkusan `orWhere('deskripsi', ...)` di dalam closure `where(function ($q) ...)` pada baris 36-39 adalah detail keamanan yang langsung menentukan batas akses data. Dengan closure itu, SQL yang dihasilkan adalah `WHERE penyewa_id = ? AND (judul LIKE ? OR deskripsi LIKE ?)`. Andaikan closure itu dihilangkan, operator precedence SQL akan membacanya sebagai `(penyewa_id = ? AND judul LIKE ?) OR deskripsi LIKE ?`, yang langsung membocorkan keluhan milik penghuni lain ketika kata kunci cocok dengan deskripsi mereka. Selain itu, parameter `like` diikat lewat PDO parameter binding bawaan Query Builder sehingga aman dari SQL injection.

#### Baris 50-59: Method create dan guard status penyewa aktif
```php
    public function create(): View|RedirectResponse
    {
        $penyewa = Auth::user()->penyewa;
        if (!$penyewa || $penyewa->status !== 'aktif') {
            return redirect()->route('penyewa.keluhan.index')
                ->with('error', 'Akses ditolak. Hanya penyewa aktif yang dapat membuat keluhan.');
        }

        return view('penyewa.keluhan.create');
    }
```
- Arti: Mengambil profil `$penyewa` milik user yang login; jika belum memiliki profil penyewa atau statusnya bukan `'aktif'` (misalnya sudah checkout/`nonaktif` atau baru mendaftar reservasi), langsung mengarahkan kembali ke `penyewa.keluhan.index` dengan flash error. Jika aktif, menampilkan form `penyewa.keluhan.create`.
- Fungsi: Mencegah calon penyewa yang belum menghuni kamar atau mantan penyewa yang sudah pindah untuk membuka formulir pengajuan keluhan baru.
- Kegunaan: Menjaga antrean keluhan di panel admin tetap bersih dan hanya berisi laporan dari penghuni yang saat ini benar-benar tinggal di kost.
- Manfaat & Dampak: Aturan yang sama juga ditegakkan pada `StoreKeluhanRequest::authorize()` di sisi `POST /penyewa/keluhan`, sehingga meskipun seseorang mencoba menembak langsung endpoint POST tanpa lewat halaman form `create`, server tetap menolaknya.

#### Baris 61-98: Method store, upload foto_bukti, transaksi DB, event KeluhanDibuat, dan cleanup anti-dangling-file
```php
    /**
     * Store a newly created complaint in storage.
     */
    public function store(StoreKeluhanRequest $request): RedirectResponse
    {
        $penyewa = $request->user()->penyewa;
        $validated = $request->validated();

        $fotoPath = null;
        if ($request->hasFile('foto_bukti')) {
            $fotoPath = $request->file('foto_bukti')->store('keluhan', 'public');
        }

        try {
            $keluhan = DB::transaction(function () use ($penyewa, $validated, $fotoPath) {
                return Keluhan::create([
                    'penyewa_id' => $penyewa->id,
                    'judul' => $validated['judul'],
                    'kategori' => $validated['kategori'],
                    'deskripsi' => $validated['deskripsi'],
                    'foto_bukti' => $fotoPath,
                    'status' => 'pending',
                ]);
            });

            // Trigger event to send WhatsApp notification to admin
            event(new KeluhanDibuat($keluhan));

            return redirect()->route('penyewa.keluhan.index')
                ->with('success', 'Keluhan Anda berhasil dikirim.');
        } catch (\Throwable $e) {
            // Hapus file bukti jika insert database gagal untuk mencegah dangling file
            if ($fotoPath && Storage::disk('public')->exists($fotoPath)) {
                Storage::disk('public')->delete($fotoPath);
            }
            throw $e;
        }
    }
```
- Arti: Mengambil data penyewa dan array `$validated` dari `StoreKeluhanRequest` (yang sudah memastikan penyewa berstatus `'aktif'`, membersihkan `judul` dan `deskripsi` dengan `strip_tags()`, serta membatasi gambar maksimal 2MB berformat `jpeg,png,jpg,webp`). Jika ada file `foto_bukti`, file disimpan ke folder `keluhan` pada disk `public`. Selanjutnya baris `Keluhan` dibuat di dalam `DB::transaction` dengan `penyewa_id` dari `$penyewa->id` dan `status => 'pending'`, lalu event `KeluhanDibuat` dipicu sebelum redirect sukses. Bila terjadi `\Throwable` di dalam blok `try`, file foto yang telanjur diunggah dihapus kembali dari disk lalu exception dilempar ulang.
- Fungsi: Mencatat laporan keluhan beserta bukti foto secara rapi dan memicu notifikasi WhatsApp ke admin agar penanganan lebih cepat.
- Kegunaan: Mengamankan penyimpanan disk server dari penumpukan gambar yatim (dangling file) saat terjadi kegagalan insert database.
- Manfaat & Dampak: Pengisian `penyewa_id` dari `$request->user()->penyewa->id` dan `status => 'pending'` secara eksplisit menutup celah mass assignment / tampering (penyewa tidak bisa memalsukan keluhan atas nama orang lain atau langsung menyetel status `'selesai'`). Namun ada satu detail halus pada posisi baris 87: `event(new KeluhanDibuat($keluhan))` diletakkan di dalam blok `try` yang sama dengan cleanup file! Apabila `DB::transaction` sudah sukses commit lalu listener notifikasi WhatsApp melempar exception sinkron, blok `catch` akan menghapus `foto_bukti` yang sebenarnya sudah direferensikan oleh baris `keluhan` yang tersimpan di database, sehingga gambar menjadi rusak (broken link). Memindahkan `event()` ke luar blok `try/catch` cleanup file (atau membungkus `event()` secara terpisah) akan menghindarkan efek samping ini.

#### Baris 100-110: Method show dan otorisasi anti-IDOR KeluhanPolicy::view
```php
    /**
     * Display the specified complaint.
     */
    public function show(Keluhan $keluhan): View
    {
        // Refaktor Otorisasi: Menggunakan KeluhanPolicy
        $this->authorize('view', $keluhan);

        return view('penyewa.keluhan.show', compact('keluhan'));
    }
}
```
- Arti: Memeriksa hak akses `'view'` pada `$keluhan` lewat `KeluhanPolicy::view()` (`admin` atau `$keluhan->penyewa?->user_id === $user->id`) sebelum merender halaman detail `penyewa.keluhan.show`.
- Fungsi: Memblokir akses penyewa lain yang mencoba mengganti angka ID di URL `/penyewa/keluhan/{keluhan}` untuk membaca isi keluhan, foto kamar, atau balasan admin milik orang lain.
- Kegunaan: Memberi akses baca detail keluhan lengkap bagi pemiliknya, termasuk mantan penyewa yang ingin meninjau riwayat laporan terdahulu.
- Manfaat & Dampak: Tanpa baris 106, seluruh foto bukti ruangan dan keluhan pribadi antar penghuni kost dapat diintip lewat enumerasi ID sederhana (IDOR).

**Catatan Baris Kritis**
- Baris 36-39: Pengelompokan `orWhere` di dalam closure `$query->where(function ($q) ...)` wajib dipertahankan; membongkarnya akan merusak filter `penyewa_id` dan menciptakan kebocoran data lintas penyewa saat fitur pencarian digunakan.
- Baris 53 & 66: Otorisasi penyewa aktif dijaga di dua sisi (`create()` dan `StoreKeluhanRequest::authorize()`). Jika `StoreKeluhanRequest` diubah hingga meloloskan user tanpa profil `penyewa`, baris 77 (`$penyewa->id`) akan melempar error akses properti pada `null`.
- Baris 87-96: Karena `event(new KeluhanDibuat($keluhan))` berada di dalam `try` yang sama dengan rollback file foto, kegagalan sinkron pada listener event setelah DB commit dapat menghapus file foto milik record `Keluhan` yang sudah tersimpan.
- Baris 106: `$this->authorize('view', $keluhan)` adalah garis pertahanan anti-IDOR utama untuk halaman detail keluhan dan lampiran fotonya.

---

## `app/Http/Controllers/Penyewa/NotifikasiController.php` (48 baris)

**Konteks File**
Controller ringkas ini melayani satu halaman di portal penyewa: `GET /penyewa/notifikasi` (`penyewa.notifikasi.index`), yang menampilkan riwayat log notifikasi WhatsApp dan email yang pernah dikirim sistem kepada penyewa yang sedang login. Rutenya berada di `routes/web.php` di bawah grup `penyewa.` dan mengandalkan `NotifikasiService::formatLogMessage()` untuk menyusun teks pesan cadangan apabila entri log lama di tabel `log_notifikasi` belum menyimpan isi teks di kolom `pesan`.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, import, dan constructor property promotion NotifikasiService
```php
<?php

namespace App\Http\Controllers\Penyewa;

use App\Http\Controllers\Controller;
use App\Models\LogNotifikasi;
use App\Services\NotifikasiService;
use Illuminate\View\View;
use Illuminate\Pagination\LengthAwarePaginator;

class NotifikasiController extends Controller
{
    /**
     * Inject NotifikasiService dependency.
     */
    public function __construct(protected NotifikasiService $notifikasiService)
    {
    }
```
- Arti: Mendeklarasikan `NotifikasiController` di namespace `App\Http\Controllers\Penyewa`, mengimpor `LogNotifikasi`, `NotifikasiService`, `View`, dan `LengthAwarePaginator`, lalu menyuntikkan `$notifikasiService` lewat constructor property promotion.
- Fungsi: Menghubungkan controller riwayat notifikasi dengan generator template pesan di `NotifikasiService`.
- Kegunaan: Menjaga agar logika penyusunan ulang kalimat notifikasi (tagihan baru, denda, pengingat jatuh tempo, pembayaran sukses, welcome penyewa) tidak ditulis ulang di controller maupun di Blade.
- Manfaat & Dampak: Perubahan redaksi template di `NotifikasiService` otomatis tercermin pula pada log-log lama yang kolom `pesan`-nya kosong.

#### Baris 20-35: Method index, isolasi penyewaId, eager loading tagihan.pembayaran, dan paginasi
```php
    /**
     * Tampilkan riwayat notifikasi untuk penyewa yang sedang login dengan eager loading.
     */
    public function index(): View
    {
        $penyewa = auth()->user()?->penyewa;
        $penyewaId = $penyewa?->id;
        
        // Optimasi: Gunakan Eager Loading untuk relasi tagihan dan pembayaran
        $logs = $penyewaId 
            ? LogNotifikasi::with(['tagihan.pembayaran'])
                ->where('penyewa_id', $penyewaId)
                ->latest('id')
                ->paginate(10)
                ->withQueryString()
            : new LengthAwarePaginator([], 0, 10);
```
- Arti: Mengambil profil `$penyewa` dari user login secara aman lewat nullsafe operator `?->`. Jika `$penyewaId` ada, menarik 10 baris terbaru (`latest('id')`) dari `LogNotifikasi` yang khusus milik `$penyewaId` sambil melakukan eager loading `tagihan.pembayaran` dan mempertahankan query string paginasi. Jika user belum punya profil penyewa, membuat `LengthAwarePaginator` kosong.
- Fungsi: Membatasi data secara ketat ke milik penyewa sendiri dan mencegah N+1 query saat `formatLogMessage()` mengakses `$log->tagihan` dan `$tagihan->pembayaran` di langkah berikutnya.
- Kegunaan: Menampilkan daftar log pengiriman pengingat sewa, konfirmasi pembayaran, maupun pengumuman ke akun penyewa.
- Manfaat & Dampak: Mengurutkan berdasarkan `latest('id')` memakai primary key auto-increment lebih cepat daripada mengurutkan berdasarkan `created_at` yang mungkin tidak terindeks, sekaligus konsisten ketika dua notifikasi (WhatsApp dan email) tercatat di detik yang sama.

#### Baris 37-48: Transformasi koleksi logs untuk fallback pesan dan render view
```php
        if ($penyewa && $logs->count() > 0) {
            $logs->getCollection()->transform(function ($log) use ($penyewa) {
                if (empty($log->pesan)) {
                    $log->pesan = $this->notifikasiService->formatLogMessage($log, $penyewa);
                }
                return $log;
            });
        }

        return view('penyewa.notifikasi.index', compact('logs'));
    }
}
```
- Arti: Jika penyewa ada dan halaman paginasi memuat minimal satu baris log, menjalankan `transform()` pada koleksi internal paginator. Untuk setiap `$log` yang kolom `pesan`-nya kosong, atribut `$log->pesan` diisi sementara di memori dengan hasil `$this->notifikasiService->formatLogMessage($log, $penyewa)`, kemudian `$logs` dikirim ke view `penyewa.notifikasi.index`.
- Fungsi: Menjaga kompatibilitas mundur (backward compatibility) terhadap baris `log_notifikasi` historis yang dibuat sebelum kolom `pesan` disimpan langsung saat pengiriman, tanpa mengubah isi database dan tanpa merusak metadata paginasi (`total`, `links`, `currentPage`).
- Kegunaan: Memastikan tidak ada kartu notifikasi yang tampil kosong melompong di layar penyewa hanya karena data lama tidak memiliki teks tersimpan.
- Manfaat & Dampak: Karena hanya `getCollection()->transform(...)` yang dijalankan tanpa memanggil `$log->save()`, tidak ada beban query `UPDATE` pada request `GET` ini. Catatan kecil performa: jika `$log->pesan` kosong dan `formatLogMessage()` memanggil template yang membaca relasi `$penyewa->kamar` atau `$penyewa->user`, relasi `kamar` dan `user` belum di-eager-load pada `$penyewa` di baris 25 (meski maksimal hanya terpicu sekali pada objek `$penyewa` yang sama karena sudah di-cache di instance model `$penyewa`).

**Catatan Baris Kritis**
- Baris 25-31: Isolasi data dijamin lewat `where('penyewa_id', $penyewaId)` yang berasal dari `auth()->user()?->penyewa`, tanpa menerima parameter ID dari URL sehingga tidak memiliki celah IDOR. File ini murni controller baca-saja tanpa jalur mutasi database maupun pembayaran yang sensitif.
