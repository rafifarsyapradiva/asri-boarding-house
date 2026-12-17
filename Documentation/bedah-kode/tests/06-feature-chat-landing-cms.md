[Kembali ke indeks master tests/](../kode-tests.md)

# Bedah kode tests/ klaster 06: Feature tests chat, guest chat, landing, galeri, FAQ, fasilitas, promo, reviews, dan tentang kami

Dokumen ini membedah tuntas 18 file feature test di root folder `tests/Feature/` dengan total 3.132 baris PHP. Cakupannya meliputi fitur obrolan reservasi (termasuk polling dan endpoint `/api/chat`), obrolan tamu beserta caching dan command pruning, halaman publik landing page, katalog dan kalkulator harga kamar, rendering komponen Blade, galeri foto, FAQ dinamis, cache dan ikon fasilitas, promo marketing, CRUD ulasan pelanggan, pengaturan konten CMS beserta proteksi XSS embed peta, serta halaman tentang kami dan cara booking.

---

## `tests/Feature/CaraBookingTest.php` (38 baris)

**Konteks File**
File ini menguji halaman panduan pemesanan kamar (`landing.caraBooking`) lewat suite PHPUnit Laravel. Test ini menyentuh routing publik dan view Blade panduan booking tanpa login, lalu mengecek apakah empat langkah utama, empat pertanyaan umum, dan dua tautan ajakan bertindak (katalog kamar dan WhatsApp) benar-benar muncul di HTML.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class CaraBookingTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan file PHP berada di namespace `Tests\Feature`, mengimpor trait `RefreshDatabase` dan base class `TestCase`, lalu membuka kelas `CaraBookingTest` yang mereset database sebelum skenario dijalankan.
- Fungsi: Autoloader Composer mengenali kelas ini sebagai bagian dari suite feature test Laravel. Saat `php artisan test` jalan, `RefreshDatabase` menyiapkan skema database bersih dan membungkus eksekusi test dalam transaksi.
- Kegunaan: Memberi pondasi aman untuk memanggil halaman `landing.caraBooking`, karena layout landing biasanya membaca tabel `settings` atau data pendukung lain (seperti nomor WhatsApp) yang butuh tabel sudah termigrasi.
- Manfaat & Dampak: Namespace yang cocok dengan path folder mencegah error autoload. Kalau `RefreshDatabase` dicabut, test bisa meledak dengan error tabel tidak ditemukan saat berjalan di database testing kosong, terutama ketika view atau composer layout menyentuh `settings`.

#### Baris 12-20: Pengiriman request GET ke halaman cara booking
```php
    /**
     * Test that the booking guide page renders successfully and contains the correct contents.
     */
    public function test_booking_guide_page_renders_successfully(): void
    {
        $response = $this->get(route('landing.caraBooking'));

        $response->assertStatus(200);
```
- Arti: Mendefinisikan satu method test dengan awalan `test_` (konvensi PHPUnit) yang mengirim request HTTP GET ke named route `landing.caraBooking` dan memeriksa kode statusnya 200 OK.
- Fungsi: Laravel menyelesaikan URL dari nama route `landing.caraBooking`, melewati middleware web standar, memanggil controller dan merender view Blade terkait, lalu mengembalikan objek `TestResponse`.
- Kegunaan: Memverifikasi bahwa pengunjung anonim dapat membuka panduan cara booking tanpa terkena redirect paksa, error 404, atau error server 500.
- Manfaat & Dampak: Memakai `route()` lebih aman daripada menulis path mentah karena kalau URI berubah di `routes/web.php`, test tidak ikut patah selama nama route tetap sama. Jika view gagal dirender atau route terhapus, baris ini langsung gagal di tahap paling awal.

#### Baris 21-38: Verifikasi heading langkah booking, FAQ, dan tautan CTA
```php
        // Verify key headers and step descriptions
        $response->assertSee('CARA BOOKING KOST');
        $response->assertSee('Pilih & Cek Kamar');
        $response->assertSee('Isi Data Diri');
        $response->assertSee('Bayar Instan');
        $response->assertSee('Terima Nota');

        // Verify FAQs
        $response->assertSee('Bagaimana cara pembayaran DP atau Pelunasan?');
        $response->assertSee('Berapa lama batas waktu pembayaran setelah mengisi formulir?');
        $response->assertSee('Apakah saya bisa melakukan pembatalan booking?');
        $response->assertSee('Bagaimana cara mendapatkan Kode Akses Kamar digital?');

        // Verify CTA links
        $response->assertSee(route('landing.kamar'));
        $response->assertSee('https://wa.me/');
    }
}
```
- Arti: Mengecek bahwa body HTML mengandung judul utama, empat judul langkah pemesanan, empat pertanyaan FAQ statis, URL penuh ke katalog kamar (`landing.kamar`), dan awalan tautan `https://wa.me/`.
- Fungsi: `assertSee()` secara default meng-escape argumen dengan `e()` sebelum mencari substring di konten response HTML, sehingga karakter `&` pada `'Pilih & Cek Kamar'` dicocokkan terhadap `&amp;` di markup.
- Kegunaan: Menjaga agar copywriting utama panduan pemesanan dan jalur konversi menuju katalog kamar serta WhatsApp admin tidak sengaja terhapus saat ada revisi tampilan.
- Manfaat & Dampak: Cocok sebagai smoke test regresi konten, meski sifatnya cukup rapuh terhadap perubahan teks kecil di UI. Kalau copywriter mengganti satu kata pada pertanyaan FAQ, test ini akan merah dan perlu ikut disesuaikan; selain itu, pengecekan `'https://wa.me/'` belum memverifikasi apakah nomor telepon di belakangnya valid atau kosong.

**Catatan Baris Kritis**
- Baris 22-32: Ketergantungan penuh pada string copywriting statis membuat test sensitif terhadap perubahan teks marketing, padahal struktur halaman sebenarnya masih normal.
- Baris 36: `assertSee('https://wa.me/')` hanya memeriksa prefix domain tanpa mengecek keberadaan digit nomor WhatsApp admin di belakangnya.

---

## `tests/Feature/ChatPollingTest.php` (347 baris)

**Konteks File**
File ini menguji sistem obrolan dua arah antara calon penyewa (pemilik reservasi) dan admin pada alur reservasi. Pengujian mencakup dua set endpoint sekaligus, yaitu route web (`chat.fetch`, `chat.send`) dan route API (`api.chat.fetch`, `api.chat.send`), ditambah pengecekan visibilitas kotak chat pada halaman detail reservasi (`reservasi.show`). Fokus utamanya ada di kontrol akses (401/403 anti-IDOR), validasi pesan, penandaan `is_read`, batas muatan awal 50 pesan, polling inkremental lewat parameter `after`, dan pemblokiran chat pada reservasi berstatus tutup.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, impor model, dan properti fixture
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\ChatMessage;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ChatPollingTest extends TestCase
{
    use RefreshDatabase;

    private User $owner;
    private User $otherUser;
    private User $admin;
    private Kamar $kamar;
    private Reservasi $reservasi;
```
- Arti: Mengimpor empat model domain (`Kamar`, `User`, `Reservasi`, `ChatMessage`), trait `RefreshDatabase`, dan `TestCase`, lalu menyiapkan lima properti typed private untuk menyimpan fixture bersama.
- Fungsi: Mendefinisikan kontrak tipe data agar setiap method test dapat mengakses aktor (`$owner`, `$otherUser`, `$admin`) serta objek domain (`$kamar`, `$reservasi`) tanpa khawatir nilainya null atau salah kelas.
- Kegunaan: Mewakili seluruh pihak yang terlibat dalam satu skenario obrolan reservasi: pemilik reservasi, penyewa lain (untuk uji IDOR), admin kost, kamar yang dipesan, dan transaksi reservasinya.
- Manfaat & Dampak: Menghilangkan duplikasi pembuatan data di sebelas method test. Jika salah satu properti tidak diisi di `setUp()`, PHP langsung melempar `Error: Typed property must not be accessed before initialization`.

#### Baris 22-51: Penyiapan tiga aktor user di setUp
```php
    protected function setUp(): void
    {
        parent::setUp();

        $this->owner = User::create([
            'nama' => 'Owner Penyewa',
            'email' => 'owner@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $this->otherUser = User::create([
            'nama' => 'Other Penyewa',
            'email' => 'other@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567893',
            'role' => 'admin',
            'is_active' => 1,
        ]);
```
- Arti: Memanggil `parent::setUp()` lebih dulu, lalu menyisipkan tiga baris ke tabel `users` memakai `User::create()`: dua penyewa aktif dengan email/HP unik dan satu admin aktif.
- Fungsi: `parent::setUp()` mem-boot framework Laravel dan mereset database lewat `RefreshDatabase`. Pemanggilan `bcrypt('password')` menghasilkan hash Bcrypt untuk masing-masing akun.
- Kegunaan: Memberi identitas terpisah untuk menguji siapa yang boleh membaca dan mengirim pesan pada satu reservasi.
- Manfaat & Dampak: Penulisan manual dengan `User::create()` membuat test bebas dari kejutan nilai acak factory, tetapi konsekuensinya jika nanti ada kolom `NOT NULL` baru tanpa default di tabel `users`, blok ini harus diupdate manual. Selain itu, tiga kali `bcrypt()` di setiap test (total 33 hash dalam satu file) bisa memperlambat eksekusi jika cost Bcrypt tidak diturunkan di `phpunit.xml`.

#### Baris 53-74: Penyiapan data kamar dan reservasi awal
```php
        $this->kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        $this->reservasi = Reservasi::create([
            'user_id' => $this->owner->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d'),
            'tanggal_selesai' => date('Y-m-d', strtotime('+1 month')),
            'durasi' => 1,
            'total_harga' => 1000000,
            'is_dp' => false,
            'status' => 'pending',
            'order_id' => 'RSV-CHAT-TEST'
        ]);
    }
```
- Arti: Membuat satu kamar standar bernomor `101` dengan harga Rp1.000.000 per bulan, lalu membuat satu reservasi bulanan berstatus `pending` milik `$this->owner` pada kamar tersebut.
- Fungsi: Menyimpan relasi parent-child (`kamar` dan `reservasi`) langsung via Eloquent untuk memenuhi foreign key `user_id` dan `kamar_id`.
- Kegunaan: Status awal `pending` adalah prasyarat agar ruang chat detail reservasi terbuka di seluruh skenario normal.
- Manfaat & Dampak: Semua test langsung punya `order_id` deterministik (`RSV-CHAT-TEST`). Namun memakai `date()` dan `strtotime('+1 month')` terikat jam sistem server, bukan Carbon `now()` yang bisa dimanipulasi lewat `Carbon::setTestNow()`.

#### Baris 76-86: Uji blokir guest pada endpoint chat web
```php
    /**
     * Test guest cannot access chat endpoints.
     */
    public function test_guest_tidak_dapat_mengakses_chat(): void
    {
        $this->getJson(route('chat.fetch', $this->reservasi->id))
            ->assertStatus(401);

        $this->postJson(route('chat.send', $this->reservasi->id), ['message' => 'Hello'])
            ->assertStatus(401);
    }
```
- Arti: Mengirim request GET dan POST bertipe JSON ke `chat.fetch` dan `chat.send` tanpa autentikasi, lalu memeriksa keduanya ditolak dengan status 401 Unauthorized.
- Fungsi: Karena memakai `getJson()` dan `postJson()`, Laravel menyertakan header `Accept: application/json`, sehingga middleware `auth` merespons 401 JSON alih-alih redirect 302 ke halaman login.
- Kegunaan: Melindungi endpoint obrolan reservasi agar pihak asing tanpa login tidak bisa mengintip percakapan atau menyuntikkan pesan spam.
- Manfaat & Dampak: Kalau middleware autentikasi pada route `chat.*` tidak sengaja terlepas saat refactor `routes/web.php`, test ini langsung menangkap kebocorannya.

#### Baris 88-100: Uji proteksi IDOR untuk penyewa lain
```php
    /**
     * Test other user cannot access chat endpoints (403).
     */
    public function test_calon_penyewa_hanya_bisa_membaca_chat_reservasi_milik_sendiri(): void
    {
        $this->actingAs($this->otherUser)
            ->getJson(route('chat.fetch', $this->reservasi->id))
            ->assertStatus(403);

        $this->actingAs($this->otherUser)
            ->postJson(route('chat.send', $this->reservasi->id), ['message' => 'Hello'])
            ->assertStatus(403);
    }
```
- Arti: Login sebagai `$this->otherUser` (bukan pemilik reservasi dan bukan admin), lalu mencoba mengambil dan mengirim pesan pada `$this->reservasi->id`, dengan ekspektasi 403 Forbidden.
- Fungsi: `actingAs()` menyimulasikan sesi login user tersebut di guard default. Controller atau policy seharusnya membandingkan `$reservasi->user_id` dengan `auth()->id()` dan peran admin, lalu melempar 403.
- Kegunaan: Menutup celah IDOR (Insecure Direct Object Reference) di mana penyewa iseng mengganti ID reservasi di URL AJAX untuk membaca chat milik orang lain.
- Manfaat & Dampak: Sekalipun user sudah terautentikasi, akses tetap dibatasi per kepemilikan. Menghapus cek otorisasi di controller akan langsung membuat kedua assertion ini gagal.

#### Baris 102-130: Uji kirim pesan oleh owner dan ambil pesan oleh admin
```php
    /**
     * Test owner and admin can fetch and send messages.
     */
    public function test_owner_dan_admin_dapat_mengakses_dan_mengirim_chat(): void
    {
        // 1. Send message as Owner
        $response = $this->actingAs($this->owner)
            ->postJson(route('chat.send', $this->reservasi->id), [
                'message' => 'Halo Admin, kamar ini masih tersedia?'
            ]);

        $response->assertStatus(200)
            ->assertJsonFragment(['success' => true]);

        $this->assertDatabaseHas('chat_messages', [
            'reservasi_id' => $this->reservasi->id,
            'sender_id' => $this->owner->id,
            'message' => 'Halo Admin, kamar ini masih tersedia?',
            'is_read' => false
        ]);

        // 2. Fetch messages as Admin
        $responseFetch = $this->actingAs($this->admin)
            ->getJson(route('chat.fetch', $this->reservasi->id));

        $responseFetch->assertStatus(200)
            ->assertJsonStructure(['messages'])
            ->assertJsonCount(1, 'messages');
```
- Arti: Bagian pertama alur chat lengkap: owner mengirim satu pesan, diverifikasi tersimpan di tabel `chat_messages` dengan `is_read` bernilai `false`, lalu admin mengambil daftar pesan dan mendapatkan 1 item.
- Fungsi: `assertJsonFragment(['success' => true])` mengecek pasangan key-value di body JSON tanpa mewajibkan struktur identik penuh. `assertDatabaseHas()` menjalankan query SELECT ke database testing untuk memastikan penyimpanan benar terjadi.
- Kegunaan: Memverifikasi jalur pengiriman dari sisi penyewa dan pembacaan dari sisi pengelola kost.
- Manfaat & Dampak: Selain mengecek status HTTP 200, test ini juga memverifikasi field `sender_id` dan `is_read` tercatat benar di database. Catatan kecil: setelah admin fetch pada langkah 2, test belum menegaskan apakah pesan owner ikut berubah menjadi `is_read => true`.

#### Baris 131-151: Uji balasan admin dan penandaan pesan sudah dibaca
```php
        // 3. Admin replying
        $responseReply = $this->actingAs($this->admin)
            ->postJson(route('chat.send', $this->reservasi->id), [
                'message' => 'Ya, kamar tersedia dan siap dihuni.'
            ]);

        $responseReply->assertStatus(200);

        // 4. Owner fetching messages, which should mark admin message as read
        $responseOwnerFetch = $this->actingAs($this->owner)
            ->getJson(route('chat.fetch', $this->reservasi->id));

        $responseOwnerFetch->assertStatus(200)
            ->assertJsonCount(2, 'messages');

        // Assert that the message sent by Admin is marked as read now
        $this->assertDatabaseHas('chat_messages', [
            'sender_id' => $this->admin->id,
            'is_read' => true
        ]);
    }
```
- Arti: Lanjutan skenario sebelumnya: admin membalas pesan, owner menarik ulang daftar pesan (kini berisi 2 pesan), lalu test mengecek pesan milik admin di database sudah berubah menjadi `is_read => true`.
- Fungsi: Endpoint `chat.fetch` saat dipanggil owner mengeksekusi query update untuk menandai pesan dari pengirim lawan (`sender_id != auth()->id()`) sebagai sudah dibaca.
- Kegunaan: Menguji mekanisme read-receipt sederhana agar badge notifikasi pesan belum dibaca di antarmuka penyewa bisa hilang setelah percakapan dibuka.
- Manfaat & Dampak: Kalau logika `markAsRead` di controller terhapus atau terbalik (malah menandai pesan sendiri), assertion baris 147 gagal.

#### Baris 153-169: Validasi pesan kosong dan batas 1000 karakter
```php
    /**
     * Test message validation.
     */
    public function test_pesan_chat_wajib_diisi_dan_maksimal_1000_karakter(): void
    {
        // Empty message
        $this->actingAs($this->owner)
            ->postJson(route('chat.send', $this->reservasi->id), ['message' => ''])
            ->assertStatus(422)
            ->assertJsonValidationErrors(['message']);

        // Message too long (1001 chars)
        $this->actingAs($this->owner)
            ->postJson(route('chat.send', $this->reservasi->id), ['message' => str_repeat('a', 1001)])
            ->assertStatus(422)
            ->assertJsonValidationErrors(['message']);
    }
```
- Arti: Menguji dua kasus input invalid pada field `message`: string kosong dan string sepanjang 1.001 karakter (`str_repeat('a', 1001)`). Keduanya harus ditolak dengan HTTP 422 dan error validasi pada key `message`.
- Fungsi: Laravel menjalankan aturan validasi (`required` dan `max:1000`) lalu mengembalikan JSON error standar 422 Unprocessable Entity.
- Kegunaan: Mencegah penyimpanan pesan kosong serta melindungi database dari payload teks raksasa yang membebani polling.
- Manfaat & Dampak: Batas atas diuji tepat satu karakter di atas maksimum (1001). Test belum menambahkan batas tepat valid (1000 karakter) atau string berisi spasi saja, meski middleware `TrimStrings` biasanya sudah mengubah spasi kosong menjadi `null`.

#### Baris 171-207: Pembatasan payload awal 50 pesan terakhir
```php
    /**
     * Test that fetching messages for a reservation limits the initial payload to the last 50 messages.
     */
    public function test_reservation_chat_fetch_messages_limits_to_latest_50_messages(): void
    {
        // Create 60 messages in the database
        for ($i = 1; $i <= 60; $i++) {
            ChatMessage::create([
                'reservasi_id' => $this->reservasi->id,
                'sender_id' => $this->owner->id,
                'message' => "Reservasi message {$i}",
                'is_read' => false,
            ]);
        }

        // Fetch without 'after' parameter
        $response = $this->actingAs($this->owner)
            ->getJson(route('chat.fetch', $this->reservasi->id));

        $response->assertStatus(200)
            ->assertJsonCount(50, 'messages');

        $messages = $response->json('messages');
        // The first message in the returned list should be message number 11
        $this->assertEquals('Reservasi message 11', $messages[0]['message']);
        // The last message in the returned list should be message number 60
        $this->assertEquals('Reservasi message 60', $messages[49]['message']);

        // Fetch with 'after' parameter
        $tenthMessageId = ChatMessage::where('message', 'Reservasi message 10')->first()->id;
        $responseWithAfter = $this->actingAs($this->owner)
            ->getJson(route('chat.fetch', $this->reservasi->id) . "?after={$tenthMessageId}");

        // It should return 50 messages (Message 11 to 60)
        $responseWithAfter->assertStatus(200)
            ->assertJsonCount(50, 'messages');
    }
```
- Arti: Membuat 60 pesan berurutan, lalu mengecek dua pola pengambilan: tanpa parameter `after` harus mengembalikan tepat 50 pesan terbaru (urutan naik dari pesan 11 sampai 60), dan dengan `?after=<id pesan 10>` juga mengembalikan 50 pesan (11 sampai 60).
- Fungsi: Loop `for` menyisipkan 60 baris `chat_messages`. Request pertama memverifikasi bahwa controller mengambil 50 data terakhir (biasanya `latest()->take(50)->reverse()->values()`) agar urut kronologis di UI tetap lama ke baru.
- Kegunaan: Menjaga performa polling awal agar riwayat chat yang panjang tidak dikirim semua sekaligus ke browser.
- Manfaat & Dampak: Pengecekan indeks `0` (`message 11`) dan `49` (`message 60`) sekaligus membuktikan arah pengurutan benar, bukan terbalik (60 ke 11).

#### Baris 209-231: Penolakan kirim pesan pada reservasi batal
```php
    /**
     * Test that user cannot send message when reservation status is closed (e.g. dikonfirmasi or batal).
     */
    public function test_pembatasan_kirim_pesan_pada_reservasi_chat_closed(): void
    {
        // Cancel the reservation
        $this->reservasi->update(['status' => 'batal']);

        $response = $this->actingAs($this->owner)
            ->postJson(route('chat.send', $this->reservasi->id), [
                'message' => 'Halo Admin, masih bisa diproses?',
            ]);

        $response->assertStatus(403)
            ->assertJsonFragment([
                'message' => 'Obrolan ini telah ditutup secara permanen oleh Admin.'
            ]);

        $this->assertDatabaseMissing('chat_messages', [
            'reservasi_id' => $this->reservasi->id,
            'message' => 'Halo Admin, masih bisa diproses?',
        ]);
    }
```
- Arti: Mengubah status reservasi menjadi `batal`, lalu mencoba mengirim pesan sebagai owner dan memeriksa hasilnya 403 beserta pesan penolakan khusus, sekaligus memastikan baris tidak tersimpan di `chat_messages`.
- Fungsi: Controller memeriksa status reservasi sebelum membuat record `ChatMessage`. `assertDatabaseMissing()` mengonfirmasi tidak ada kebocoran penulisan meskipun status 403 dikembalikan.
- Kegunaan: Menutup jalur komunikasi pada reservasi yang sudah selesai atau dibatalkan supaya admin tidak perlu memantau thread mati.
- Manfaat & Dampak: Mengamankan aturan bisnis dari sisi server (bukan hanya menyembunyikan tombol di frontend). Meski docblock menyebut `dikonfirmasi or batal`, body test hanya menguji status `batal`.

#### Baris 233-254: Visibilitas kotak chat berdasarkan status reservasi
```php
    /**
     * Test chat box only loads if reservation status is pending.
     */
    public function test_chat_box_hanya_bisa_dimuat_jika_status_reservasi_pending(): void
    {
        // 1. Pending status: Chat box should be visible
        $this->reservasi->update(['status' => 'pending']);
        $responsePending = $this->actingAs($this->owner)
            ->get(route('reservasi.show', $this->reservasi->id));

        $responsePending->assertStatus(200);
        $responsePending->assertSee('Obrolan Diskusi Reservasi');

        // 2. DP status: Chat box should not be visible (should redirect to private chat room link)
        $this->reservasi->update(['status' => 'dp']);
        $responseDp = $this->actingAs($this->owner)
            ->get(route('reservasi.show', $this->reservasi->id));

        $responseDp->assertStatus(200);
        $responseDp->assertDontSee('Obrolan Diskusi Reservasi');
        $responseDp->assertSee('Obrolan detail dinonaktifkan. Silakan berdiskusi di');
    }
```
- Arti: Membuka halaman HTML `reservasi.show` dua kali: saat status `pending` harus muncul teks `'Obrolan Diskusi Reservasi'`, dan saat status diubah ke `dp` teks itu harus hilang diganti pemberitahuan bahwa obrolan detail dinonaktifkan.
- Fungsi: Menguji percabangan `@if` di template Blade detail reservasi terkait status reservasi.
- Kegunaan: Mengarahkan penyewa yang sudah membayar DP agar pindah dari kotak diskusi pra-pembayaran ke ruang chat privat terpisah.
- Manfaat & Dampak: Mencegah kebingungan dua saluran chat aktif bersamaan. Jika kondisi `@if ($reservasi->status === 'pending')` di view rusak, test langsung gagal.

#### Baris 256-293: Polling inkremental berdasarkan pointer after
```php
    /**
     * Test polling returns latest messages based on pointer after_id.
     */
    public function test_polling_chat_mengembalikan_pesan_terakhir_berdasarkan_pointer_after_id(): void
    {
        // Create 3 messages
        $msg1 = ChatMessage::create([
            'reservasi_id' => $this->reservasi->id,
            'sender_id' => $this->owner->id,
            'message' => 'Message 1',
            'is_read' => false
        ]);

        $msg2 = ChatMessage::create([
            'reservasi_id' => $this->reservasi->id,
            'sender_id' => $this->admin->id,
            'message' => 'Message 2',
            'is_read' => false
        ]);

        $msg3 = ChatMessage::create([
            'reservasi_id' => $this->reservasi->id,
            'sender_id' => $this->owner->id,
            'message' => 'Message 3',
            'is_read' => false
        ]);

        // Request with after = $msg1->id
        $response = $this->actingAs($this->owner)
            ->getJson(route('chat.fetch', $this->reservasi->id) . "?after={$msg1->id}");

        $response->assertStatus(200)
            ->assertJsonCount(2, 'messages');

        $messages = $response->json('messages');
        $this->assertEquals('Message 2', $messages[0]['message']);
        $this->assertEquals('Message 3', $messages[1]['message']);
    }
```
- Arti: Menyisipkan tiga pesan berturut-turut lalu memanggil `chat.fetch` dengan query string `?after={$msg1->id}`. Response harus berisi tepat dua pesan: `Message 2` dan `Message 3` secara berurutan.
- Fungsi: Menguji klausa query `where('id', '>', $after)` pada controller polling.
- Kegunaan: Inti mekanisme AJAX short-polling agar setiap interval detik browser hanya mengunduh delta pesan baru, bukan mengulang seluruh percakapan.
- Manfaat & Dampak: Menghemat bandwidth dan mencegah duplikasi bubble pesan di layar. Kalau operator query salah tulis menjadi `>=`, `Message 1` akan ikut terkirim dan `assertJsonCount(2, 'messages')` langsung gagal.

#### Baris 295-347: Pengujian autentikasi, otorisasi, dan akses pada route `/api/chat`
```php
    /**
     * Test guest cannot access /api/chat endpoints.
     */
    public function test_guest_tidak_dapat_mengakses_api_chat(): void
    {
        $this->getJson(route('api.chat.fetch', $this->reservasi->id))
            ->assertStatus(401);

        $this->postJson(route('api.chat.send', $this->reservasi->id), ['message' => 'Hello'])
            ->assertStatus(401);
    }

    /**
     * Test other user cannot access /api/chat endpoints (IDOR protection).
     */
    public function test_calon_penyewa_hanya_bisa_membaca_api_chat_reservasi_milik_sendiri(): void
    {
        $this->actingAs($this->otherUser)
            ->getJson(route('api.chat.fetch', $this->reservasi->id))
            ->assertStatus(403);

        $this->actingAs($this->otherUser)
            ->postJson(route('api.chat.send', $this->reservasi->id), ['message' => 'Hello'])
            ->assertStatus(403);
    }

    /**
     * Test owner and admin can access and send via /api/chat endpoints.
     */
    public function test_owner_dan_admin_dapat_mengakses_dan_mengirim_api_chat(): void
    {
        // 1. Fetch as Owner
        $responseFetch = $this->actingAs($this->owner)
            ->getJson(route('api.chat.fetch', $this->reservasi->id));
        $responseFetch->assertStatus(200);

        // 2. Send as Owner
        $responseSend = $this->actingAs($this->owner)
            ->postJson(route('api.chat.send', $this->reservasi->id), ['message' => 'Hello Admin']);
        $responseSend->assertStatus(200);

        // 3. Fetch as Admin
        $responseAdminFetch = $this->actingAs($this->admin)
            ->getJson(route('api.chat.fetch', $this->reservasi->id));
        $responseAdminFetch->assertStatus(200);

        // 4. Send as Admin
        $responseAdminSend = $this->actingAs($this->admin)
            ->postJson(route('api.chat.send', $this->reservasi->id), ['message' => 'Hello Tenant']);
        $responseAdminSend->assertStatus(200);
    }
}
```
- Arti: Tiga method test penutup yang mengulang skenario akses untuk pasangan endpoint `api.chat.fetch` dan `api.chat.send`: guest mendapat 401, penyewa lain mendapat 403, sementara owner dan admin keduanya mendapat 200 untuk fetch maupun send.
- Fungsi: Mengecek middleware dan guard pada grup route `/api/chat` (terpisah dari grup route `chat.*` yang diuji di bagian atas).
- Kegunaan: Mengantisipasi kemungkinan aplikasi mengekspos dua alias route (web dan API) yang punya risiko middleware berbeda saat salah satunya diedit.
- Manfaat & Dampak: Menutup celah klasik ketika developer mengunci route web tetapi lupa mengunci route API pendampingnya. Untuk test ketiga (baris 324-345), assertion hanya mengecek status 200 tanpa memeriksa `assertDatabaseHas` atau struktur JSON karena perilaku penyimpanan sudah diasumsikan memakai controller yang sama.

**Catatan Baris Kritis**
- Baris 91-100 dan 310-319: Dua blok anti-IDOR paling sensitif di file ini; keduanya memverifikasi penyewa lain tidak bisa membaca atau menyisipkan pesan di reservasi milik orang lain pada route web maupun API.
- Baris 147-150: `assertDatabaseHas` tidak menyertakan `reservasi_id`, aman selama setiap test terisolasi oleh `RefreshDatabase` dan hanya ada satu pesan admin.
- Baris 212-231: Hanya menguji status `batal`, belum menguji status tertutup lain seperti `dikonfirmasi` atau `dp` yang disebut di komentar baris 210 dan skenario baris 247.
- Baris 298-345: Memakai `actingAs()` tanpa guard eksplisit (menggunakan guard default); jika di masa depan `/api/chat` dipindah ke token Sanctum murni, pemanggilan ini perlu disesuaikan.

---

## `tests/Feature/ComponentsTest.php` (59 baris)

**Konteks File**
File ini menguji rendering lima komponen Blade global yang dipakai lintas halaman (`<x-reservation-status-badge>`, `<x-wa-float-button>`, `<x-toast>`, dan `<x-primary-button>`). Berbeda dari kebanyakan feature test lain, file ini tidak memakai `RefreshDatabase` karena seluruh komponen dirender langsung di memori via `$this->blade()` tanpa menyentuh database.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace, atribut Test PHPUnit 10+, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;


use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;

class ComponentsTest extends TestCase
{
```
- Arti: Mengimpor atribut `PHPUnit\Framework\Attributes\Test` dan `TestCase`, lalu membuka kelas `ComponentsTest` tanpa trait database.
- Fungsi: Atribut `#[Test]` memberi tahu PHPUnit 10/11 bahwa suatu method adalah test case meskipun namanya tidak diawali `test_` (misalnya diawali `it_`).
- Kegunaan: Mempercepat pengujian komponen UI umum yang murni menerima props atau data session.
- Manfaat & Dampak: Tanpa `RefreshDatabase`, eksekusi file ini jauh lebih ringan karena bebas overhead migrasi. Namun jika suatu saat salah satu komponen di dalamnya mulai memanggil model database (misalnya `Setting::get()`), test bisa gagal karena tabel belum dibuat.

#### Baris 11-27: Uji badge status reservasi (lunas dan null)
```php
    #[Test]
    public function it_renders_reservation_status_badge_correctly()
    {
        $view = $this->blade('<x-reservation-status-badge status="lunas" />');

        $view->assertSee('LUNAS');
        $view->assertSee('admin-badge-success');
    }

    #[Test]
    public function it_handles_null_reservation_status_gracefully()
    {
        $view = $this->blade('<x-reservation-status-badge :status="null" />');

        $view->assertSee('N/A');
        $view->assertSee('admin-badge-neutral');
    }
```
- Arti: Merender `<x-reservation-status-badge>` dalam dua kondisi: `status="lunas"` harus menghasilkan label `LUNAS` dengan class `admin-badge-success`, sedangkan `:status="null"` (di-bind sebagai PHP `null`, bukan string `"null"`) harus menghasilkan `N/A` dengan class `admin-badge-neutral`.
- Fungsi: `$this->blade()` mengompilasi cuplikan Blade menjadi HTML dan membungkusnya dalam `TestView` agar method `assertSee()` bisa dipakai.
- Kegunaan: Dipakai di tabel daftar reservasi admin maupun portal penyewa agar status pembayaran punya warna konsisten dan tidak crash ketika nilai status kosong.
- Manfaat & Dampak: Kasus `null` mencegah `UnhandledMatchError` atau warning PHP 8 saat `match()` / `strtoupper()` menerima data lama yang statusnya belum terisi.

#### Baris 29-36: Uji tombol mengambang WhatsApp dengan nomor dan pesan kustom
```php
    #[Test]
    public function it_renders_wa_floating_button_with_custom_phone_and_message()
    {
        $view = $this->blade('<x-wa-float-button waNumber="08123456789" message="Tanya kamar VIP" />');

        $view->assertSee('https://wa.me/08123456789?text=Tanya%20kamar%20VIP', false);
        $view->assertSee('Hubungi Admin via WhatsApp');
    }
```
- Arti: Merender `<x-wa-float-button>` dengan nomor dan pesan kustom, lalu memeriksa URL hasil encoding (`Tanya%20kamar%20VIP`) serta label aksesibilitas/teks `'Hubungi Admin via WhatsApp'`.
- Fungsi: Argumen kedua `false` pada `assertSee()` mematikan HTML escaping agar pencocokan URL mentah di atribut `href` tidak terganggu konversi entitas HTML.
- Kegunaan: Menguji tombol CTA WhatsApp melayang yang tampil di pojok layar pengunjung.
- Manfaat & Dampak: Memastikan spasi pada pesan ter-encode menjadi `%20` (via `rawurlencode()`), bukan `+` atau spasi mentah yang bisa rusak di beberapa browser seluler. Terlihat juga komponen ini tidak otomatis mengubah awalan `08` menjadi `628` karena menerima `08123456789` apa adanya.

#### Baris 38-48: Uji komponen toast saat ada flash session success
```php
    #[Test]
    public function it_renders_toast_component_when_session_success_exists()
    {
        session()->flash('success', 'Reservasi Berhasil!');

        $view = $this->blade('<x-toast />');

        $view->assertSee('Reservasi Berhasil!');
        $view->assertSee('Sukses');
        $view->assertSee('bg-emerald-400');
    }
```
- Arti: Menaruh pesan flash `'Reservasi Berhasil!'` pada key `success` di session, lalu merender `<x-toast />` dan mengecek teks pesan, judul `'Sukses'`, serta class latar hijau `bg-emerald-400`.
- Fungsi: `session()->flash()` menyimpan data sementara untuk satu siklus request. Saat Blade dirender, komponen membaca `session('success')` dan menampilkan notifikasi.
- Kegunaan: Menjadi saluran umpan balik visual setiap kali aksi simpan, ubah, hapus, atau reservasi selesai di aplikasi.
- Manfaat & Dampak: Test ini hanya menguji varian `success`; varian `error`, `warning`, atau kondisi tanpa flash session belum dicakup di sini.

#### Baris 50-59: Uji tombol utama bergaya neo-brutalist
```php
    #[Test]
    public function it_renders_primary_button_with_neo_brutalist_styling()
    {
        $view = $this->blade('<x-primary-button>Simpan Data</x-primary-button>');

        $view->assertSee('Simpan Data');
        $view->assertSee('border-4 border-black');
        $view->assertSee('shadow-[4px_4px_0px_0px_#000000]');
    }
}
```
- Arti: Merender `<x-primary-button>` dengan slot teks `'Simpan Data'`, lalu mengecek slot tercetak dan class Tailwind neo-brutalist (`border-4 border-black` serta arbitrary shadow `shadow-[4px_4px_0px_0px_#000000]`) ikut keluar.
- Fungsi: Memastikan variabel `$slot` dan daftar default class pada komponen Blade `primary-button` tetap utuh.
- Kegunaan: Menjaga identitas desain neo-brutalist tombol utama di seluruh formulir aplikasi.
- Manfaat & Dampak: Pengecekan class CSS literal sangat ketat; jika tim desain mengubah ketebalan border dari `border-4` ke `border-2` atau merapikan shadow ke custom utility class, test akan langsung gagal meski fungsi tombol baik-baik saja.

**Catatan Baris Kritis**
- Baris 32-34: Komponen `wa-float-button` merender nomor `08123456789` langsung tanpa konversi kode negara `62`; caller wajib menormalisasi nomor sebelum memasukkannya sebagai prop agar tautan `wa.me` selalu valid.
- Baris 41: Test menguji keberadaan `bg-emerald-400` dan `border-4 border-black` (baris 56), yang sifatnya terikat erat ke utility class Tailwind.

---

## `tests/Feature/CustomerReviewCrudTest.php` (268 baris)

**Konteks File**
File ini menguji siklus penuh pengelolaan ulasan pelanggan (`CustomerReview`) dari sisi panel admin (`admin.reviews.*`) sampai penampilannya di halaman publik (`landing.index` dan `landing.testimoni`). Di dalamnya terdapat sepuluh skenario yang mengecek hak akses admin versus penyewa, tambah/ubah/hapus data dengan dan tanpa unggahan foto menggunakan `Storage::fake('public')`, validasi kolom wajib dan tipe file, serta perilaku mempertahankan foto lama saat admin hanya mengedit teks ulasan.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, impor dependensi upload, dan properti kelas
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\CustomerReview;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class CustomerReviewCrudTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;
```
- Arti: Mengimpor model `User` dan `CustomerReview`, trait `RefreshDatabase`, helper file tiruan `UploadedFile`, facade `Storage`, serta `TestCase`. Kelas menyimpan dua properti user bertipe `private`: `$admin` dan `$user`.
- Fungsi: Menyiapkan dependensi untuk simulasi unggah file dan isolasi disk penyimpanan lokal selama test berjalan.
- Kegunaan: Memisahkan aktor pengelola konten (admin) dari penyewa biasa agar aturan middleware role bisa diuji langsung.
- Manfaat & Dampak: Impor `Storage` dan `UploadedFile` menjaga folder `storage/app/public` asli di komputer developer tetap bersih dari file sampah hasil testing (asalkan `Storage::fake()` dipanggil di setiap skenario upload).

#### Baris 19-40: Pembuatan akun admin dan penyewa di setUp
```php
    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.reviews@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->user = User::create([
            'nama' => 'Penyewa Biasa',
            'email' => 'penyewa@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Menjalankan `parent::setUp()` lalu menyisipkan satu akun admin (`admin.reviews@example.com`) dan satu akun penyewa (`penyewa@example.com`) ke tabel `users`.
- Fungsi: Dieksekusi otomatis oleh PHPUnit sebelum masing-masing dari sepuluh method test dimulai, pada database kosong hasil `RefreshDatabase`.
- Kegunaan: Menyediakan sesi login siap pakai untuk seluruh request CRUD review.
- Manfaat & Dampak: Pembuatan eksplisit lewat `User::create()` memberi data seragam yang mudah ditebak saat debugging, meski perlu penyesuaian manual jika skema tabel `users` menambah kolom wajib baru tanpa nilai default.

#### Baris 42-58: Uji akses halaman indeks manajemen review (admin vs non-admin)
```php
    public function test_admin_bisa_mengakses_halaman_manajemen_review(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.reviews.index'));

        $response->assertStatus(200);
        $response->assertSee('Daftar Review Pelanggan');
        $response->assertSee('Tambah Review Baru');
    }

    public function test_non_admin_tidak_bisa_mengakses_halaman_manajemen_review(): void
    {
        $response = $this->actingAs($this->user)
            ->get(route('admin.reviews.index'));

        $response->assertStatus(403);
    }
```
- Arti: Memverifikasi bahwa admin bisa membuka `admin.reviews.index` (status 200 dengan judul `'Daftar Review Pelanggan'` dan tombol `'Tambah Review Baru'`), sementara penyewa biasa ditolak dengan status 403 Forbidden.
- Fungsi: Request melewati middleware autentikasi dan pengecekan role admin sebelum menyentuh controller index review.
- Kegunaan: Mengunci halaman manajemen testimoni agar penyewa tidak dapat membuat atau menghapus ulasan fiktif di panel admin.
- Manfaat & Dampak: Jika middleware role pada grup route `admin.reviews.*` hilang, test kedua langsung merah. Pengujian belum mencakup request dari guest (tanpa login) yang idealnya diarahkan ke halaman login admin.

#### Baris 60-87: Tambah review tanpa foto dan cek kemunculan di landing page
```php
    public function test_admin_bisa_menambah_review_tanpa_foto(): void
    {
        $payload = [
            'nama' => 'Ahmad Yusuf',
            'pekerjaan' => 'Mahasiswa Rantau UNDIP',
            'bintang' => 5,
            'ulasan' => 'Kost yang sangat recommended. Nyaman dan dekat kampus.',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.reviews.store'), $payload);

        $response->assertRedirect(route('admin.reviews.index'));
        $response->assertSessionHas('success', 'Review berhasil ditambahkan!');

        $this->assertDatabaseHas('customer_reviews', [
            'nama' => 'Ahmad Yusuf',
            'ulasan' => 'Kost yang sangat recommended. Nyaman dan dekat kampus.',
            'bintang' => 5,
        ]);

        // Verifikasi tampil di landing page
        $landingResponse = $this->get(route('landing.index'));
        $landingResponse->assertStatus(200);
        $landingResponse->assertSee('Ahmad Yusuf');
        $landingResponse->assertSee('Mahasiswa Rantau UNDIP');
        $landingResponse->assertSee('Kost yang sangat recommended. Nyaman dan dekat kampus.');
    }
```
- Arti: Mengirim form POST tanpa field `foto` ke `admin.reviews.store`, mengecek redirect balik ke index plus flash message sukses, mengecek baris tersimpan di `customer_reviews`, lalu langsung membuka `landing.index` untuk memeriksa data tampil di beranda.
- Fungsi: Menguji alur end-to-end mini dari penyimpanan backend sampai pembacaan view publik (termasuk memastikan tidak ada cache basi yang menahan review baru agar tidak muncul).
- Kegunaan: Membuktikan bahwa foto bersifat opsional (nullable) dan ulasan baru langsung tayang di beranda calon penghuni.
- Manfaat & Dampak: Menggabungkan pengecekan database dengan pengecekan beranda mempercepat deteksi bug query (misalnya filter `whereNotNull('foto')` yang keliru di `LandingController`).

#### Baris 89-112: Tambah review disertai unggahan foto
```php
    public function test_admin_bisa_menambah_review_dengan_foto(): void
    {
        Storage::fake('public');

        $file = UploadedFile::fake()->create('ahmad.jpg', 100, 'image/jpeg');

        $payload = [
            'nama' => 'Ahmad Yusuf',
            'pekerjaan' => 'Mahasiswa Rantau UNDIP',
            'bintang' => 5,
            'ulasan' => 'Kost yang sangat recommended. Nyaman dan dekat kampus.',
            'foto' => $file,
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.reviews.store'), $payload);

        $response->assertRedirect(route('admin.reviews.index'));
        $response->assertSessionHas('success', 'Review berhasil ditambahkan!');

        $review = CustomerReview::first();
        $this->assertNotNull($review->foto);
        Storage::disk('public')->assertExists($review->foto);
    }
```
- Arti: Mengaktifkan disk palsu `public`, membuat file dummy `ahmad.jpg` berukuran 100 KB dengan MIME `image/jpeg`, mengirimnya bersama data review, lalu memverifikasi kolom `foto` tidak null dan file benar-benar tersimpan di disk `public`.
- Fungsi: `Storage::fake('public')` mengalihkan operasi disk ke direktori sementara testing. `UploadedFile::fake()->create()` membuat file sintetis tanpa merender piksel gambar sungguhan.
- Kegunaan: Menguji jalur unggah foto profil pengulas agar tidak patah saat admin menambahkan avatar pelanggan.
- Manfaat & Dampak: Memakai `create()` alih-alih `image()` membuat test tetap bisa jalan di mesin PHP yang belum mengaktifkan ekstensi GD/Imagick. Konsekuensinya, jika validasi controller kelak ditambah rule `dimensions` atau pembacaan binary gambar (misalnya via Intervention Image), baris 93 ini akan gagal dan perlu diganti `image()`.

#### Baris 114-145: Validasi kolom wajib kosong dan format foto salah
```php
    public function test_validation_saat_tambah_review_kolom_wajib_kosong(): void
    {
        $payload = [
            'nama' => '', // Kosong
            'pekerjaan' => 'Mahasiswa Rantau',
            'bintang' => '', // Kosong
            'ulasan' => '', // Kosong
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.reviews.store'), $payload);

        $response->assertSessionHasErrors(['nama', 'bintang', 'ulasan']);
    }

    public function test_validation_saat_tambah_review_format_foto_salah(): void
    {
        $file = UploadedFile::fake()->create('document.pdf', 500, 'application/pdf');

        $payload = [
            'nama' => 'Ahmad Yusuf',
            'pekerjaan' => 'Mahasiswa Rantau',
            'bintang' => 5,
            'ulasan' => 'Kost yang sangat recommended.',
            'foto' => $file, // File PDF
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.reviews.store'), $payload);

        $response->assertSessionHasErrors(['foto']);
    }
```
- Arti: Dua test negatif validasi: pertama mengosongkan `nama`, `bintang`, dan `ulasan` (menuntut error di ketiganya), kedua mengunggah `document.pdf` bertipe `application/pdf` pada field `foto` (menuntut error di `foto`).
- Fungsi: Karena request dikirim lewat `post()` biasa (bukan `postJson()`), Laravel meredirect balik dengan `MessageBag` error di session yang diperiksa melalui `assertSessionHasErrors()`.
- Kegunaan: Mencegah data testimoni cacat tersimpan dan menolak unggahan non-gambar pada kolom avatar.
- Manfaat & Dampak: Aturan `mimes` dan `required` tetap terjaga. Namun pada test kedua (baris 129-145), `Storage::fake('public')` tidak dipanggil; selama validasi menolak PDF sebelum `store()`, disk aman, tetapi kalau suatu saat validasi jebol, file PDF dummy akan menulis ke `storage/app/public` sungguhan.

#### Baris 147-181: Ubah review sekaligus menambahkan foto baru
```php
    public function test_admin_bisa_mengubah_review(): void
    {
        Storage::fake('public');

        $review = CustomerReview::create([
            'nama' => 'Lama',
            'pekerjaan' => 'Pekerja Rantau',
            'bintang' => 4,
            'ulasan' => 'Ulasan lama.',
            'foto' => null,
        ]);

        $file = UploadedFile::fake()->create('baru.png', 100, 'image/png');

        $payload = [
            'nama' => 'Baru',
            'pekerjaan' => 'Pekerja Rantau Terupdate',
            'bintang' => 5,
            'ulasan' => 'Ulasan yang sudah diperbarui.',
            'foto' => $file,
        ];

        $response = $this->actingAs($this->admin)
            ->put(route('admin.reviews.update', $review->id), $payload);

        $response->assertRedirect(route('admin.reviews.index'));
        $response->assertSessionHas('success', 'Review berhasil diperbarui!');

        $review->refresh();
        $this->assertEquals('Baru', $review->nama);
        $this->assertEquals('Ulasan yang sudah diperbarui.', $review->ulasan);
        $this->assertEquals(5, $review->bintang);
        $this->assertNotNull($review->foto);
        Storage::disk('public')->assertExists($review->foto);
    }
```
- Arti: Membuat review awal tanpa foto (`'foto' => null`), mengirim request `PUT` ke `admin.reviews.update` dengan teks baru dan file `baru.png`, lalu memanggil `$review->refresh()` untuk memverifikasi perubahan di database dan keberadaan file di disk palsu.
- Fungsi: `$review->refresh()` memuat ulang atribut model dari database agar perbandingan tidak membaca state lama di memori PHP.
- Kegunaan: Menguji fungsi edit testimoni sekaligus mengonfirmasi format PNG diterima.
- Manfaat & Dampak: Karena data awal memakai `'foto' => null`, skenario ini belum menguji apakah mengganti foto lama dengan foto baru ikut menghapus file lama dari disk (orphan file cleanup).

#### Baris 183-210: Hapus review beserta penghapusan file foto dari storage
```php
    public function test_admin_bisa_menghapus_review(): void
    {
        Storage::fake('public');

        $file = UploadedFile::fake()->create('review.jpg', 100, 'image/jpeg');
        $path = $file->store('reviews', 'public');

        $review = CustomerReview::create([
            'nama' => 'Ahmad Yusuf',
            'pekerjaan' => 'Mahasiswa',
            'bintang' => 5,
            'ulasan' => 'Kost yang sangat recommended.',
            'foto' => $path,
        ]);

        Storage::disk('public')->assertExists($path);

        $response = $this->actingAs($this->admin)
            ->delete(route('admin.reviews.destroy', $review->id));

        $response->assertRedirect(route('admin.reviews.index'));
        $response->assertSessionHas('success', 'Review berhasil dihapus!');

        $this->assertDatabaseMissing('customer_reviews', [
            'id' => $review->id,
        ]);
        Storage::disk('public')->assertMissing($path);
    }
```
- Arti: Menyimpan file dummy ke folder `reviews` pada disk `public`, menautkannya ke record `CustomerReview`, memastikan file ada (`assertExists`), lalu memanggil `DELETE admin.reviews.destroy` dan mengecek baris hilang dari database sekaligus file hilang dari disk (`assertMissing`).
- Fungsi: Memverifikasi bahwa aksi `destroy` mengeksekusi penghapusan file via `Storage::disk('public')->delete()` selain menghapus baris SQL.
- Kegunaan: Mencegah penumpukan file gambar yatim di server setiap kali admin menghapus testimoni.
- Manfaat & Dampak: Pengecekan ganda (DB dan disk) menjaga kebersihan penyimpanan. Jika kode `Storage::delete()` di controller terhapus, test ini langsung gagal.

#### Baris 212-247: Ubah review tanpa mengganti foto lama
```php
    public function test_admin_bisa_mengubah_review_tanpa_mengganti_foto(): void
    {
        Storage::fake('public');

        $file = UploadedFile::fake()->create('lama.jpg', 100, 'image/jpeg');
        $path = $file->store('reviews', 'public');

        $review = CustomerReview::create([
            'nama' => 'Lama',
            'pekerjaan' => 'Pekerja Rantau',
            'bintang' => 4,
            'ulasan' => 'Ulasan lama.',
            'foto' => $path,
        ]);

        $payload = [
            'nama' => 'Baru',
            'pekerjaan' => 'Pekerja Rantau Terupdate',
            'bintang' => 5,
            'ulasan' => 'Ulasan yang sudah diperbarui.',
            'foto' => null, // Tidak mengganti foto
        ];

        $response = $this->actingAs($this->admin)
            ->put(route('admin.reviews.update', $review->id), $payload);

        $response->assertRedirect(route('admin.reviews.index'));
        $response->assertSessionHas('success', 'Review berhasil diperbarui!');

        $review->refresh();
        $this->assertEquals('Baru', $review->nama);
        $this->assertEquals('Ulasan yang sudah diperbarui.', $review->ulasan);
        $this->assertEquals(5, $review->bintang);
        $this->assertEquals($path, $review->foto); // Foto lama tetap dipertahankan
        Storage::disk('public')->assertExists($path);
    }
```
- Arti: Menyiapkan review yang sudah punya foto `lama.jpg`, lalu mengirim `PUT` dengan teks baru dan `'foto' => null`. Setelah diperbarui, teks berubah, sementara `$review->foto` tetap bernilai `$path` dan file lama masih utuh di disk.
- Fungsi: Menguji cabang `else` pada controller update agar input `foto` bernilai null (dari form multipart tanpa file baru) tidak menimpa kolom `foto` di database menjadi `NULL`.
- Kegunaan: Kasus harian saat admin hanya membetulkan typo ulasan atau mengganti jumlah bintang tanpa mengunggah ulang foto pengulas.
- Manfaat & Dampak: Menangkap bug klasik penggunaan `$review->update($request->validated())` mentah tanpa `unset($data['foto'])` ketika tidak ada file baru yang diunggah.

#### Baris 249-268: Akses halaman testimoni publik
```php
    public function test_halaman_testimoni_public_bisa_diakses_dan_menampilkan_data(): void
    {
        // Buat review dummy
        CustomerReview::create([
            'nama' => 'Budi Santoso',
            'pekerjaan' => 'Pekerja Kantoran',
            'bintang' => 4,
            'ulasan' => 'Tempatnya bersih dan tenang.',
            'foto' => null,
        ]);

        $response = $this->get(route('landing.testimoni'));

        $response->assertStatus(200);
        $response->assertSee('TESTIMONI PENYEWA KOST 💬');
        $response->assertSee('Budi Santoso');
        $response->assertSee('Pekerja Kantoran');
        $response->assertSee('Tempatnya bersih dan tenang.');
    }
}
```
- Arti: Menyisipkan satu ulasan dummy atas nama `Budi Santoso`, mengakses route publik `landing.testimoni` tanpa login, lalu memeriksa status 200, heading `'TESTIMONI PENYEWA KOST 💬'`, nama, pekerjaan, dan isi ulasan.
- Fungsi: Menguji integrasi controller landing testimoni, query `CustomerReview`, dan view Blade publik.
- Kegunaan: Memverifikasi halaman daftar lengkap testimoni (terpisah dari cuplikan di beranda) bisa dibuka pengunjung.
- Manfaat & Dampak: Pengecekan emoji literal di heading (baris 263) membuat test terikat pada dekorasi judul; jika emoji dihapus dari heading, assertion gagal walaupun data ulasan tampil sempurna.

**Catatan Baris Kritis**
- Baris 52-58: Hanya menguji penolakan penyewa di `admin.reviews.index`; endpoint mutasi (`store`, `update`, `destroy`) belum diuji terhadap request penyewa maupun guest.
- Baris 93, 159, 187, 216: Menggunakan `UploadedFile::fake()->create()` tanpa header binary gambar asli, sehingga tidak menguji validasi dimensi atau integritas piksel.
- Baris 129-145: `Storage::fake('public')` tidak dipanggil sebelum mengunggah PDF dummy; berisiko menulis file ke disk asli jika validasi foto mengalami regresi.
- Baris 147-181: Tidak menguji penghapusan foto lama ketika admin mengganti foto yang sudah ada dengan file baru (karena fixture awalnya memakai `'foto' => null`).

---

## `tests/Feature/ExampleTest.php` (34 baris)

**Konteks File**
File ini adalah turunan file contoh bawaan scaffold Laravel yang kemudian dimodifikasi untuk memuat dua smoke test sederhana: beranda `/` dan halaman `/tentang-kami`. Cakupannya tumpang tindih dengan `LandingViewsTest.php` dan `TentangKamiTest.php`, dan masih memakai path URL hardcoded alih-alih helper `route()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Membuka kelas `ExampleTest` di namespace `Tests\Feature` dengan `RefreshDatabase` aktif.
- Fungsi: Menyiapkan database kosong sebelum setiap smoke test agar query layout beranda dan tentang kami (seperti `settings`, `kamar`, atau `fasilitas`) tidak gagal.
- Kegunaan: Titik cek paling ringan apakah aplikasi bisa merespons dua halaman publik utama.
- Manfaat & Dampak: Menambahkan `RefreshDatabase` ke `ExampleTest` bawaan Laravel (yang aslinya mengomentari trait ini) wajib dilakukan karena `/` di proyek ini membaca tabel database.

#### Baris 12-20: Smoke test halaman root `/`
```php
    /**
     * A basic test example.
     */
    public function test_the_application_returns_a_successful_response(): void
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }
```
- Arti: Mengirim GET ke `/` dan memeriksa status HTTP 200.
- Fungsi: Menjalankan seluruh lifecycle request Laravel dari `public/index.php` sampai rendering view `landing.index`.
- Kegunaan: Deteksi cepat jika ada syntax error Blade, error di `AppServiceProvider`, atau kegagalan query di beranda.
- Manfaat & Dampak: Tidak memeriksa isi HTML sama sekali; halaman kosong dengan status 200 tetap lolos.

#### Baris 22-34: Smoke test halaman `/tentang-kami`
```php
    /**
     * Test /tentang-kami route returns a successful response and contains correct text.
     */
    public function test_tentang_kami_returns_successful_response(): void
    {
        $response = $this->get('/tentang-kami');

        $response->assertStatus(200);
        $response->assertSee('PROFIL KOST ASRI');
        $response->assertSee('VISI KAMI');
        $response->assertSee('MISI KAMI');
    }
}
```
- Arti: Mengirim GET ke path hardcoded `/tentang-kami`, memeriksa status 200, dan mengecek tiga subjudul default: `PROFIL KOST ASRI`, `VISI KAMI`, serta `MISI KAMI`.
- Fungsi: Memverifikasi route `/tentang-kami` merender view dengan nilai fallback default saat tabel `settings` masih kosong.
- Kegunaan: Pengujian cepat halaman profil kost yang sejajar dengan `TentangKamiTest::test_tentang_kami_page_renders_successfully_for_guest`.
- Manfaat & Dampak: Memakai URL literal `/tentang-kami` akan langsung gagal kalau slug route diubah di `routes/web.php` (berbeda dari `route('landing.tentangKami')`). Karena duplikat dengan `TentangKamiTest.php`, perubahan copy default akan memaksa pembaruan di dua file.

**Catatan Baris Kritis**
- File ini tidak menyentuh jalur keamanan, pembayaran, atau mutasi data; isinya murni smoke test GET publik. Satu-satunya catatan pemeliharaan adalah penggunaan path hardcoded (`/tentang-kami` di baris 27) dan duplikasi skenario dengan `TentangKamiTest.php` serta `LandingViewsTest.php`.

---

## `tests/Feature/FaqDynamicSystemTest.php` (155 baris)

**Konteks File**
File ini menguji fitur FAQ dinamis yang dikelola admin (`admin.faq.*`) dan ditampilkan ke pengunjung di dua lokasi: halaman FAQ penuh (`landing.faq`) serta potongan maksimal 5 item di beranda (`landing.index`). Selain alur CRUD lengkap dan filter status `is_active`, file ini mengecek otorisasi guest dan penyewa terhadap halaman admin FAQ.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Namespace, impor, dan properti aktor
```php
<?php

namespace Tests\Feature;

use App\Models\Faq;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class FaqDynamicSystemTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $penyewa;
```
- Arti: Mengimpor model `Faq` dan `User`, `RefreshDatabase`, dan `TestCase`, lalu mendeklarasikan properti `$admin` dan `$penyewa`.
- Fungsi: Menyiapkan isolasi database dan tipe data untuk dua aktor yang dipakai lintas test.
- Kegunaan: Mendukung pengujian akses publik maupun panel admin untuk modul FAQ.
- Manfaat & Dampak: Deklarasi `private User` menjaga konsistensi tipe pada empat method test di bawahnya.

#### Baris 17-40: Setup user dengan flag `require_password_change`
```php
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
            'require_password_change' => 0, // Bypass force password change middleware
        ]);

        $this->penyewa = User::create([
            'nama' => 'Penyewa Kost',
            'email' => 'penyewa@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
            'require_password_change' => 0,
        ]);
    }
```
- Arti: Membuat akun admin dan penyewa di `setUp()` dengan kolom `'require_password_change' => 0` yang diset eksplisit.
- Fungsi: Sesuai komentar di baris 28, flag `0` mencegah middleware paksa ganti password mencegat request ke route terproteksi dan mengalihkannya ke form ubah password.
- Kegunaan: Menjaga fokus test tetap pada logika FAQ, bukan terjebak redirect onboarding akun baru.
- Manfaat & Dampak: Kalau nilai default kolom `require_password_change` di migrasi suatu saat berubah menjadi `1`, test ini tetap aman karena nilainya ditentukan eksplisit (berbeda dari `CustomerReviewCrudTest` yang tidak menyertakan kolom ini).

#### Baris 42-63: Uji filter FAQ aktif pada halaman publik `landing.faq`
```php
    public function test_faq_public_page_displays_active_faqs(): void
    {
        Faq::create([
            'pertanyaan' => 'Pertanyaan Aktif 1',
            'jawaban' => 'Jawaban Aktif 1',
            'urutan' => 1,
            'is_active' => 1,
        ]);

        Faq::create([
            'pertanyaan' => 'Pertanyaan Non-Aktif 2',
            'jawaban' => 'Jawaban Non-Aktif 2',
            'urutan' => 2,
            'is_active' => 0,
        ]);

        $response = $this->get(route('landing.faq'));

        $response->assertStatus(200);
        $response->assertSee('Pertanyaan Aktif 1');
        $response->assertDontSee('Pertanyaan Non-Aktif 2');
    }
```
- Arti: Membuat satu FAQ aktif (`is_active => 1`) dan satu FAQ non-aktif (`is_active => 0`), mengakses `landing.faq`, lalu memastikan hanya pertanyaan aktif yang tampil.
- Fungsi: Menguji klausa `where('is_active', true)` (atau scope aktif) pada query FAQ publik.
- Kegunaan: Memungkinkan admin menyimpan draf atau menonaktifkan pertanyaan lama sementara tanpa menghapusnya dari database.
- Manfaat & Dampak: Jika filter `is_active` terhapus di controller, `assertDontSee('Pertanyaan Non-Aktif 2')` langsung menggagalkan test.

#### Baris 65-84: Uji batas maksimal 5 FAQ aktif di beranda
```php
    public function test_landing_page_displays_up_to_five_active_faqs(): void
    {
        // Create 6 active FAQs
        for ($i = 1; $i <= 6; $i++) {
            Faq::create([
                'pertanyaan' => "Pertanyaan Aktif Ke-{$i}",
                'jawaban' => "Jawaban Ke-{$i}",
                'urutan' => $i,
                'is_active' => 1,
            ]);
        }

        $response = $this->get(route('landing.index'));

        $response->assertStatus(200);
        $response->assertSee('Pertanyaan Aktif Ke-1');
        $response->assertSee('Pertanyaan Aktif Ke-5');
        // The 6th FAQ should not be displayed on the landing page (take(5))
        $response->assertDontSee('Pertanyaan Ke-6');
    }
```
- Arti: Menyisipkan 6 FAQ aktif dengan `urutan` 1 sampai 6 dan judul `"Pertanyaan Aktif Ke-{$i}"`, lalu membuka `landing.index` untuk mengecek item ke-1 dan ke-5 tampil sementara item ke-6 tidak tampil.
- Fungsi: Dimaksudkan untuk memverifikasi `orderBy('urutan')->take(5)` pada `LandingController::index()`.
- Kegunaan: Menjaga bagian FAQ di beranda tetap ringkas agar tidak memanjangkan halaman terlalu jauh.
- Manfaat & Dampak: Ada typo serius di baris 83: data yang dibuat berbunyi `'Pertanyaan Aktif Ke-6'`, tetapi assertion mencari `'Pertanyaan Ke-6'` (kurang kata `Aktif`). Akibatnya, sekalipun `take(5)` dihapus dan item ke-6 ikut muncul di HTML, `assertDontSee('Pertanyaan Ke-6')` akan tetap lolos (false positive).

#### Baris 86-142: Uji alur CRUD lengkap FAQ oleh admin
```php
    public function test_admin_can_manage_faq_crud(): void
    {
        // 1. View Index
        $response = $this->actingAs($this->admin)
            ->get(route('admin.faq.index'));
        $response->assertStatus(200);

        // 2. Create/Store
        $response = $this->actingAs($this->admin)
            ->post(route('admin.faq.store'), [
                'pertanyaan' => 'Pertanyaan Baru',
                'jawaban' => 'Jawaban Baru',
                'urutan' => 10,
                'is_active' => 1,
            ]);

        $response->assertRedirect(route('admin.faq.index'));
        $response->assertSessionHas('success', 'FAQ berhasil ditambahkan!');
        
        $this->assertDatabaseHas('faqs', [
            'pertanyaan' => 'Pertanyaan Baru',
            'jawaban' => 'Jawaban Baru',
            'urutan' => 10,
            'is_active' => 1,
        ]);

        $faq = Faq::first();

        // 3. Edit/Update
        $response = $this->actingAs($this->admin)
            ->put(route('admin.faq.update', $faq->id), [
                'pertanyaan' => 'Pertanyaan Diubah',
                'jawaban' => 'Jawaban Diubah',
                'urutan' => 5,
                'is_active' => 0,
            ]);

        $response->assertRedirect(route('admin.faq.index'));
        $response->assertSessionHas('success', 'FAQ berhasil diperbarui!');

        $this->assertDatabaseHas('faqs', [
            'id' => $faq->id,
            'pertanyaan' => 'Pertanyaan Diubah',
            'is_active' => 0,
        ]);

        // 4. Delete
        $response = $this->actingAs($this->admin)
            ->delete(route('admin.faq.destroy', $faq->id));

        $response->assertRedirect(route('admin.faq.index'));
        $response->assertSessionHas('success', 'FAQ berhasil dihapus!');

        $this->assertDatabaseMissing('faqs', [
            'id' => $faq->id,
        ]);
    }
```
- Arti: Satu method test berurutan yang menjalankan empat operasi CRUD sekaligus sebagai admin: buka index (200), buat FAQ baru (`urutan` 10, aktif), ubah FAQ (`urutan` 5, non-aktif), lalu hapus FAQ tersebut.
- Fungsi: Setiap langkah mutasi mengecek tiga hal: redirect ke `admin.faq.index`, isi flash session `success`, dan kondisi aktual tabel `faqs`.
- Kegunaan: Memverifikasi siklus hidup penuh data FAQ di panel admin dalam satu skenario ringkas.
- Manfaat & Dampak: Lebih cepat karena hanya satu kali `setUp()`, tetapi kalau langkah `store` gagal, langkah `update` dan `delete` di bawahnya otomatis tidak pernah sempat dieksekusi (berbeda dengan pemisahan satu method per aksi seperti di `CustomerReviewCrudTest`).

#### Baris 144-155: Uji penolakan guest dan penyewa di halaman admin FAQ
```php
    public function test_guest_and_tenant_cannot_access_faq_admin_crud(): void
    {
        // Guest index
        $response = $this->get(route('admin.faq.index'));
        $response->assertRedirect(route('admin.login'));

        // Tenant index
        $response = $this->actingAs($this->penyewa)
            ->get(route('admin.faq.index'));
        $response->assertStatus(403);
    }
}
```
- Arti: Mengecek bahwa pengunjung tanpa login yang mengakses `admin.faq.index` diarahkan ke `admin.login`, sementara penyewa yang sudah login mendapat respons 403 Forbidden.
- Fungsi: Memverifikasi kombinasi middleware autentikasi (redirect ke portal login admin, bukan login user biasa) dan middleware role admin.
- Kegunaan: Melindungi halaman manajemen FAQ dari akses tidak berwenang.
- Manfaat & Dampak: Menjaga pagar otorisasi halaman index. Namun walau nama method menyebut `crud`, request `POST store`, `PUT update`, dan `DELETE destroy` belum ikut diuji untuk guest maupun penyewa.

**Catatan Baris Kritis**
- Baris 83: Bug false positive pada assertion. Fixture dibuat dengan teks `'Pertanyaan Aktif Ke-6'` (baris 70), sedangkan pengecekan menulis `$response->assertDontSee('Pertanyaan Ke-6')` tanpa kata `Aktif`. Jika `take(5)` di `LandingController` rusak dan 6 item tampil, test tetap hijau.
- Baris 144-154: Pengecekan akses non-admin hanya menyentuh `GET admin.faq.index`, belum menguji endpoint mutasi (`store`, `update`, `destroy`).

---

## `tests/Feature/FasilitasCacheTest.php` (37 baris)

**Konteks File**
File ringkas ini menguji invalidasi cache fasilitas di landing page (`fasilitas_aktif_landing`) ketika model `Fasilitas` berubah. Mekanisme ini biasanya digerakkan oleh Eloquent model event (`saved`/`created`/`deleted`) atau `FasilitasObserver` agar perubahan fasilitas di admin langsung terlihat di beranda tanpa menunggu TTL cache 1 jam (3600 detik) habis.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Fasilitas;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Tests\TestCase;

class FasilitasCacheTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mengimpor model `Fasilitas`, `RefreshDatabase`, facade `Cache`, dan `TestCase`, lalu membuka kelas `FasilitasCacheTest`.
- Fungsi: Menyediakan akses langsung ke layer cache Laravel (umumnya driver `array` di environment testing) serta database bersih.
- Kegunaan: Menguji integrasi antara operasi Eloquent model `Fasilitas` dan facade `Cache`.
- Manfaat & Dampak: `RefreshDatabase` diperlukan karena test benar-benar menulis baris ke tabel `fasilitas` untuk memicu event Eloquent.

#### Baris 14-37: Uji penghapusan cache `fasilitas_aktif_landing` saat create
```php
    /**
     * Test that changing a facility clears the landing page facilities cache.
     */
    public function test_perubahan_fasilitas_mengosongkan_cache_landing_page(): void
    {
        // Simpan data dummy ke dalam cache
        Cache::remember('fasilitas_aktif_landing', 3600, function () {
            return collect([
                ['nama' => 'WiFi Old', 'ikon' => 'wifi']
            ]);
        });

        // Simulasi perubahan data (buat baru atau update) pada model Fasilitas
        Fasilitas::create([
            'nama' => 'WiFi New',
            'ikon' => 'wifi-icon',
            'deskripsi' => 'Super fast internet',
            'is_active' => true,
        ]);

        // Assert bahwa cache didelete/bernilai null setelah perubahan data fasilitas
        $this->assertNull(Cache::get('fasilitas_aktif_landing'));
    }
}
```
- Arti: Mengisi key cache `fasilitas_aktif_landing` dengan koleksi dummy (`WiFi Old`) selama 3600 detik, membuat satu record `Fasilitas` baru (`WiFi New`), lalu mengecek `Cache::get('fasilitas_aktif_landing')` bernilai `null`.
- Fungsi: `Fasilitas::create()` memicu lifecycle event Eloquent (`created`/`saved`), yang seharusnya memanggil `Cache::forget('fasilitas_aktif_landing')`.
- Kegunaan: Mencegah halaman beranda menampilkan daftar fasilitas usang ketika admin baru menambah fasilitas.
- Manfaat & Dampak: Kalau nama key cache di observer berbeda satu huruf dari yang dibaca di `LandingController`, test langsung menangkapnya. Namun test ini hanya menguji operasi `create()`, belum menguji `update()` atau `delete()`, dan tidak mengecek `$this->assertNotNull(Cache::get(...))` sebelum `create()` (jadi jika driver cache di konfigurasi testing suatu saat diset `null`, test bisa tetap lulus secara semu).

**Catatan Baris Kritis**
- Baris 20-24 dan 35: Tidak ada assertion awal bahwa cache benar-benar terisi sebelum `Fasilitas::create()`, serta skenario `update()` dan `delete()` belum diuji.

---

## `tests/Feature/FasilitasRenderingTest.php` (54 baris)

**Konteks File**
File ini menguji apakah fasilitas dengan nilai kolom `ikon` `'desktop'` dirender menjadi emoji `'🖥️'` secara konsisten di tiga halaman publik sekaligus: `/fasilitas` (`landing.fasilitas`), beranda `/` (`landing.index`), dan detail kamar `/kamar/{id}` (`landing.show`). Pengujian ini mengonfirmasi accessor `getEmojiAttribute()` pada `App\Models\Fasilitas` serta pemakaiannya di ketiga template Blade terkait.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Fasilitas;
use App\Models\Kamar;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Tests\TestCase;

class FasilitasRenderingTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mengimpor model `Fasilitas` dan `Kamar`, `RefreshDatabase`, facade `Cache`, serta `TestCase`.
- Fungsi: Menyiapkan lingkungan database bersih dan kontrol cache untuk pengujian rendering lintas halaman.
- Kegunaan: Dibutuhkan karena fasilitas harus ditautkan ke kamar lewat relasi many-to-many sebelum halaman detail kamar dibuka.
- Manfaat & Dampak: Menjaga isolasi data dan cache agar tidak dipengaruhi test lain.

#### Baris 15-38: Bersihkan cache, buat fasilitas `desktop`, dan tautkan ke kamar
```php
    public function test_desktop_facility_icon_renders_correct_emoji_on_public_pages(): void
    {
        // Clear landing cache before testing
        Cache::forget('fasilitas_aktif_landing');

        // Create a facility with 'desktop' icon
        $fasilitas = Fasilitas::create([
            'nama' => 'Meja Belajar',
            'ikon' => 'desktop',
            'deskripsi' => 'Meja belajar minimalis dengan kursi nyaman.',
            'is_active' => true,
        ]);

        // Create a room and attach this facility
        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 750000,
            'status' => 'tersedia',
        ]);
        $kamar->fasilitas()->attach($fasilitas->id);
```
- Arti: Menghapus key cache `fasilitas_aktif_landing`, membuat fasilitas `'Meja Belajar'` aktif dengan ikon `'desktop'`, membuat kamar `101`, lalu menempelkan fasilitas ke kamar lewat tabel pivot `kamar_fasilitas`.
- Fungsi: `$kamar->fasilitas()->attach($fasilitas->id)` menyisipkan pasangan `(kamar_id, fasilitas_id)` ke tabel pivot relasi `belongsToMany`.
- Kegunaan: Memastikan data `Meja Belajar` tersedia baik untuk query daftar fasilitas global maupun relasi fasilitas per kamar.
- Manfaat & Dampak: `Cache::forget()` di awal mencegah data cache sisa dari proses lain menutupi fasilitas yang baru dibuat.

#### Baris 39-54: Verifikasi emoji `'🖥️'` pada tiga route publik
```php
        // 1. Check facilities page (/fasilitas)
        $responseFasilitas = $this->get(route('landing.fasilitas'));
        $responseFasilitas->assertStatus(200);
        $responseFasilitas->assertSee('🖥️');

        // 2. Check homepage (/)
        $responseHome = $this->get(route('landing.index'));
        $responseHome->assertStatus(200);
        $responseHome->assertSee('🖥️');

        // 3. Check room details page (/kamar/{id})
        $responseDetail = $this->get(route('landing.show', $kamar->id));
        $responseDetail->assertStatus(200);
        $responseDetail->assertSee('🖥️');
    }
}
```
- Arti: Memanggil `landing.fasilitas`, `landing.index`, dan `landing.show` berturut-turut; ketiganya harus merespons 200 dan menampilkan karakter emoji `'🖥️'`.
- Fungsi: Di dalam `Fasilitas::getEmojiAttribute()`, `'desktop'` dipetakan ke `'🖥️'` (fallback-nya `'🏠'`). Jika salah satu view masih mencetak `$fasilitas->ikon` mentah atau memakai mapping terpisah yang lupa mencantumkan `'desktop'`, assertion pada halaman tersebut gagal.
- Kegunaan: Menjaga konsistensi ikon fasilitas di seluruh titik temu pengunjung, kemungkinan ditulis sebagai regression test setelah ikon `desktop` ditambahkan atau sempat jatuh ke fallback `'🏠'`.
- Manfaat & Dampak: Hanya satu key ikon (`desktop`) yang diuji di file ini; tujuh key lain (`wifi`, `snowflake`, `bath`, `bed`, `door-closed`, `shower`, `bolt`) dan fallback `'🏠'` tidak dicek di sini.

**Catatan Baris Kritis**
- File ini murni regression test tampilan emoji fasilitas tanpa jalur keamanan, autentikasi, atau transaksi finansial. Satu catatan kecil: baris 42, 47, dan 52 mencocokkan emoji `'🖥️'` yang mengandung variation selector Unicode (`U+FE0F`), sehingga string di view/accessor harus memakai urutan codepoint yang persis sama.

---

## `tests/Feature/GuestChatOptimizationTest.php` (225 baris)

**Konteks File**
File ini menguji lapisan optimasi dan pemeliharaan pada fitur live chat tamu (`GuestChatThread` dan `GuestChatMessage`). Fokusnya meliputi empat hal: caching status dan pesan thread yang sudah `closed` agar polling tidak terus memukul database, sinkronisasi serta penghapusan cache saat admin menutup atau menghapus thread, idempotensi aksi tutup obrolan (pesan sistem `___CHAT_CLOSED___` tidak boleh ganda), dan command Artisan `chat-guest:prune` yang menghapus thread tertutup berumur lebih dari 90 hari beserta pesan turunannya.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Namespace, impor, dan helper `createAdmin`
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\GuestChatThread;
use App\Models\GuestChatMessage;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Artisan;
use Tests\TestCase;

class GuestChatOptimizationTest extends TestCase
{
    use RefreshDatabase;

    private function createAdmin(): User
    {
        return User::create([
            'nama' => 'Admin Asep',
            'email' => 'admin-asep@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '6281234567890',
            'role' => 'admin',
            'is_active' => 1,
        ]);
    }
```
- Arti: Mengimpor model `User`, `GuestChatThread`, `GuestChatMessage`, `RefreshDatabase`, facade `Cache`, facade `Artisan`, dan `TestCase`. Di dalam kelas disediakan helper privat `createAdmin()` untuk membuat akun admin hanya pada test yang membutuhkannya.
- Fungsi: Facade `Cache` dipakai untuk `flush()`, `has()`, dan `get()`; facade `Artisan` dipakai untuk memanggil command CLI `chat-guest:prune` dari dalam PHPUnit.
- Kegunaan: Menjaga test yang tidak butuh login admin (seperti uji cache tamu dan uji pruning) tetap cepat tanpa perlu menjalankan `User::create()` dan `bcrypt()` di `setUp()`.
- Manfaat & Dampak: Lebih hemat dibanding `setUp()` universal, tetapi jika helper ini dipanggil dua kali dalam satu method test, email `admin-asep@gmail.com` akan menabrak constraint unique.

#### Baris 29-66: Cache miss awal pada thread tertutup dan pengisian cache
```php
    /**
     * Test that closed thread status is cached and served from RAM (Cache) on subsequent polls.
     */
    public function test_closed_thread_status_is_cached_and_serves_from_cache(): void
    {
        // 1. Create a guest thread and close it
        $token = 'test-cache-token-uuid';
        $hashedToken = hash('sha256', $token);

        $thread = GuestChatThread::create([
            'session_token' => $hashedToken,
            'name' => 'Budi Cache',
            'no_hp' => '081234567890',
            'status' => 'closed',
        ]);

        // Create a message in thread
        GuestChatMessage::create([
            'guest_chat_thread_id' => $thread->id,
            'sender_type' => 'guest',
            'message' => 'Pesan sebelum ditutup',
        ]);

        // Clear cache first to ensure a clean state
        Cache::flush();

        // 2. Fetch messages (first load - Cache Miss, queries DB and populates Cache)
        $response1 = $this->withHeaders(['X-Guest-Chat-Token' => $token])
            ->getJson(route('guest-chat.messages'));

        $response1->assertStatus(200)
            ->assertJsonFragment(['status' => 'closed'])
            ->assertJsonCount(1, 'messages');

        // Verify it exists in cache
        $this->assertTrue(Cache::has("guest_chat_closed_status_{$hashedToken}"));
        $this->assertEquals('closed', Cache::get("guest_chat_closed_status_{$hashedToken}"));
```
- Arti: Membuat thread tamu berstatus `closed` dengan token mentah yang di-hash SHA-256 sebelum disimpan ke kolom `session_token`, menambah satu pesan, membersihkan cache lewat `Cache::flush()`, lalu memanggil `guest-chat.messages` sambil mengirim token mentah di header `X-Guest-Chat-Token`.
- Fungsi: Controller tamu mengambil header `X-Guest-Chat-Token`, menghitung `hash('sha256', $token)`, mencari thread di DB (cache miss), mengembalikan status `closed` beserta 1 pesan, dan menyimpan penanda cache dengan key `guest_chat_closed_status_{$hashedToken}`.
- Kegunaan: Memverifikasi pola penyimpanan token tamu yang aman (server hanya menyimpan hash SHA-256, bukan token polos) sekaligus memverifikasi populasi cache untuk thread tertutup.
- Manfaat & Dampak: Karena browser tamu yang lupa menutup tab tetap bisa mem-polling thread lama, status `closed` perlu di-cache agar beban query MySQL tidak membengkak.

#### Baris 67-90: Bukti cache hit setelah thread dihapus langsung dari database
```php
        // 3. Delete the thread from DB completely to simulate database independence
        $thread->delete();

        // 4. Fetch messages again (Cache Hit - returns from Cache directly, no MySQL query to thread table)
        $response2 = $this->withHeaders(['X-Guest-Chat-Token' => $token])
            ->getJson(route('guest-chat.messages'));

        // It should still return successfully with closed status and cached messages from cache
        $response2->assertStatus(200)
            ->assertJsonFragment(['status' => 'closed'])
            ->assertJsonCount(1, 'messages');

        // 5. Send message on closed thread (Cache Hit - returns 403 instantly without DB queries)
        $response3 = $this->withHeaders(['X-Guest-Chat-Token' => $token])
            ->postJson(route('guest-chat.send'), [
                'message' => 'Should fail instantly via Cache',
            ]);

        $response3->assertStatus(403)
            ->assertJsonFragment([
                'success' => false,
                'message' => 'Obrolan ini telah ditutup secara permanen oleh Admin.'
            ]);
    }
```
- Arti: Menghapus `$thread` langsung via Eloquent (`$thread->delete()`, tanpa lewat endpoint admin yang membersihkan cache), lalu memanggil `guest-chat.messages` dan `guest-chat.send` sekali lagi. GET tetap mengembalikan 200 dengan 1 pesan dari cache, dan POST langsung mengembalikan 403.
- Fungsi: Penghapusan baris di DB dipakai sebagai trik pembuktian: jika controller sempat mengecek DB, GET akan menganggap sesi tidak valid atau kosong, sedangkan POST akan mengembalikan pesan sesi kedaluwarsa, bukan pesan `'Obrolan ini telah ditutup secara permanen oleh Admin.'`.
- Kegunaan: Membuktikan bahwa baik pembacaan maupun penolakan kirim pesan pada thread tertutup benar-benar dilayani langsung dari cache tanpa menyentuh tabel thread.
- Manfaat & Dampak: Teknik ini pintar karena tidak bergantung pada mocking query DB yang rapuh. Sebagai catatan perilaku produksi: ini juga berarti jika seseorang menghapus baris thread manual di phpMyAdmin (bukan lewat controller admin), cache `guest_chat_closed_status_*` dan `guest_chat_messages_*` masih akan hidup sampai TTL-nya habis.

#### Baris 92-129: Sinkronisasi cache saat admin menutup dan menghapus thread
```php
    /**
     * Test admin actions update and clear short-term cache appropriately.
     */
    public function test_admin_actions_synchronize_cache(): void
    {
        $admin = $this->createAdmin();

        $token = 'sync-cache-token-uuid';
        $hashedToken = hash('sha256', $token);

        $thread = GuestChatThread::create([
            'session_token' => $hashedToken,
            'name' => 'Budi Sync',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        Cache::flush();

        // 1. Close thread via admin
        $responseClose = $this->actingAs($admin)
            ->postJson(route('admin.guest-chats.close', $thread->id));

        $responseClose->assertStatus(200);

        // Assert status is cached as closed immediately
        $this->assertEquals('closed', Cache::get("guest_chat_closed_status_{$hashedToken}"));

        // 2. Destroy thread via admin
        $responseDestroy = $this->actingAs($admin)
            ->deleteJson(route('admin.guest-chats.destroy', $thread->id));

        $responseDestroy->assertStatus(200);

        // Assert cache is completely cleared for this token
        $this->assertFalse(Cache::has("guest_chat_closed_status_{$hashedToken}"));
        $this->assertFalse(Cache::has("guest_chat_messages_{$hashedToken}"));
    }
```
- Arti: Membuat thread aktif, mengosongkan cache, memanggil `admin.guest-chats.close` dan memastikan `guest_chat_closed_status_{$hashedToken}` langsung terisi `'closed'`. Berikutnya memanggil `admin.guest-chats.destroy` dan memastikan dua key cache (`guest_chat_closed_status_*` dan `guest_chat_messages_*`) ikut terhapus.
- Fungsi: Menguji kontrak cache write-through pada aksi close dan cache invalidation pada aksi destroy di controller admin guest chat.
- Kegunaan: Menjaga konsistensi data antara tindakan admin di panel dan cache yang dibaca endpoint polling tamu.
- Manfaat & Dampak: Mencegah bug di mana thread sudah dihapus permanen oleh admin namun tamu masih melihat pesan hantu dari cache. Catatan kecil: key `guest_chat_messages_{$hashedToken}` tidak pernah dicek `assertTrue(Cache::has(...))` sebelum `destroy`, jadi test tidak mengonfirmasi bahwa key tersebut memang sempat terisi sebelum dihapus.

#### Baris 131-163: Idempotensi aksi tutup obrolan oleh admin
```php
    /**
     * Test closing a thread is idempotent and does not create duplicate system messages.
     */
    public function test_admin_close_thread_is_idempotent(): void
    {
        $admin = $this->createAdmin();

        $token = 'idempotent-close-uuid';
        $hashedToken = hash('sha256', $token);

        $thread = GuestChatThread::create([
            'session_token' => $hashedToken,
            'name' => 'Budi Idempotent',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        // First close
        $response1 = $this->actingAs($admin)
            ->postJson(route('admin.guest-chats.close', $thread->id));
        $response1->assertStatus(200);

        // Second close
        $response2 = $this->actingAs($admin)
            ->postJson(route('admin.guest-chats.close', $thread->id));
        $response2->assertStatus(200);

        // Verify only 1 system message is created
        $msgCount = GuestChatMessage::where('guest_chat_thread_id', $thread->id)
            ->where('message', '___CHAT_CLOSED___')
            ->count();
        $this->assertEquals(1, $msgCount);
    }
```
- Arti: Memanggil endpoint `admin.guest-chats.close` dua kali berturut-turut untuk thread yang sama; kedua request harus mengembalikan 200, dan jumlah baris `GuestChatMessage` berisi penanda `'___CHAT_CLOSED___'` di database harus tetap tepat 1.
- Fungsi: Menguji guard di controller close (misalnya `if ($thread->status === 'closed')` langsung return 200 tanpa insert pesan baru).
- Kegunaan: Melindungi antarmuka chat dari double-click tombol tutup oleh admin atau request ulang akibat jaringan lambat.
- Manfaat & Dampak: Mencegah munculnya dua banner "obrolan ditutup" berurutan di jendela chat tamu dan admin.

#### Baris 165-225: Uji command `chat-guest:prune` untuk batas 90 hari
```php
    /**
     * Test chat-guest:prune command deletes closed threads older than 90 days.
     */
    public function test_prune_command_deletes_threads_older_than_90_days(): void
    {
        // 1. Closed thread, 95 days old (Should be deleted)
        $oldClosedThread = GuestChatThread::create([
            'session_token' => 'old-closed',
            'name' => 'Old Closed',
            'no_hp' => '081234567890',
            'status' => 'closed',
        ]);
        $oldClosedThread->updated_at = now()->subDays(95);
        $oldClosedThread->created_at = now()->subDays(95);
        $oldClosedThread->timestamps = false;
        $oldClosedThread->save();

        $oldMsg = GuestChatMessage::create([
            'guest_chat_thread_id' => $oldClosedThread->id,
            'sender_type' => 'guest',
            'message' => 'Pesan kuno',
        ]);
        $oldMsg->created_at = now()->subDays(95);
        $oldMsg->timestamps = false;
        $oldMsg->save();

        // 2. Closed thread, 5 days old (Should remain)
        $recentClosedThread = GuestChatThread::create([
            'session_token' => 'recent-closed',
            'name' => 'Recent Closed',
            'no_hp' => '081234567890',
            'status' => 'closed',
        ]);
        $recentClosedThread->updated_at = now()->subDays(5);
        $recentClosedThread->created_at = now()->subDays(5);
        $recentClosedThread->timestamps = false;
        $recentClosedThread->save();

        // 3. Active thread, 95 days old (Should remain)
        $oldActiveThread = GuestChatThread::create([
            'session_token' => 'old-active',
            'name' => 'Old Active',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);
        $oldActiveThread->updated_at = now()->subDays(95);
        $oldActiveThread->created_at = now()->subDays(95);
        $oldActiveThread->timestamps = false;
        $oldActiveThread->save();

        // Run the command
        Artisan::call('chat-guest:prune');

        // Assert database records
        $this->assertDatabaseMissing('guest_chat_threads', ['id' => $oldClosedThread->id]);
        $this->assertDatabaseMissing('guest_chat_messages', ['id' => $oldMsg->id]); // cascade delete verified

        $this->assertDatabaseHas('guest_chat_threads', ['id' => $recentClosedThread->id]);
        $this->assertDatabaseHas('guest_chat_threads', ['id' => $oldActiveThread->id]);
    }
}
```
- Arti: Menyiapkan tiga thread dengan kombinasi status dan umur berbeda: (1) `closed` berumur 95 hari beserta 1 pesan (harus terhapus), (2) `closed` berumur 5 hari (harus bertahan), dan (3) `active` berumur 95 hari (harus bertahan). Setelah `Artisan::call('chat-guest:prune')`, database diverifikasi.
- Fungsi: Menyetel `$model->timestamps = false` sebelum `save()` menahan Eloquent agar tidak otomatis menimpa `updated_at` kembali ke waktu sekarang (`now()`). Setelah command dijalankan, baris lama dan pesan turunannya dicek hilang (memverifikasi cascade delete).
- Kegunaan: Menguji job pembersihan berkala agar tabel obrolan tamu tidak membengkak tanpa batas sementara percakapan aktif atau baru ditutup tetap aman.
- Manfaat & Dampak: Matriks 3 kasus ini mencakup dua syarat logika `AND` (`status = 'closed'` dan umur `> 90 hari`). Untuk batas presisi (89 vs 90 vs 91 hari), test ini memakai jarak longgar (5 vs 95 hari), sehingga selisih 1 hari (`<` vs `<=`) belum diuji; selain itu `created_at` dan `updated_at` dimundurkan bersamaan sehingga tidak membedakan mana kolom acuan cutoff.

**Catatan Baris Kritis**
- Baris 68-89: Membuktikan data `closed` tetap disajikan dari cache setelah baris DB dihapus langsung; jika ada penghapusan manual di luar endpoint `admin.guest-chats.destroy`, cache tidak otomatis bersih sampai kedaluwarsa.
- Baris 128: `assertFalse(Cache::has("guest_chat_messages_{$hashedToken}"))` tidak didahului `assertTrue` sebelum `destroy`, sehingga tidak memastikan key pesan memang sempat terisi lebih dulu.
- Baris 177-180, 198-201, 210-213: Mematikan `$timestamps = false` untuk memundurkan timestamp. Jika baris ini dihapus, Eloquent akan mengisi `updated_at` dengan waktu sekarang sehingga thread 95 hari tidak akan terhapus oleh command prune.

---

## `tests/Feature/GuestChatTest.php` (465 baris)

**Konteks File**
File ini adalah suite pengujian utama untuk fitur live chat pengunjung anonim (tamu yang belum punya akun), mencakup dua sisi sekaligus: endpoint publik `guest-chat.*` yang memakai header token `X-Guest-Chat-Token`, serta panel manajemen admin `admin.guest-chats.*`. Total ada 2 helper privat dan 16 method test yang memverifikasi mulai thread, validasi nama/nomor HP, kirim dan ambil pesan, penandaan terbaca dua arah, otorisasi admin vs penyewa, pagination daftar thread AJAX beserta `unread_count`, batas awal 50 pesan, race condition saat thread dihapus, pemblokiran kirim pesan oleh tamu pada thread `closed`, dan reaktivasi otomatis saat admin membalas thread `closed`.

### Bedah Per Baris / Blok Kode

#### Baris 1-37: Namespace, impor, dan dua helper pembuatan user
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\GuestChatThread;
use App\Models\GuestChatMessage;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class GuestChatTest extends TestCase
{
    use RefreshDatabase;

    private function createAdmin(): User
    {
        return User::create([
            'nama' => 'Admin Asep',
            'email' => 'admin-asep@gmail.com',
            'password' => bcrypt('password'),
            'no_hp' => '6281234567890',
            'role' => 'admin',
            'is_active' => 1,
        ]);
    }

    private function createPenyewa(): User
    {
        return User::create([
            'nama' => 'Penyewa Dummy',
            'email' => 'penyewa@dummy.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567890',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Mengimpor `User`, `GuestChatThread`, `GuestChatMessage`, `RefreshDatabase`, dan `TestCase`. Kelas menyediakan helper privat `createAdmin()` dan `createPenyewa()` dengan data statis.
- Fungsi: Membuat baris user on-demand hanya di method test yang membutuhkannya.
- Kegunaan: Test sisi tamu (seperti mulai chat atau validasi) tidak perlu membayar biaya pembuatan user dan hashing `bcrypt()`.
- Manfaat & Dampak: Lebih ringkas dibanding `setUp()` bersama, selama masing-masing helper tidak dipanggil dua kali dalam satu test (karena alamat emailnya hardcoded).

#### Baris 39-71: Memulai thread tamu (data valid dan gagal validasi)
```php
    /**
     * Test guest can start a chat thread with valid data.
     */
    public function test_guest_bisa_memulai_thread_chat_dengan_data_valid(): void
    {
        $response = $this->postJson(route('guest-chat.start'), [
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
        ]);

        $response->assertStatus(200)
            ->assertJsonStructure(['success', 'token', 'thread']);

        $this->assertDatabaseHas('guest_chat_threads', [
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);
    }

    /**
     * Test guest start chat validation fails with invalid data.
     */
    public function test_guest_memulai_chat_validasi_gagal_jika_data_tidak_valid(): void
    {
        $response = $this->postJson(route('guest-chat.start'), [
            'name' => '',
            'no_hp' => 'invalid-phone',
        ]);

        $response->assertStatus(422)
            ->assertJsonValidationErrors(['name', 'no_hp']);
    }
```
- Arti: Test pertama mengirim `name` dan `no_hp` valid ke `guest-chat.start`, memeriksa HTTP 200, key JSON `success`, `token`, `thread`, serta baris baru di `guest_chat_threads` berstatus `active`. Test kedua mengirim nama kosong dan nomor `'invalid-phone'`, lalu menuntut 422 pada kedua field.
- Fungsi: `guest-chat.start` membuat sesi obrolan tamu, mengembalikan token mentah satu kali ke browser (untuk disimpan di localStorage/memori klien), dan menyimpan versi hash-nya di database.
- Kegunaan: Pintu masuk widget live chat bagi calon penyewa sebelum mendaftar akun.
- Manfaat & Dampak: Test ini memeriksa struktur `token` di response, walau belum secara eksplisit membandingkan `hash('sha256', $response->json('token'))` dengan kolom `session_token` di database.

#### Baris 73-110: Kirim pesan tamu dengan dan tanpa token valid
```php
    /**
     * Test guest can send messages when token is valid.
     */
    public function test_guest_bisa_mengirim_pesan_dengan_token_valid(): void
    {
        $thread = GuestChatThread::create([
            'session_token' => hash('sha256', 'test-token-uuid-1234'),
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        $response = $this->withHeaders(['X-Guest-Chat-Token' => 'test-token-uuid-1234'])
            ->postJson(route('guest-chat.send'), [
                'message' => 'Halo, apakah kamar VIP kosong?',
            ]);

        $response->assertStatus(200)
            ->assertJsonFragment(['success' => true]);

        $this->assertDatabaseHas('guest_chat_messages', [
            'guest_chat_thread_id' => $thread->id,
            'sender_type' => 'guest',
            'message' => 'Halo, apakah kamar VIP kosong?',
        ]);
    }

    /**
     * Test guest cannot send messages with invalid token.
     */
    public function test_guest_tidak_bisa_mengirim_pesan_tanpa_token_valid(): void
    {
        $response = $this->postJson(route('guest-chat.send'), [
            'message' => 'Halo, apakah kamar VIP kosong?',
        ]);

        $response->assertStatus(403);
    }
```
- Arti: Test pertama membuat thread dengan `session_token` berupa hash SHA-256 dari `'test-token-uuid-1234'`, lalu mengirim pesan dengan header `X-Guest-Chat-Token` berisi token polosnya dan mengecek status 200 serta baris di `guest_chat_messages` (`sender_type => 'guest'`). Test kedua memanggil `guest-chat.send` tanpa header sama sekali dan menuntut 403.
- Fungsi: Memverifikasi autentikasi berbasis custom header token untuk tamu yang tidak punya session Laravel user.
- Kegunaan: Mencegah pihak luar mengirim pesan ke thread milik tamu lain tanpa memegang token sesi yang cocok.
- Manfaat & Dampak: Pengiriman tanpa header diuji, sedangkan pengiriman dengan header berisi token acak yang salah belum punya assertion terpisah di file ini (walau keduanya masuk ke cabang pengecekan token yang sama di middleware/controller).

#### Baris 112-149: Ambil pesan oleh tamu dan penandaan pesan admin terbaca
```php
    /**
     * Test guest can fetch messages.
     */
    public function test_guest_bisa_mengambil_pesan_dan_pesan_admin_ditandai_terbaca(): void
    {
        $admin = $this->createAdmin();

        $thread = GuestChatThread::create([
            'session_token' => hash('sha256', 'test-token-uuid-1234'),
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        $msg1 = GuestChatMessage::create([
            'guest_chat_thread_id' => $thread->id,
            'sender_type' => 'guest',
            'message' => 'Halo Admin',
            'is_read' => false,
        ]);

        $msg2 = GuestChatMessage::create([
            'guest_chat_thread_id' => $thread->id,
            'sender_type' => 'admin',
            'sender_id' => $admin->id,
            'message' => 'Halo Budi, ya ada yang bisa kami bantu?',
            'is_read' => false,
        ]);

        $response = $this->withHeaders(['X-Guest-Chat-Token' => 'test-token-uuid-1234'])
            ->getJson(route('guest-chat.messages'));

        $response->assertStatus(200)
            ->assertJsonStructure(['messages', 'status'])
            ->assertJsonCount(2, 'messages');

        $this->assertTrue($msg2->fresh()->is_read);
    }
```
- Arti: Membuat satu pesan tamu (`$msg1`) dan satu pesan admin (`$msg2`), keduanya `is_read => false`. Saat tamu memanggil `guest-chat.messages` dengan token valid, response mengembalikan 2 pesan beserta key `status`, lalu `$msg2->fresh()->is_read` harus menjadi `true`.
- Fungsi: `$msg2->fresh()` mengambil salinan baru record dari database untuk memastikan update `is_read` tersimpan dan ter-cast menjadi boolean `true` (bukan integer `1`, karena `assertTrue` membandingkan ketat).
- Kegunaan: Memperbarui status baca balasan admin begitu jendela chat tamu mengambil pesan terbaru.
- Manfaat & Dampak: Test belum menambahkan `$this->assertFalse($msg1->fresh()->is_read)` untuk membuktikan bahwa fetch dari sisi tamu tidak ikut menandai pesan tamu sendiri sebagai terbaca oleh admin.

#### Baris 151-176: Otorisasi halaman indeks manajemen obrolan tamu
```php
    /**
     * Test admin can access guest chats index page.
     */
    public function test_admin_bisa_mengakses_halaman_manajemen_obrolan_guest(): void
    {
        $admin = $this->createAdmin();

        $response = $this->actingAs($admin)
            ->get(route('admin.guest-chats.index'));

        $response->assertStatus(200);
    }

    /**
     * Test non-admin role (tenant) cannot access guest chats page.
     */
    public function test_non_admin_tidak_bisa_mengakses_halaman_manajemen_obrolan_guest(): void
    {
        $penyewa = $this->createPenyewa();

        $response = $this->actingAs($penyewa)
            ->get(route('admin.guest-chats.index'));

        // Non-admin will trigger role middleware which redirects or aborts (403)
        $response->assertStatus(403);
    }
```
- Arti: Memastikan admin mendapat 200 saat membuka `admin.guest-chats.index`, sedangkan penyewa mendapat 403 Forbidden.
- Fungsi: Menguji middleware role pada route halaman utama inbox obrolan tamu di panel admin.
- Kegunaan: Menjaga kerahasiaan data calon penghuni (nama, nomor HP, dan isi pertanyaan) dari penyewa biasa.
- Manfaat & Dampak: Jika middleware role admin terlepas, test kedua langsung merah. Seperti pada `CustomerReviewCrudTest`, skenario guest tanpa login belum diuji di sini.

#### Baris 178-209: Ambil daftar thread tamu via AJAX beserta `unread_count`
```php
    /**
     * Test admin can list all guest threads.
     */
    public function test_admin_bisa_mengambil_daftar_thread_guest_via_ajax(): void
    {
        $admin = $this->createAdmin();

        $thread = GuestChatThread::create([
            'session_token' => 'token-1',
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        GuestChatMessage::create([
            'guest_chat_thread_id' => $thread->id,
            'sender_type' => 'guest',
            'message' => 'Tanya Kamar',
            'is_read' => false,
        ]);

        $response = $this->actingAs($admin)
            ->getJson(route('admin.guest-chats.threads'));

        $response->assertStatus(200)
            ->assertJsonStructure(['threads' => ['data']])
            ->assertJsonCount(1, 'threads.data')
            ->assertJsonFragment([
                'name' => 'Budi Santoso',
                'unread_count' => 1,
            ]);
    }
```
- Arti: Membuat satu thread dengan satu pesan tamu belum dibaca, lalu memanggil `admin.guest-chats.threads` sebagai admin. Response JSON harus terbungkus paginator (`threads.data`), berisi 1 item, dengan `name` `'Budi Santoso'` dan `unread_count` bernilai `1`.
- Fungsi: Menguji endpoint sidebar inbox admin, termasuk query agregasi `withCount` untuk menghitung pesan tamu yang `is_read = false` serta format paginasi Laravel.
- Kegunaan: Menampilkan daftar antrean obrolan di panel admin lengkap dengan badge jumlah pesan baru per pengunjung.
- Manfaat & Dampak: Perhatikan bahwa di test sisi admin (baris 186, 219, 250, 280, 307, 442), `session_token` diisi string polos seperti `'token-1'` tanpa `hash('sha256', ...)` karena admin mengakses thread lewat numeric `$thread->id`, bukan lewat header token.

#### Baris 211-270: Admin membaca pesan thread (mark read) dan mengirim balasan
```php
    /**
     * Test admin can fetch messages and guest messages are marked as read.
     */
    public function test_admin_bisa_mengambil_pesan_thread_dan_pesan_guest_ditandai_terbaca(): void
    {
        $admin = $this->createAdmin();

        $thread = GuestChatThread::create([
            'session_token' => 'token-1',
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        $msg = GuestChatMessage::create([
            'guest_chat_thread_id' => $thread->id,
            'sender_type' => 'guest',
            'message' => 'Halo Admin',
            'is_read' => false,
        ]);

        $response = $this->actingAs($admin)
            ->getJson(route('admin.guest-chats.messages', $thread->id));

        $response->assertStatus(200)
            ->assertJsonStructure(['messages', 'status'])
            ->assertJsonCount(1, 'messages');

        $this->assertTrue($msg->fresh()->is_read);
    }

    /**
     * Test admin can send reply message.
     */
    public function test_admin_bisa_mengirim_pesan_balasan(): void
    {
        $admin = $this->createAdmin();

        $thread = GuestChatThread::create([
            'session_token' => 'token-1',
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        $response = $this->actingAs($admin)
            ->postJson(route('admin.guest-chats.send', $thread->id), [
                'message' => 'Jawaban Admin',
            ]);

        $response->assertStatus(200)
            ->assertJsonFragment(['success' => true]);

        $this->assertDatabaseHas('guest_chat_messages', [
            'guest_chat_thread_id' => $thread->id,
            'sender_type' => 'admin',
            'sender_id' => $admin->id,
            'message' => 'Jawaban Admin',
        ]);
    }
```
- Arti: Dua test sisi admin: pertama membuka detail pesan lewat `admin.guest-chats.messages` dan memverifikasi pesan tamu berubah menjadi `is_read === true`; kedua membalas lewat `admin.guest-chats.send` dan memverifikasi baris tersimpan dengan `sender_type => 'admin'` serta `sender_id => $admin->id`.
- Fungsi: Menguji kebalikan arah read-receipt (admin membuka pesan tamu) dan pencatatan identitas admin pengirim balasan.
- Kegunaan: Memungkinkan badge `unread_count` di inbox admin turun ke nol saat percakapan dibuka, serta mencatat admin mana yang merespons jika kelak ada lebih dari satu akun admin.
- Manfaat & Dampak: Pengecekan `sender_type` dan `sender_id` memastikan balasan admin tidak salah tampil sebagai bubble milik tamu.

#### Baris 272-328: Admin menutup obrolan dan menghapus permanen
```php
    /**
     * Test admin can close thread.
     */
    public function test_admin_bisa_menutup_obrolan(): void
    {
        $admin = $this->createAdmin();

        $thread = GuestChatThread::create([
            'session_token' => 'token-1',
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        $response = $this->actingAs($admin)
            ->postJson(route('admin.guest-chats.close', $thread->id));

        $response->assertStatus(200)
            ->assertJsonFragment(['success' => true]);

        $this->assertEquals('closed', $thread->fresh()->status);
        $this->assertDatabaseHas('guest_chat_messages', [
            'guest_chat_thread_id' => $thread->id,
            'message' => '___CHAT_CLOSED___',
        ]);
    }

    /**
     * Test admin can delete guest chat thread permanently.
     */
    public function test_admin_bisa_menghapus_obrolan_secara_permanen(): void
    {
        $admin = $this->createAdmin();

        $thread = GuestChatThread::create([
            'session_token' => 'token-1',
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        GuestChatMessage::create([
            'guest_chat_thread_id' => $thread->id,
            'sender_type' => 'guest',
            'message' => 'Pesan Budi',
            'is_read' => false,
        ]);

        $response = $this->actingAs($admin)
            ->deleteJson(route('admin.guest-chats.destroy', $thread->id));

        $response->assertStatus(200)
            ->assertJsonFragment(['success' => true]);

        $this->assertDatabaseMissing('guest_chat_threads', ['id' => $thread->id]);
        $this->assertDatabaseMissing('guest_chat_messages', ['guest_chat_thread_id' => $thread->id]);
    }
```
- Arti: Test pertama memanggil `admin.guest-chats.close` dan memastikan status berubah ke `'closed'` serta tersisip pesan sentinel `'___CHAT_CLOSED___'`. Test kedua memanggil `admin.guest-chats.destroy` dan memastikan baris thread maupun seluruh pesannya hilang dari database.
- Fungsi: Menguji dua aksi manajemen akhir siklus thread: penutupan (soft end) dan penghapusan permanen (hard delete + cascade).
- Kegunaan: Memberi admin kendali untuk mengakhiri sesi tanya-jawab yang selesai atau membersihkan spam dari inbox.
- Manfaat & Dampak: String sentinel `'___CHAT_CLOSED___'` adalah kontrak antara backend dan frontend JS (yang menerjemahkannya menjadi banner penutupan); jika konstanta itu diubah sepihak, test langsung memperingatkan.

#### Baris 330-373: Batas muatan awal 50 pesan terakhir pada polling tamu
```php
    /**
     * Test that guest fetchMessages limits the initial payload to the last 50 messages.
     */
    public function test_guest_fetch_messages_limits_to_latest_50_messages(): void
    {
        $thread = GuestChatThread::create([
            'session_token' => hash('sha256', 'limit-test-token'),
            'name' => 'Budi Santoso',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        // Create 60 messages
        for ($i = 1; $i <= 60; $i++) {
            GuestChatMessage::create([
                'guest_chat_thread_id' => $thread->id,
                'sender_type' => 'guest',
                'message' => "Message number {$i}",
                'is_read' => false,
            ]);
        }

        // Fetch without 'after' parameter
        $response = $this->withHeaders(['X-Guest-Chat-Token' => 'limit-test-token'])
            ->getJson(route('guest-chat.messages'));

        $response->assertStatus(200)
            ->assertJsonCount(50, 'messages');

        $messages = $response->json('messages');
        // The first message in the returned list should be message number 11 (offset by 10)
        $this->assertEquals('Message number 11', $messages[0]['message']);
        // The last message in the returned list should be message number 60
        $this->assertEquals('Message number 60', $messages[49]['message']);

        // Fetch with 'after' parameter (e.g. after message ID of Message 10)
        $tenthMessageId = GuestChatMessage::where('message', 'Message number 10')->first()->id;
        $responseWithAfter = $this->withHeaders(['X-Guest-Chat-Token' => 'limit-test-token'])
            ->getJson(route('guest-chat.messages') . "?after={$tenthMessageId}");

        // It should return 50 messages (Message 11 to 60)
        $responseWithAfter->assertStatus(200)
            ->assertJsonCount(50, 'messages');
    }
```
- Arti: Membuat 60 pesan tamu, lalu mengecek `guest-chat.messages` tanpa parameter `after` (mengembalikan 50 pesan terakhir, indeks 0 adalah `Message number 11` dan indeks 49 adalah `Message number 60`) serta dengan `?after={$tenthMessageId}` (mengembalikan 50 pesan).
- Fungsi: Cerminan logika batas 50 pesan pada `ChatPollingTest`, kali ini untuk endpoint live chat tamu.
- Kegunaan: Menahan ukuran JSON saat tamu membuka ulang widget chat yang riwayatnya panjang.
- Manfaat & Dampak: Mengecek urutan kronologis naik (11 ke 60) sekaligus verifikasi filter `after`.

#### Baris 375-432: Penolakan 403 saat thread sudah dihapus atau berstatus `closed`
```php
    /**
     * Test that guest sendMessage returns 403 when thread is deleted.
     */
    public function test_guest_send_message_fails_gracefully_with_403_when_thread_is_deleted(): void
    {
        $thread = GuestChatThread::create([
            'session_token' => hash('sha256', 'delete-race-token'),
            'name' => 'Budi Race',
            'no_hp' => '081234567890',
            'status' => 'active',
        ]);

        // Simulating the thread being deleted before message creation
        $threadId = $thread->id;
        $thread->delete();

        $response = $this->withHeaders(['X-Guest-Chat-Token' => 'delete-race-token'])
            ->postJson(route('guest-chat.send'), [
                'message' => 'Should fail with 403',
            ]);

        $response->assertStatus(403)
            ->assertJsonFragment(['success' => false, 'message' => 'Sesi chat telah kedaluwarsa atau tidak valid.']);

        $this->assertDatabaseMissing('guest_chat_messages', [
            'guest_chat_thread_id' => $threadId,
            'message' => 'Should fail with 403',
        ]);
    }

    /**
     * Test that guest cannot send message when thread is closed.
     */
    public function test_guest_tidak_bisa_mengirim_pesan_pada_thread_closed(): void
    {
        $thread = GuestChatThread::create([
            'session_token' => hash('sha256', 'closed-test-token'),
            'name' => 'Budi Closed',
            'no_hp' => '081234567890',
            'status' => 'closed',
        ]);

        $response = $this->withHeaders(['X-Guest-Chat-Token' => 'closed-test-token'])
            ->postJson(route('guest-chat.send'), [
                'message' => 'Halo, apakah kamar VIP kosong?',
            ]);

        $response->assertStatus(403)
            ->assertJsonFragment([
                'success' => false,
                'message' => 'Obrolan ini telah ditutup secara permanen oleh Admin.'
            ]);

        $this->assertDatabaseMissing('guest_chat_messages', [
            'guest_chat_thread_id' => $thread->id,
            'message' => 'Halo, apakah kamar VIP kosong?',
        ]);
    }
```
- Arti: Dua skenario gagal kirim pesan dari sisi tamu: pertama thread sudah dihapus tepat sebelum tamu menekan kirim (menuntut 403 dengan pesan `'Sesi chat telah kedaluwarsa atau tidak valid.'`), kedua thread berstatus `closed` (menuntut 403 dengan pesan `'Obrolan ini telah ditutup secara permanen oleh Admin.'`). Keduanya memeriksa tidak ada baris pesan tersimpan.
- Fungsi: Memastikan controller tidak melempar 500 `Integrity constraint violation` (foreign key) saat thread terhapus, dan membedakan pesan error antara sesi hilang vs sesi ditutup admin.
- Kegunaan: Memberi sinyal tepat ke frontend JS widget agar menghapus token kedaluwarsa di localStorage (pada kasus hapus) atau mengunci input box (pada kasus tutup).
- Manfaat & Dampak: Perbedaan pesan error pada status 403 yang sama membuat UI bisa menangani dua kondisi secara spesifik tanpa menampilkan layar error mentah.

#### Baris 434-465: Admin membalas thread `closed` memicu reaktivasi otomatis
```php
    /**
     * Test that admin can send message when thread is closed, and it automatically becomes active.
     */
    public function test_admin_bisa_mengirim_pesan_pada_thread_closed_dan_otomatis_aktif(): void
    {
        $admin = $this->createAdmin();

        $thread = GuestChatThread::create([
            'session_token' => 'closed-test-token-2',
            'name' => 'Budi Closed 2',
            'no_hp' => '081234567890',
            'status' => 'closed',
        ]);

        $response = $this->actingAs($admin)
            ->postJson(route('admin.guest-chats.send', $thread->id), [
                'message' => 'Halo Budi, ada yang bisa saya bantu?',
            ]);

        $response->assertStatus(200)
            ->assertJsonFragment([
                'success' => true
            ]);

        $this->assertEquals('active', $thread->fresh()->status);

        $this->assertDatabaseHas('guest_chat_messages', [
            'guest_chat_thread_id' => $thread->id,
            'message' => 'Halo Budi, ada yang bisa saya bantu?',
        ]);
    }
}
```
- Arti: Membuat thread berstatus `closed`, lalu admin mengirim pesan balasan lewat `admin.guest-chats.send`. Request harus sukses (200), status `$thread->fresh()->status` berubah otomatis kembali ke `'active'`, dan pesan tersimpan di database.
- Fungsi: Menguji aturan bisnis asimetris: tamu tidak boleh membuka kembali thread yang ditutup, tetapi admin bisa membukanya kembali cukup dengan mengirim pesan baru.
- Kegunaan: Memudahkan admin menindaklanjuti calon penyewa (misalnya mengabari kamar yang tadinya penuh kini kosong) tanpa meminta tamu memulai sesi baru.
- Manfaat & Dampak: Test ini mengecek status DB berubah ke `active`, tetapi belum mengecek apakah cache `guest_chat_closed_status_{hash}` ikut dihapus saat reaktivasi (seandainya thread sempat di-cache sebagai `closed`).

**Catatan Baris Kritis**
- Baris 42-57: Belum memverifikasi bahwa `token` yang dikembalikan `guest-chat.start` disimpan dalam bentuk hash SHA-256 di kolom `session_token` (bukan plaintext).
- Baris 79, 120, 336, 381, 411: Mengonfirmasi kontrak keamanan bahwa endpoint tamu menuntut kecocokan `hash('sha256', headerToken)` terhadap `session_token`.
- Baris 115-149: Tidak menguji `$this->assertFalse($msg1->fresh()->is_read)` setelah tamu mengambil pesan, sehingga bug yang menandai seluruh pesan (termasuk pesan tamu sendiri) sebagai terbaca tidak akan terdeteksi di sini.
- Baris 437-464: Tidak mengecek penghapusan cache `guest_chat_closed_status_*` saat admin mereaktivasi thread `closed`; perlu diperhatikan bersama `GuestChatOptimizationTest.php`.

---

## `tests/Feature/LandingComponentsTest.php` (89 baris)

**Konteks File**
File ini menguji lima komponen Blade khusus halaman landing (`<x-landing.cta-whatsapp>`, `<x-landing.facility-card>`, `<x-landing.kamar-card>`, `<x-landing.review-card>`, dan `<x-landing.faq-item>`) secara terisolasi memakai `$this->blade()`. Seluruh method memakai atribut `#[Test]` bergaya PHPUnit 10+, dan berfokus pada rendering data aman ketika relasi tidak di-load atau field opsional bernilai kosong/null.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;


use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Config;

class LandingComponentsTest extends TestCase
{
```
- Arti: Mengimpor atribut `Test`, `TestCase`, `RefreshDatabase`, dan facade `Config`, lalu membuka kelas `LandingComponentsTest`.
- Fungsi: `Config` dipakai untuk menyuntikkan nomor WhatsApp admin sementara di memori tanpa mengubah file `.env`.
- Kegunaan: Menyiapkan lingkungan ringan untuk rendering komponen Blade tanpa menyentuh HTTP routing.
- Manfaat & Dampak: Impor `RefreshDatabase` di baris 8 tidak pernah diaktifkan dengan `use RefreshDatabase;` di dalam tubuh kelas (unused import). Ini aman selama semua komponen benar-benar tidak menyentuh database, dan baris impor tersebut bisa dihapus tanpa memengaruhi test.

#### Baris 13-22: Uji komponen CTA WhatsApp dengan konfigurasi runtime
```php
    #[Test]
    public function cta_whatsapp_renders_default_content_safely()
    {
        Config::set('reservasi.admin_wa', '628999999999');

        $view = $this->blade('<x-landing.cta-whatsapp />');

        $view->assertSee('Tunggu Apa Lagi?');
        $view->assertSee('https://wa.me/628999999999', false);
    }
```
- Arti: Mengatur `config('reservasi.admin_wa')` menjadi `'628999999999'`, merender `<x-landing.cta-whatsapp />` tanpa props, lalu mengecek heading default `'Tunggu Apa Lagi?'` dan tautan `https://wa.me/628999999999`.
- Fungsi: `Config::set()` menimpa nilai konfigurasi di repositori config Laravel selama test berjalan. Argumen `false` mematikan HTML escaping pada `assertSee()`.
- Kegunaan: Menguji komponen ajakan bertindak WhatsApp yang dipakai di beberapa halaman publik.
- Manfaat & Dampak: Tidak bergantung pada isi `.env` mesin lokal sehingga hasil test konsisten di CI maupun laptop developer.

#### Baris 24-38: Uji kartu fasilitas berbasis array asosiatif
```php
    #[Test]
    public function facility_card_renders_data_safely()
    {
        $facility = [
            'emoji' => '📶',
            'nama' => 'Wi-Fi Cepat',
            'deskripsi' => 'Koneksi hingga 100Mbps.'
        ];

        $view = $this->blade('<x-landing.facility-card :facility="$facility" />', ['facility' => $facility]);

        $view->assertSee('📶');
        $view->assertSee('Wi-Fi Cepat');
        $view->assertSee('Koneksi hingga 100Mbps.');
    }
```
- Arti: Memberikan array `$facility` (bukan instance model `Fasilitas`) ke komponen `<x-landing.facility-card>`, lalu mengecek emoji, nama, dan deskripsi tercetak.
- Fungsi: Argumen kedua `$this->blade()` menyuplai variabel `$facility` ke scope kompilasi Blade agar binding `:facility="$facility"` valid.
- Kegunaan: Membuktikan kartu fasilitas tahan terhadap input berbentuk array (misalnya data hasil deserialisasi cache atau array fallback).
- Manfaat & Dampak: Jika di masa depan komponen diubah memakai akses properti `$facility->nama` secara langsung tanpa `data_get()` atau pengecekan tipe, test ini langsung gagal.

#### Baris 40-61: Uji kartu kamar saat relasi fasilitas null
```php
    #[Test]
    public function kamar_card_handles_unloaded_facilities_relation_without_crashing()
    {
        $room = (object) [
            'id' => 10,
            'nomor_kamar' => 'A101',
            'tipe' => 'Deluxe',
            'luas_m2' => 18,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
            'foto_url' => 'https://example.com/room.jpg',
            'deskripsi' => 'Kamar bersih dan nyaman.',
            'lantai' => 1,
            'fasilitas' => null // Relasi null / tidak di-load
        ];

        $view = $this->blade('<x-landing.kamar-card :room="$room" />', ['room' => $room]);

        $view->assertSee('Kamar A101');
        $view->assertSee('Rp 1.500.000');
        $view->assertSee('Pesan Unit');
    }
```
- Arti: Mengirim objek `stdClass` tiruan kamar dengan `'fasilitas' => null` ke `<x-landing.kamar-card>`, lalu mengecek label `'Kamar A101'`, format rupiah `'Rp 1.500.000'`, dan tombol `'Pesan Unit'`.
- Fungsi: Menguji defensive rendering di komponen agar pemanggilan `@foreach ($room->fasilitas ...)` atau `->take()` tidak melempar `Error: Call to a member function on null` saat properti `fasilitas` kosong.
- Kegunaan: Berguna untuk kasus ketika query kamar lupa melakukan eager load atau data berasal dari objek ringan/DTO.
- Manfaat & Dampak: Sekaligus menguji format pemisah ribuan dengan titik (`Rp 1.500.000`).

#### Baris 63-79: Uji kartu review saat nama kosong dan foto/pekerjaan null
```php
    #[Test]
    public function review_card_handles_empty_name_and_missing_photo()
    {
        $review = (object) [
            'bintang' => 4,
            'ulasan' => 'Pelayanan ramah dan bersih.',
            'nama' => '',
            'foto' => null,
            'pekerjaan' => null
        ];

        $view = $this->blade('<x-landing.review-card :review="$review" />', ['review' => $review]);

        $view->assertSee('Pelayanan ramah dan bersih.');
        $view->assertSee('Penyewa Kost');
        $view->assertSee('A'); // Inisial default untuk nama kosong
    }
```
- Arti: Mengirim objek review dengan `nama` string kosong serta `foto` dan `pekerjaan` bernilai `null`, lalu memeriksa ulasan tampil, fallback pekerjaan `'Penyewa Kost'` keluar, dan inisial default `'A'` (misalnya dari "Anonim") dirender.
- Fungsi: Menguji cabang fallback tampilan avatar huruf ketika tidak ada foto maupun nama.
- Kegunaan: Mencegah broken image atau error indeks string saat data ulasan lama tidak lengkap.
- Manfaat & Dampak: Catatan kecil: `$view->assertSee('A')` sangat lemah karena mencari huruf kapital `A` di seluruh HTML output komponen (bisa saja terpicu dari atribut atau kata lain seperti `Arial` atau `Anonim`, meski tidak ada inisial avatar).

#### Baris 81-89: Uji komponen item FAQ
```php
    #[Test]
    public function faq_item_renders_sanitized_question_and_answer()
    {
        $view = $this->blade('<x-landing.faq-item index="0" pertanyaan="Apakah bisa bulanan?" jawaban="Ya, pembayaran fleksibel." />');

        $view->assertSee('Apakah bisa bulanan?');
        $view->assertSee('Ya, pembayaran fleksibel.');
    }
}
```
- Arti: Merender `<x-landing.faq-item>` dengan `index="0"` serta pertanyaan dan jawaban polos, lalu mengecek keduanya muncul di HTML.
- Fungsi: Memverifikasi props `pertanyaan` dan `jawaban` tercetak di dalam komponen accordion FAQ.
- Kegunaan: Komponen yang dipakai berulang pada daftar FAQ di beranda dan halaman `/faq`.
- Manfaat & Dampak: Meskipun nama method memuat kata `sanitized`, input yang dimasukkan adalah teks polos tanpa tag HTML atau skrip (seperti `<script>alert(1)</script>`), jadi test ini belum benar-benar menguji escaping XSS.

**Catatan Baris Kritis**
- Baris 8: Impor `Illuminate\Foundation\Testing\RefreshDatabase` tidak dipakai di dalam kelas (dead import).
- Baris 78: `assertSee('A')` terlalu longgar karena akan cocok dengan kemunculan huruf `A` mana pun di markup HTML.
- Baris 82-88: Nama method mengklaim menguji sanitasi (`sanitized`), tetapi payload tidak mengandung karakter HTML/JS berbahaya untuk memverifikasi proteksi XSS.

---

## `tests/Feature/LandingControllerRefactorTest.php` (148 baris)

**Konteks File**
File ini dibuat untuk mengawal hasil refactor `LandingController` agar kalkulasi harga didelegasikan ke logika model, batas durasi sewa ditaati sesuai `config/reservasi.php`, pengecekan ketersediaan kamar menyaring unit berstatus `maintenance`, dan normalisasi nomor WhatsApp terpusat. Pengujian menyentuh endpoint `landing.hitungHarga`, `landing.cekKetersediaan`, dan `landing.index`.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, impor, dan deklarasi kelas
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\Setting;
use App\Models\User;
use App\Models\Reservasi;
use App\Models\Penyewa;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Cache;
use Tests\TestCase;

class LandingControllerRefactorTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mengimpor lima model (`Kamar`, `Setting`, `User`, `Reservasi`, `Penyewa`), `RefreshDatabase`, `Config`, `Cache`, dan `TestCase`, lalu membuka kelas test dengan reset database.
- Fungsi: Menyiapkan dependensi untuk mengetes endpoint controller landing.
- Kegunaan: Menguji perilaku `LandingController` dengan konfigurasi dan cache yang dikendalikan penuh.
- Manfaat & Dampak: Tiga impor pada baris 7-9 (`User`, `Reservasi`, `Penyewa`) tidak pernah dipakai di seluruh file; kemungkinan sisa saat penulis berencana menambahkan skenario kamar yang sedang dibooking/ditempati.

#### Baris 19-33: Pembersihan cache dan penentuan konfigurasi default di setUp
```php
    protected function setUp(): void
    {
        parent::setUp();

        // Clear cache before each test
        Cache::flush();

        // Setup default configuration
        Config::set('reservasi.admin_wa', '62895330031313');
        Config::set('reservasi.dp_percentage', 0.30);
        Config::set('reservasi.min_durasi.harian', 1);
        Config::set('reservasi.max_durasi.harian', 7);
        Config::set('reservasi.min_durasi.bulanan', 1);
        Config::set('reservasi.max_durasi.bulanan', 12);
    }
```
- Arti: Sebelum setiap test, menghapus seluruh cache dan menyetel enam kunci konfigurasi `reservasi.*`: nomor WA default, persentase DP 30%, rentang durasi harian 1-7 hari, dan rentang durasi bulanan 1-12 bulan.
- Fungsi: Mengunci parameter bisnis di memori agar test tidak goyah bila file `config/reservasi.php` atau `.env` diubah.
- Kegunaan: Memberi dasar angka deterministik untuk perhitungan DP 30% dan validasi batas durasi harian maksimal 7 hari.
- Manfaat & Dampak: Jauh lebih stabil dibanding `LandingControllerTest` yang mengandalkan nilai default config secara implisit.

#### Baris 35-61: Uji kalkulasi harga bulanan dan DP 30%
```php
    /**
     * Test price calculation through AJAX hitung-harga endpoint.
     */
    public function test_hitung_harga_calculates_correctly_with_delegated_model_logic(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        // 1. Bulanan calculation (no discounts)
        $response = $this->postJson(route('landing.hitungHarga', $kamar->id), [
            'tipe_sewa' => 'bulanan',
            'durasi' => 2,
        ]);

        $response->assertStatus(200)
            ->assertJson([
                'success' => true,
                'total_harga' => 2000000,
                'dp_minimal' => 600000, // 30% of 2000000
            ]);
    }
```
- Arti: Membuat kamar seharga Rp1.000.000/bulan, mengirim request AJAX ke `landing.hitungHarga` untuk sewa bulanan 2 bulan (tidak kena diskon default karena diskon ada di 3 dan 12 bulan), lalu mengecek `total_harga` 2.000.000 dan `dp_minimal` 600.000.
- Fungsi: Endpoint mengambil kamar, memvalidasi input, lalu mendelegasikan perhitungan total dan DP ke method model/service.
- Kegunaan: Memasok estimasi biaya real-time pada widget kalkulator harga di halaman detail kamar.
- Manfaat & Dampak: Memilih durasi 2 bulan menghindari pencampuran dengan logika diskon 3 atau 12 bulan. Kalau rumus DP di model berubah (misalnya pembulatan salah), assertion ini langsung menangkapnya.

#### Baris 63-88: Uji penolakan durasi di luar batas konfigurasi
```php
    /**
     * Test price calculation handles validation bounds correctly.
     */
    public function test_hitung_harga_enforces_duration_bounds(): void
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        // Rent daily for 10 days, max duration is 7
        $response = $this->postJson(route('landing.hitungHarga', $kamar->id), [
            'tipe_sewa' => 'harian',
            'durasi' => 10,
        ]);

        $response->assertStatus(422)
            ->assertJson([
                'success' => false,
                'message' => 'Durasi sewa untuk tipe harian harus antara 1 dan 7.'
            ]);
    }
```
- Arti: Mengirim permintaan sewa harian selama 10 hari (melebihi batas `max_durasi.harian` = 7 yang diset di `setUp`), lalu menuntut HTTP 422 dengan `success: false` dan pesan error yang persis menyebut rentang 1 dan 7.
- Fungsi: Memverifikasi bahwa controller membaca batas min/max dari `config('reservasi.*')`, bukan angka hardcoded.
- Kegunaan: Mencegah pengguna menyimulasikan sewa harian berbulan-bulan yang bisa mengganggu struktur tarif harian vs bulanan.
- Manfaat & Dampak: Pesan error yang diuji terikat ketat ke redaksi bahasa Indonesia tertentu; jika kalimat pesan diubah sedikit saja, test ini harus ikut diperbarui.

#### Baris 90-131: Uji filter kamar berstatus `maintenance` pada cek ketersediaan
```php
    /**
     * Test that room availability excludes maintenance rooms.
     */
    public function test_cek_ketersediaan_excludes_maintenance_rooms_correctly(): void
    {
        // 1. Create a rentable room
        $kamarTersedia = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        // 2. Create a room in maintenance status
        $kamarMaintenance = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'maintenance',
        ]);

        // Request availability check for 1 month starting today
        $response = $this->postJson(route('landing.cekKetersediaan'), [
            'tanggal_masuk' => date('Y-m-d'),
            'durasi' => 1,
        ]);

        $response->assertStatus(200);

        // Room 101 should be available
        $this->assertTrue($response->json("availability.{$kamarTersedia->id}.is_available"));

        // Room 102 (maintenance) should NOT be in the availability list (or is not marked as available)
        // Since we refactored it to filter rentable rooms, room 102 should either be absent from the list,
        // or if somehow queried, not marked as available. Our query checks whereIn status ['tersedia', 'terisi'].
        // Therefore, it will not be present in the keys, ensuring it can't be booked.
        $this->assertArrayNotHasKey($kamarMaintenance->id, $response->json('availability'));
    }
```
- Arti: Membuat kamar `101` (`tersedia`) dan kamar `102` (`maintenance`), memanggil `landing.cekKetersediaan` mulai hari ini untuk durasi 1 (default bulanan), lalu memeriksa kamar `101` punya `is_available === true` sedangkan ID kamar `102` tidak ada sama sekali di map `availability`.
- Fungsi: Menguji filter `whereIn('status', ['tersedia', 'terisi'])` pada endpoint cek ketersediaan (sesuai penjelasan komentar baris 128).
- Kegunaan: Mencegah calon penyewa memesan kamar yang sedang diperbaiki atau tidak layak huni.
- Manfaat & Dampak: Memeriksa absennya key `kamarMaintenance->id` menjamin unit perbaikan tidak ikut muncul sebagai opsi booking.

#### Baris 133-148: Uji normalisasi metadata WhatsApp di landing page
```php
    /**
     * Test WhatsApp metadata helper is centralized and formats correctly.
     */
    public function test_landing_page_renders_whatsapp_metadata_correctly(): void
    {
        // Set custom contact whatsapp
        Setting::updateOrCreate(['key' => 'contact_whatsapp'], ['value' => '08123456789']);

        $response = $this->get(route('landing.index'));

        $response->assertStatus(200);
        
        // Formatted WhatsApp should starts with 628123456789
        $response->assertSee('628123456789');
    }
}
```
- Arti: Menyimpan setting `contact_whatsapp` berformat lokal `'08123456789'` langsung ke tabel `settings`, lalu membuka `landing.index` dan memeriksa angka `'628123456789'` muncul di HTML.
- Fungsi: Menguji helper normalisasi nomor WhatsApp di controller yang mengganti awalan `0` menjadi kode negara `62` saat nilai dari database masih berformat lokal.
- Kegunaan: Memastikan semua link WhatsApp di beranda tetap berfungsi meskipun admin (atau seeder) memasukkan nomor berawalan `08`.
- Manfaat & Dampak: Sekaligus menguji bahwa nilai `Setting` di database meng-override fallback `Config::set('reservasi.admin_wa', '62895330031313')` dari `setUp()`.

**Catatan Baris Kritis**
- Baris 7-9: Tiga impor model (`User`, `Reservasi`, `Penyewa`) tidak digunakan di file ini.
- Baris 93-131: Hanya menguji kamar `tersedia` vs `maintenance`; skenario bentrok tanggal dengan reservasi aktif atau penyewa aktif belum diuji di sini (padahal komentar baris 128 menyebut `terisi` tetap masuk query).

---

## `tests/Feature/LandingControllerTest.php` (161 baris)

**Konteks File**
File ini menguji endpoint-endpoint utama `LandingController`: beranda (`landing.index`), halaman fasilitas (`landing.fasilitas`), katalog kamar dengan filter tipe (`landing.kamar`), kalkulator harga valid dan invalid (`landing.hitungHarga`), cek ketersediaan sewa harian (`landing.cekKetersediaan`), serta pelacakan klik tombol WhatsApp (`analytics.track-whatsapp`). Sebagian skenario (`hitungHarga` 2 bulan) beririsan dengan `LandingControllerRefactorTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, impor, dan pembersihan dua key cache di setUp
```php
<?php

namespace Tests\Feature;

use App\Models\Fasilitas;
use App\Models\Kamar;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Tests\TestCase;

class LandingControllerTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();
        Cache::forget('fasilitas_aktif_landing');
        Cache::forget('kamar_aktif_landing');
    }
```
- Arti: Mengimpor `Fasilitas`, `Kamar`, `RefreshDatabase`, `Cache`, dan `TestCase`, lalu menghapus secara spesifik dua key cache (`fasilitas_aktif_landing` dan `kamar_aktif_landing`) sebelum tiap test.
- Fungsi: Mencegah data cache antar test saling bocor saat menguji halaman publik.
- Kegunaan: Menjaga hasil query fasilitas dan kamar di beranda selalu segar sesuai fixture test yang sedang berjalan.
- Manfaat & Dampak: Lebih terarah dibanding `Cache::flush()`, namun jika `LandingController` menambah key cache ketiga (misalnya `setting:*` atau cache review), key tersebut tidak ikut terhapus oleh `setUp()` ini.

#### Baris 22-44: Uji muat halaman beranda dan halaman fasilitas
```php
    public function test_landing_page_loads_successfully()
    {
        Fasilitas::create([
            'nama' => 'WiFi Super Cepat',
            'ikon' => 'wifi',
            'deskripsi' => 'Koneksi internet cepat 100Mbps',
            'is_active' => true,
        ]);

        $response = $this->get(route('landing.index'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.index');
        $response->assertViewHasAll(['fasilitas', 'kamarList', 'cleanWa', 'reviews']);
    }

    public function test_fasilitas_page_loads_successfully()
    {
        $response = $this->get(route('landing.fasilitas'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.fasilitas');
    }
```
- Arti: Test pertama membuat satu fasilitas aktif, mengakses `landing.index`, memeriksa status 200, nama view `'landing.index'`, serta empat variabel wajib yang dikirim ke view (`fasilitas`, `kamarList`, `cleanWa`, `reviews`). Test kedua mengecek `landing.fasilitas` mengembalikan 200 dengan view `'landing.fasilitas'`.
- Fungsi: `assertViewHasAll()` memverifikasi kontrak data antara `LandingController` dan template Blade beranda.
- Kegunaan: Mencegah `Undefined variable` di Blade bila ada developer yang mengganti nama variabel di `compact(...)` atau array return `view()`.
- Manfaat & Dampak: Mengecek nama view dan variabelnya lebih kokoh terhadap perubahan desain teks dibanding hanya `assertSee()` copywriting.

#### Baris 46-70: Uji halaman katalog kamar dengan query `tipe_kamar`
```php
    public function test_kamar_list_page_filters_by_type()
    {
        Kamar::create([
            'nomor_kamar' => 'VIP-01',
            'lantai' => 1,
            'tipe' => 'vip',
            'luas_m2' => 20.0,
            'harga_bulan' => 1500000,
            'status' => 'tersedia',
        ]);

        Kamar::create([
            'nomor_kamar' => 'STD-01',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 800000,
            'status' => 'tersedia',
        ]);

        $response = $this->get(route('landing.kamar', ['tipe_kamar' => 'vip']));

        $response->assertStatus(200);
        $response->assertViewIs('landing.kamar-list');
    }
```
- Arti: Membuat dua kamar (`VIP-01` dan `STD-01`), lalu mengakses `landing.kamar` dengan query string `tipe_kamar=vip`, kemudian memeriksa status 200 dan view `landing.kamar-list`.
- Fungsi: Mengirim parameter filter ke controller katalog kamar.
- Kegunaan: Dimaksudkan untuk memastikan filter tipe kamar di katalog publik bekerja.
- Manfaat & Dampak: Ada celah assertion yang mencolok di baris 68-69: test tidak pernah memanggil `$response->assertSee('VIP-01')` maupun `$response->assertDontSee('STD-01')` (atau memeriksa koleksi `kamar` via `assertViewHas`). Jadi kalau logika filter `tipe_kamar` rusak total dan tetap menampilkan semua kamar, test ini masih hijau.

#### Baris 72-114: Uji kalkulasi harga valid dan durasi 0 (invalid)
```php
    public function test_hitung_harga_returns_correct_pricing()
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        $response = $this->postJson(route('landing.hitungHarga', $kamar->id), [
            'tipe_sewa' => 'bulanan',
            'durasi'    => 2,
        ]);

        $response->assertStatus(200)
            ->assertJson([
                'success'     => true,
                'total_harga' => 2000000,
                'dp_minimal'  => 600000, // Default 30% DP
            ]);
    }

    public function test_hitung_harga_fails_on_invalid_duration()
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        $response = $this->postJson(route('landing.hitungHarga', $kamar->id), [
            'tipe_sewa' => 'bulanan',
            'durasi'    => 0,
        ]);

        $response->assertStatus(422)
            ->assertJsonValidationErrors(['durasi']);
    }
```
- Arti: Test pertama menghitung sewa bulanan 2 bulan pada kamar Rp1.000.000/bulan (ekspektasi total 2.000.000 dan DP 600.000). Test kedua mengirim `durasi => 0` dan menuntut HTTP 422 dengan error validasi pada field `durasi`.
- Fungsi: Menguji jalur sukses dan batas bawah validasi (`min:1`) pada endpoint `landing.hitungHarga`.
- Kegunaan: Melengkapi uji batas atas (`durasi => 10` untuk harian) yang ada di `LandingControllerRefactorTest.php`.
- Manfaat & Dampak: Berbeda dari `LandingControllerRefactorTest`, test baris 72-94 bergantung langsung pada default `dp_percentage = 0.30` di konfigurasi proyek tanpa `Config::set()`. Jika pemilik kost suatu saat mengubah `DP_PERCENTAGE` default menjadi 50%, test ini akan gagal.

#### Baris 116-135: Uji cek ketersediaan untuk sewa harian
```php
    public function test_cek_ketersediaan_handles_daily_rental_period_properly()
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '103',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        $response = $this->postJson(route('landing.cekKetersediaan'), [
            'tanggal_masuk' => now()->addDays(2)->format('Y-m-d'),
            'durasi'        => 3,
            'tipe_sewa'     => 'harian',
        ]);

        $response->assertStatus(200)
            ->assertJsonPath("availability.{$kamar->id}.is_available", true);
    }
```
- Arti: Membuat kamar `103` tersedia, lalu memanggil `landing.cekKetersediaan` untuk masuk 2 hari dari sekarang selama 3 hari (`tipe_sewa => 'harian'`), dan mengecek path JSON `availability.{id}.is_available` bernilai `true`.
- Fungsi: Menguji cabang kalkulasi tanggal selesai harian (`addDays($durasi)`) pada `LandingController`.
- Kegunaan: Memastikan fitur cek ketersediaan mendukung penyewaan singkat harian, bukan hanya bulanan.
- Manfaat & Dampak: Memakai `now()->addDays(2)` menjaga tanggal masuk selalu valid (tidak terkena validasi `after_or_equal:today`).

#### Baris 137-161: Uji pencatatan analitik klik WhatsApp
```php
    public function test_track_whatsapp_click_registers_activity()
    {
        $kamar = Kamar::create([
            'nomor_kamar' => '104',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.0,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);

        $response = $this->postJson(route('analytics.track-whatsapp'), [
            'source'   => 'landing_hero',
            'kamar_id' => $kamar->id,
        ]);

        $response->assertStatus(200)
            ->assertJson(['success' => true]);

        $this->assertDatabaseHas('whatsapp_clicks', [
            'source'   => 'landing_hero',
            'kamar_id' => $kamar->id,
        ]);
    }
}
```
- Arti: Mengirim POST JSON ke `analytics.track-whatsapp` dengan `source` `'landing_hero'` dan `kamar_id` milik kamar `104`, lalu mengecek response `{'success': true}` dan baris baru di tabel `whatsapp_clicks`.
- Fungsi: Menguji endpoint pelacakan konversi yang dipicu JS saat pengunjung mengklik tombol WhatsApp.
- Kegunaan: Memberi data ke dashboard admin mengenai tombol CTA mana (misalnya `landing_hero`) dan kamar mana yang paling sering menarik calon penyewa untuk chat.
- Manfaat & Dampak: Endpoint ini dipanggil tanpa autentikasi (publik), sehingga jika skema tabel `whatsapp_clicks` berubah atau foreign key `kamar_id` bermasalah, test langsung menangkapnya.

**Catatan Baris Kritis**
- Baris 46-70: Assertion filter tipe kamar hilang; `test_kamar_list_page_filters_by_type` hanya mengecek status 200 dan nama view tanpa memverifikasi `VIP-01` tampil dan `STD-01` tersembunyi.
- Baris 92: Bergantung pada nilai default 30% DP dari config aplikasi tanpa override eksplisit lewat `Config::set()`.
- Baris 148-159: Endpoint `analytics.track-whatsapp` adalah route POST publik yang menulis ke tabel `whatsapp_clicks`; test hanya memverifikasi jalur sukses, belum menguji validasi `kamar_id` tidak valid atau rate limiting spam.

---

## `tests/Feature/LandingPageContentSettingsTest.php` (401 baris)

**Konteks File**
File ini menguji modul CMS pengaturan konten landing page di panel admin (`admin.settings.edit` dan `admin.settings.update`) serta model `App\Models\Setting`. Selain otorisasi admin vs penyewa, penyimpanan 19 kunci setting sekaligus, dan validasi input, file ini menjadi garda keamanan utama untuk sanitasi nomor WhatsApp dan pencegahan stored XSS pada field `google_maps_embed` (menolak `<script>`, iframe domain asing, domain bypass `google.com.attacker-domain.dev`, serta event handler `onload`). Dua method terakhir memverifikasi invalidasi cache `setting:logo_text` saat `Setting` disimpan dan dihapus.

### Bedah Per Baris / Blok Kode

#### Baris 1-38: Namespace, impor, properti, dan setup dua user
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Setting;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class LandingPageContentSettingsTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.settings@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567891',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->user = User::create([
            'nama' => 'Penyewa Dummy',
            'email' => 'penyewa.settings@dummy.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567892',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);
    }
```
- Arti: Mengimpor `User`, `Setting`, `RefreshDatabase`, dan `TestCase`, lalu membuat akun `$admin` dan `$user` (penyewa) di `setUp()`.
- Fungsi: Menyiapkan database kosong dan dua aktor sebelum masing-masing dari sepuluh method test jalan.
- Kegunaan: Mendukung uji akses halaman CMS dan pengujian POST pengaturan konten sebagai admin.
- Manfaat & Dampak: Facade `Cache` tidak diimpor di bagian atas, melainkan dipanggil dengan fully qualified name `\Illuminate\Support\Facades\Cache` pada baris 378 dan 390.

#### Baris 40-56: Uji akses halaman edit pengaturan (admin vs penyewa)
```php
    public function test_admin_bisa_mengakses_halaman_pengaturan_konten(): void
    {
        $response = $this->actingAs($this->admin)
            ->get(route('admin.settings.edit'));

        $response->assertStatus(200);
        $response->assertSee('Pengaturan Konten Landing Page');
        $response->assertSee('Identitas & Branding Kost', false);
    }

    public function test_non_admin_tidak_bisa_mengakses_halaman_pengaturan_konten(): void
    {
        $response = $this->actingAs($this->user)
            ->get(route('admin.settings.edit'));

        $response->assertStatus(403);
    }
```
- Arti: Memastikan admin bisa membuka `admin.settings.edit` (status 200 dengan teks `'Pengaturan Konten Landing Page'` dan `'Identitas & Branding Kost'` tanpa escaping HTML), sementara penyewa ditolak dengan 403.
- Fungsi: Argumen kedua `false` di baris 47 menandakan teks `'Identitas & Branding Kost'` di template Blade ditulis sebagai `&` mentah (bukan `&amp;`) atau berada di konteks unescaped.
- Kegunaan: Melindungi halaman konfigurasi vital (termasuk nomor rekening bank kost dan kode embed peta) dari akses penyewa biasa.
- Manfaat & Dampak: Jika middleware role admin terlepas, penyewa berpotensi mengganti nomor rekening transfer di seluruh situs; test kedua menjaga jalur GET ini (walau `POST admin.settings.update` untuk non-admin dan guest belum ikut diuji secara terpisah).

#### Baris 58-87: Update penuh 19 field pengaturan konten oleh admin
```php
    public function test_admin_bisa_mengupdate_pengaturan_konten(): void
    {
        $payload = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite nomor satu.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '0895330031313',
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<iframe src="https://www.google.com/maps/embed"></iframe>',
            'bank_name' => 'Bank Mandiri Baru',
            'bank_account_number' => '987-654-3210',
            'bank_account_owner' => 'Pemilik Kost Baru',
            'about_title' => 'Profil Terbaru Asri',
            'about_description' => 'Kost eksklusif bergaya modern di Semarang.',
            'about_visi' => 'Menjadi hunian ternyaman se-Jateng.',
            'about_misi_1' => 'Kebersihan adalah prioritas.',
            'about_misi_2' => 'Keamanan terjamin.',
            'about_misi_3' => 'Kamar mandi dalam.',
            'about_misi_4' => 'Free WiFi 100 Mbps.',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payload);

        $response->assertRedirect(route('admin.settings.edit'));
        $response->assertSessionHas('success');
```
- Arti: Mengirim 19 pasangan key-value yang mencakup identitas logo, hero section, kontak, embed Google Maps, rekening bank, dan halaman Tentang Kami ke `POST admin.settings.update`, lalu mengecek redirect balik ke form edit dan keberadaan flash session `success`.
- Fungsi: Route `admin.settings.update` menggunakan metode `POST` (bukan `PUT`/`PATCH`), memvalidasi seluruh 19 field, menormalisasi WA serta `iframe`, lalu menyimpannya ke tabel key-value `settings`.
- Kegunaan: Menguji aksi simpan utama dari form pengaturan CMS di panel admin.
- Manfaat & Dampak: Array 19 field yang sama ini juga diulang di empat method berikutnya tanpa helper `validPayload(array $overrides = [])`, sehingga kalau satu field wajib baru ditambahkan ke CMS, lima blok harus diedit satu per satu.

#### Baris 88-124: Verifikasi penyimpanan ke tabel `settings` termasuk normalisasi
```php
        $this->assertDatabaseHas('settings', [
            'key' => 'logo_text',
            'value' => 'Kost Asri Modern',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'logo_icon',
            'value' => '🏢',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'contact_whatsapp',
            'value' => '62895330031313',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'google_maps_embed',
            'value' => '<iframe src="https://www.google.com/maps/embed" width="100%" height="100%" loading="lazy" style="border:0;" class="w-full h-full"></iframe>',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'bank_name',
            'value' => 'Bank Mandiri Baru',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'bank_account_number',
            'value' => '987-654-3210',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'bank_account_owner',
            'value' => 'Pemilik Kost Baru',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'about_title',
            'value' => 'Profil Terbaru Asri',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'about_description',
            'value' => 'Kost eksklusif bergaya modern di Semarang.',
        ]);
```
- Arti: Mengecek 9 dari 19 key di tabel `settings`, termasuk dua transformasi otomatis: `contact_whatsapp` `'0895330031313'` berubah menjadi `'62895330031313'`, dan `google_maps_embed` disusun ulang menjadi tag `<iframe>` lengkap dengan atribut standar (`width="100%"`, `height="100%"`, `loading="lazy"`, `style="border:0;"`, `class="w-full h-full"`).
- Fungsi: Membuktikan backend tidak menyimpan string input mentah untuk WhatsApp dan peta, melainkan hasil sanitasi yang siap pakai.
- Kegunaan: Menjaga konsistensi format nomor WA untuk `wa.me` dan menjaga embed peta tetap responsif di berbagai ukuran layar.
- Manfaat & Dampak: Karena baris 102 mencocokkan string `<iframe>` lengkap beserta urutan atributnya, perubahan urutan atribut di sanitizer akan memicu kegagalan di baris ini.

#### Baris 125-146: Verifikasi dampak perubahan pada halaman beranda dan tentang kami
```php
        // Verifikasi perubahan tampil di landing page
        $landingResponse = $this->get(route('landing.index'));
        $landingResponse->assertStatus(200);
        $landingResponse->assertSee('Kost Asri Modern');
        $landingResponse->assertSee('🏢');
        $landingResponse->assertSee('✨ Hunian Termewah');
        $landingResponse->assertSee('SELAMAT DATANG DI KOST ASRI');
        $landingResponse->assertSee('Kost elite nomor satu.');
        $landingResponse->assertSee('Jl. Baru No. 12');
        $landingResponse->assertSee('admin@kostasrimodern.com');

        // Verifikasi perubahan tampil di tentang-kami page
        $aboutResponse = $this->get(route('landing.tentangKami'));
        $aboutResponse->assertStatus(200);
        $aboutResponse->assertSee('PROFIL TERBARU ASRI ⚡');
        $aboutResponse->assertSee('Kost eksklusif bergaya modern di Semarang.');
        $aboutResponse->assertSee('Menjadi hunian ternyaman se-Jateng.');
        $aboutResponse->assertSee('Kebersihan adalah prioritas.');
        $aboutResponse->assertSee('Keamanan terjamin.');
        $aboutResponse->assertSee('Kamar mandi dalam.');
        $aboutResponse->assertSee('Free WiFi 100 Mbps.');
    }
```
- Arti: Membuka `landing.index` dan `landing.tentangKami` setelah update untuk memastikan seluruh teks baru tampil di publik. Perhatikan `hero_title` dicari dalam huruf kapital penuh (`SELAMAT DATANG DI KOST ASRI`) dan `about_title` dalam kapital penuh ditambah emoji (`PROFIL TERBARU ASRI ⚡`).
- Fungsi: Memverifikasi template Blade memakai `strtoupper()` / `Str::upper()` pada judul hero dan judul profil, sekaligus membuktikan perubahan `Setting` langsung terlihat tanpa tertahan cache lama.
- Kegunaan: Menguji alur penuh CMS dari simpan admin sampai tayang di sisi pengunjung.
- Manfaat & Dampak: Kalau cache `Setting` tidak ter-invalidate atau Blade salah memanggil nama key setting, test ini langsung gagal.

#### Baris 148-181: Validasi field wajib kosong dan format kontak salah
```php
    public function test_validation_saat_update_pengaturan_konten(): void
    {
        $payload = [
            'logo_text' => '', // Empty
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite nomor satu.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => 'invalid-wa-format', // Invalid
            'contact_email' => 'invalid-email', // Invalid
            'google_maps_embed' => '', // Empty
            'bank_name' => '', // Empty
            'bank_account_number' => '', // Empty
            'bank_account_owner' => '', // Empty
            'about_title' => '',
            'about_description' => '',
            'about_visi' => '',
            'about_misi_1' => '',
            'about_misi_2' => '',
            'about_misi_3' => '',
            'about_misi_4' => '',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payload);

        $response->assertSessionHasErrors([
            'logo_text', 'contact_whatsapp', 'contact_email', 'google_maps_embed', 
            'bank_name', 'bank_account_number', 'bank_account_owner',
            'about_title', 'about_description', 'about_visi',
            'about_misi_1', 'about_misi_2', 'about_misi_3', 'about_misi_4'
        ]);
    }
```
- Arti: Mengosongkan 12 field wajib (termasuk data bank, embed peta, dan seluruh field Tentang Kami) serta mengisi `contact_whatsapp` dan `contact_email` dengan format salah, lalu menuntut 14 error validasi sekaligus di session.
- Fungsi: Menjalankan `FormRequest` atau `$request->validate()` pada controller settings.
- Kegunaan: Mencegah admin tidak sengaja menyimpan nomor rekening kosong atau email kontak cacat.
- Manfaat & Dampak: Lima field lain (`logo_icon`, `hero_tagline`, `hero_title`, `hero_description`, `contact_address`) tetap diisi valid di test ini, jadi status wajib/tidaknya lima field itu tidak diverifikasi di sini.

#### Baris 183-218: Sanitasi nomor WhatsApp sebelum validasi
```php
    public function test_whatsapp_disanitasi_sebelum_validasi(): void
    {
        $payload = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite nomor satu.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '+62 895-3300-31313', // Has spaces, dashes, and +
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<iframe src="https://www.google.com/maps/embed"></iframe>',
            'bank_name' => 'Bank Mandiri Baru',
            'bank_account_number' => '987-654-3210',
            'bank_account_owner' => 'Pemilik Kost Baru',
            'about_title' => 'Tentang Kami',
            'about_description' => 'Kost Asri Boarding House adalah hunian eksklusif...',
            'about_visi' => 'Menjadi pelopor...',
            'about_misi_1' => 'Misi 1',
            'about_misi_2' => 'Misi 2',
            'about_misi_3' => 'Misi 3',
            'about_misi_4' => 'Misi 4',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payload);

        $response->assertRedirect(route('admin.settings.edit'));
        $response->assertSessionHas('success');

        // Check if saved as sanitized digits
        $this->assertDatabaseHas('settings', [
            'key' => 'contact_whatsapp',
            'value' => '62895330031313',
        ]);
    }
```
- Arti: Mengirim `contact_whatsapp` berformat `'+62 895-3300-31313'` (ada tanda `+`, spasi, dan strip), lalu memeriksa request tetap lolos validasi dan tersimpan sebagai digit bersih `'62895330031313'`.
- Fungsi: Menguji proses `prepareForValidation()` (atau `preg_replace('/\D/', '', ...)` sebelum validasi regex/numeric) agar karakter pemisah dibuang lebih dulu.
- Kegunaan: Ramah pengguna saat admin copy-paste nomor langsung dari buku kontak ponsel.
- Manfaat & Dampak: Kalau urutan sanitasi dipindah ke sesudah validasi, input `'+62 895-3300-31313'` akan ditolak validasi dan test ini langsung menangkapnya.

#### Baris 220-275: Penolakan tag `<script>` dan iframe domain asing pada `google_maps_embed`
```php
    public function test_google_maps_embed_validasi_menolak_format_tidak_valid(): void
    {
        // 1. Script tag (stored XSS attempt)
        $payloadXss = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite nomor satu.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '0895330031313',
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<script>alert("hack")</script>', // XSS
            'bank_name' => 'Bank Mandiri Baru',
            'bank_account_number' => '987-654-3210',
            'bank_account_owner' => 'Pemilik Kost Baru',
            'about_title' => 'Tentang Kami',
            'about_description' => 'Kost Asri Boarding House adalah hunian eksklusif...',
            'about_visi' => 'Menjadi pelopor...',
            'about_misi_1' => 'Misi 1',
            'about_misi_2' => 'Misi 2',
            'about_misi_3' => 'Misi 3',
            'about_misi_4' => 'Misi 4',
        ];

        $response1 = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payloadXss);
        $response1->assertSessionHasErrors(['google_maps_embed']);

        // 2. Iframe but not Google Maps
        $payloadNonGoogle = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite nomor satu.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '0895330031313',
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<iframe src="https://attacker.com/evil-map"></iframe>', // Non google map
            'bank_name' => 'Bank Mandiri Baru',
            'bank_account_number' => '987-654-3210',
            'bank_account_owner' => 'Pemilik Kost Baru',
            'about_title' => 'Tentang Kami',
            'about_description' => 'Kost Asri Boarding House adalah hunian eksklusif...',
            'about_visi' => 'Menjadi pelopor...',
            'about_misi_1' => 'Misi 1',
            'about_misi_2' => 'Misi 2',
            'about_misi_3' => 'Misi 3',
            'about_misi_4' => 'Misi 4',
        ];

        $response2 = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payloadNonGoogle);
        $response2->assertSessionHasErrors(['google_maps_embed']);
    }
```
- Arti: Menguji dua payload serangan dasar pada `google_maps_embed`: `<script>alert("hack")</script>` dan `<iframe src="https://attacker.com/evil-map"></iframe>`. Keduanya harus ditolak dengan error validasi di key `google_maps_embed`.
- Fungsi: Karena embed peta dirender mentah (`{!! ... !!}`) di halaman publik, rule validasi custom wajib menolak tag selain `<iframe>` Google Maps.
- Kegunaan: Menutup celah stored XSS dan clickjacking/iframe phishing pada beranda publik.
- Manfaat & Dampak: Sekalipun akun admin bocor atau terkena CSRF, penyerang tidak bisa menanamkan `<script>` bebas lewat kolom embed peta.

#### Baris 277-332: Penolakan bypass domain dan injeksi event handler `onload`
```php
    public function test_google_maps_embed_menolak_domain_bypass_xss(): void
    {
        // 1. Attack via manipulated domain
        $payloadDomainBypass = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '0895330031313',
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<iframe src="https://google.com.attacker-domain.dev/maps/embed"></iframe>',
            'bank_name' => 'Bank Mandiri',
            'bank_account_number' => '123456',
            'bank_account_owner' => 'Owner',
            'about_title' => 'Tentang Kami',
            'about_description' => 'Deskripsi',
            'about_visi' => 'Visi',
            'about_misi_1' => 'Misi 1',
            'about_misi_2' => 'Misi 2',
            'about_misi_3' => 'Misi 3',
            'about_misi_4' => 'Misi 4',
        ];

        $response1 = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payloadDomainBypass);
        $response1->assertSessionHasErrors(['google_maps_embed']);

        // 2. Attack via event handler injection
        $payloadOnloadBypass = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '0895330031313',
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<iframe src="https://www.google.com/maps/embed" onload="alert(1)"></iframe>',
            'bank_name' => 'Bank Mandiri',
            'bank_account_number' => '123456',
            'bank_account_owner' => 'Owner',
            'about_title' => 'Tentang Kami',
            'about_description' => 'Deskripsi',
            'about_visi' => 'Visi',
            'about_misi_1' => 'Misi 1',
            'about_misi_2' => 'Misi 2',
            'about_misi_3' => 'Misi 3',
            'about_misi_4' => 'Misi 4',
        ];

        $response2 = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payloadOnloadBypass);
        $response2->assertSessionHasErrors(['google_maps_embed']);
    }
```
- Arti: Menguji dua trik bypass yang sering lolos dari regex naif `str_contains($val, 'google.com/maps')`: (1) subdomain spoof `https://google.com.attacker-domain.dev/maps/embed` dan (2) atribut event handler `onload="alert(1)"` pada URL Google Maps yang sah.
- Fungsi: Memastikan rule validasi benar-benar mem-parse host dengan `parse_url()` (atau regex ketat yang mengunci batas host) serta memblokir/menolak atribut `on*`.
- Kegunaan: Memperkuat pertahanan XSS embed peta dari serangan lanjutan.
- Manfaat & Dampak: Salah satu test keamanan terbaik di klaster ini karena langsung menguji dua pola bypass dunia nyata.

#### Baris 334-374: Normalisasi otomatis atribut `<iframe>` sambil menjaga `title`
```php
    public function test_google_maps_embed_normalisasi_otomatis_atribut(): void
    {
        $payload = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '0895330031313',
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<iframe src="https://www.google.com/maps/embed?pb=123" width="600" height="450" title="Peta Kost"></iframe>',
            'bank_name' => 'Bank Mandiri',
            'bank_account_number' => '123456',
            'bank_account_owner' => 'Owner',
            'about_title' => 'Tentang Kami',
            'about_description' => 'Deskripsi',
            'about_visi' => 'Visi',
            'about_misi_1' => 'Misi 1',
            'about_misi_2' => 'Misi 2',
            'about_misi_3' => 'Misi 3',
            'about_misi_4' => 'Misi 4',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payload);

        $response->assertRedirect(route('admin.settings.edit'));
        
        $savedValue = Setting::get('google_maps_embed');
        
        // Assert standardized attributes are present
        $this->assertStringContainsString('width="100%"', $savedValue);
        $this->assertStringContainsString('height="100%"', $savedValue);
        $this->assertStringContainsString('loading="lazy"', $savedValue);
        $this->assertStringContainsString('class="w-full h-full"', $savedValue);
        $this->assertStringContainsString('style="border:0;"', $savedValue);
        
        // Assert other attributes are preserved/cleaned
        $this->assertStringContainsString('title="Peta Kost"', $savedValue);
    }
```
- Arti: Mengirim kode embed khas hasil salin Google Maps (`width="600" height="450"`) ditambah atribut aksesibilitas `title="Peta Kost"`. Setelah disimpan, nilai yang dibaca lewat `Setting::get('google_maps_embed')` dicek sudah menimpa dimensi ke `100%`, menambah `loading="lazy"`, `class="w-full h-full"`, dan `style="border:0;"`, serta mempertahankan `title="Peta Kost"`.
- Fungsi: Menguji normalisasi HTML sanitizer (mengubah ukuran statis menjadi responsif, mengaktifkan lazy loading, dan hanya meloloskan atribut allowlist seperti `title`).
- Kegunaan: Admin cukup menempelkan kode embed mentah dari Google Maps tanpa perlu mengedit lebar/tinggi manual agar tidak merusak layout mobile.
- Manfaat & Dampak: Menggunakan `assertStringContainsString()` per atribut sehingga lebih tahan terhadap perubahan urutan atribut dibanding pengecekan string utuh di baris 102.

#### Baris 376-401: Uji invalidasi cache `Setting` saat save dan delete
```php
    public function test_setting_save_invalidates_cache(): void
    {
        \Illuminate\Support\Facades\Cache::shouldReceive('forget')
            ->with('setting:logo_text')
            ->atLeast()->once();

        Setting::updateOrCreate(
            ['key' => 'logo_text'],
            ['value' => 'New Logo Text']
        );
    }

    public function test_setting_delete_invalidates_cache(): void
    {
        \Illuminate\Support\Facades\Cache::shouldReceive('forget')
            ->with('setting:logo_text')
            ->atLeast()->once();

        $setting = Setting::updateOrCreate(
            ['key' => 'logo_text'],
            ['value' => 'New Logo Text']
        );

        $setting->delete();
    }
}
```
- Arti: Memasang ekspektasi mock Mockery pada facade `Cache::forget('setting:logo_text')` minimal terpanggil satu kali (`atLeast()->once()`), lalu menjalankan `Setting::updateOrCreate(...)` di test pertama, dan `updateOrCreate` diikuti `$setting->delete()` di test kedua.
- Fungsi: Di dalam `App\Models\Setting::booted()`, kedua listener `static::saved` dan `static::deleted` masing-masing memanggil `Cache::forget('setting:' . $setting->key)`.
- Kegunaan: Memastikan nilai setting yang di-cache 86.400 detik (24 jam) oleh `Setting::get()` langsung terhapus ketika diubah atau dihapus lewat Eloquent.
- Manfaat & Dampak: Ada kelemahan logika pada test kedua (baris 388-400): karena `Setting::updateOrCreate()` di baris 394 sudah memicu `static::saved` dan memanggil `Cache::forget('setting:logo_text')` satu kali, ekspektasi `atLeast()->once()` sudah terpenuhi sebelum `$setting->delete()` di baris 399 dijalankan. Artinya, jika listener `static::deleted` di `Setting.php` dihapus, test baris 388 akan tetap lulus; idealnya mock dipasang setelah `updateOrCreate` atau menuntut `->twice()`.

**Catatan Baris Kritis**
- Baris 50-56: Hanya menguji `GET admin.settings.edit` untuk non-admin; `POST admin.settings.update` (yang bisa mengubah nomor rekening bank dan konten publik) belum diuji untuk penyewa maupun guest.
- Baris 220-332: Suite keamanan XSS untuk `google_maps_embed` yang sangat penting karena nilai ini dirender sebagai HTML mentah di halaman publik.
- Baris 388-400: False-confidence bug pada mock `atLeast()->once()`: `updateOrCreate()` sudah memicu `Cache::forget()` via event `saved`, sehingga kegagalan event `deleted` pada `$setting->delete()` tidak akan tertangkap.

---

## `tests/Feature/LandingViewsTest.php` (199 baris)

**Konteks File**
File ini bertindak sebagai pengujian sapu bersih untuk seluruh halaman view publik di bawah `landing.*` beserta satu uji komponen `<x-landing.kamar-card>`. Memakai atribut PHPUnit 10+ `#[Test]`, sebelas method di dalamnya mengecek status 200, nama view Blade (`assertViewIs`), serta potongan teks kunci di beranda, katalog kamar, detail kamar tersedia, detail kamar terisi (memastikan form booking disembunyikan), FAQ, fasilitas, galeri, cara booking, tentang kami, dan testimoni.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Namespace, impor, dan test halaman beranda (`landing.index`)
```php
<?php

namespace Tests\Feature;


use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;
use App\Models\Kamar;
use App\Models\Fasilitas;
use App\Models\Faq;
use App\Models\CustomerReview;
use App\Models\Gallery;
use Illuminate\Foundation\Testing\RefreshDatabase;

class LandingViewsTest extends TestCase
{
    use RefreshDatabase;

    #[Test]
    public function index_landing_page_renders_successfully()
    {
        $response = $this->get(route('landing.index'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.index');
        $response->assertViewHas('logoText');
        $response->assertViewHas('waNumber');
    }
```
- Arti: Mengimpor lima model publik (`Kamar`, `Fasilitas`, `Faq`, `CustomerReview`, `Gallery`), atribut `Test`, `RefreshDatabase`, dan `TestCase`. Test pertama membuka `landing.index` tanpa fixture apa pun lalu mengecek status 200, view `landing.index`, serta keberadaan variabel `logoText` dan `waNumber`.
- Fungsi: Memastikan beranda bisa dirender bahkan ketika seluruh tabel konten masih kosong (mengandalkan nilai fallback/default `Setting`).
- Kegunaan: Menjaga agar variabel identitas `logoText` dan `waNumber` (yang biasa disuplai via controller atau `View::composer`) selalu tersedia di view.
- Manfaat & Dampak: Melengkapi `LandingControllerTest` yang mengecek `fasilitas`, `kamarList`, `cleanWa`, dan `reviews`.

#### Baris 30-67: Test katalog kamar dan detail kamar tersedia
```php
    #[Test]
    public function kamar_catalog_page_renders_successfully()
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'A101',
            'tipe' => 'vip',
            'status' => 'tersedia',
            'harga_bulan' => 1500000,
            'lantai' => 1,
            'luas_m2' => 20,
        ]);

        $response = $this->get(route('landing.kamar'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.kamar-list');
        $response->assertSee('A101');
        $response->assertSee('VIP');
    }

    #[Test]
    public function kamar_detail_page_renders_successfully()
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'B202',
            'tipe' => 'deluxe',
            'status' => 'tersedia',
            'harga_bulan' => 1200000,
            'lantai' => 2,
            'luas_m2' => 16,
        ]);

        $response = $this->get(route('landing.show', $kamar->id));

        $response->assertStatus(200);
        $response->assertViewIs('landing.show');
        $response->assertSee('Kamar B202');
    }
```
- Arti: Membuat kamar VIP `A101` untuk menguji `landing.kamar` (view `landing.kamar-list`, menampilkan `A101` dan `VIP` huruf besar), lalu membuat kamar deluxe `B202` untuk menguji `landing.show` (view `landing.show`, menampilkan `Kamar B202`).
- Fungsi: Memverifikasi routing katalog, route parameter `$kamar->id`, dan rendering dasar dua view kamar utama.
- Kegunaan: Mengawal halaman inti yang paling sering diakses calon penyewa saat memilih unit.
- Manfaat & Dampak: Variabel `$kamar` pada baris 33 sebenarnya tidak perlu disimpan karena tidak dipakai lagi, sedangkan di baris 53 dipakai untuk `route('landing.show', $kamar->id)`.

#### Baris 69-87: Test detail kamar terisi menyembunyikan form booking
```php
    #[Test]
    public function occupied_kamar_detail_hides_booking_form_and_shows_occupied_notice()
    {
        $kamar = Kamar::create([
            'nomor_kamar' => 'B203',
            'tipe' => 'vip',
            'status' => 'terisi',
            'harga_bulan' => 1400000,
            'lantai' => 1,
            'luas_m2' => 24,
        ]);

        $response = $this->get(route('landing.show', $kamar->id));

        $response->assertStatus(200);
        $response->assertSee('Kamar Sedang Terisi');
        $response->assertDontSee('id="form-booking-real"', false);
        $response->assertDontSee('id="form-simulasi"', false);
    }
```
- Arti: Membuat kamar `B203` berstatus `'terisi'`, membuka `landing.show`, lalu mengecek munculnya pesan `'Kamar Sedang Terisi'` sekaligus memastikan atribut `id="form-booking-real"` dan `id="form-simulasi"` tidak dirender di HTML.
- Fungsi: Argumen kedua `false` pada `assertDontSee()` mematikan HTML escaping agar tanda kutip ganda `"` pada `id="..."` tidak diubah menjadi `&quot;`.
- Kegunaan: Mencegah pengunjung melihat dan mencoba mengisi form pemesanan atau simulasi pada unit yang sudah berpenghuni.
- Manfaat & Dampak: Ini adalah test bisnis paling berguna di file `LandingViewsTest`. Jika tanda `false` lupa diberikan, `assertDontSee('id="form-booking-real"')` akan mencari `id=&quot;form-booking-real&quot;` dan selalu lolos meski formnya masih tercetak.

#### Baris 89-138: Test halaman FAQ, fasilitas, dan galeri
```php
    #[Test]
    public function faq_page_renders_successfully()
    {
        Faq::create([
            'pertanyaan' => 'Bagaimana cara booking?',
            'jawaban' => 'Klik tombol pesan unit pada katalog kamar.',
            'urutan' => 1,
            'is_active' => true,
        ]);

        $response = $this->get(route('landing.faq'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.faq');
        $response->assertSee('Bagaimana cara booking?');
    }

    #[Test]
    public function fasilitas_page_renders_successfully()
    {
        Fasilitas::create([
            'nama' => 'Wi-Fi Cepat',
            'emoji' => '📶',
            'deskripsi' => 'Internet fiber optic 100Mbps.',
        ]);

        $response = $this->get(route('landing.fasilitas'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.fasilitas');
        $response->assertSee('Wi-Fi Cepat');
    }

    #[Test]
    public function galeri_page_renders_successfully()
    {
        Gallery::create([
            'judul' => 'Kamar VIP Super',
            'deskripsi' => 'Fasilitas mewah lengkap.',
            'foto' => 'gallery/sample.jpg',
            'urutan' => 1,
            'is_active' => true,
        ]);

        $response = $this->get(route('landing.galeri'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.galeri');
        $response->assertSee('Kamar VIP Super');
    }
```
- Arti: Tiga test berurutan yang memasukkan masing-masing satu record (`Faq`, `Fasilitas`, `Gallery`), membuka route publiknya, mengecek status 200, nama view, dan judul item tampil.
- Fungsi: Menguji koneksi dasar antara model konten, controller landing, dan template Blade untuk tiga halaman informasi.
- Kegunaan: Memastikan tidak ada error rendering di halaman FAQ, fasilitas, dan galeri.
- Manfaat & Dampak: Di baris 111, `'emoji' => '📶'` dikirim ke `Fasilitas::create()`, padahal pada `app/Models/Fasilitas.php` `$fillable` hanya berisi `['nama', 'ikon', 'deskripsi', 'is_active']` dan `emoji` adalah accessor (`getEmojiAttribute()`). Eloquent diam-diam membuang key `'emoji'`, sehingga kolom `ikon` memakai default DB (jika ada) dan test tetap lolos karena hanya mengecek `'Wi-Fi Cepat'`, bukan emoji `'📶'`. Jika `Model::preventSilentlyDiscardingAttributes()` diaktifkan di `AppServiceProvider`, baris 109 akan langsung melempar `MassAssignmentException`.

#### Baris 140-175: Test halaman cara booking, tentang kami, dan testimoni
```php
    #[Test]
    public function cara_booking_page_renders_successfully()
    {
        $response = $this->get(route('landing.caraBooking'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.cara-booking');
        $response->assertSee('CARA BOOKING KOST');
    }

    #[Test]
    public function tentang_kami_page_renders_successfully()
    {
        $response = $this->get(route('landing.tentangKami'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.tentang-kami');
        $response->assertSee('PROFIL KOST ASRI');
    }

    #[Test]
    public function testimoni_page_renders_successfully()
    {
        CustomerReview::create([
            'nama' => 'Budi Santoso',
            'ulasan' => 'Kost sangat nyaman dan aman.',
            'bintang' => 5,
            'is_approved' => true,
        ]);

        $response = $this->get(route('landing.testimoni'));

        $response->assertStatus(200);
        $response->assertViewIs('landing.testimoni');
        $response->assertSee('Budi Santoso');
    }
```
- Arti: Tiga smoke test lanjutan untuk `landing.caraBooking` (view `landing.cara-booking`), `landing.tentangKami` (view `landing.tentang-kami`), dan `landing.testimoni` (view `landing.testimoni` dengan satu data `CustomerReview`).
- Fungsi: Memverifikasi nama view dan kemunculan satu teks identitas per halaman.
- Kegunaan: Menjaga cakupan 100% seluruh halaman statis/dinamis di grup `landing.*`.
- Manfaat & Dampak: Sama seperti temuan pada `Fasilitas`, key `'is_approved' => true` di baris 167 tidak tercantum di `CustomerReview::$fillable` (`['nama', 'pekerjaan', 'bintang', 'ulasan', 'foto']`). Eloquent diam-diam mengabaikannya, dan akan gagal bila mode strict mass-assignment Laravel dihidupkan.

#### Baris 177-199: Test komponen `<x-landing.kamar-card>` dengan instance `Kamar::make()`
```php
    #[Test]
    public function kamar_card_component_renders_correctly()
    {
        $kamar = Kamar::make([
            'id' => 999,
            'nomor_kamar' => 'C303',
            'tipe' => 'standar',
            'status' => 'tersedia',
            'harga_bulan' => 900000,
            'lantai' => 3,
            'luas_m2' => 12,
        ]);

        $view = $this->blade('<x-landing.kamar-card :room="$room" cleanWa="62895330031313" />', [
            'room' => $kamar
        ]);

        $view->assertSee('Kamar C303');
        $view->assertSee('standar');
        $view->assertSee('✓ Tersedia');
        $view->assertSee('Pesan Unit →');
    }
}
```
- Arti: Membuat instance model `Kamar` di memori lewat `Kamar::make()` (tidak disimpan ke database), mengirimkannya ke `<x-landing.kamar-card>` bersama prop `cleanWa="62895330031313"`, lalu mengecek empat string (`Kamar C303`, `standar`, `✓ Tersedia`, dan `Pesan Unit →`).
- Fungsi: `Kamar::make()` menginstansiasi objek Eloquent tanpa mengeksekusi query `INSERT`, lalu `$this->blade()` merender komponennya.
- Kegunaan: Menguji tampilan kartu kamar memakai instance model `Kamar` sungguhan (melengkapi `LandingComponentsTest` yang memakai `stdClass`).
- Manfaat & Dampak: Perhatikan `'id' => 999` di baris 181: jika `id` tidak termasuk `$fillable` di model `Kamar`, `Kamar::make(['id' => 999, ...])` akan mengabaikan `id` sehingga `$kamar->id` tetap `null` (kecuali `route('landing.show', $room->id)` tidak mewajibkan atau memakai fallback). Selain itu, baris 196-197 mencocokkan karakter Unicode `✓` dan `→` secara literal.

**Catatan Baris Kritis**
- Baris 85-86: Argumen `false` pada `assertDontSee()` wajib dipertahankan agar pengecekan atribut `id="form-booking-real"` dan `id="form-simulasi"` benar-benar mencocokkan HTML mentah.
- Baris 111: `'emoji' => '📶'` tidak ada di `Fasilitas::$fillable` (seharusnya `'ikon' => 'wifi'`), sehingga atribut ini diam-diam dibuang Eloquent.
- Baris 167: `'is_approved' => true` tidak ada di `CustomerReview::$fillable`, sehingga juga diam-diam dibuang Eloquent dan akan gagal jika `Model::shouldBeStrict()` / `preventSilentlyDiscardingAttributes()` diaktifkan.

---

## `tests/Feature/PromoMarketingDynamicTest.php` (282 baris)

**Konteks File**
File ini menguji fitur promo dan diskon durasi sewa dinamis yang dikelola lewat halaman pengaturan admin (`admin.settings.update`) dan disimpan di model `Setting`. Cakupannya menyentuh tiga lapisan aplikasi sekaligus: helper `Setting::getDiscountForDuration()`, endpoint kalkulator harga AJAX `landing.hitungHarga`, dan service transaksi `App\Services\ReservasiService::buatReservasi()` yang menuliskan `total_harga`, `nominal_dp`, serta `nominal_sisa` ke tabel `reservasi`. Di bagian akhir, file ini memverifikasi bahwa perubahan persentase diskon oleh admin langsung memengaruhi kalkulasi harga dan durasi paket promo dibatasi sesuai `config/reservasi.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-50: Namespace, impor, properti, dan setup fixture
```php
<?php

namespace Tests\Feature;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Setting;
use App\Services\ReservasiService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PromoMarketingDynamicTest extends TestCase
{
    use RefreshDatabase;

    private User $admin;
    private User $user;
    private Kamar $kamar;

    protected function setUp(): void
    {
        parent::setUp();

        $this->admin = User::create([
            'nama' => 'Admin Kost',
            'email' => 'admin.promo@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567811',
            'role' => 'admin',
            'is_active' => 1,
        ]);

        $this->user = User::create([
            'nama' => 'Penyewa Promo',
            'email' => 'penyewa.promo@example.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567812',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $this->kamar = Kamar::create([
            'nomor_kamar' => 'PRM-01',
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 16.0,
            'harga_bulan' => 2000000,
            'status' => 'tersedia',
        ]);
    }
```
- Arti: Mengimpor `Kamar`, `User`, `Setting`, `ReservasiService`, `RefreshDatabase`, dan `TestCase`. Di `setUp()`, dibuat satu admin, satu penyewa, dan satu kamar deluxe `PRM-01` dengan tarif bulat Rp2.000.000 per bulan.
- Fungsi: Menyiapkan aktor dan kamar acuan sebelum masing-masing dari lima skenario promo dijalankan.
- Kegunaan: Angka Rp2.000.000 memudahkan perhitungan manual diskon 5%, 8,33%, dan 15% tanpa angka desimal yang membingungkan.
- Manfaat & Dampak: File ini tidak memanggil `Cache::flush()` maupun `Config::set()` di `setUp()`, sehingga bergantung pada nilai default konfigurasi promo dan `dp_percentage` (30%) dari `config/settings.php` dan `config/reservasi.php`.

#### Baris 52-68: Uji helper `Setting::getDiscountForDuration` dengan konfigurasi default
```php
    /**
     * Test Setting model helper for getting discounts.
     */
    public function test_setting_helper_resolves_discounts_correctly(): void
    {
        // Default configuration:
        // Package 1: bulanan, 1 month, 0% discount
        // Package 2: bulanan, 3 months, 5% discount
        // Package 3: bulanan, 12 months, 8.33% discount
        
        $this->assertEquals(0, Setting::getDiscountForDuration('bulanan', 1));
        $this->assertEquals(5, Setting::getDiscountForDuration('bulanan', 3));
        $this->assertEquals(8.33, Setting::getDiscountForDuration('bulanan', 12));
        
        // Random duration should have 0% discount
        $this->assertEquals(0, Setting::getDiscountForDuration('bulanan', 5));
    }
```
- Arti: Memeriksa nilai pengembalian default `Setting::getDiscountForDuration()` untuk tipe `bulanan`: 1 bulan = `0`, 3 bulan = `5`, 12 bulan = `8.33`, dan durasi 5 bulan (tidak terdaftar di paket mana pun) = `0`.
- Fungsi: Ketika tabel `settings` masih kosong, `Setting` jatuh ke nilai fallback default (3 paket promo).
- Kegunaan: Mengonfirmasi bahwa pencocokan diskon bersifat exact-match pada durasi paket, bukan threshold bertingkat (5 bulan tidak otomatis ikut diskon 3 bulan).
- Manfaat & Dampak: Jika developer mengubah logika helper menjadi `>=` (misalnya `durasi >= 3` dapat 5%), baris 67 langsung menggagalkan test.

#### Baris 70-109: Uji kalkulator harga AJAX dengan tiga skenario diskon
```php
    /**
     * Test AJAX pricing calculator handles promo discounts.
     */
    public function test_ajax_calculator_returns_discounted_prices(): void
    {
        // 1. Without discount (1 Month)
        $response1 = $this->postJson(route('landing.hitungHarga', $this->kamar->id), [
            'tipe_sewa' => 'bulanan',
            'durasi' => 1,
        ]);
        $response1->assertStatus(200)
            ->assertJson([
                'success' => true,
                'total_harga' => 2000000, // 2,000,000 * 1 = 2,000,000
            ]);

        // 2. With 5% discount (3 Months)
        // Original: 2,000,000 * 3 = 6,000,000; Promo: 6,000,000 * 0.95 = 5,700,000
        $response2 = $this->postJson(route('landing.hitungHarga', $this->kamar->id), [
            'tipe_sewa' => 'bulanan',
            'durasi' => 3,
        ]);
        $response2->assertStatus(200)
            ->assertJson([
                'success' => true,
                'total_harga' => 5700000,
            ]);

        // 3. With 8.33% discount (12 Months)
        // Original: 2,000,000 * 12 = 24,000,000; Promo: 24,000,000 * (1 - 0.0833) = 22,000,800
        $response3 = $this->postJson(route('landing.hitungHarga', $this->kamar->id), [
            'tipe_sewa' => 'bulanan',
            'durasi' => 12,
        ]);
        $response3->assertStatus(200)
            ->assertJson([
                'success' => true,
                'total_harga' => 22000800,
            ]);
    }
```
- Arti: Memanggil `landing.hitungHarga` tiga kali untuk durasi 1, 3, dan 12 bulan pada kamar Rp2.000.000/bulan, lalu memeriksa `total_harga` berturut-turut: `2000000` (0%), `5700000` (5% dari 6 juta), dan `22000800` (8,33% dari 24 juta, potongan Rp1.999.200).
- Fungsi: Menguji perhitungan aritmetika diskon persentase desimal (`8.33%`) di endpoint JSON.
- Kegunaan: Menjaga harga estimasi yang dilihat calon penyewa di kalkulator akurat sampai rupiah terakhir.
- Manfaat & Dampak: Kasus 8,33% (`22000800`) sangat bagus untuk menangkap error pembulatan floating-point atau pemotongan integer (truncation) yang bisa muncul bila diskon di-cast ke `int` (yang akan menganggapnya 8%).

#### Baris 111-135: Uji `ReservasiService::buatReservasi` menyimpan total, DP, dan sisa terdiskon
```php
    /**
     * Test checkout service correctly writes discounted total to database.
     */
    public function test_reservation_checkout_writes_discounted_price_to_db(): void
    {
        $service = new ReservasiService();

        // 3 Months with 5% discount: Total 5,700,000; DP 30% = 1,710,000; Sisa = 3,990,000
        $dataInput = [
            'user_id' => $this->user->id,
            'kamar_id' => $this->kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => date('Y-m-d', strtotime('+1 day')),
            'durasi' => 3,
        ];

        $reservasi = $service->buatReservasi($dataInput);

        $this->assertDatabaseHas('reservasi', [
            'id' => $reservasi->id,
            'total_harga' => 5700000,
            'nominal_dp' => 1710000,
            'nominal_sisa' => 3990000,
        ]);
    }
```
- Arti: Menginstansiasi `ReservasiService` langsung dengan `new`, memanggil `buatReservasi()` untuk sewa 3 bulan mulai besok, lalu mengecek tabel `reservasi` mencatat `total_harga` 5.700.000 (diskon 5%), `nominal_dp` 1.710.000 (30% dari total setelah diskon), dan `nominal_sisa` 3.990.000 (70% sisanya).
- Fungsi: Membuktikan bahwa DP 30% dihitung dari harga setelah diskon (bukan harga kotor 6 juta), dan hasil kalkulator AJAX konsisten dengan nominal tagihan nyata yang disimpan saat checkout.
- Kegunaan: Mencegah selisih nominal antara harga yang ditampilkan di halaman detail kamar dan tagihan yang dikirim ke Midtrans/database.
- Manfaat & Dampak: Pemanggilan `new ReservasiService()` di baris 116 melewati service container Laravel; jika suatu hari `ReservasiService::__construct()` menambah dependency injection, baris ini akan gagal dengan `ArgumentCountError` (memakai `app(ReservasiService::class)` lebih tahan perubahan).

#### Baris 137-219: Uji admin memperbarui konfigurasi tiga paket promo secara dinamis
```php
    /**
     * Test admin can update these settings dynamically.
     */
    public function test_admin_can_update_promo_configurations(): void
    {
        $payload = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite nomor satu.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '0895330031313',
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<iframe src="https://www.google.com/maps/embed"></iframe>',
            'bank_name' => 'Bank Mandiri Baru',
            'bank_account_number' => '987-654-3210',
            'bank_account_owner' => 'Pemilik Kost Baru',
            
            // Tentang Kami
            'about_title' => 'Tentang Kami',
            'about_description' => 'Kost Asri Boarding House adalah hunian eksklusif...',
            'about_visi' => 'Menjadi pelopor...',
            'about_misi_1' => 'Misi 1',
            'about_misi_2' => 'Misi 2',
            'about_misi_3' => 'Misi 3',
            'about_misi_4' => 'Misi 4',

            // Promo Overrides
            'promo_pkg1_name' => 'Promo Bulanan Baru',
            'promo_pkg1_type' => 'bulanan',
            'promo_pkg1_duration' => 1,
            'promo_pkg1_discount' => 10, // Increased discount to 10%
            'promo_pkg1_desc' => 'Diskon perkenalan 10%',
            
            'promo_pkg2_name' => 'Promo Triwulan Baru',
            'promo_pkg2_type' => 'bulanan',
            'promo_pkg2_duration' => 3,
            'promo_pkg2_discount' => 15, // Increased discount to 15%
            'promo_pkg2_desc' => 'Hemat gila-gilaan 15%',

            'promo_pkg3_name' => 'Promo Tahunan Baru',
            'promo_pkg3_type' => 'bulanan',
            'promo_pkg3_duration' => 12,
            'promo_pkg3_discount' => 20, // Increased discount to 20%
            'promo_pkg3_desc' => 'Dapatkan free 2 bulan lebih sewa!',

            'promo_section_title' => 'Daftar Promo Super Gila',
            'promo_section_subtitle' => 'Pilih paket terbaik saat ini juga!',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payload);

        $response->assertRedirect(route('admin.settings.edit'));
        $response->assertSessionHas('success');

        // Check if settings are updated in db
        $this->assertDatabaseHas('settings', [
            'key' => 'promo_pkg1_discount',
            'value' => '10',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'promo_pkg2_discount',
            'value' => '15',
        ]);
        $this->assertDatabaseHas('settings', [
            'key' => 'promo_section_title',
            'value' => 'Daftar Promo Super Gila',
        ]);

        // Verifikasi kalkulasi harga AJAX yang baru (Kamar 2,000,000/bulan)
        // 3 Months with 15% discount: 6,000,000 * 0.85 = 5,100,000
        $responsePrice = $this->postJson(route('landing.hitungHarga', $this->kamar->id), [
            'tipe_sewa' => 'bulanan',
            'durasi' => 3,
        ]);
        $responsePrice->assertStatus(200)
            ->assertJson([
                'success' => true,
                'total_harga' => 5100000,
            ]);
    }
```
- Arti: Mengirim 19 field setting wajib plus 17 field promo (3 paket x 5 atribut + `promo_section_title` + `promo_section_subtitle`, total 36 field) ke `admin.settings.update` untuk mengubah diskon menjadi 10%, 15%, dan 20%. Setelah mengecek penyimpanan di tabel `settings`, test langsung memanggil `landing.hitungHarga` untuk 3 bulan dan memverifikasi hasilnya turun dari 5.700.000 menjadi 5.100.000 (diskon 15%).
- Fungsi: Menguji end-to-end pembaruan promo, invalidasi cache `Setting`, dan pembacaan diskon baru oleh kalkulator harga dalam satu siklus request.
- Kegunaan: Memungkinkan pengelola kost menggelar promo musiman dari panel admin tanpa mengubah kode atau deploy ulang.
- Manfaat & Dampak: Sekaligus membuktikan secara tidak langsung bahwa static `$requestCache` dan Redis/array cache `Setting` tersinkronisasi saat `POST admin.settings.update` dilanjutkan `POST landing.hitungHarga` dalam proses PHP yang sama.

#### Baris 221-282: Validasi durasi paket promo tidak boleh melebihi batas config
```php
    /**
     * Test that setting promo package duration outside config limits fails validation.
     */
    public function test_promo_package_duration_must_conform_to_config_limits(): void
    {
        // Max duration for bulanan is 12 (as per config/reservasi.php)
        // If we try to set bulanan duration to 15, validation should fail.
        $payload = [
            'logo_text' => 'Kost Asri Modern',
            'logo_icon' => '🏢',
            'hero_tagline' => '✨ Hunian Termewah',
            'hero_title' => 'Selamat Datang di Kost Asri',
            'hero_description' => 'Kost elite nomor satu.',
            'contact_address' => 'Jl. Baru No. 12',
            'contact_whatsapp' => '0895330031313',
            'contact_email' => 'admin@kostasrimodern.com',
            'google_maps_embed' => '<iframe src="https://www.google.com/maps/embed"></iframe>',
            'bank_name' => 'Bank Mandiri Baru',
            'bank_account_number' => '987-654-3210',
            'bank_account_owner' => 'Pemilik Kost Baru',
            
            // Tentang Kami
            'about_title' => 'Tentang Kami',
            'about_description' => 'Kost Asri Boarding House adalah hunian eksklusif...',
            'about_visi' => 'Menjadi pelopor...',
            'about_misi_1' => 'Misi 1',
            'about_misi_2' => 'Misi 2',
            'about_misi_3' => 'Misi 3',
            'about_misi_4' => 'Misi 4',

            // Invalid Promo Configuration: bulanan duration = 15 (> 12 max bulanan)
            'promo_pkg1_name' => 'Promo Bulanan Baru',
            'promo_pkg1_type' => 'bulanan',
            'promo_pkg1_duration' => 15, // INVALID
            'promo_pkg1_discount' => 10,
            'promo_pkg1_desc' => 'Diskon perkenalan 10%',

            'promo_pkg2_name' => 'Promo Triwulan Baru',
            'promo_pkg2_type' => 'bulanan',
            'promo_pkg2_duration' => 3,
            'promo_pkg2_discount' => 15,
            'promo_pkg2_desc' => 'Hemat gila-gilaan 15%',

            'promo_pkg3_name' => 'Promo Tahunan Baru',
            'promo_pkg3_type' => 'bulanan',
            'promo_pkg3_duration' => 12,
            'promo_pkg3_discount' => 20,
            'promo_pkg3_desc' => 'Dapatkan free 2 bulan lebih sewa!',

            'promo_section_title' => 'Daftar Promo Super Gila',
            'promo_section_subtitle' => 'Pilih paket terbaik saat ini juga!',
        ];

        $response = $this->actingAs($this->admin)
            ->post(route('admin.settings.update'), $payload);

        $response->assertSessionHasErrors(['promo_pkg1_duration']);
        
        $errors = session('errors')->get('promo_pkg1_duration');
        $this->assertContains('Durasi Paket 1 harus antara 1 dan 12 untuk tipe sewa Bulanan.', $errors);
    }
}
```
- Arti: Mengirim payload promo yang sama dengan satu perubahan invalid: `promo_pkg1_duration => 15` untuk tipe `bulanan` (melebihi batas 12 bulan di `config/reservasi.php`). Test mengecek keberadaan error pada `promo_pkg1_duration` beserta isi pesan persis `'Durasi Paket 1 harus antara 1 dan 12 untuk tipe sewa Bulanan.'`.
- Fungsi: Menguji rule validasi silang (cross-field validation) antara `promo_pkg1_type` dan `promo_pkg1_duration` terhadap `config('reservasi.max_durasi.*')`.
- Kegunaan: Mencegah admin memasang kartu promo yang mustahil dipesan oleh penyewa (misalnya promo 15 bulan padahal form booking hanya mengizinkan sampai 12 bulan).
- Manfaat & Dampak: Menjaga sinkronisasi aturan marketing dan aturan transaksi. Belum ada skenario di sini untuk diskon ekstrem (misalnya `< 0` atau `> 100`) maupun `promo_pkg1_type => 'harian'` melebihi 7 hari.

**Catatan Baris Kritis**
- Baris 62-64, 80-108, 129-134: Bergantung pada nilai default promo (0%, 5%, 8,33%) dan DP (30%) tanpa `Config::set()` atau seeding eksplisit.
- Baris 116: Instansiasi langsung `new ReservasiService()` alih-alih `app(ReservasiService::class)` akan patah jika constructor service menerima dependensi baru.
- Baris 129-134: Verifikasi nilai finansial (`total_harga`, `nominal_dp`, `nominal_sisa`) di database; bug pembulatan atau urutan diskon/DP langsung tertangkap di sini.
- Baris 140-281: Tidak menguji penolakan diskon negatif atau diskon di atas 100% yang dapat menghasilkan tagihan negatif atau nol.

---

## `tests/Feature/PublicGalleryTest.php` (93 baris)

**Konteks File**
File ini menguji halaman galeri foto publik (`landing.galeri`) yang membaca model `App\Models\Gallery`. Empat skenario di dalamnya memverifikasi rendering dasar halaman, penyaringan foto aktif versus non-aktif, tampilan kotak fallback statis ketika tabel `galleries` kosong, serta keberadaan section CTA booking dan enam ID elemen DOM yang dibutuhkan skrip modal Lightbox.

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Namespace, impor, dan test muat dasar galeri
```php
<?php

namespace Tests\Feature;

use App\Models\Gallery;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PublicGalleryTest extends TestCase
{
    use RefreshDatabase;

    /**
     * Test that the public gallery page renders successfully.
     */
    public function test_gallery_page_renders_successfully(): void
    {
        $response = $this->get(route('landing.galeri'));

        $response->assertStatus(200);
        $response->assertSee('GALERI FOTO KOST ASRI');
    }
```
- Arti: Mengimpor `Gallery`, `RefreshDatabase`, dan `TestCase`, lalu mengirim GET ke `landing.galeri` untuk mengecek status 200 dan judul `'GALERI FOTO KOST ASRI'`.
- Fungsi: Smoke test bahwa halaman galeri bisa dibuka pengunjung tanpa login.
- Kegunaan: Memverifikasi route dan heading utama galeri tetap utuh.
- Manfaat & Dampak: Berjalan pada tabel `galleries` kosong hasil `RefreshDatabase`.

#### Baris 24-53: Uji filter foto aktif vs non-aktif
```php
    /**
     * Test that the gallery page displays active galleries and hides inactive ones.
     */
    public function test_gallery_page_displays_active_galleries(): void
    {
        // Create active gallery
        Gallery::create([
            'judul' => 'Kamar VIP Super Mewah',
            'deskripsi' => 'Deskripsi kamar VIP super mewah terupdate.',
            'foto' => 'https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=800&q=80',
            'urutan' => 1,
            'is_active' => true,
        ]);

        // Create inactive gallery
        Gallery::create([
            'judul' => 'Kamar Standar Tersembunyi',
            'deskripsi' => 'Deskripsi kamar standar tersembunyi yang disembunyikan.',
            'foto' => 'https://images.unsplash.com/photo-1598928506311-c55ded91a20c?auto=format&fit=crop&w=800&q=80',
            'urutan' => 2,
            'is_active' => false,
        ]);

        $response = $this->get(route('landing.galeri'));

        $response->assertStatus(200);
        $response->assertSee('Kamar VIP Super Mewah');
        $response->assertSee('Deskripsi kamar VIP super mewah terupdate.');
        $response->assertDontSee('Kamar Standar Tersembunyi');
    }
```
- Arti: Membuat satu entri galeri aktif dan satu non-aktif (keduanya memakai URL Unsplash di kolom `foto`), mengakses `landing.galeri`, lalu memeriksa judul dan deskripsi foto aktif muncul sedangkan judul foto non-aktif tidak muncul.
- Fungsi: Menguji klausa `where('is_active', true)` pada query galeri publik.
- Kegunaan: Memberi admin opsi menyembunyikan foto kamar lama sementara tanpa menghapus file aslinya.
- Manfaat & Dampak: URL eksternal Unsplash tidak benar-benar diunduh PHPUnit (hanya string di kolom `foto` dan atribut `src` HTML), sehingga test tetap cepat dan bisa jalan offline.

#### Baris 55-70: Uji tampilan fallback statis saat tabel galeri kosong
```php
    /**
     * Test that the gallery page displays fallback static boxes when no galleries exist.
     */
    public function test_gallery_page_displays_fallback_when_empty(): void
    {
        // Ensure no galleries exist
        Gallery::query()->delete();

        $response = $this->get(route('landing.galeri'));

        $response->assertStatus(200);
        // Fallback static boxes check
        $response->assertSee('Kamar VIP Eksklusif');
        $response->assertSee('Kamar Deluxe Nyaman');
        $response->assertSee('Kamar Standar Fungsional');
    }
```
- Arti: Menghapus semua baris di `galleries` lewat `Gallery::query()->delete()`, membuka `landing.galeri`, lalu mengecek tiga judul kotak statis fallback (`Kamar VIP Eksklusif`, `Kamar Deluxe Nyaman`, `Kamar Standar Fungsional`).
- Fungsi: Menguji cabang `@empty` pada directive `@forelse` di template Blade `landing.galeri`.
- Kegunaan: Menjaga halaman galeri tidak terlihat kosong melompong saat instalasi baru belum diisi foto oleh admin.
- Manfaat & Dampak: Pengecekan ini memastikan kondisi fallback berjalan, meski `Gallery::query()->delete()` sebenarnya redundant dengan `RefreshDatabase` (berguna hanya jika di masa depan ada seeder otomatis).

#### Baris 72-93: Uji bagian CTA booking dan enam elemen DOM Lightbox
```php
    /**
     * Test that the gallery page contains the booking CTA section and Lightbox elements.
     */
    public function test_gallery_page_contains_booking_cta_and_lightbox(): void
    {
        $response = $this->get(route('landing.galeri'));

        $response->assertStatus(200);
        
        // Assert CTA Section rendering
        $response->assertSee('Tertarik Menginap di Kost Asri?');
        $response->assertSee('Hubungi via WhatsApp 💬', false);
        
        // Assert Lightbox elements presence
        $response->assertSee('id="gallery-lightbox"', false);
        $response->assertSee('id="lightbox-img"', false);
        $response->assertSee('id="lightbox-title"', false);
        $response->assertSee('id="lightbox-desc"', false);
        $response->assertSee('id="lightbox-wa-btn"', false);
        $response->assertSee('id="lightbox-booking-btn"', false);
    }
}
```
- Arti: Membuka `landing.galeri` dan memeriksa teks CTA `'Tertarik Menginap di Kost Asri?'`, tombol `'Hubungi via WhatsApp 💬'`, serta enam atribut `id` HTML (`gallery-lightbox`, `lightbox-img`, `lightbox-title`, `lightbox-desc`, `lightbox-wa-btn`, `lightbox-booking-btn`) dengan `$escape = false`.
- Fungsi: Memverifikasi bahwa hook DOM yang akan dicari oleh JavaScript (`document.getElementById(...)`) tetap ada di markup hasil render Blade.
- Kegunaan: Menjaga fitur zoom/preview foto Lightbox beserta tombol WhatsApp dan booking di dalamnya agar tidak rusak karena seseorang mengganti nama `id` saat merapikan HTML.
- Manfaat & Dampak: Ini hanya mengecek keberadaan elemen di HTML, bukan interaksi klik JS (untuk interaksi klik dibutuhkan Dusk/browser test).

**Catatan Baris Kritis**
- File ini murni pengujian tampilan publik galeri tanpa jalur autentikasi, mutasi, atau keamanan sensitif. Satu catatan: baris 86-91 memakai `false` pada `assertSee()` agar tanda kutip pada `id="..."` tidak di-escape saat dicocokkan dengan HTML mentah.

---

## `tests/Feature/TentangKamiTest.php` (77 baris)

**Konteks File**
File ini menguji halaman profil kost `landing.tentangKami` dalam tiga kondisi: pengunjung tamu tanpa login (dengan konten fallback default), pengguna penyewa yang sudah login memakai `User::factory()`, dan konten dinamis setelah tujuh kunci `about_*` diisi ke model `Setting`. File ini juga menguji secara tidak langsung bahwa `about_title` diubah ke huruf kapital penuh di template Blade.

### Bedah Per Baris / Blok Kode

#### Baris 1-35: Namespace, impor, dan test halaman untuk tamu (konten default)
```php
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;
use App\Models\User;

class TentangKamiTest extends TestCase
{
    use RefreshDatabase;

    /**
     * Test that the Tentang Kami page renders successfully for guests.
     */
    public function test_tentang_kami_page_renders_successfully_for_guest(): void
    {
        $response = $this->get(route('landing.tentangKami'));

        $response->assertStatus(200);

        // Verify page layout sections and headings
        $response->assertSee('TENTANG KAMI ⚡');
        $response->assertSee('PROFIL KOST ASRI');
        $response->assertSee('VISI KAMI');
        $response->assertSee('MISI KAMI');
        $response->assertSee('MENGAPA MEMILIH KAMI? 🌟');
        $response->assertSee('PEMILIK KOST 🤝');
        $response->assertSee('Pak Asep (48 Tahun)');
        $response->assertSee('GALERI HUNIAN KAMI 📸');

        // Verify CTAs and links
        $response->assertSee(route('landing.kamar'));
        $response->assertSee('https://wa.me/');
    }
```
- Arti: Mengimpor `RefreshDatabase`, `TestCase`, dan `User`, lalu mengakses `landing.tentangKami` sebagai tamu. Test memeriksa status 200, delapan heading/teks section default (termasuk emoji dan nama `'Pak Asep (48 Tahun)'`), URL `route('landing.kamar')`, dan prefix `https://wa.me/`.
- Fungsi: Memverifikasi seluruh bagian halaman profil tampil dengan data fallback saat tabel `settings` kosong.
- Kegunaan: Menjaga halaman profil kost yang membangun kepercayaan calon penyewa (visi, misi, profil pemilik, dan tautan konversi).
- Manfaat & Dampak: Teks `'Pak Asep (48 Tahun)'` di baris 29 hardcoded ke usia dan nama spesifik, jadi setiap perubahan profil pemilik atau emoji heading akan langsung memaksa update test ini.

#### Baris 37-51: Uji halaman untuk user terautentikasi
```php
    /**
     * Test that the Tentang Kami page renders successfully for authenticated users.
     */
    public function test_tentang_kami_page_renders_successfully_for_authenticated_user(): void
    {
        $user = User::factory()->create([
            'role' => 'penyewa',
            'no_hp' => '081234567890',
        ]);

        $response = $this->actingAs($user)->get(route('landing.tentangKami'));

        $response->assertStatus(200);
        $response->assertSee('TENTANG KAMI ⚡');
    }
```
- Arti: Membuat satu user penyewa via `User::factory()->create()`, login sebagai user tersebut lewat `actingAs()`, lalu membuka `landing.tentangKami` dan memeriksa status 200 serta heading `'TENTANG KAMI ⚡'`.
- Fungsi: Memastikan route `landing.tentangKami` tidak sengaja terbungkus middleware `guest` (yang akan me-redirect user yang sudah login ke dashboard) dan navbar cabang `@auth` tidak melempar error di halaman ini.
- Kegunaan: Mengizinkan penyewa yang sedang login tetap bisa mengakses halaman profil kost dari menu navigasi.
- Manfaat & Dampak: Berbeda dari sebagian besar file lain di klaster ini yang memakai `User::create()` manual, method ini memanfaatkan `User::factory()` sehingga lebih tahan jika tabel `users` menambah kolom baru yang sudah diatur di factory.

#### Baris 53-77: Uji konten dinamis dari model `Setting`
```php
    /**
     * Test that the Tentang Kami page renders dynamically based on settings model.
     */
    public function test_tentang_kami_page_renders_dynamically_based_on_settings(): void
    {
        \App\Models\Setting::updateOrCreate(['key' => 'about_title'], ['value' => 'Tentang Asri']);
        \App\Models\Setting::updateOrCreate(['key' => 'about_description'], ['value' => 'Hunian nyaman, asri, dan aman.']);
        \App\Models\Setting::updateOrCreate(['key' => 'about_visi'], ['value' => 'Menjadi kost terpercaya di Semarang.']);
        \App\Models\Setting::updateOrCreate(['key' => 'about_misi_1'], ['value' => 'Menjaga ketertiban kost.']);
        \App\Models\Setting::updateOrCreate(['key' => 'about_misi_2'], ['value' => 'Memberikan servis terbaik.']);
        \App\Models\Setting::updateOrCreate(['key' => 'about_misi_3'], ['value' => 'Fasilitas super lengkap.']);
        \App\Models\Setting::updateOrCreate(['key' => 'about_misi_4'], ['value' => 'Harga terjangkau mahasiswa.']);

        $response = $this->get(route('landing.tentangKami'));

        $response->assertStatus(200);
        $response->assertSee('TENTANG ASRI ⚡');
        $response->assertSee('Hunian nyaman, asri, dan aman.');
        $response->assertSee('Menjadi kost terpercaya di Semarang.');
        $response->assertSee('Menjaga ketertiban kost.');
        $response->assertSee('Memberikan servis terbaik.');
        $response->assertSee('Fasilitas super lengkap.');
        $response->assertSee('Harga terjangkau mahasiswa.');
    }
}
```
- Arti: Memasukkan tujuh kunci setting (`about_title`, `about_description`, `about_visi`, `about_misi_1` sampai `about_misi_4`) menggunakan nama kelas lengkap `\App\Models\Setting::updateOrCreate()`, lalu membuka `landing.tentangKami` dan memeriksa ketujuh nilai baru tampil, dengan `about_title` `'Tentang Asri'` berubah menjadi `'TENTANG ASRI ⚡'`.
- Fungsi: Menguji bahwa controller/view membaca tujuh key `about_*` dari tabel `settings` dan memprioritaskannya di atas teks fallback default, sekaligus mengonfirmasi transformasi huruf kapital pada judul.
- Kegunaan: Memastikan perubahan CMS di panel admin langsung menggantikan teks profil, visi, dan empat poin misi di halaman Tentang Kami.
- Manfaat & Dampak: Karena `Setting::updateOrCreate()` memicu event `saved` di `Setting::booted()`, cache tiap key langsung dibersihkan sebelum `get()` dipanggil. Nama kelas `\App\Models\Setting` ditulis berulang tujuh kali tanpa `use App\Models\Setting;` di bagian atas file, sekadar soal kerapian gaya penulisan.

**Catatan Baris Kritis**
- File ini murni pengujian halaman profil publik tanpa mutasi HTTP, pembayaran, atau jalur keamanan sensitif. Dua catatan pemeliharaan: baris 29 mengikat assertion ke teks hardcoded `'Pak Asep (48 Tahun)'`, dan baris 40-51 menjaga agar route tidak keliru diberi middleware `guest`.
