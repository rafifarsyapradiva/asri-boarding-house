[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode `app/` klaster 11: controller admin layanan, notifikasi, CMS, dan profil

Klaster ini membedah 10 controller di dalam namespace `App\Http\Controllers\Admin` yang mengurus sisi layanan penghuni, komunikasi, pengaturan konten publik, hingga keamanan akun pengelola di proyek `asri-boarding-house`. Seluruh rute yang memanggil controller ini dilindungi grup middleware `auth`, `role:admin`, `ensure.profile.complete`, dan `ensure.password.changed` pada `routes/web.php`. Dari penanganan keluhan harian dan live chat tamu sampai kontrol profil serta wajib ganti password pertama kali, semua logika admin di luar modul kamar dan transaksi keuangan berkumpul di sini.

## `app/Http/Controllers/Admin/KeluhanController.php` (90 baris)

**Konteks File**
Controller ini menangani operasional pengelolaan keluhan penyewa di panel admin melalui tiga rute resource pada `routes/web.php` (`admin.keluhan.index`, `admin.keluhan.show`, dan `admin.keluhan.update`). Setiap kali admin memperbarui status atau memberi tanggapan, controller ini menyimpan perubahan ke model `Keluhan` lalu memicu event `KeluhanDitanggapi` yang ditangkap oleh listener `KirimNotifikasiKeluhanDitanggapi` (untuk kirim pesan WhatsApp ke penyewa) dan `NotifikasiKhususSubscriber` (untuk mencatat log aktivitas sistem).

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Keluhan;
use App\Events\KeluhanDitanggapi;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;
use Carbon\Carbon;

class KeluhanController extends Controller
{
```
- Arti: Mendeklarasikan file berada di namespace `App\Http\Controllers\Admin`, mengimpor kelas model, event, tipe HTTP Laravel, serta `Carbon`, lalu membuka definisi kelas `KeluhanController` yang mewarisi base `Controller`.
- Fungsi: Memberi autoloader Composer peta kelas pendek agar method di bawah bisa memanggil `Keluhan`, `KeluhanDitanggapi`, `View`, `RedirectResponse`, dan `Carbon` tanpa menulis path lengkap.
- Kegunaan: Menyiapkan fondasi controller manajemen keluhan kos di portal admin.
- Manfaat & Dampak: Penulisan return type `View` dan `RedirectResponse` langsung terlihat jelas sejak bagian header, sehingga kontrak keluaran tiap action gampang dicek. Kalau salah satu import seperti `KeluhanDitanggapi` atau `Carbon` terhapus, PHP melempar error class not found saat admin menyimpan tanggapan keluhan.

#### Baris 15-28: Awal `index()`, pembacaan query parameter, eager loading, dan filter status
```php
    /**
     * Display a listing of all complaints with status filter.
     */
    public function index(Request $request): View
    {
        $status = $request->query('status');
        $search = $request->query('search');

        $query = Keluhan::with(['penyewa.user', 'penyewa.kamar'])
            ->orderBy('created_at', 'desc');

        if ($status && in_array($status, ['pending', 'diproses', 'selesai'])) {
            $query->where('status', $status);
        }
```
- Arti: Membaca parameter URL `status` dan `search`, membangun query `Keluhan` yang sudah memuat relasi bersarang `penyewa.user` serta `penyewa.kamar` urut dari yang paling baru, lalu memfilter kolom `status` bila nilainya cocok dengan daftar yang diizinkan.
- Fungsi: Menjalankan query builder Eloquent dengan eager loading untuk mencegah N+1 query saat Blade menampilkan nama penyewa dan nomor kamar di tiap baris tabel, sambil membatasi filter status lewat whitelist tiga nilai (`pending`, `diproses`, `selesai`).
- Kegunaan: Mendukung tab atau dropdown filter status keluhan di halaman daftar keluhan admin (`admin.keluhan.index`).
- Manfaat & Dampak: Pengecekan `in_array` menjaga agar query parameter asal dari URL tidak menghasilkan kondisi `WHERE status = ...` yang tidak masuk akal dan bikin tabel kosong tanpa alasan jelas. Menghapus `with(['penyewa.user', 'penyewa.kamar'])` bakal memicu puluhan query tambahan per halaman karena setiap baris keluhan memanggil relasi user dan kamar satu per satu.

#### Baris 29-45: Pencarian lintas kolom dan relasi, paginasi, lalu render view
```php
        if ($request->filled('search')) {
            $query->where(function ($q) use ($search) {
                $q->where('judul', 'like', "%{$search}%")
                  ->orWhereHas('penyewa.user', function ($qu) use ($search) {
                      $qu->where('nama', 'like', "%{$search}%");
                  })
                  ->orWhereHas('penyewa.kamar', function ($qk) use ($search) {
                      $qk->where('nomor_kamar', 'like', "%{$search}%");
                  });
            });
        }

        $keluhan = $query->paginate(10)->withQueryString();

        return view('admin.keluhan.index', compact('keluhan', 'status'));
    }
```
- Arti: Jika input pencarian tidak kosong, query menambahkan grup kondisi `OR` yang mencari kecocokan kata kunci pada judul keluhan, nama user penyewa, atau nomor kamar, lalu memecah hasil 10 baris per halaman dan mengirimnya ke view `admin.keluhan.index`.
- Fungsi: Mengelompokkan tiga cabang `OR` ke dalam satu closure `where(function ($q) ...)` supaya SQL membungkusnya dalam tanda kurung `AND (judul LIKE ... OR EXISTS ... OR EXISTS ...)`, dilanjutkan `paginate(10)->withQueryString()` agar filter tetap terbawa saat admin berpindah halaman.
- Kegunaan: Memudahkan admin mencari laporan kerusakan AC, bocor, atau masalah lain cukup dengan mengetik judul keluhan, nama penghuni, atau nomor kamarnya.
- Manfaat & Dampak: Pembungkusan closure sangat menentukan kebenaran filter gabungan antara `status` dan `search`. Tanpa closure pengelompokan itu, `orWhereHas` bakal mengabaikan filter `where('status', $status)` di baris 27 sehingga keluhan dengan status lain ikut bocor ke hasil pencarian.

#### Baris 47-54: Method `show()` untuk menampilkan detail satu keluhan
```php
    /**
     * Display the specified complaint details.
     */
    public function show(Keluhan $keluhan): View
    {
        $keluhan->load(['penyewa.user', 'penyewa.kamar']);
        return view('admin.keluhan.show', compact('keluhan'));
    }
```
- Arti: Menerima instance `Keluhan` otomatis lewat Route Model Binding, memuat relasi user penyewa serta kamarnya secara lazy eager loading, lalu merender tampilan detail keluhan.
- Fungsi: Laravel mencocokkan ID di URL ke tabel `keluhan` (otomatis 404 kalau tidak ketemu), lalu `load()` menarik data relasi `penyewa`, `user`, dan `kamar` sebelum Blade `admin.keluhan.show` dieksekusi.
- Kegunaan: Menampilkan isi lengkap laporan keluhan, foto bukti, identitas pelapor, nomor kamar, serta form tanggapan admin.
- Manfaat & Dampak: Pemakaian `load()` di sini menjaga tampilan detail tetap ringkas tanpa menembak database berulang kali di template Blade. Di model `Keluhan`, relasi `penyewa()` juga sudah memakai `withTrashed()`, jadi detail keluhan penghuni yang sudah checkout tetap aman tampil.

#### Baris 56-68: Signature `update()` dan validasi input status serta tanggapan
```php
    /**
     * Update the specified complaint's status and response.
     */
    public function update(Request $request, Keluhan $keluhan): RedirectResponse
    {
        $validated = $request->validate([
            'status' => ['required', 'in:diproses,selesai'],
            'tanggapan_admin' => ['required', 'string'],
        ], [
            'status.required' => 'Status wajib dipilih.',
            'status.in' => 'Status tidak valid.',
            'tanggapan_admin.required' => 'Tanggapan wajib diisi.',
        ]);
```
- Arti: Memvalidasi data yang dikirim dari form tanggapan agar `status` wajib bernilai `diproses` atau `selesai`, dan `tanggapan_admin` wajib berupa teks yang tidak kosong, disertai pesan error bahasa Indonesia.
- Fungsi: Menjalankan validator Laravel sebelum menulis apa pun ke database; jika gagal, request otomatis dialihkan kembali ke form dengan session error dan input lama.
- Kegunaan: Memastikan admin tidak bisa mengembalikan keluhan ke status `pending` lewat form tanggapan atau menutup keluhan tanpa meninggalkan penjelasan apa pun buat penyewa.
- Manfaat & Dampak: Pembatasan `in:diproses,selesai` mengunci alur kerja keluhan supaya selalu bergerak maju dari `pending`. Kalau aturan `in` ini dilonggarkan atau dihapus, nilai status sembarang dari request yang dimodifikasi bisa masuk ke database dan merusak badge status di UI.

#### Baris 70-90: Pengaturan `tanggal_selesai`, update database, pemicuan event, dan redirect
```php
        $data = [
            'status' => $validated['status'],
            'tanggapan_admin' => $validated['tanggapan_admin'],
        ];

        // Automatically set tanggal_selesai if status is updated to selesai, otherwise nullify it
        if ($validated['status'] === 'selesai') {
            $data['tanggal_selesai'] = Carbon::now();
        } else {
            $data['tanggal_selesai'] = null;
        }

        $keluhan->update($data);

        // Trigger event to notify the tenant via WhatsApp
        event(new KeluhanDitanggapi($keluhan));

        return redirect()->route('admin.keluhan.show', $keluhan)
            ->with('success', 'Tanggapan keluhan berhasil diperbarui.');
    }
}
```
- Arti: Menyusun array pembaruan dari hasil validasi, mengisi `tanggal_selesai` dengan waktu sekarang jika statusnya `selesai` (atau mengosongkannya ke `null` bila statusnya `diproses`), memperbarui record `Keluhan`, menembakkan event `KeluhanDitanggapi`, lalu mengarahkan admin kembali ke halaman detail dengan flash message sukses.
- Fungsi: Mengeksekusi SQL `UPDATE` pada tabel `keluhan`, membangunkan seluruh listener event `KeluhanDitanggapi` memakai instance `$keluhan` yang sudah ter-update, lalu mengirim HTTP 302 redirect.
- Kegunaan: Memberi cap waktu penyelesaian keluhan secara otomatis sekaligus mengabari penyewa lewat WhatsApp dan mencatat log ke notifikasi khusus tanpa membuat controller bergantung langsung ke service pengiriman pesan.
- Manfaat & Dampak: Reset `tanggal_selesai` menjadi `null` saat status dikembalikan dari `selesai` ke `diproses` menjaga histori data tetap jujur (tidak ada keluhan yang masih diproses tapi punya tanggal selesai). Jika baris `event(new KeluhanDitanggapi($keluhan))` terhapus, penyewa tidak akan menerima notifikasi WhatsApp otomatis saat keluhannya sudah ditanggapi admin.

**Catatan Baris Kritis**
- Baris 31-39: Pencarian multi-kolom dibungkus closure `where(...)` agar operator `OR` tidak membatalkan filter `status` pada baris 26-28; jangan mengeluarkan `orWhereHas` ke level luar query.
- Baris 62: Whitelist `in:diproses,selesai` mengendalikan state machine keluhan dan langsung memengaruhi pengisian `tanggal_selesai` di baris 76-80.
- Baris 85: Pemanggilan `event(new KeluhanDitanggapi($keluhan))` harus tetap berada sesudah `$keluhan->update($data)` supaya listener membaca status dan isi `tanggapan_admin` yang terbaru, bukan data sebelum disimpan.

## `app/Http/Controllers/Admin/GuestChatController.php` (194 baris)

**Konteks File**
Controller ini menggerakkan halaman live chat calon penyewa (pengunjung tamu yang belum login) di panel admin, melayani enam rute di `routes/web.php` mulai dari tampilan utama `admin.guest-chats.index` sampai lima endpoint JSON AJAX (`threads`, `messages`, `send`, `close`, dan `destroy`). Di sisi publik, lawan bicaranya adalah `App\Http\Controllers\Api\GuestChatApiController` yang membaca key cache dengan prefix `guest_chat_closed_status_`, `guest_chat_thread_name_`, dan `guest_chat_messages_` berdasarkan `session_token` yang sudah di-hash SHA-256.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\GuestChatThread;
use App\Models\GuestChatMessage;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Str;
use Illuminate\Support\Facades\Cache;

class GuestChatController extends Controller
{
```
- Arti: Mendefinisikan kelas `GuestChatController` di namespace `App\Http\Controllers\Admin` sambil mengimpor model `GuestChatThread`, `GuestChatMessage`, `JsonResponse`, facade `Auth`, `Cache`, dan helper string `Str`.
- Fungsi: Memuat simbol kelas yang dipakai untuk transaksi pesan, otentikasi ID admin yang sedang login, pemotongan teks preview, dan manipulasi cache lintas sisi admin-tamu.
- Kegunaan: Menjadi pusat kendali inbox obrolan pengunjung landing page untuk admin.
- Manfaat & Dampak: Semua endpoint AJAX memakai type hint `JsonResponse` sehingga format respons terjaga konsisten berupa JSON. Perhatikan bahwa facade `DB` tidak diimpor di bagian atas, melainkan dipanggil dengan FQCN `\Illuminate\Support\Facades\DB` di beberapa method bawah.

#### Baris 16-22: Method `index()` untuk merender halaman dashboard chat tamu
```php
    /**
     * Display the guest chats management dashboard.
     */
    public function index()
    {
        return view('admin.guest-chats.index');
    }
```
- Arti: Mengembalikan tampilan Blade `admin.guest-chats.index` tanpa menyuntikkan query database apa pun dari server pada muatan halaman awal.
- Fungsi: Menjawab request `GET /admin/guest-chats` dengan kerangka HTML dan script JavaScript yang selanjutnya akan memanggil endpoint AJAX `listThreads` dan `fetchMessages`.
- Kegunaan: Membuka tampilan antarmuka dua panel (daftar percakapan di kiri, ruang obrolan di kanan) pada dashboard admin.
- Manfaat & Dampak: Memisahkan render HTML awal dari pengambilan data chat membuat halaman langsung terbuka cepat, sementara polling berkala tinggal mengonsumsi endpoint JSON tanpa reload penuh.

#### Baris 24-35: Awal `listThreads()` untuk mengambil daftar thread dan menghitung pesan belum dibaca
```php
    /**
     * Get list of all guest chat threads via AJAX.
     */
    public function listThreads(Request $request): JsonResponse
    {
        $threadsPaginator = GuestChatThread::with(['latestMessage'])
            ->withCount(['messages as unread_count' => function ($query) {
                $query->where('sender_type', 'guest')
                    ->where('is_read', false);
            }])
            ->orderBy('updated_at', 'desc')
            ->paginate(10);
```
- Arti: Mengambil daftar percakapan tamu per 10 thread urut dari yang paling baru diperbarui, sekaligus memuat satu pesan terakhir (`latestMessage`) dan menghitung jumlah pesan dari tamu yang statusnya belum dibaca (`unread_count`).
- Fungsi: Menjalankan query Eloquent dengan relasi `HasOne::latestOfMany('id')` pada model `GuestChatThread` serta subquery `COUNT(*)` lewat `withCount`, sehingga jumlah badge unread tidak perlu dihitung manual di PHP.
- Kegunaan: Mengisi panel sidebar daftar percakapan di layar admin agar admin langsung melihat tamu mana yang baru mengirim pesan.
- Manfaat & Dampak: Menggunakan `with(['latestMessage'])` jauh lebih hemat memori dibanding memuat semua pesan dari tiap thread hanya untuk menampilkan satu baris preview. Kalau `orderBy('updated_at', 'desc')` dihapus, percakapan aktif yang baru mendapat balasan tidak akan naik ke urutan paling atas.

#### Baris 37-55: Transformasi item paginator dan pengiriman JSON daftar thread
```php
        $threadsPaginator->getCollection()->transform(function ($thread) {
            $preview = $thread->latestMessage ? $thread->latestMessage->message : 'Belum ada pesan.';
            if ($preview === '___CHAT_CLOSED___') {
                $preview = 'Chat ditutup oleh Admin.';
            }

            return [
                'id' => $thread->id,
                'name' => $thread->name,
                'no_hp' => $thread->no_hp,
                'status' => $thread->status,
                'unread_count' => $thread->unread_count,
                'last_message' => Str::limit($preview, 60),
                'updated_at' => $thread->updated_at ? $thread->updated_at->format('d M H:i') : '',
            ];
        });

        return response()->json(['threads' => $threadsPaginator]);
    }
```
- Arti: Mengubah setiap objek model di dalam koleksi paginator menjadi array ringkas berisi tujuh field siap pakai oleh frontend, termasuk menerjemahkan penanda internal `___CHAT_CLOSED___` menjadi teks ramah pengguna dan memangkas preview maksimal 60 karakter.
- Fungsi: Memodifikasi koleksi internal `LengthAwarePaginator` in-place via `transform()` sehingga metadata paginasi (`current_page`, `last_page`, `total`) tetap utuh saat diserialisasi ke JSON.
- Kegunaan: Menyajikan daftar thread yang bersih di UI admin tanpa membocorkan kolom sensitif seperti `session_token` ke respons AJAX.
- Manfaat & Dampak: Pemetaan eksplisit seperti ini mencegah kebocoran kolom database yang tidak diperlukan frontend sekaligus memastikan string penanda `___CHAT_CLOSED___` tidak pernah tampil mentah di sidebar. Jika `Str::limit($preview, 60)` dibuang, pesan tamu yang panjang bisa merusak tata letak kartu sidebar.

#### Baris 57-77: Awal `fetchMessages()` dengan mode polling inkremental dan muat awal
```php
    /**
     * Fetch all messages for a specific guest thread.
     */
    public function fetchMessages(GuestChatThread $thread, Request $request): JsonResponse
    {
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
- Arti: Menarik pesan milik satu thread dalam dua mode: kalau query parameter `after` bernilai angka positif, sistem hanya mengambil pesan baru dengan `id` lebih besar dari nilai tersebut; kalau tidak ada `after`, sistem mengambil 50 pesan terakhir lalu membalik urutannya agar kronologis dari lama ke baru.
- Fungsi: Mengeksekusi query `GuestChatMessage` dengan kolom relasi `sender` yang dibatasi hanya `id` dan `nama`, lalu pada muat awal memakai `orderBy('id', 'desc')->limit(50)` diikuti `reverse()->values()` supaya indeks array JSON kembali berurut mulai dari 0.
- Kegunaan: Melayani pembacaan isi percakapan saat admin pertama kali mengklik sebuah thread dan saat browser melakukan polling pesan baru setiap beberapa detik.
- Manfaat & Dampak: Strategi `after` membuat bandwidth polling sangat ringan karena hanya pesan baru yang dikirim ulang, sedangkan batas 50 pesan pada muat awal melindungi server dari thread yang sudah menumpuk ribuan baris. Membuang `->values()` setelah `->reverse()` bakal mengubah koleksi jadi objek JSON ber-key numerik acak (bukan array), yang sering mematahkan `.forEach()` di JavaScript frontend.

#### Baris 79-99: Tandai pesan tamu sudah dibaca, format payload, dan return JSON
```php
        // Mark guest messages as read
        GuestChatMessage::where('guest_chat_thread_id', $thread->id)
            ->where('sender_type', 'guest')
            ->where('is_read', false)
            ->update(['is_read' => true]);

        $formattedMessages = $messages->map(function ($msg) {
            return [
                'id' => $msg->id,
                'message' => $msg->message,
                'sender_type' => $msg->sender_type,
                'sender_name' => $msg->sender_type === 'admin' ? ($msg->sender->nama ?? 'Admin') : 'Guest',
                'created_at' => $msg->created_at ? $msg->created_at->format('Y-m-d H:i:s') : '',
            ];
        });

        return response()->json([
            'messages' => $formattedMessages,
            'status' => $thread->status,
        ]);
    }
```
- Arti: Mengubah status `is_read` semua pesan tamu yang belum terbaca pada thread ini menjadi `true`, memformat tiap pesan menjadi struktur JSON seragam, lalu mengirim daftar pesan beserta status thread terkini.
- Fungsi: Menjalankan satu perintah `UPDATE` massal ke tabel `guest_chat_messages`, memetakan nama pengirim (fallback `'Admin'` bila relasi user admin tidak tersedia atau terhapus, dan `'Guest'` untuk pesan tamu), lalu mengembalikan respons HTTP 200 JSON.
- Kegunaan: Menghilangkan badge angka belum dibaca di sidebar begitu admin membuka percakapan, sekaligus memberi tahu UI apakah thread sedang `active` atau `closed`.
- Manfaat & Dampak: Pengecekan `$msg->sender->nama ?? 'Admin'` mencegah error properti null jika akun admin pengirim pesan lama pernah dihapus dari tabel `users`. Apabila query `update(['is_read' => true])` ini dihapus, counter unread di `listThreads()` tidak pernah kembali ke nol.

#### Baris 101-120: Validasi `sendMessage()`, transaksi dengan row lock, dan buka ulang thread tertutup
```php
    /**
     * Send a reply message from admin.
     */
    public function sendMessage(GuestChatThread $thread, Request $request): JsonResponse
    {
        $request->validate([
            'message' => ['required', 'string', 'max:2000'],
        ]);

        return \Illuminate\Support\Facades\DB::transaction(function () use ($thread, $request) {
            $lockedThread = GuestChatThread::where('id', $thread->id)->lockForUpdate()->first();
            if (!$lockedThread) {
                return response()->json(['success' => false, 'message' => 'Obrolan tidak ditemukan.'], 404);
            }

            if ($lockedThread->status === 'closed') {
                $lockedThread->update(['status' => 'active']);
                \Illuminate\Support\Facades\Cache::forget("guest_chat_closed_status_{$lockedThread->session_token}");
                \Illuminate\Support\Facades\Cache::forget("guest_chat_messages_{$lockedThread->session_token}");
            }
```
- Arti: Memvalidasi isi pesan wajib string maksimal 2000 karakter, lalu membuka transaksi database sambil mengunci baris thread dengan `lockForUpdate()`; kalau thread ternyata sudah dihapus saat request berjalan, kembalikan 404, dan kalau statusnya `closed`, ubah kembali ke `active` serta hapus cache status tutupnya.
- Fungsi: Menggunakan pessimistic row locking (`SELECT ... FOR UPDATE`) untuk menghindari race condition jika ada dua admin (atau admin dan proses hapus/tutup) memodifikasi thread yang sama bersamaan, sekaligus menyinkronkan cache yang dibaca `GuestChatApiController`.
- Kegunaan: Memungkinkan admin langsung membalas thread yang sebelumnya sudah ditutup tanpa harus meminta pengunjung membuka sesi baru dari awal.
- Manfaat & Dampak: Menghapus dua key cache (`guest_chat_closed_status_...` dan `guest_chat_messages_...`) di baris 118-119 membuat sisi pengunjung langsung melihat thread aktif lagi tanpa menunggu TTL cache 8 detik habis. Tanpa `lockForUpdate()`, balasan admin bisa saja tersisip ke thread yang sepersekian detik sebelumnya sedang dihapus oleh tab admin lain.

#### Baris 122-138: Simpan pesan balasan admin, `touch()` thread, dan kembalikan JSON
```php
            $message = GuestChatMessage::create([
                'guest_chat_thread_id' => $lockedThread->id,
                'sender_type' => 'admin',
                'sender_id' => Auth::id(),
                'message' => $request->message,
                'is_read' => false,
            ]);

            // Touch updated_at of the thread to bring it to the top of list
            $lockedThread->touch();

            return response()->json([
                'success' => true,
                'message' => $message,
            ]);
        });
    }
```
- Arti: Membuat record pesan baru dengan pengirim `admin` dan ID user yang sedang login, memperbarui timestamp `updated_at` pada thread induk, lalu mengembalikan status sukses beserta objek pesan dalam JSON.
- Fungsi: Menyisipkan baris baru ke `guest_chat_messages` di dalam transaksi yang sama, memanggil `touch()` agar kolom `updated_at` di `guest_chat_threads` naik ke waktu terkini, lalu commit transaksi saat closure selesai.
- Kegunaan: Mengirim balasan admin ke pengunjung sekaligus menaikkan thread tersebut ke bagian teratas daftar sidebar `listThreads()`.
- Manfaat & Dampak: Penyetelan `'is_read' => false` menandai pesan admin belum dibaca oleh pihak tamu di sisi publik. Kalau `$lockedThread->touch()` dihilangkan, thread yang baru saja dibalas admin bisa tertinggal di bawah urutan daftar percakapan.

#### Baris 140-156: Awal `closeThread()` dengan row lock dan pengecekan idempoten
```php
    /**
     * Close the guest chat thread.
     */
    public function closeThread(GuestChatThread $thread): JsonResponse
    {
        return \Illuminate\Support\Facades\DB::transaction(function () use ($thread) {
            $lockedThread = GuestChatThread::where('id', $thread->id)->lockForUpdate()->first();
            if (!$lockedThread) {
                return response()->json(['success' => false, 'message' => 'Obrolan tidak ditemukan.'], 404);
            }

            if ($lockedThread->status === 'closed') {
                return response()->json(['success' => true, 'message' => 'Obrolan sudah ditutup sebelumnya.']);
            }

            $lockedThread->update(['status' => 'closed']);
```
- Arti: Membuka transaksi dan mengunci baris thread; jika sudah tidak ada, kirim respons 404, jika memang sudah berstatus `closed`, langsung kembalikan sukses tanpa melakukan aksi ganda, dan jika masih aktif, ubah statusnya menjadi `closed`.
- Fungsi: Menjaga operasi penutupan thread bersifat idempoten di bawah `lockForUpdate()`, sehingga klik ganda pada tombol tutup chat tidak menimbulkan pesan sistem kembar.
- Kegunaan: Memberi admin cara rapi untuk mengakhiri sesi konsultasi pengunjung saat pertanyaan sudah terjawab.
- Manfaat & Dampak: Guard `if ($lockedThread->status === 'closed')` mencegah sisipan pesan `___CHAT_CLOSED___` muncul dua kali beruntun di riwayat obrolan bila admin menekan tombol tutup secara cepat dua kali.

#### Baris 157-173: Pesan sistem penutupan dan pengisian cache jangka pendek
```php
            // Send system message
            GuestChatMessage::create([
                'guest_chat_thread_id' => $lockedThread->id,
                'sender_type' => 'admin',
                'sender_id' => Auth::id(),
                'message' => '___CHAT_CLOSED___',
                'is_read' => true,
            ]);

            // Seed short-term cache for 'closed' status instantly
            $sessionToken = $lockedThread->session_token;
            Cache::put("guest_chat_closed_status_{$sessionToken}", 'closed', 8);
            Cache::put("guest_chat_thread_name_{$sessionToken}", $lockedThread->name, 8);

            return response()->json(['success' => true]);
        });
    }
```
- Arti: Menyimpan satu baris pesan khusus berisi penanda `___CHAT_CLOSED___`, lalu segera mengisi dua key cache selama 8 detik berisi status `closed` dan nama tamu, sebelum mengembalikan JSON sukses.
- Fungsi: Menulis penanda akhir sesi ke tabel pesan sekaligus memanaskan cache aplikasi (`Cache::put(..., 8)`) memakai `$lockedThread->session_token` (hash SHA-256 yang juga dipakai `GuestChatApiController::fetchMessages()`).
- Kegunaan: Memberi sinyal visual di UI admin maupun pengunjung bahwa percakapan telah ditutup, sambil meredam beban query database saat browser pengunjung terus melakukan polling pada thread yang sudah ditutup.
- Manfaat & Dampak: Penyamaan konvensi string `___CHAT_CLOSED___` dan format key cache antara controller admin ini dengan `GuestChatApiController` serta script Blade harus dijaga ketat. Jika salah satu pihak mengganti format key cache atau teks penanda, widget chat di landing page tidak akan sadar obrolan sudah ditutup atau menampilkan teks mentah `___CHAT_CLOSED___`.

#### Baris 175-194: Method `destroy()` untuk menghapus thread secara permanen
```php
    /**
     * Delete the guest chat thread permanently.
     */
    public function destroy(GuestChatThread $thread): JsonResponse
    {
        return \Illuminate\Support\Facades\DB::transaction(function () use ($thread) {
            $lockedThread = GuestChatThread::where('id', $thread->id)->lockForUpdate()->first();
            if ($lockedThread) {
                $sessionToken = $lockedThread->session_token;
                $lockedThread->delete();

                // Clear cache on deletion
                Cache::forget("guest_chat_closed_status_{$sessionToken}");
                Cache::forget("guest_chat_thread_name_{$sessionToken}");
                Cache::forget("guest_chat_messages_{$sessionToken}");
            }
            return response()->json(['success' => true]);
        });
    }
}
```
- Arti: Mengunci baris thread di dalam transaksi, mengambil `session_token` lalu menghapus thread dari database bila masih ada, kemudian membersihkan seluruh tiga key cache terkait sebelum mengembalikan JSON sukses.
- Fungsi: Menghapus record di `guest_chat_threads` (diikuti penghapusan pesan anaknya melalui foreign key cascade di database) dan menginvalidasi cache sesi pengunjung terkait.
- Kegunaan: Memungkinkan admin membersihkan riwayat chat tamu yang sudah selesai atau spam dari dashboard.
- Manfaat & Dampak: Mengambil `$sessionToken` sebelum `$lockedThread->delete()` dan membersihkan ketiga key cache mencegah `GuestChatApiController` terus membalas status `closed` dari cache padahal thread sudah dihapus dari database. Di sisi lain, pengecekan `if ($lockedThread)` membuat panggilan hapus ganda tidak melempar exception 500.

**Catatan Baris Kritis**
- Baris 111, 146, 181: Semua operasi tulis (`sendMessage`, `closeThread`, `destroy`) membungkus mutasi dalam `DB::transaction` dan `lockForUpdate()`, sehingga perubahan paralel oleh banyak tab admin tetap konsisten.
- Baris 118-119, 168-169, 187-189: Format key cache (`guest_chat_closed_status_`, `guest_chat_thread_name_`, `guest_chat_messages_`) terikat langsung dengan `App\Http\Controllers\Api\GuestChatApiController`; jangan ubah nama key hanya di satu sisi.
- Baris 39 & 162: Konstanta string `___CHAT_CLOSED___` dipakai sebagai protokol internal untuk status penutupan obrolan; perubahan teks tanpa update di frontend dan API publik akan merusak tampilan status tutup.

## `app/Http/Controllers/Admin/NotifikasiController.php` (188 baris)

**Konteks File**
Controller ini mengatur pusat komunikasi dan audit notifikasi admin pada empat rute di `routes/web.php`: `admin.notifikasi.index`, `admin.notifikasi.broadcast`, `admin.notifikasi.retry`, dan `admin.notifikasi.destroyPengumuman`. Ia bergantung pada `App\Services\NotifikasiService` untuk membangun ulang template pesan serta mengirim ulang notifikasi gagal, dan mendorong pengiriman massal WhatsApp/Email ke antrean background memakai `App\Jobs\KirimNotifikasiKustomJob`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, import, deklarasi kelas, dan constructor injection
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\LogNotifikasi;
use App\Models\Penyewa;
use App\Models\Pengumuman;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Services\NotifikasiService;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;

class NotifikasiController extends Controller
{
    public function __construct(protected NotifikasiService $notifikasiService)
    {
    }
```
- Arti: Mendeklarasikan `NotifikasiController` dengan mengimpor lima model (`LogNotifikasi`, `Penyewa`, `Pengumuman`, `Tagihan`, `Pembayaran`) beserta `NotifikasiService` yang langsung disuntikkan melalui constructor property promotion PHP 8.
- Fungsi: Laravel Service Container otomatis menginstansiasi `NotifikasiService` dan menyimpannya ke properti `$this->notifikasiService` setiap kali controller ini dipanggil.
- Kegunaan: Menghubungkan controller dengan mesin generator template pesan dan gateway pengiriman ulang WhatsApp/Email milik aplikasi.
- Manfaat & Dampak: Dependency injection di constructor membuat controller mudah diuji dengan mock `NotifikasiService` saat menjalankan feature test. Jika constructor ini dihapus, pemanggilan `$this->notifikasiService` pada method `retry()` akan gagal dengan error properti tidak terdefinisi.

#### Baris 22-43: Awal `index()` dengan query audit log dan filter kondisional
```php
    /**
     * Tampilkan halaman utama Manajemen Notifikasi & Pengumuman
     */
    public function index(Request $request): View
    {
        // 1. Ambil data log audit notifikasi otomatis & manual
        $logs = LogNotifikasi::with(['penyewa.user', 'penyewa.kamar'])
            ->when($request->filled('search'), function ($query) use ($request) {
                $search = $request->input('search');
                $query->whereHas('penyewa.user', function ($q) use ($search) {
                    $q->where('nama', 'like', "%{$search}%");
                });
            })
            ->when($request->filled('channel'), function ($query) use ($request) {
                $query->where('channel', $request->input('channel'));
            })
            ->when($request->filled('status'), function ($query) use ($request) {
                $query->where('status', $request->input('status'));
            })
            ->latest('id')
            ->paginate(10)
            ->withQueryString();
```
- Arti: Mengambil riwayat `LogNotifikasi` lengkap dengan relasi user penyewa dan kamarnya, menerapkan tiga filter opsional (`search` berdasarkan nama penyewa, `channel`, dan `status`), lalu mengurutkannya dari ID terbaru dan memaginasi 10 baris per halaman.
- Fungsi: Memakai method `when()` Eloquent agar klausa `WHERE` hanya disisipkan ketika input filter benar-benar terisi, serta `withQueryString()` agar filter tetap aktif ketika admin menekan tombol halaman berikutnya.
- Kegunaan: Menyajikan tabel audit pengiriman notifikasi otomatis maupun broadcast manual sehingga admin bisa memantau pesan mana yang sukses atau gagal terkirim.
- Manfaat & Dampak: Pengurutan `latest('id')` memakai primary key berindeks sehingga lebih cepat dan deterministik dibanding `created_at` saat banyak log masuk pada detik yang sama.

#### Baris 45-52: Pengambilan pengumuman aktif, daftar penyewa aktif, dan render view
```php
        // 2. Ambil data pengumuman aktif untuk portal penyewa
        $pengumumanList = Pengumuman::latest()->get();

        // 3. Data penyewa aktif untuk target pengiriman manual
        $penyewaAktif = Penyewa::where('status', 'aktif')->with(['user', 'kamar'])->get();

        return view('admin.notifikasi.index', compact('logs', 'pengumumanList', 'penyewaAktif'));
    }
```
- Arti: Mengambil seluruh daftar pengumuman urut terbaru dan semua penyewa yang masih berstatus `aktif` beserta data user dan kamarnya, lalu mengirim ketiga koleksi tersebut ke view `admin.notifikasi.index`.
- Fungsi: Menyiapkan tiga sumber data untuk satu halaman dashboard notifikasi: tabel log audit, daftar pengumuman yang bisa dihapus, dan pilihan dropdown target penerima broadcast manual.
- Kegunaan: Mengisi form kirim broadcast agar admin bisa memilih target "semua penyewa aktif" atau satu penghuni spesifik berdasarkan nama dan nomor kamar.
- Manfaat & Dampak: Eager loading `with(['user', 'kamar'])` pada `$penyewaAktif` menghindarkan ratusan query kecil saat Blade merender `<option>` dropdown penyewa.

#### Baris 54-68: Signature `broadcast()` dan validasi input form siaran
```php
    /**
     * Kirim broadcast pesan manual ke WA, Email, dan/atau posting ke Web
     */
    public function broadcast(Request $request): RedirectResponse
    {
        $request->validate([
            'judul' => ['required_if:post_to_web,1', 'nullable', 'string', 'max:150'],
            'target' => ['required', 'string'], // 'all' atau ID penyewa spesifik
            'pesan' => ['required', 'string', 'min:5'],
        ], [
            'judul.required_if' => 'Judul wajib diisi jika Anda memposting ke web portal.',
            'target.required' => 'Target penerima wajib dipilih.',
            'pesan.required' => 'Isi pesan pengumuman wajib diisi.',
            'pesan.min' => 'Pesan minimal terdiri dari 5 karakter.',
        ]);
```
- Arti: Memvalidasi payload broadcast: `judul` hanya wajib bila checkbox `post_to_web` bernilai `1` (maksimal 150 karakter), `target` wajib string, dan `pesan` minimal 5 karakter.
- Fungsi: Menolak permintaan broadcast kosong atau terlalu pendek sebelum masuk ke logika pembuatan pengumuman maupun penjadwalan antrean job.
- Kegunaan: Menjaga kualitas isi pengumuman dan mencegah pengiriman pesan broadcast tak sengaja karena kolom pesan belum lengkap.
- Manfaat & Dampak: Pemakaian `required_if:post_to_web,1` memberi fleksibilitas saat admin hanya ingin mengirim chat WA singkat tanpa judul, sambil tetap mewajibkan judul ketika pengumuman bakal dipajang di dashboard penyewa.

#### Baris 70-87: Pembacaan opsi saluran, pengecekan saluran minimal, dan resolusi target penyewa
```php
        $pesan = $request->input('pesan');
        $target = $request->input('target');
        $judul = $request->input('judul');

        $sendWa = $request->boolean('send_wa');
        $sendEmail = $request->boolean('send_email');
        $postToWeb = $request->boolean('post_to_web');

        if (!$sendWa && !$sendEmail && !$postToWeb) {
            return redirect()->back()->with('error', 'Silakan pilih minimal satu saluran pengiriman (WhatsApp, Email, atau Posting Web).');
        }

        // Tentukan daftar penyewa tujuan
        if ($target === 'all') {
            $penyewas = Penyewa::where('status', 'aktif')->get();
        } else {
            $penyewas = Penyewa::where('id', $target)->get();
        }
```
- Arti: Mengekstrak teks input dan mengubah tiga checkbox saluran (`send_wa`, `send_email`, `post_to_web`) menjadi boolean; jika ketiganya `false`, kembalikan error, lalu ambil koleksi penyewa target (`all` berarti seluruh penyewa aktif, selain itu dicari berdasarkan ID spesifik).
- Fungsi: Memakai `$request->boolean(...)` untuk menormalkan nilai checkbox HTML (`"1"`, `"on"`, `true`, atau tidak terkirim), lalu menjalankan query `Penyewa` sesuai pilihan target.
- Kegunaan: Mengarahkan broadcast apakah menyasar seluruh penghuni kos atau satu penghuni tertentu saja.
- Manfaat & Dampak: Guard di baris 78-80 mencegah request yang valid secara teks namun tidak mencentang satu saluran pun pulang dengan pesan sukses palsu. Mengembalikan koleksi `$penyewas` juga saat target hanya satu ID membuat perulangan pengiriman di bawah tetap seragam tanpa percabangan ganda.

#### Baris 89-96: Publikasi pengumuman ke portal web penyewa
```php
        // 1. Posting ke Web (Notifikasi Sistem internal portal penyewa)
        if ($postToWeb) {
            Pengumuman::create([
                'judul' => $judul ?? 'Pengumuman Pengelola',
                'isi' => $pesan,
                'is_active' => true,
            ]);
        }
```
- Arti: Jika opsi `post_to_web` aktif, sistem membuat satu record baru di tabel `pengumuman` dengan judul yang diisi (atau fallback `'Pengumuman Pengelola'`), isi sesuai pesan, dan status aktif.
- Fungsi: Menyimpan pengumuman global ke database supaya langsung muncul pada portal dashboard penyewa.
- Kegunaan: Mempublikasikan informasi umum kos seperti jadwal pemadaman listrik, pembersihan toren air, atau perubahan jam gerbang di halaman web penyewa.
- Manfaat & Dampak: Perlu diperhatikan bahwa `Pengumuman` tidak menyimpan `penyewa_id`, jadi pengumuman web bersifat siaran umum untuk seluruh penyewa yang login ke portal. Fallback `?? 'Pengumuman Pengelola'` melindungi kolom judul dari nilai null jika suatu saat checkbox bernilai truthy selain `"1"` sehingga lolos aturan `required_if:post_to_web,1`.

#### Baris 98-117: Penjadwalan broadcast WhatsApp dan Email ke antrean background
```php
        // 2. Pengiriman Broadcast luar (WA / Email)
        $totalSendCount = 0;
        $delay = 0;

        if (($sendWa || $sendEmail) && !$penyewas->isEmpty()) {
            foreach ($penyewas as $penyewa) {
                if ($sendWa) {
                    $totalSendCount++;
                    \App\Jobs\KirimNotifikasiKustomJob::dispatch($penyewa, 'whatsapp', $pesan)
                        ->delay(now()->addSeconds($delay));
                    $delay += 2; // jeda 2 detik per pengiriman WhatsApp
                }
                if ($sendEmail) {
                    $totalSendCount++;
                    \App\Jobs\KirimNotifikasiKustomJob::dispatch($penyewa, 'email', $pesan, $judul ?? 'Pengumuman Asri Boarding House')
                        ->delay(now()->addSeconds($delay));
                    $delay += 2; // jeda 2 detik per pengiriman Email
                }
            }
        }
```
- Arti: Menginisialisasi penghitung jumlah pengiriman dan waktu tunda (`$delay = 0`), lalu untuk setiap penyewa pada daftar target, mendorong `KirimNotifikasiKustomJob` ke queue untuk saluran WhatsApp dan/atau Email dengan jarak tunda bertambah 2 detik per job.
- Fungsi: Menjadwalkan job asinkron (`ShouldQueue`) dengan `->delay(now()->addSeconds($delay))` supaya pengiriman keluar tidak memblokir respons HTTP admin dan tidak menembak API WhatsApp/SMTP serentak dalam satu detik.
- Kegunaan: Menjalankan pengiriman broadcast massal ke puluhan penghuni tanpa timeout browser maupun terkena rate limit atau blokir nomor dari penyedia gateway WA/email.
- Manfaat & Dampak: Penambahan jeda `$delay += 2` adalah mekanisme throttling sederhana yang ampuh menjaga reputasi nomor WhatsApp kos dari deteksi spam. Jika pengiriman ini diubah jadi sinkron di dalam loop, halaman admin bisa hang puluhan detik dan berisiko timeout saat penghuni aktif banyak.

#### Baris 119-128: Penyusunan pesan flash dinamis dan redirect ke indeks notifikasi
```php
        $msg = "Aksi broadcast berhasil diproses!";
        if ($postToWeb) {
            $msg .= " Pengumuman telah dipublikasikan di dashboard penyewa.";
        }
        if ($totalSendCount > 0) {
            $msg .= " Sebanyak {$totalSendCount} notifikasi WA/Email telah dijadwalkan ke dalam antrean background system (proses pengiriman bertahap dengan jeda aman).";
        }

        return redirect()->route('admin.notifikasi.index')->with('success', $msg);
    }
```
- Arti: Merangkai kalimat notifikasi sukses sesuai saluran yang benar-benar dieksekusi (web, antrean WA/Email, atau keduanya), lalu mengalihkan admin kembali ke `admin.notifikasi.index`.
- Fungsi: Menyimpan string `$msg` ke session flash `success` dan mengembalikan respons redirect HTTP 302.
- Kegunaan: Memberi umpan balik transparan ke admin soal berapa jumlah pesan WA/Email yang masuk antrean background.
- Manfaat & Dampak: Admin tahu persis bahwa pesan dikirim bertahap oleh worker queue, jadi mereka tidak panik atau menekan tombol kirim berulang kali saat pesan belum langsung muncul di detik pertama.

#### Baris 130-141: Awal `retry()`, verifikasi penyewa, dan pembacaan teks pesan tersimpan
```php
    /**
     * Kirim ulang notifikasi yang gagal
     */
    public function retry(LogNotifikasi $log): RedirectResponse
    {
        $penyewa = $log->penyewa;
        if (!$penyewa) {
            return redirect()->back()->with('error', 'Data penyewa tidak ditemukan untuk pengiriman ulang.');
        }

        $pesan = $log->pesan ?? '';
```
- Arti: Mengambil relasi `penyewa` dari record `LogNotifikasi` yang hendak dikirim ulang; jika datanya sudah tidak ditemukan, langsung hentikan proses dengan pesan error, lalu ambil teks `$log->pesan` yang tersimpan (atau string kosong jika null).
- Fungsi: Memastikan penerima masih ada di database sebelum mencoba membangun pesan atau menghubungi gateway eksternal.
- Kegunaan: Menjadi titik masuk tombol "Kirim Ulang" pada baris log notifikasi yang berstatus gagal di tabel audit.
- Manfaat & Dampak: Guard `if (!$penyewa)` menyelamatkan aplikasi dari null pointer exception saat admin mengklik kirim ulang pada log lama yang data penyewanya sudah terhapus permanen.

#### Baris 142-165: Rekonstruksi ulang template pesan otomatis berdasarkan jenis event
```php
        // Jika pesan kosong (biasanya untuk notifikasi otomatis yang templatenya dinamis), coba generate ulang sesuai jenis eventnya
        if (empty($pesan)) {
            if ($log->tagihan_id) {
                $tagihan = Tagihan::find($log->tagihan_id);
                if ($tagihan) {
                    if ($log->event === 'tagihan_baru') {
                        $pesan = $this->notifikasiService->templateTagihanBaru($tagihan, $penyewa);
                    } elseif ($log->event === 'denda_dikenakan') {
                        $pesan = $this->notifikasiService->templateDenda($tagihan, $penyewa);
                    } elseif ($log->event === 'reminder_penyewa') {
                        $pesan = $this->notifikasiService->templateReminderJatuhTempo($tagihan, $penyewa);
                    } elseif ($log->event === 'notifikasi_wali') {
                        $pesan = $this->notifikasiService->templateNotifikasiWali($tagihan, $penyewa);
                    } elseif ($log->event === 'pembayaran_sukses') {
                        $pembayaran = Pembayaran::where('tagihan_id', $tagihan->id)->latest()->first();
                        if ($pembayaran) {
                            $pesan = $this->notifikasiService->templatePembayaranBerhasil($pembayaran);
                        }
                    }
                }
            } elseif ($log->event === 'welcome_penyewa') {
                $pesan = $this->notifikasiService->templateWelcomePenyewa($penyewa);
            }
        }
```
- Arti: Kalau kolom `pesan` di log ternyata kosong, controller mencoba menyusun ulang isi pesan memakai helper template di `NotifikasiService` dengan mencocokkan nilai `$log->event` serta mencari `Tagihan` (dan `Pembayaran` terbaru khusus untuk `pembayaran_sukses`) atau template `welcome_penyewa`.
- Fungsi: Melakukan pemetaan enam jenis event otomatis (`tagihan_baru`, `denda_dikenakan`, `reminder_penyewa`, `notifikasi_wali`, `pembayaran_sukses`, dan `welcome_penyewa`) ke method template masing-masing.
- Kegunaan: Memungkinkan pengiriman ulang tetap jalan untuk log notifikasi otomatis lama yang hanya mencatat jenis event dan `tagihan_id` tanpa menyimpan salinan teks pesan mentahnya.
- Manfaat & Dampak: Karena template dirakit ulang dari data `Tagihan` dan `Penyewa` terbaru, angka tagihan atau denda yang dikirim ulang sesuai kondisi terkini di database. Jika suatu saat muncul jenis event baru yang tidak menyimpan kolom `pesan`, cabang `elseif` baru harus ditambahkan di sini agar tombol retry tidak mentok pada error gagal generate.

#### Baris 167-178: Guard pesan kosong, eksekusi kirim ulang, dan redirect hasil
```php
        if (empty($pesan)) {
            return redirect()->back()->with('error', 'Template pesan gagal digenerate otomatis.');
        }

        $res = $this->notifikasiService->kirimUlangNotifikasi($log, $pesan);

        if ($res) {
            return redirect()->route('admin.notifikasi.index')->with('success', 'Pesan berhasil dikirim ulang!');
        }

        return redirect()->route('admin.notifikasi.index')->with('error', 'Pengiriman ulang masih gagal. Silakan periksa log.');
    }
```
- Arti: Memastikan `$pesan` benar-benar terisi setelah tahap rekonstruksi, kemudian memanggil `$this->notifikasiService->kirimUlangNotifikasi($log, $pesan)` dan mengarahkan balik dengan flash `success` atau `error` sesuai nilai boolean kembaliannya.
- Fungsi: Mendelegasikan koneksi HTTP ke gateway WhatsApp/Email serta pencatatan status hasil ke `NotifikasiService`, lalu melaporkan hasilnya ke antarmuka admin.
- Kegunaan: Menyelesaikan siklus recovery notifikasi gagal secara satu klik dari panel admin.
- Manfaat & Dampak: Guard `if (empty($pesan))` memastikan sistem tidak mengirim pesan blank ke penyewa bila record tagihan terkait sudah terhapus atau jenis event belum dikenali.

#### Baris 180-188: Method `destroyPengumuman()` untuk menghapus pengumuman web
```php
    /**
     * Hapus postingan pengumuman portal penyewa
     */
    public function destroyPengumuman(Pengumuman $pengumuman): RedirectResponse
    {
        $pengumuman->delete();
        return redirect()->route('admin.notifikasi.index')->with('success', 'Pengumuman web berhasil dihapus.');
    }
}
```
- Arti: Menerima instance `Pengumuman` lewat Route Model Binding, menghapusnya dari database, lalu mengembalikan admin ke halaman indeks notifikasi dengan pesan sukses.
- Fungsi: Mengeksekusi query `DELETE` pada tabel `pengumuman` agar pengumuman tidak lagi muncul di dashboard penyewa.
- Kegunaan: Memungkinkan admin menurunkan pengumuman yang sudah kedaluwarsa atau salah ketik dari portal penghuni.
- Manfaat & Dampak: Sederhana dan langsung pakai binding model Laravel sehingga ID yang tidak valid otomatis dijawab 404 tanpa perlu pengecekan manual.

**Catatan Baris Kritis**
- Baris 60 & 92: Aturan `required_if:post_to_web,1` mengharapkan nilai input `"1"`, sementara baris 76 membaca checkbox via `$request->boolean('post_to_web')` (yang juga menerima `"true"` atau `"on"`); fallback `'Pengumuman Pengelola'` di baris 92 menjadi pengaman agar insert tidak gagal saat nilai truthy non-`1` dikirim.
- Baris 106-114: Penjadwalan antrean memakai `delay()` bertahap 2 detik untuk menghindari rate limit WhatsApp/SMTP, namun juga bergantung pada worker queue Laravel (`php artisan queue:work`) yang harus aktif agar pesan benar-benar terkirim.
- Baris 144-164: Daftar event pada `retry()` ter-hardcode untuk enam event; setiap penambahan jenis event otomatis baru yang tidak mengisi kolom `log_notifikasi.pesan` harus ikut didaftarkan di blok ini.

## `app/Http/Controllers/Admin/NotifikasiKhususController.php` (72 baris)

**Konteks File**
Controller ini mengelola halaman audit log aktivitas sensitif sistem ("Notifikasi Khusus") yang terdaftar pada tiga rute di `routes/web.php`: `admin.notifikasi-khusus.index`, `admin.notifikasi-khusus.destroy`, dan `admin.notifikasi-khusus.clear`. Entri di tabel `notifikasi_khusus` sendiri dihasilkan oleh `NotifikasiKhusus::log()` yang dipicu oleh berbagai observer (seperti `SettingObserver`) serta `NotifikasiKhususSubscriber` ketika ada kejadian pada reservasi, tagihan, maupun perubahan pengaturan oleh admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\NotifikasiKhusus;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;

class NotifikasiKhususController extends Controller
{
```
- Arti: Mendeklarasikan `NotifikasiKhususController` di bawah namespace admin dengan mengimpor model `NotifikasiKhusus`, `Request`, `RedirectResponse`, dan `View`.
- Fungsi: Menyiapkan kelas controller yang hanya fokus pada pembacaan, penyaringan, serta pembersihan tabel log `notifikasi_khusus`.
- Kegunaan: Menjadi pintu masuk halaman pemantauan jejak aktivitas bisnis dan webhook di portal admin.
- Manfaat & Dampak: Struktur impornya ramping karena pembuatan log dilakukan dari observer dan event subscriber, jadi controller ini cukup menyediakan fungsi baca dan bersih-bersih.

#### Baris 13-37: Query daftar log dengan filter pencarian teks, sumber, dan rentang tanggal
```php
    /**
     * Tampilkan daftar notifikasi khusus dengan filter pencarian dan sumber
     */
    public function index(Request $request): View
    {
        $notifikasi = NotifikasiKhusus::with('user')
            ->when($request->filled('search'), function ($query) use ($request) {
                $search = $request->input('search');
                $query->where(function ($q) use ($search) {
                    $q->where('deskripsi', 'like', "%{$search}%")
                      ->orWhere('tipe_aktivitas', 'like', "%{$search}%");
                });
            })
            ->when($request->filled('sumber') && in_array($request->input('sumber'), ['reservasi', 'tagihan', 'admin']), function ($query) use ($request) {
                $query->where('sumber', $request->input('sumber'));
            })
            ->when($request->filled('tanggal_mulai'), function ($query) use ($request) {
                $query->whereDate('created_at', '>=', $request->input('tanggal_mulai'));
            })
            ->when($request->filled('tanggal_selesai'), function ($query) use ($request) {
                $query->whereDate('created_at', '<=', $request->input('tanggal_selesai'));
            })
            ->latest()
            ->paginate(10)
            ->withQueryString();
```
- Arti: Memuat data `NotifikasiKhusus` beserta relasi `user`, lalu menyusun filter berantai secara kondisional untuk pencarian kata pada `deskripsi` atau `tipe_aktivitas`, filter whitelist `sumber` (`reservasi`, `tagihan`, `admin`), dan rentang tanggal `tanggal_mulai` hingga `tanggal_selesai`, sebelum mengurutkan dari yang terbaru dan memaginasi 10 item per halaman.
- Fungsi: Menjalankan satu query Eloquent berantai menggunakan `when()` dan `whereDate()` agar perbandingan tanggal mengabaikan komponen jam-menit-detik di kolom `created_at`, plus `with('user')` (yang di modelnya memakai `withTrashed()`).
- Kegunaan: Membantu admin menelusuri kronologi kejadian tertentu, misalnya melacak semua perubahan tagihan atau callback pembayaran Midtrans pada tanggal tertentu.
- Manfaat & Dampak: Pembungkusan `orWhere` di dalam closure baris 21-24 menjaga agar pencarian teks tidak mengabaikan filter `sumber` dan tanggal. Jika `withQueryString()` dihapus, begitu admin pindah ke halaman 2, seluruh filter tanggal dan sumber langsung hilang kembali ke kondisi awal.

#### Baris 39-47: Penghitungan ringkasan jumlah per sumber dan render view
```php
        $counts = [
            'semua' => NotifikasiKhusus::count(),
            'reservasi' => NotifikasiKhusus::where('sumber', 'reservasi')->count(),
            'tagihan' => NotifikasiKhusus::where('sumber', 'tagihan')->count(),
            'admin' => NotifikasiKhusus::where('sumber', 'admin')->count(),
        ];

        return view('admin.notifikasi-khusus.index', compact('notifikasi', 'counts'));
    }
```
- Arti: Menghitung total seluruh entri log dan total masing-masing untuk kategori `reservasi`, `tagihan`, serta `admin`, lalu meneruskan hasil paginasi `$notifikasi` bersama array `$counts` ke view `admin.notifikasi-khusus.index`.
- Fungsi: Menjalankan empat query `SELECT COUNT(*)` terpisah untuk mengisi angka badge pada tab filter kategori di bagian atas halaman.
- Kegunaan: Memberi admin gambaran cepat sebaran log aktivitas tanpa harus membuka satu per satu tab terlebih dahulu.
- Manfaat & Dampak: Angka `$counts` dihitung dari keseluruhan tabel (tidak terpengaruh filter pencarian aktif), jadi badge kategori tetap menunjukkan total populasi data asli. Pada skala jutaan baris log nanti, empat query ini bisa digabung jadi satu query `GROUP BY sumber` agar lebih hemat round-trip database.

#### Baris 49-59: Method `destroy()` untuk menghapus satu entri log
```php
    /**
     * Hapus satu entri notifikasi khusus
     */
    public function destroy(NotifikasiKhusus $notifikasi): RedirectResponse
    {
        $notifikasi->delete();

        return redirect()
            ->route('admin.notifikasi-khusus.index')
            ->with('success', 'Entri log notifikasi khusus berhasil dihapus.');
    }
```
- Arti: Menerima model `NotifikasiKhusus` melalui Route Model Binding, menghapus baris tersebut dari tabel, lalu mengalihkan kembali ke halaman indeks dengan pesan sukses.
- Fungsi: Menjalankan perintah SQL `DELETE FROM notifikasi_khusus WHERE id = ?` untuk satu entri spesifik.
- Kegunaan: Membersihkan catatan log individual yang sudah ditinjau admin.
- Manfaat & Dampak: Nama parameter `$notifikasi` cocok dengan segmen rute `DELETE /admin/notifikasi-khusus/{notifikasi}`, sehingga Laravel otomatis mengembalikan 404 kalau ID sudah tidak ada.

#### Baris 61-72: Method `clearAll()` untuk mengosongkan seluruh tabel log
```php
    /**
     * Hapus semua log notifikasi khusus
     */
    public function clearAll(): RedirectResponse
    {
        NotifikasiKhusus::truncate();

        return redirect()
            ->route('admin.notifikasi-khusus.index')
            ->with('success', 'Seluruh log notifikasi khusus berhasil dibersihkan.');
    }
}
```
- Arti: Menjalankan `TRUNCATE TABLE` pada tabel `notifikasi_khusus` untuk menghapus semua baris sekaligus dan mereset auto-increment, lalu redirect kembali dengan notifikasi sukses.
- Fungsi: Mengeksekusi DDL `TRUNCATE` langsung di database yang jauh lebih cepat daripada `DELETE` baris per baris, dan tidak memicu model event `deleting`/`deleted` Eloquent.
- Kegunaan: Memberi tombol "Bersihkan Semua" bagi admin untuk mengosongkan tabel audit saat data sudah menumpuk.
- Manfaat & Dampak: Karena `truncate()` menghapus seluruh riwayat audit tanpa soft delete dan tanpa konfirmasi tambahan di sisi server, tombol pemanggilnya di view wajib memiliki dialog konfirmasi dan perlindungan CSRF. Di sisi database MySQL, `TRUNCATE` juga langsung melakukan implicit commit, jadi jangan pernah membungkus method ini di dalam transaksi yang diharapkan bisa di-rollback.

**Catatan Baris Kritis**
- Baris 26: Whitelist `in_array(..., ['reservasi', 'tagihan', 'admin'])` membatasi nilai filter `sumber` agar tetap sinkron dengan kategori yang diakui model `NotifikasiKhusus`.
- Baris 66: `NotifikasiKhusus::truncate()` bersifat destruktif permanen terhadap seluruh jejak audit sistem dan otomatis mereset urutan ID; hanya rute admin terautentikasi dengan method `DELETE` yang boleh memanggilnya (perhatikan juga di `routes/web.php` rute `/notifikasi-khusus/clear` harus selalu dideklarasikan sebelum `/notifikasi-khusus/{notifikasi}` agar kata `clear` tidak tertangkap sebagai parameter ID).

## `app/Http/Controllers/Admin/SettingController.php` (176 baris)

**Konteks File**
Controller ini merupakan CMS pengaturan dinamis landing page dan profil bisnis kos yang melayani dua rute di `routes/web.php`: `GET /admin/pengaturan-konten` (`admin.settings.edit`) dan `POST /admin/pengaturan-konten` (`admin.settings.update`). Setiap nilai disimpan sebagai pasangan `key`-`value` lewat model `App\Models\Setting`, di mana setiap penyimpanan otomatis memicu `SettingObserver::saved()` (menghapus cache `setting:<key>`, mereset cache `LayoutSettingComposer`, dan mencatat audit log ke `NotifikasiKhusus`). Untuk keamanan embed peta, controller ini bekerja sama dengan custom validation rule `App\Rules\ValidGoogleMapsEmbed` serta `Setting::sanitizeGoogleMapsEmbed()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Setting;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;

class SettingController extends Controller
{
```
- Arti: Menetapkan `SettingController` di namespace `App\Http\Controllers\Admin` sambil mengimpor model `Setting` dan tiga kelas HTTP/View standar Laravel.
- Fungsi: Menyiapkan struktur kelas controller untuk form baca dan perbarui konfigurasi konten situs.
- Kegunaan: Menjadi penghubung antara antarmuka admin pengaturan landing page dengan tabel `settings`.
- Manfaat & Dampak: Impor dibuat minimal di atas, sedangkan dependensi khusus yang hanya dipakai sekali seperti `ValidGoogleMapsEmbed` dan `Storage` dipanggil lewat FQCN di dalam `update()`.

#### Baris 13-24: Method `edit()` untuk memuat semua nilai pengaturan ke form CMS
```php
    /**
     * Display the settings form.
     */
    public function edit(): View
    {
        $settings = [];
        foreach (array_keys(Setting::$defaults) as $key) {
            $settings[$key] = Setting::get($key);
        }

        return view('admin.settings.index', compact('settings'));
    }
```
- Arti: Melakukan iterasi pada seluruh nama kunci yang terdaftar di `Setting::$defaults`, mengambil nilai aktif masing-masing melalui `Setting::get($key)`, lalu mengirim array asosiatif `$settings` ke view `admin.settings.index`.
- Fungsi: Memanfaatkan mekanisme caching `Setting::get()` (yang sudah dilengkapi fallback ke `config('settings.defaults.<key>')`) supaya form pengaturan selalu terisi data mutakhir tanpa menanggung nilai kosong saat database baru pertama kali di-seed.
- Kegunaan: Mengisi nilai awal seluruh field form CMS mulai dari teks logo, banner hero, kontak WhatsApp, rekening bank, tiga paket promo, hingga visi misi.
- Manfaat & Dampak: Karena daftar kunci diambil dari `Setting::$defaults` (yang diisi di `Setting::booted()` dari `config/settings.php`), penambahan satu key konfigurasi baru di file config otomatis terbaca di sini tanpa harus menyentuh loop `edit()`. Catatan pentingnya: `Setting::$defaults` baru terisi ketika model `Setting` sudah mengalami booting (misalnya lewat `LayoutSettingComposer` yang berjalan atau akses model sebelumnya); jika suatu test memanggil controller tanpa booting model `Setting` terlebih dahulu, array `$defaults` bisa kosong sampai model di-boot.

#### Baris 26-38: Awal `update()` dan pra-normalisasi nomor WhatsApp serta embed Google Maps
```php
    /**
     * Update the settings.
     */
    public function update(Request $request): RedirectResponse
    {
        if ($request->has('contact_whatsapp') && is_string($request->input('contact_whatsapp'))) {
            $cleanWa = Setting::formatWhatsapp($request->input('contact_whatsapp'));
            $request->merge(['contact_whatsapp' => $cleanWa]);
        }

        if ($request->has('google_maps_embed') && is_string($request->input('google_maps_embed'))) {
            $request->merge(['google_maps_embed' => trim($request->input('google_maps_embed'))]);
        }
```
- Arti: Sebelum menjalankan validator, controller merapikan format input `contact_whatsapp` lewat `Setting::formatWhatsapp()` (menghapus spasi/strip dan mengubah awalan `0` menjadi `62`) serta memangkas spasi tepi pada `google_maps_embed` dengan `trim()`, lalu menimpa ulang keduanya ke dalam objek `$request`.
- Fungsi: Menggunakan `$request->merge(...)` sehingga aturan validasi di baris berikutnya memeriksa nilai yang sudah bersih, bukan string mentah berkoma atau berspasi dari copy-paste admin.
- Kegunaan: Membuat admin nyaman saat menempel nomor seperti `0812-3456-7890` atau kode `<iframe>` Google Maps yang sering membawa spasi atau baris baru di awal dan akhir.
- Manfaat & Dampak: Tanpa pra-normalisasi ini, admin yang mengetik nomor WhatsApp memakai tanda hubung atau spasi bakal terus ditolak regex validasi di baris 48, dan kode embed peta dengan spasi di ujung bakal gagal pengecekan `str_starts_with(..., '<iframe')` di `ValidGoogleMapsEmbed`.

#### Baris 40-70: Daftar aturan validasi statis untuk seluruh bagian konten landing page
```php
        $rules = [
            'logo_text' => ['required', 'string', 'max:100'],
            'logo_icon' => ['required', 'string', 'max:50'],
            'hero_tagline' => ['required', 'string', 'max:200'],
            'hero_title' => ['required', 'string', 'max:250'],
            'hero_description' => ['required', 'string', 'max:1000'],
            'hero_image' => ['nullable', 'image', 'mimes:jpg,jpeg,png', 'max:2048'],
            'contact_address' => ['required', 'string', 'max:500'],
            'contact_whatsapp' => ['required', 'string', 'regex:/^(\+)?(0|62)8[0-9]{8,13}$/'],
            'contact_email' => ['required', 'string', 'email', 'max:150'],
            'google_maps_embed' => [
                'required',
                'string',
                'max:2000',
                new \App\Rules\ValidGoogleMapsEmbed(),
            ],
            'bank_name' => ['required', 'string', 'max:100'],
            'bank_account_number' => ['required', 'string', 'max:50'],
            'bank_account_owner' => ['required', 'string', 'max:150'],

            'promo_section_title' => ['sometimes', 'required', 'string', 'max:100'],
            'promo_section_subtitle' => ['sometimes', 'required', 'string', 'max:200'],

            'about_title' => ['required', 'string', 'max:150'],
            'about_description' => ['required', 'string', 'max:1500'],
            'about_visi' => ['required', 'string', 'max:1000'],
            'about_misi_1' => ['required', 'string', 'max:500'],
            'about_misi_2' => ['required', 'string', 'max:500'],
            'about_misi_3' => ['required', 'string', 'max:500'],
            'about_misi_4' => ['required', 'string', 'max:500'],
        ];
```
- Arti: Mendefinisikan aturan validasi untuk 22 field pengaturan statis mencakup identitas brand, bagian hero (termasuk upload `hero_image` opsional maksimal 2MB format JPG/PNG), kontak dan peta Google Maps, informasi rekening bank, judul seksi promo (dengan `sometimes`), serta seksi Tentang Kami (judul, deskripsi, visi, dan empat poin misi).
- Fungsi: Menyiapkan array `$rules` dengan batas panjang karakter yang tegas, validasi format nomor HP Indonesia lewat regex, dan proteksi keamanan XSS/HTML injection lewat `new \App\Rules\ValidGoogleMapsEmbed()` yang memverifikasi DOM iframe hanya mengarah ke HTTPS `google.com`/`google.co.id` dengan path `/maps/`.
- Kegunaan: Menjaga semua teks landing page, tautan WhatsApp, rekening transfer, dan peta lokasi tetap valid dan aman sebelum disimpan lalu dirender ke pengunjung publik.
- Manfaat & Dampak: Pemakaian `sometimes` pada `promo_section_title` dan `promo_section_subtitle` membolehkan request parsial yang tidak menyertakan tab promo tetap lulus validasi, namun bila field dikirim kosong tetap ditolak. Menghapus `ValidGoogleMapsEmbed` pada baris 54 berisiko membuka celah Stored XSS serius karena kode iframe peta biasanya dirender mentah memakai `{!! !!}` di halaman publik.

#### Baris 72-99: Pesan error validasi kustom dalam bahasa Indonesia
```php
        $messages = [
            'logo_text.required' => 'Nama brand/logo wajib diisi.',
            'logo_icon.required' => 'Ikon logo wajib diisi.',
            'hero_tagline.required' => 'Tagline hero wajib diisi.',
            'hero_title.required' => 'Judul utama hero wajib diisi.',
            'hero_description.required' => 'Deskripsi hero wajib diisi.',
            'hero_image.image' => 'Hero image harus berupa file gambar.',
            'hero_image.mimes' => 'Format hero image harus jpeg, jpg, atau png.',
            'hero_image.max' => 'Ukuran hero image maksimal adalah 2MB.',
            'contact_address.required' => 'Alamat kontak wajib diisi.',
            'contact_whatsapp.required' => 'Nomor WhatsApp wajib diisi.',
            'contact_whatsapp.regex' => 'Format nomor WhatsApp tidak valid (contoh: 0812xxx atau 62812xxx).',
            'contact_email.required' => 'Email kontak wajib diisi.',
            'contact_email.email' => 'Format email tidak valid.',
            'google_maps_embed.required' => 'Tautan / Embed Google Maps wajib diisi.',
            'bank_name.required' => 'Nama bank wajib diisi.',
            'bank_account_number.required' => 'Nomor rekening wajib diisi.',
            'bank_account_owner.required' => 'Nama pemilik rekening wajib diisi.',
            'promo_section_title.required' => 'Judul bagian promo wajib diisi.',
            'promo_section_subtitle.required' => 'Subjudul bagian promo wajib diisi.',
            'about_title.required' => 'Judul Tentang Kami wajib diisi.',
            'about_description.required' => 'Deskripsi Tentang Kami wajib diisi.',
            'about_visi.required' => 'Visi Tentang Kami wajib diisi.',
            'about_misi_1.required' => 'Misi poin 1 wajib diisi.',
            'about_misi_2.required' => 'Misi poin 2 wajib diisi.',
            'about_misi_3.required' => 'Misi poin 3 wajib diisi.',
            'about_misi_4.required' => 'Misi poin 4 wajib diisi.',
        ];
```
- Arti: Memetakan kombinasi `field.rule` ke kalimat error berbahasa Indonesia yang spesifik bagi tiap input CMS statis.
- Fungsi: Menggantikan pesan default validator Laravel agar admin langsung mendapat petunjuk jelas saat ada field yang lupa diisi atau format gambar/WhatsApp tidak cocok.
- Kegunaan: Meningkatkan kejelasan umpan balik pada halaman form pengaturan konten yang punya banyak tab dan puluhan kolom.
- Manfaat & Dampak: Ketika validasi gagal di salah satu tab, admin langsung tahu persis bagian mana yang bermasalah (misalnya "Misi poin 3 wajib diisi") tanpa perlu menebak arti nama key teknis seperti `about_misi_3`.

#### Baris 101-136: Validasi dinamis tiga paket promo dan eksekusi `validate()`
```php
        for ($i = 1; $i <= 3; $i++) {
            $rules["promo_pkg{$i}_name"] = ['sometimes', 'required', 'string', 'max:100'];
            $rules["promo_pkg{$i}_type"] = ['sometimes', 'required', 'string', 'in:harian,mingguan,bulanan'];
            $rules["promo_pkg{$i}_duration"] = [
                'sometimes', 'required', 'integer', 'min:1', 'max:30',
                function ($attribute, $value, $fail) use ($request, $i) {
                    $typeKey = "promo_pkg{$i}_type";
                    $type = $request->input($typeKey);
                    if ($type) {
                        $min = config("reservasi.min_durasi.{$type}", 1);
                        $max = config("reservasi.max_durasi.{$type}", 30);
                        if ($value < $min || $value > $max) {
                            $typeLabel = $type === 'harian' ? 'Harian' : ($type === 'mingguan' ? 'Mingguan' : 'Bulanan');
                            $fail("Durasi Paket {$i} harus antara {$min} dan {$max} untuk tipe sewa {$typeLabel}.");
                        }
                    }
                }
            ];
            $rules["promo_pkg{$i}_discount"] = ['sometimes', 'required', 'numeric', 'min:0', 'max:100'];
            $rules["promo_pkg{$i}_desc"] = ['sometimes', 'required', 'string', 'max:500'];

            $messages["promo_pkg{$i}_name.required"] = "Nama Paket {$i} wajib diisi.";
            $messages["promo_pkg{$i}_type.required"] = "Tipe sewa Paket {$i} wajib diisi.";
            $messages["promo_pkg{$i}_type.in"] = "Tipe sewa Paket {$i} harus berupa harian, mingguan, atau bulanan.";
            $messages["promo_pkg{$i}_duration.required"] = "Durasi Paket {$i} wajib diisi.";
            $messages["promo_pkg{$i}_duration.integer"] = "Durasi Paket {$i} harus berupa angka bulat.";
            $messages["promo_pkg{$i}_duration.min"] = "Durasi Paket {$i} minimal 1.";
            $messages["promo_pkg{$i}_duration.max"] = "Durasi Paket {$i} maksimal 30.";
            $messages["promo_pkg{$i}_discount.required"] = "Diskon Paket {$i} wajib diisi.";
            $messages["promo_pkg{$i}_discount.numeric"] = "Diskon Paket {$i} harus berupa angka.";
            $messages["promo_pkg{$i}_discount.min"] = "Diskon Paket {$i} minimal 0.";
            $messages["promo_pkg{$i}_discount.max"] = "Diskon Paket {$i} maksimal 100.";
            $messages["promo_pkg{$i}_desc.required"] = "Deskripsi Paket {$i} wajib diisi.";
        }

        $request->validate($rules, $messages);
```
- Arti: Menggunakan loop `for` 1 sampai 3 untuk membangkitkan aturan validasi dan pesan error bagi tiga paket promo (`name`, `type`, `duration`, `discount`, `desc`), dilengkapi closure validasi khusus yang mencocokkan batas durasi dengan `config/reservasi.php`, lalu menjalankan `$request->validate($rules, $messages)`.
- Fungsi: Mengecek aturan silang antar-field: durasi `harian` boleh 1-30, `mingguan` 1-8, dan `bulanan` 1-12 sesuai `config/reservasi.php`, serta membatasi persentase diskon antara 0 sampai 100.
- Kegunaan: Menjaga data promo yang tampil di landing page selalu sinkron dengan aturan kalkulator harga reservasi (`Setting::getDiscountForDuration()`).
- Manfaat & Dampak: Menulis aturan lewat loop menghilangkan duplikasi hingga puluhan baris dan mencegah promo mustahil dibuat (seperti promo mingguan berdurasi 25 minggu yang tidak pernah bisa dipilih di form booking).

#### Baris 138-142: Sanitasi akhir HTML `google_maps_embed` sebelum disimpan
```php
        if ($request->has('google_maps_embed') && is_string($request->input('google_maps_embed'))) {
            $request->merge([
                'google_maps_embed' => Setting::sanitizeGoogleMapsEmbed($request->input('google_maps_embed'))
            ]);
        }
```
- Arti: Setelah embed peta lolos validasi `ValidGoogleMapsEmbed`, nilainya dilewatkan lagi ke `Setting::sanitizeGoogleMapsEmbed()` (yang mendelegasikan ke `SanitizerService`) lalu ditulis balik ke `$request`.
- Fungsi: Menerapkan pertahanan berlapis (defense-in-depth): validasi menolak markup berbahaya, lalu sanitasi merapikan atribut iframe agar responsif dan bersih sebelum masuk database.
- Kegunaan: Memastikan embed peta yang nantinya dirender di halaman kontak landing page tampil pas di layar HP maupun desktop tanpa atribut liar.
- Manfaat & Dampak: Menaruh sanitasi setelah `validate()` membuat kesalahan ketik admin tetap dilaporkan oleh validator terlebih dahulu, bukan diam-diam diubah sebelum divalidasi.

#### Baris 144-158: Upload file `hero_image` baru dan pembersihan file lokal lama
```php
        if ($request->hasFile('hero_image')) {
            $file = $request->file('hero_image');
            
            // Hapus file lama jika ada dan bukan URL eksternal
            $oldPath = Setting::get('hero_image');
            if ($oldPath && !str_starts_with($oldPath, 'http')) {
                \Illuminate\Support\Facades\Storage::disk('public')->delete($oldPath);
            }
            
            $path = $file->store('settings', 'public');
            Setting::updateOrCreate(
                ['key' => 'hero_image'],
                ['value' => $path]
            );
        }
```
- Arti: Jika admin mengunggah gambar hero baru, controller membaca path gambar lama lewat `Setting::get('hero_image')`, menghapusnya dari disk `public` selama bukan URL eksternal (`http...`), menyimpan file baru ke folder `storage/app/public/settings`, lalu memperbarui record `key = 'hero_image'` di tabel `settings`.
- Fungsi: Menangani penyimpanan file biner dan manajemen sampah storage supaya file gambar lama tidak terus menumpuk di server tiap kali banner hero diganti.
- Kegunaan: Mengganti foto latar utama (hero banner) landing page langsung dari panel admin.
- Manfaat & Dampak: Pengecekan `!str_starts_with($oldPath, 'http')` menghindarkan pemanggilan `Storage::delete()` terhadap URL fallback default dari Unsplash. Karena penyimpanan memakai `Setting::updateOrCreate`, event `saved` pada `Setting` dan `SettingObserver` otomatis terpanggil untuk membersihkan cache `setting:hero_image`.

#### Baris 160-176: Loop simpan seluruh pengaturan, redirect, dan komentar penutup file
```php
        foreach (array_keys(Setting::$defaults) as $key) {
            if ($key === 'hero_image') {
                continue;
            }
            if ($request->has($key)) {
                Setting::updateOrCreate(
                    ['key' => $key],
                    ['value' => $request->input($key)]
                );
            }
        }

        return redirect()->route('admin.settings.edit')->with('success', 'Pengaturan konten landing page berhasil diperbarui!');
    }
}

// System Configuration: Manage dynamic boarding house rules, bank accounts, and contact info.
```
- Arti: Melakukan perulangan atas seluruh kunci resmi di `Setting::$defaults`, melewatkan `hero_image` (karena sudah diurus blok upload file), lalu untuk setiap kunci yang hadir di request, menyimpannya ke database memakai `Setting::updateOrCreate()`, kemudian mengalihkan admin balik ke form pengaturan dengan flash sukses; baris 176 adalah komentar deskriptif penutup file.
- Fungsi: Menyimpan hanya key yang terdaftar dalam whitelist `Setting::$defaults`, sehingga parameter asing dari form (seperti `_token` atau payload sisipan) tidak akan pernah masuk ke tabel `settings`.
- Kegunaan: Memperbarui konfigurasi teks landing page, rekening bank, kontak, dan promo secara massal dalam satu klik simpan.
- Manfaat & Dampak: Melewatkan `hero_image` pada baris 161-163 mencegah objek `UploadedFile` atau nilai kosong menimpa path gambar yang baru saja disimpan di baris 154-157. Sebagai catatan performa, karena `updateOrCreate` memicu `SettingObserver::saved()` untuk setiap key yang berubah, satu kali submit form bisa menulis puluhan entri log `pengaturan_konten_diubah` di `NotifikasiKhusus`.

**Catatan Baris Kritis**
- Baris 31-38 & 138-142: Normalisasi WhatsApp dan `trim()` peta dijalankan sebelum `validate()`, sementara `sanitizeGoogleMapsEmbed()` dijalankan sesudah `validate()` untuk menghasilkan lapisan keamanan ganda terhadap XSS pada HTML iframe.
- Baris 54: Aturan `new \App\Rules\ValidGoogleMapsEmbed()` merupakan pagar utama keamanan embed HTML; jangan menghapus atau menggantinya dengan aturan `string` biasa.
- Baris 160-169: Whitelist `array_keys(Setting::$defaults)` melindungi tabel `settings` dari polusi key sembarang, sedangkan `if ($key === 'hero_image') continue;` mencegah rusaknya path gambar hero.

## `app/Http/Controllers/Admin/FaqController.php` (106 baris)

**Konteks File**
Controller ini menyediakan CRUD penuh untuk manajemen pertanyaan umum (FAQ) yang tampil di halaman publik `/faq`, didaftarkan lewat `Route::resource('faq', AdminFaqController::class)->except(['show'])` di `routes/web.php`. Seluruh operasinya berinteraksi langsung dengan model `App\Models\Faq` dan merender tiga view di bawah direktori `admin/faq/` (`index`, `create`, dan `edit`).

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Faq;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;

class FaqController extends Controller
{
```
- Arti: Membuka kelas `FaqController` pada namespace `App\Http\Controllers\Admin` dengan mengimpor model `Faq`, `Request`, `RedirectResponse`, dan `View`.
- Fungsi: Menyediakan kelas dasar controller resource standar untuk entitas FAQ.
- Kegunaan: Mengelola data tanya-jawab seputar aturan, pembayaran, dan fasilitas kos di portal admin.
- Manfaat & Dampak: Tetap ringkas karena FAQ tidak memerlukan upload file atau integrasi service eksternal.

#### Baris 13-31: Method `index()` untuk pencarian, pengurutan, dan paginasi daftar FAQ
```php
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): View
    {
        $query = Faq::query();

        if ($request->filled('search')) {
            $search = $request->search;
            $query->where(function($q) use ($search) {
                $q->where('pertanyaan', 'like', "%{$search}%")
                  ->orWhere('jawaban', 'like', "%{$search}%");
            });
        }

        // Ambil data FAQ diurutkan berdasarkan kolom 'urutan' secara ascending
        $faqs = $query->orderBy('urutan', 'asc')->paginate(10)->withQueryString();
        return view('admin.faq.index', compact('faqs'));
    }
```
- Arti: Memulai query builder `Faq`, menambahkan pencarian kata kunci pada kolom `pertanyaan` maupun `jawaban` jika parameter `search` terisi, lalu mengurutkan hasil berdasarkan kolom `urutan` dari kecil ke besar dengan paginasi 10 baris per halaman.
- Fungsi: Menjalankan query pencarian teks dengan pengelompokan closure `where(...)` serta mempertahankan query string pencarian pada link paginasi.
- Kegunaan: Menampilkan daftar FAQ di panel admin dengan urutan yang sama persis seperti urutan tampilnya di halaman publik `/faq`.
- Manfaat & Dampak: Pengurutan `orderBy('urutan', 'asc')` membuat admin gampang mengecek apakah ada nomor urut yang dobel atau melompat.

#### Baris 33-39: Method `create()` untuk menampilkan form tambah FAQ
```php
    /**
     * Show the form for creating a new resource.
     */
    public function create(): View
    {
        return view('admin.faq.create');
    }
```
- Arti: Mengembalikan halaman Blade `admin.faq.create` tanpa perlu mengambil data tambahan dari database.
- Fungsi: Menjawab rute `GET /admin/faq/create` (`admin.faq.create`).
- Kegunaan: Menampilkan formulir input pertanyaan, jawaban, nomor urutan, dan sakelar status aktif FAQ baru.
- Manfaat & Dampak: Sederhana dan langsung ke tujuan karena FAQ tidak memiliki foreign key ke tabel lain.

#### Baris 41-63: Method `store()` untuk validasi dan penyimpanan FAQ baru
```php
    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request): RedirectResponse
    {
        $validated = $request->validate([
            'pertanyaan' => ['required', 'string'],
            'jawaban' => ['required', 'string'],
            'urutan' => ['required', 'integer'],
            'is_active' => ['nullable'],
        ], [
            'pertanyaan.required' => 'Pertanyaan wajib diisi.',
            'jawaban.required' => 'Jawaban wajib diisi.',
            'urutan.required' => 'Urutan wajib diisi.',
            'urutan.integer' => 'Urutan harus berupa angka.',
        ]);

        $validated['is_active'] = $request->boolean('is_active');

        Faq::create($validated);

        return redirect()->route('admin.faq.index')->with('success', 'FAQ berhasil ditambahkan!');
    }
```
- Arti: Memvalidasi `pertanyaan`, `jawaban`, `urutan` (angka bulat), dan `is_active` (opsional), menormalkan `is_active` menjadi boolean sejati lewat `$request->boolean('is_active')`, menyimpannya melalui `Faq::create($validated)`, lalu mengarahkan balik ke daftar FAQ dengan flash sukses.
- Fungsi: Menjamin hanya field yang lolos validasi yang diteruskan ke mass assignment `Faq::create()`, sekaligus menangani perilaku checkbox HTML yang tidak mengirim nilai apa pun saat tidak dicentang.
- Kegunaan: Menambahkan item FAQ baru dari form admin ke database.
- Manfaat & Dampak: Baris `$validated['is_active'] = $request->boolean('is_active');` sangat praktis karena mengubah nilai `"on"`, `"1"`, atau tidak adanya field sama sekali menjadi `true`/`false` yang bersih bagi kolom boolean database. Tanpa baris ini, checkbox yang tidak dicentang tidak akan menyetel nilai `false` secara eksplisit di array `$validated`.

#### Baris 65-71: Method `edit()` untuk menampilkan form ubah FAQ
```php
    /**
     * Show the form for editing the specified resource.
     */
    public function edit(Faq $faq): View
    {
        return view('admin.faq.edit', compact('faq'));
    }
```
- Arti: Mengambil record `Faq` berdasarkan parameter rute lewat Route Model Binding lalu meneruskannya ke view `admin.faq.edit`.
- Fungsi: Menjawab rute `GET /admin/faq/{faq}/edit` dengan data FAQ yang sudah ada (atau 404 jika ID tidak ditemukan).
- Kegunaan: Memuat teks pertanyaan, jawaban, urutan, dan status aktif lama ke form penyuntingan admin.
- Manfaat & Dampak: Mengurangi kode boilerplate `findOrFail()` sambil tetap menjamin keamanan tipe `Faq`.

#### Baris 73-95: Method `update()` untuk validasi dan pembaruan data FAQ
```php
    /**
     * Update the specified resource in storage.
     */
    public function update(Request $request, Faq $faq): RedirectResponse
    {
        $validated = $request->validate([
            'pertanyaan' => ['required', 'string'],
            'jawaban' => ['required', 'string'],
            'urutan' => ['required', 'integer'],
            'is_active' => ['nullable'],
        ], [
            'pertanyaan.required' => 'Pertanyaan wajib diisi.',
            'jawaban.required' => 'Jawaban wajib diisi.',
            'urutan.required' => 'Urutan wajib diisi.',
            'urutan.integer' => 'Urutan harus berupa angka.',
        ]);

        $validated['is_active'] = $request->boolean('is_active');

        $faq->update($validated);

        return redirect()->route('admin.faq.index')->with('success', 'FAQ berhasil diperbarui!');
    }
```
- Arti: Memvalidasi ulang seluruh input perubahan dengan aturan yang sama seperti `store()`, mengonversi `is_active` menjadi boolean, memperbarui model `$faq` di database, lalu redirect ke indeks FAQ dengan pesan sukses.
- Fungsi: Mengeksekusi `UPDATE` pada tabel `faqs` untuk satu baris tertentu.
- Kegunaan: Memperbaiki redaksi jawaban, menggeser urutan tampil, atau menonaktifkan sementara satu FAQ tanpa harus menghapusnya.
- Manfaat & Dampak: Pemakaian `$request->boolean('is_active')` pada `update()` menjadi jauh lebih terasa dampaknya dibanding saat `store()`: kalau admin menonaktifkan checkbox `is_active`, browser tidak mengirim field `is_active`, dan baris 90 memastikan kolom di database benar-benar berubah menjadi `false` (tidak tertahan di nilai `true` lama).

#### Baris 97-106: Method `destroy()` untuk menghapus satu FAQ
```php
    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Faq $faq): RedirectResponse
    {
        $faq->delete();

        return redirect()->route('admin.faq.index')->with('success', 'FAQ berhasil dihapus!');
    }
}
```
- Arti: Menghapus record `Faq` yang terikat pada parameter rute lalu mengembalikan admin ke `admin.faq.index` dengan pesan flash sukses.
- Fungsi: Menjalankan query `DELETE` pada record FAQ terpilih.
- Kegunaan: Menghapus item FAQ yang sudah tidak relevan dari daftar admin dan halaman publik.
- Manfaat & Dampak: Ringkas dan bersih karena tidak ada file media terlampir yang harus ikut dibersihkan di storage.

**Catatan Baris Kritis**
- Baris 58 & 90: Konversi `$validated['is_active'] = $request->boolean('is_active');` wajib dipertahankan; jika dihapus, menonaktifkan toggle checkbox FAQ pada saat edit tidak akan pernah menyimpan `false` ke database.
- Baris 49 & 81: Aturan `urutan` hanya mengecek `integer` tanpa `min:0` atau `min:1` (berbeda dengan `PeraturanController` yang mensyaratkan `min:1`), sehingga angka negatif secara teknis masih lolos bila dimasukkan lewat form.

## `app/Http/Controllers/Admin/GalleryController.php` (166 baris)

**Konteks File**
Controller ini mengatur galeri foto properti dan fasilitas kos yang ditampilkan pada halaman publik `/galeri`, terdaftar melalui `Route::resource('gallery', AdminGalleryController::class)->except(['show'])` di `routes/web.php`. Salah satu kekhasan modul `Gallery` di proyek ini adalah dukungannya terhadap dua sumber gambar dalam satu kolom `foto`: file lokal yang diunggah ke disk `public` (folder `galleries/`) atau tautan eksternal `http`/`https` (`foto_url`), yang nantinya diolah seragam oleh accessor `fotoUrl` pada model `App\Models\Gallery`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Gallery;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;
use Illuminate\Support\Facades\Storage;

class GalleryController extends Controller
{
```
- Arti: Mendeklarasikan `GalleryController` di namespace admin dengan mengimpor model `Gallery`, kelas HTTP/View standar Laravel, dan facade `Storage`.
- Fungsi: Menyiapkan akses ke filesystem Laravel (`Storage::disk('public')`) untuk mengecek keberadaan serta menghapus file gambar fisik ketika admin mengganti atau menghapus item galeri.
- Kegunaan: Menjadi pengelola seluruh item foto galeri di panel admin.
- Manfaat & Dampak: Mengimpor `Storage` di bagian atas menjaga pemanggilan filesystem pada `update()` dan `destroy()` tetap bersih dan konsisten.

#### Baris 14-35: Method `index()` untuk pencarian, filter status aktif/nonaktif, dan paginasi
```php
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): View
    {
        $galleries = Gallery::when($request->filled('search'), function ($query) use ($request) {
            $search = $request->input('search');
            $query->where(function ($q) use ($search) {
                $q->where('judul', 'like', "%{$search}%")
                  ->orWhere('deskripsi', 'like', "%{$search}%");
            });
        })
        ->when($request->has('status') && $request->input('status') !== null && $request->input('status') !== '', function ($query) use ($request) {
            $status = $request->input('status');
            $query->where('is_active', $status === 'active');
        })
        ->orderBy('urutan', 'asc')
        ->paginate(10)
        ->withQueryString();

        return view('admin.gallery.index', compact('galleries'));
    }
```
- Arti: Membangun query `Gallery` yang memfilter teks pada `judul` atau `deskripsi` bila `search` terisi, memfilter kolom boolean `is_active` (bernilai `true` kalau `status === 'active'`, selain itu `false`) jika parameter `status` dikirim dan tidak kosong, mengurutkannya menurut `urutan` ascending, lalu memaginasi 10 item per halaman untuk view `admin.gallery.index`.
- Fungsi: Mengeksekusi query kondisional berantai sambil mempertahankan seluruh parameter pencarian dan filter pada tautan halaman lewat `withQueryString()`.
- Kegunaan: Memudahkan admin menyaring mana foto galeri yang sedang tayang di landing page dan mana yang sedang disembunyikan.
- Manfaat & Dampak: Pengecekan eksplisit `$request->input('status') !== null && $request->input('status') !== ''` berguna karena nilai seperti `'0'` atau `'inactive'` bisa dianggap berbeda bila dibandingkan dengan pengecekan truthy biasa. Perhatikan satu detail perilaku: nilai selain `'active'` (misalnya `'inactive'` atau string lain apa pun yang tidak kosong) akan dievaluasi menjadi `is_active = false`.

#### Baris 37-43: Method `create()` untuk menampilkan form tambah galeri
```php
    /**
     * Show the form for creating a new resource.
     */
    public function create(): View
    {
        return view('admin.gallery.create');
    }
```
- Arti: Merender view `admin.gallery.create` untuk rute `GET /admin/gallery/create`.
- Fungsi: Menampilkan formulir input judul, deskripsi, upload file foto atau URL foto, nomor urut, dan checkbox status aktif.
- Kegunaan: Menjadi titik awal penambahan foto baru ke galeri kos.
- Manfaat & Dampak: Tidak memerlukan query database tambahan sehingga waktu respons halaman tambah sangat ringan.

#### Baris 45-71: Awal `store()` dengan validasi dual-source gambar dan pesan error kustom
```php
    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request): RedirectResponse
    {
        $rules = [
            'judul' => ['required', 'string', 'max:100'],
            'deskripsi' => ['nullable', 'string'],
            'foto' => ['required_without:foto_url', 'nullable', 'image', 'mimes:jpeg,png,jpg,webp', 'max:2048'],
            'foto_url' => ['nullable', 'url'],
            'urutan' => ['required', 'integer'],
            'is_active' => ['nullable'],
        ];

        $messages = [
            'judul.required' => 'Judul galeri wajib diisi.',
            'judul.max' => 'Judul galeri maksimal 100 karakter.',
            'foto.required_without' => 'File foto atau URL foto wajib disediakan.',
            'foto.image' => 'File harus berupa gambar.',
            'foto.mimes' => 'Format file harus JPG/PNG/WEBP.',
            'foto.max' => 'Ukuran file foto maksimal 2MB.',
            'foto_url.url' => 'Format URL tidak valid.',
            'urutan.required' => 'Urutan wajib diisi.',
            'urutan.integer' => 'Urutan harus berupa angka.',
        ];

        $validated = $request->validate($rules, $messages);
```
- Arti: Memvalidasi data galeri baru: `judul` wajib maksimal 100 karakter, `deskripsi` opsional, `foto` wajib ada bila `foto_url` kosong (maksimal 2MB format JPEG/PNG/JPG/WEBP), `foto_url` opsional namun harus berformat URL valid bila diisi, dan `urutan` wajib angka bulat.
- Fungsi: Menjalankan aturan saling melengkapi `required_without:foto_url` sehingga minimal salah satu sumber gambar pasti terisi, sekaligus membatasi jenis dan ukuran file gambar demi keamanan storage.
- Kegunaan: Memungkinkan admin mengisi galeri lewat unggahan foto lokal dari komputer maupun menempel link foto eksternal tanpa meloloskan record galeri tanpa gambar.
- Manfaat & Dampak: Dukungan format `webp` ikut disertakan agar admin bisa mengunggah gambar web modern yang ukurannya lebih hemat. Kalau aturan `required_without:foto_url` dihapus, admin bisa tak sengaja membuat kartu galeri kosong tanpa gambar sama sekali.

#### Baris 73-87: Normalisasi status, penyimpanan foto atau URL, pembersihan `foto_url`, dan insert database
```php
        $validated['is_active'] = $request->boolean('is_active');

        if ($request->hasFile('foto')) {
            $path = $request->file('foto')->store('galleries', 'public');
            $validated['foto'] = $path;
        } elseif ($request->filled('foto_url')) {
            $validated['foto'] = $request->input('foto_url');
        }

        unset($validated['foto_url']);

        Gallery::create($validated);

        return redirect()->route('admin.gallery.index')->with('success', 'Galeri berhasil ditambahkan!');
    }
```
- Arti: Mengonversi `is_active` ke boolean, menyimpan file unggahan ke `storage/app/public/galleries` jika ada file (prioritas pertama) atau mengisi kolom `foto` dengan string `foto_url` jika link diisi, menghapus key bantu `foto_url` dari array `$validated`, lalu menyimpan data lewat `Gallery::create()` dan redirect balik.
- Fungsi: Menyatukan dua jenis input form (`foto` dan `foto_url`) ke dalam satu kolom database `galleries.foto` sebelum mass assignment dijalankan.
- Kegunaan: Menyelesaikan penambahan item galeri baru dan memastikan model `Gallery` menerima path relatif atau URL penuh sesuai kontrak accessor `fotoUrl`.
- Manfaat & Dampak: Jika admin mengisi file upload sekaligus `foto_url`, cabang `if ($request->hasFile('foto'))` diprioritaskan sehingga file lokal yang tersimpan. Menghapus `foto_url` lewat `unset()` menjaga array `$validated` tetap bersih dan hanya membawa kolom tabel yang asli.

#### Baris 89-95: Method `edit()` untuk menampilkan form ubah galeri
```php
    /**
     * Show the form for editing the specified resource.
     */
    public function edit(Gallery $gallery): View
    {
        return view('admin.gallery.edit', compact('gallery'));
    }
```
- Arti: Mengambil model `Gallery` lewat Route Model Binding lalu meneruskannya ke view `admin.gallery.edit`.
- Fungsi: Menjawab rute `GET /admin/gallery/{gallery}/edit` dengan data item galeri yang sudah ada.
- Kegunaan: Menampilkan preview gambar saat ini bersama form pembaruan judul, deskripsi, foto/URL, urutan, dan status aktif.
- Manfaat & Dampak: Otomatis mengembalikan 404 jika ID galeri tidak ditemukan di database.

#### Baris 97-124: Awal `update()` dengan validasi fleksibel dan normalisasi `is_active`
```php
    /**
     * Update the specified resource in storage.
     */
    public function update(Request $request, Gallery $gallery): RedirectResponse
    {
        $rules = [
            'judul' => ['required', 'string', 'max:100'],
            'deskripsi' => ['nullable', 'string'],
            'foto' => ['nullable', 'image', 'mimes:jpeg,png,jpg,webp', 'max:2048'],
            'foto_url' => ['nullable', 'url'],
            'urutan' => ['required', 'integer'],
            'is_active' => ['nullable'],
        ];

        $messages = [
            'judul.required' => 'Judul galeri wajib diisi.',
            'judul.max' => 'Judul galeri maksimal 100 karakter.',
            'foto.image' => 'File harus berupa gambar.',
            'foto.mimes' => 'Format file harus JPG/PNG/WEBP.',
            'foto.max' => 'Ukuran file foto maksimal 2MB.',
            'foto_url.url' => 'Format URL tidak valid.',
            'urutan.required' => 'Urutan wajib diisi.',
            'urutan.integer' => 'Urutan harus berupa angka.',
        ];

        $validated = $request->validate($rules, $messages);

        $validated['is_active'] = $request->boolean('is_active');
```
- Arti: Memvalidasi input perubahan galeri dengan aturan yang sama seperti `store()`, kecuali `foto` kini murni `nullable` (tanpa `required_without`), lalu menormalkan nilai checkbox `is_active` menjadi boolean.
- Fungsi: Mengizinkan admin mengedit judul, deskripsi, urutan, atau status aktif tanpa harus mengunggah ulang foto yang sudah ada di server.
- Kegunaan: Mendukung pembaruan metadata galeri secara cepat tanpa mewajibkan upload gambar ulang setiap kali menyunting teks.
- Manfaat & Dampak: Pemisahan aturan `foto` antara `store()` dan `update()` menghindari frustrasi pengguna saat cuma mau membetulkan typo di judul foto.

#### Baris 126-144: Guard penghapusan URL, penggantian file/URL sambil membersihkan file lama, atau pertahankan foto lama
```php
        // Validation: If current photo is a URL, and user clears it without uploading a file
        if (!$request->hasFile('foto') && $gallery->foto && str_starts_with($gallery->foto, 'http') && $request->has('foto_url') && !$request->filled('foto_url')) {
            return back()->withErrors(['foto_url' => 'Foto URL atau file foto wajib diisi untuk menggantikan foto saat ini.'])->withInput();
        }

        if ($request->hasFile('foto')) {
            if ($gallery->foto && !str_starts_with($gallery->foto, 'http') && Storage::disk('public')->exists($gallery->foto)) {
                Storage::disk('public')->delete($gallery->foto);
            }
            $path = $request->file('foto')->store('galleries', 'public');
            $validated['foto'] = $path;
        } elseif ($request->filled('foto_url')) {
            if ($gallery->foto && !str_starts_with($gallery->foto, 'http') && Storage::disk('public')->exists($gallery->foto)) {
                Storage::disk('public')->delete($gallery->foto);
            }
            $validated['foto'] = $request->input('foto_url');
        } else {
            unset($validated['foto']);
        }
```
- Arti: Pertama, menolak request jika foto lama berasal dari URL eksternal lalu admin menghapus isi field `foto_url` tanpa mengunggah file pengganti; kedua, jika ada file foto baru atau URL baru, hapus dulu file lokal lama di disk `public` (selama bukan URL `http`) lalu simpan sumber gambar yang baru; ketiga, jika keduanya tidak dikirim, buang key `foto` dari `$validated` supaya foto lama tetap utuh.
- Fungsi: Menangani seluruh transisi sumber gambar (lokal ke lokal, lokal ke URL, URL ke lokal, URL ke URL, serta tidak mengubah gambar) tanpa meninggalkan file yatim (orphan file) di `storage/app/public/galleries`.
- Kegunaan: Menjaga konsistensi media galeri sekaligus mencegah penyimpanan server membengkak oleh sisa gambar lama yang tidak terpakai.
- Manfaat & Dampak: Cabang `else { unset($validated['foto']); }` pada baris 142-144 sangat penting karena `foto` ada di aturan validasi `nullable`: kalau input file kosong, `$validated['foto']` bisa bernilai `null` dan tanpa `unset()` akan menimpa foto lama di database menjadi kosong. Demikian juga pada cabang `elseif ($request->filled('foto_url'))`, penghapusan file lokal lama memastikan saat admin beralih dari upload lokal ke link eksternal, file lokalnya langsung bersih.

#### Baris 146-151: Pembersihan key `foto_url`, update database, dan redirect
```php
        unset($validated['foto_url']);

        $gallery->update($validated);

        return redirect()->route('admin.gallery.index')->with('success', 'Galeri berhasil diperbarui!');
    }
```
- Arti: Membuang key bantu `foto_url`, menyimpan perubahan ke model `$gallery`, lalu mengalihkan admin kembali ke `admin.gallery.index` dengan flash message sukses.
- Fungsi: Menjalankan query `UPDATE` pada tabel `galleries` lalu mengirim respons HTTP 302.
- Kegunaan: Menyelesaikan proses penyuntingan item galeri.
- Manfaat & Dampak: Data di database langsung diperbarui dengan field valid saja dan admin segera melihat perubahan pada tabel daftar galeri.

#### Baris 153-166: Method `destroy()` untuk menghapus file fisik lokal dan record galeri
```php
    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Gallery $gallery): RedirectResponse
    {
        if ($gallery->foto && !str_starts_with($gallery->foto, 'http') && Storage::disk('public')->exists($gallery->foto)) {
            Storage::disk('public')->delete($gallery->foto);
        }

        $gallery->delete();

        return redirect()->route('admin.gallery.index')->with('success', 'Galeri berhasil dihapus!');
    }
}
```
- Arti: Mengecek apakah item galeri memiliki foto lokal yang ada di disk `public` (bukan tautan `http`), menghapus file fisiknya lebih dulu, lalu menghapus baris database `$gallery` dan redirect ke indeks galeri.
- Fungsi: Menggabungkan pembersihan file sistem operasi dengan `DELETE` Eloquent dalam satu aksi.
- Kegunaan: Menghapus foto galeri yang tidak lagi dipakai dari tampilan publik sekaligus membebaskan kapasitas disk server.
- Manfaat & Dampak: Urutan hapus file sebelum (atau bersama) `$gallery->delete()` bersama pengecekan `!str_starts_with($gallery->foto, 'http')` menjaga kebersihan folder `storage/app/public/galleries` tanpa memicu error ketika menghapus item galeri yang sumbernya URL eksternal.

**Catatan Baris Kritis**
- Baris 53-54 & 105-106: Validasi `foto_url` memakai aturan `url` standar PHP (yang mengizinkan skema selain `http`/`https` seperti `ftp://`), sementara pengecekan di baris 127, 132, 138, 158 menggunakan `str_starts_with(..., 'http')`; sebaiknya pertahankan hanya URL `http`/`https` di input form dan accessor model `Gallery`.
- Baris 127-129: Guard mencegah galeri berbasis URL kehilangan gambarnya bila kolom `foto_url` sengaja dikosongkan tanpa upload file baru.
- Baris 142-144: `unset($validated['foto'])` wajib dipertahankan agar penyuntingan teks galeri tanpa upload foto baru tidak menimpa kolom `foto` di database menjadi `null`.

## `app/Http/Controllers/Admin/PeraturanController.php` (129 baris)

**Konteks File**
Controller ini mengelola daftar tata tertib kos yang ditampilkan di portal penyewa (`/penyewa/peraturan`) dan halaman informasi publik, dipetakan via `Route::resource('peraturan', AdminPeraturanController::class)->except(['show'])` di `routes/web.php`. Seluruh operasinya berinteraksi dengan model `App\Models\Peraturan` dan memakai satu helper private `getAvailableIcons()` sebagai sumber tunggal daftar ikon Heroicons untuk form maupun validasi.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Peraturan;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\View\View;
use Illuminate\Validation\Rule;

class PeraturanController extends Controller
{
```
- Arti: Mendeklarasikan `PeraturanController` di namespace admin serta mengimpor model `Peraturan`, `RedirectResponse`, `Request`, `View`, dan `Illuminate\Validation\Rule`.
- Fungsi: Menyiapkan kelas controller CRUD tata tertib kos beserta builder validasi `Rule::in(...)` untuk daftar ikon resmi.
- Kegunaan: Menjadi titik kontrol pembuatan, pengurutan, dan penyuntingan poin peraturan penghuni kos.
- Manfaat & Dampak: Mengimpor `Rule` membuat penulisan whitelist ikon dinamis dari array kunci lebih aman dan rapi dibanding menggabung string `in:...` secara manual.

#### Baris 14-31: Method `index()` untuk pencarian peraturan dan pengurutan urutan tampil
```php
    /**
     * Display a listing of the rules.
     */
    public function index(Request $request): View
    {
        $peraturan = Peraturan::when($request->filled('search'), function ($query) use ($request) {
            $search = $request->input('search');
            $query->where(function ($q) use ($search) {
                $q->where('judul', 'like', "%{$search}%")
                  ->orWhere('deskripsi', 'like', "%{$search}%");
            });
        })
        ->orderBy('urutan', 'asc')
        ->paginate(10)
        ->withQueryString();

        return view('admin.peraturan.index', compact('peraturan'));
    }
```
- Arti: Memuat daftar peraturan dengan pencarian opsional di kolom `judul` maupun `deskripsi`, mengurutkannya dari nomor `urutan` terkecil ke terbesar, lalu memaginasi 10 item per halaman dan mengirimkannya ke view `admin.peraturan.index`.
- Fungsi: Menjalankan query Eloquent berantai memakai `when()` dan membungkus pasangan `OR` di dalam closure `where(...)` serta melampirkan query string pencarian ke tombol paginasi.
- Kegunaan: Menampilkan seluruh aturan kos (jam malam, larangan merokok, tamu menginap, dan lainnya) secara terurut di panel admin.
- Manfaat & Dampak: Pencarian di kedua kolom (`judul` dan `deskripsi`) membantu admin menemukan pasal tertentu meski hanya ingat sebagian kata di dalam penjelasannya.

#### Baris 33-40: Method `create()` untuk menampilkan form tambah peraturan beserta daftar ikon
```php
    /**
     * Show the form for creating a new rule.
     */
    public function create(): View
    {
        $icons = $this->getAvailableIcons();
        return view('admin.peraturan.create', compact('icons'));
    }
```
- Arti: Mengambil daftar pilihan ikon dari `$this->getAvailableIcons()` lalu merender view `admin.peraturan.create` dengan variabel `$icons`.
- Fungsi: Mengisi dropdown pilihan ikon pada formulir pembuatan peraturan baru agar admin tinggal memilih dari opsi yang sudah didukung komponen SVG di Blade.
- Kegunaan: Memastikan setiap peraturan baru memiliki ikon visual yang serasi dengan tema antarmuka kos.
- Manfaat & Dampak: Menarik daftar opsi dari satu method terpusat mencegah ketidaksesuaian antara nilai `<option>` di form dengan daftar whitelist validator di `store()`.

#### Baris 42-65: Method `store()` untuk validasi dan penyimpanan peraturan baru
```php
    /**
     * Store a newly created rule in storage.
     */
    public function store(Request $request): RedirectResponse
    {
        $validated = $request->validate([
            'judul' => ['required', 'string', 'max:100'],
            'deskripsi' => ['required', 'string'],
            'ikon' => ['required', 'string', Rule::in(array_keys($this->getAvailableIcons()))],
            'urutan' => ['required', 'integer', 'min:1'],
        ], [
            'judul.required' => 'Judul peraturan wajib diisi.',
            'deskripsi.required' => 'Deskripsi peraturan wajib diisi.',
            'ikon.required' => 'Ikon wajib dipilih.',
            'urutan.required' => 'Nomor urutan wajib diisi.',
            'urutan.integer' => 'Nomor urutan harus berupa angka.',
            'urutan.min' => 'Nomor urutan minimal bernilai 1.',
        ]);

        Peraturan::create($validated);

        return redirect()->route('admin.peraturan.index')
            ->with('success', 'Peraturan baru berhasil ditambahkan!');
    }
```
- Arti: Memvalidasi `judul` (wajib, maksimal 100 karakter), `deskripsi` (wajib teks), `ikon` (wajib cocok dengan salah satu key pada `getAvailableIcons()`), dan `urutan` (angka bulat minimal 1), lalu menyimpan record baru lewat `Peraturan::create($validated)` dan mengarahkan balik dengan pesan sukses.
- Fungsi: Mencegah nilai ikon sembarang atau nomor urutan nol/negatif masuk ke tabel `peraturan`.
- Kegunaan: Menyimpan poin tata tertib baru yang segera tampil di halaman peraturan penyewa.
- Manfaat & Dampak: Validasi `Rule::in(array_keys($this->getAvailableIcons()))` menutup kemungkinan nilai ikon rusak masuk ke database dan menyebabkan komponen ikon SVG di Blade gagal merender atau tampil kosong.

#### Baris 67-74: Method `edit()` untuk menampilkan form ubah peraturan
```php
    /**
     * Show the form for editing the specified rule.
     */
    public function edit(Peraturan $peraturan): View
    {
        $icons = $this->getAvailableIcons();
        return view('admin.peraturan.edit', compact('peraturan', 'icons'));
    }
```
- Arti: Menerima instance `Peraturan` via Route Model Binding, mengambil daftar ikon dari `getAvailableIcons()`, lalu meneruskan keduanya ke view `admin.peraturan.edit`.
- Fungsi: Memuat data peraturan yang sudah tersimpan beserta seluruh pilihan ikon ke halaman edit.
- Kegunaan: Memungkinkan admin merevisi isi tata tertib, mengganti ikon, atau mengubah nomor urutannya.
- Manfaat & Dampak: Konsisten dengan `create()`, sehingga saat daftar ikon di `getAvailableIcons()` ditambah, form tambah dan form edit langsung terbarui serempak.

#### Baris 76-99: Method `update()` untuk validasi dan pembaruan peraturan
```php
    /**
     * Update the specified rule in storage.
     */
    public function update(Request $request, Peraturan $peraturan): RedirectResponse
    {
        $validated = $request->validate([
            'judul' => ['required', 'string', 'max:100'],
            'deskripsi' => ['required', 'string'],
            'ikon' => ['required', 'string', Rule::in(array_keys($this->getAvailableIcons()))],
            'urutan' => ['required', 'integer', 'min:1'],
        ], [
            'judul.required' => 'Judul peraturan wajib diisi.',
            'deskripsi.required' => 'Deskripsi peraturan wajib diisi.',
            'ikon.required' => 'Ikon wajib dipilih.',
            'urutan.required' => 'Nomor urutan wajib diisi.',
            'urutan.integer' => 'Nomor urutan harus berupa angka.',
            'urutan.min' => 'Nomor urutan minimal bernilai 1.',
        ]);

        $peraturan->update($validated);

        return redirect()->route('admin.peraturan.index')
            ->with('success', 'Peraturan berhasil diperbarui!');
    }
```
- Arti: Menjalankan validasi identik dengan `store()` terhadap data perubahan, menyimpan hasil validasi ke `$peraturan->update($validated)`, lalu mengembalikan admin ke daftar peraturan dengan flash message sukses.
- Fungsi: Mengeksekusi query `UPDATE` pada satu record tabel `peraturan`.
- Kegunaan: Memperbarui redaksi aturan kos atau mengatur ulang prioritas tampil pasal tata tertib.
- Manfaat & Dampak: Tetap melindungi kolom `ikon` dan `urutan` dengan aturan whitelist yang sama ketatnya saat edit maupun saat create.

#### Baris 101-110: Method `destroy()` untuk menghapus satu peraturan
```php
    /**
     * Remove the specified rule from storage.
     */
    public function destroy(Peraturan $peraturan): RedirectResponse
    {
        $peraturan->delete();

        return redirect()->route('admin.peraturan.index')
            ->with('success', 'Peraturan berhasil dihapus!');
    }
```
- Arti: Menghapus record `$peraturan` dari database dan mengalihkan admin kembali ke `admin.peraturan.index` dengan notifikasi sukses.
- Fungsi: Menjalankan query `DELETE` pada record yang cocok dengan ID parameter rute.
- Kegunaan: Menghapus poin tata tertib yang sudah dicabut oleh pengelola kos.
- Manfaat & Dampak: Langsung memanfaatkan Route Model Binding sehingga permintaan hapus untuk ID tak dikenal otomatis dijawab 404.

#### Baris 112-129: Helper private `getAvailableIcons()` sebagai sumber tunggal daftar ikon
```php
    /**
     * Get the list of available icons for the select field.
     */
    private function getAvailableIcons(): array
    {
        return [
            'sparkles' => 'Sparkles (Kebersihan / Kerapian)',
            'bolt' => 'Bolt (Listrik / Penghematan Energi)',
            'computer-desktop' => 'Computer Desktop (Alat Elektronik Tambahan)',
            'credit-card' => 'Credit Card (Pembayaran / Keuangan)',
            'exclamation-triangle' => 'Exclamation Triangle (Disiplin Kamar Mandi / Peringatan)',
            'user-group' => 'User Group (Tamu Menginap)',
            'shield-alert' => 'Shield Alert (Aturan Tamu Pria / Larangan)',
            'no-symbol' => 'No Symbol (Larangan Merokok / Area Bebas)',
            'moon' => 'Moon (Jam Malam / Gerbang)',
        ];
    }
}
```
- Arti: Mengembalikan array asosiatif berisi sembilan pasangan slug ikon dan label deskriptif bahasa Indonesia untuk opsi dropdown peraturan.
- Fungsi: Menjadi satu-satunya sumber kebenaran (single source of truth) bagi key yang divalidasi di `store()`/`update()` dan opsi `<select>` pada `create()`/`edit()`.
- Kegunaan: Memetakan tema aturan kos (kebersihan, listrik, elektronik, pembayaran, kamar mandi, tamu menginap, larangan tamu pria, bebas rokok, dan jam malam) ke nama ikon SVG yang tersedia di view.
- Manfaat & Dampak: Jika pengelola nanti menambah ikon baru di komponen Blade peraturan, developer cukup menambahkan satu baris di array ini agar langsung muncul di form dan otomatis diizinkan oleh validator.

**Catatan Baris Kritis**
- Baris 50, 84, & 115-128: Daftar key pada `getAvailableIcons()` terikat dengan pemetaan ikon SVG di view Blade (`admin/peraturan` dan `penyewa/peraturan`); mengubah atau menghapus key yang sudah tersimpan di tabel `peraturan` akan membuat peraturan lama gagal lolos validasi saat diedit ulang kecuali ikut disesuaikan.

## `app/Http/Controllers/Admin/CustomerReviewController.php` (138 baris)

**Konteks File**
Controller ini mengatur manajemen testimoni pelanggan yang dipajang di halaman publik `/testimoni` serta seksi ulasan landing page, terdaftar pada `Route::resource('reviews', AdminCustomerReviewController::class)->except(['show'])` di `routes/web.php`. Ia bekerja dengan model `App\Models\CustomerReview` dan menyimpan foto avatar pengulas yang sifatnya opsional ke direktori `storage/app/public/reviews` (saat tidak ada foto, model `CustomerReview` menyediakan fallback inisial nama lewat accessor `initials`).

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\CustomerReview;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;
use Illuminate\Support\Facades\Storage;

class CustomerReviewController extends Controller
{
```
- Arti: Mendefinisikan `CustomerReviewController` di namespace admin sambil mengimpor model `CustomerReview`, kelas HTTP/View standar, serta facade `Storage`.
- Fungsi: Menyiapkan kelas controller CRUD testimoni pelanggan lengkap dengan akses filesystem untuk membersihkan foto avatar lama saat diubah atau dihapus.
- Kegunaan: Menjadi modul CMS admin untuk menambah, menyunting, dan menurunkan testimoni penghuni kos.
- Manfaat & Dampak: Semua dependensi tercantum eksplisit di awal file sehingga mudah diaudit.

#### Baris 14-32: Method `index()` untuk pencarian ulasan lintas kolom dan paginasi terbaru
```php
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): View
    {
        $query = CustomerReview::query();

        if ($request->filled('search')) {
            $search = $request->search;
            $query->where(function($q) use ($search) {
                $q->where('nama', 'like', "%{$search}%")
                  ->orWhere('pekerjaan', 'like', "%{$search}%")
                  ->orWhere('ulasan', 'like', "%{$search}%");
            });
        }

        $reviews = $query->latest()->paginate(10)->withQueryString();
        return view('admin.reviews.index', compact('reviews'));
    }
```
- Arti: Memulai query `CustomerReview`, menambahkan pencarian kata kunci pada kolom `nama`, `pekerjaan`, atau `ulasan` bila input `search` terisi, lalu mengurutkannya dari data terbaru dengan paginasi 10 baris per halaman untuk view `admin.reviews.index`.
- Fungsi: Menjalankan filter `LIKE` terkelompok dalam closure `where(...)` serta mempertahankan query string pencarian di tombol navigasi halaman.
- Kegunaan: Memudahkan admin mencari testimoni tertentu berdasarkan nama pengulas, profesinya, atau potongan kalimat ulasannya.
- Manfaat & Dampak: Berbeda dengan FAQ, Galeri, dan Peraturan yang memakai kolom `urutan`, ulasan pelanggan memakai `latest()` (`created_at DESC`) agar testimoni terbaru selalu muncul paling depan.

#### Baris 34-40: Method `create()` untuk menampilkan form tambah ulasan
```php
    /**
     * Show the form for creating a new resource.
     */
    public function create(): View
    {
        return view('admin.reviews.create');
    }
```
- Arti: Mengembalikan tampilan Blade `admin.reviews.create` untuk rute `GET /admin/reviews/create`.
- Fungsi: Menampilkan form input nama pelanggan, pekerjaan, rating bintang, teks ulasan, dan unggah foto opsional.
- Kegunaan: Menjadi halaman input saat admin ingin menambahkan testimoni baru dari penghuni.
- Manfaat & Dampak: Tidak memerlukan query database tambahan saat membuka form.

#### Baris 42-64: Awal `store()` dengan validasi data pengulas, rating bintang, dan foto opsional
```php
    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request): RedirectResponse
    {
        $rules = [
            'nama' => ['required', 'string', 'max:100'],
            'pekerjaan' => ['nullable', 'string', 'max:100'],
            'bintang' => ['required', 'integer', 'min:1', 'max:5'],
            'ulasan' => ['required', 'string', 'max:1000'],
            'foto' => ['nullable', 'image', 'mimes:jpeg,png,jpg,webp', 'max:2048'],
        ];

        $messages = [
            'nama.required' => 'Nama pelanggan wajib diisi.',
            'bintang.required' => 'Rating wajib diisi.',
            'ulasan.required' => 'Isi ulasan wajib diisi.',
            'foto.image' => 'Format file harus berupa JPG/PNG.',
            'foto.mimes' => 'Format file harus berupa JPG/PNG.',
            'foto.max' => 'Ukuran file foto maksimal 2MB.',
        ];

        $validated = $request->validate($rules, $messages);
```
- Arti: Memvalidasi `nama` (wajib, maks 100 karakter), `pekerjaan` (opsional, maks 100 karakter), `bintang` (wajib bilangan bulat 1 sampai 5), `ulasan` (wajib, maks 1000 karakter), dan `foto` (opsional gambar JPEG/PNG/JPG/WEBP maksimal 2MB), lengkap dengan pesan error bahasa Indonesia.
- Fungsi: Menahan input yang ratingnya di luar skala 1-5, teks ulasan terlalu panjang, atau berkas bukan gambar sebelum diproses lebih lanjut.
- Kegunaan: Menjaga konsistensi kartu testimoni di halaman publik supaya jumlah ikon bintang dan panjang paragraf ulasan tetap rapi.
- Manfaat & Dampak: Satu detail kecil untuk diperhatikan: rule `mimes` pada baris 52 mengizinkan `webp`, namun pesan error `foto.mimes` di baris 60 hanya menyebut `JPG/PNG`. Secara fungsional file WEBP tetap diterima, hanya teks pemberitahuannya sedikit tertinggal dari daftar MIME yang diizinkan.

#### Baris 66-74: Penyimpanan foto avatar opsional, insert ulasan, dan redirect
```php
        if ($request->hasFile('foto')) {
            $path = $request->file('foto')->store('reviews', 'public');
            $validated['foto'] = $path;
        }

        CustomerReview::create($validated);

        return redirect()->route('admin.reviews.index')->with('success', 'Review berhasil ditambahkan!');
    }
```
- Arti: Jika admin menyertakan file foto, file disimpan ke `storage/app/public/reviews` dan path relatifnya dimasukkan ke `$validated['foto']`; selanjutnya data disimpan lewat `CustomerReview::create($validated)` dan admin diarahkan balik ke daftar ulasan.
- Fungsi: Menyimpan gambar profil secara opsional dan mengeksekusi SQL `INSERT` pada tabel `customer_reviews`.
- Kegunaan: Memungkinkan admin membuat testimoni baik dengan foto asli penghuni maupun tanpa foto (yang otomatis digantikan avatar huruf inisial oleh model `CustomerReview`).
- Manfaat & Dampak: Memakai `store('reviews', 'public')` menghasilkan nama file hash acak bawaan Laravel sehingga aman dari bentrok nama file maupun manipulasi path.

#### Baris 76-82: Method `edit()` untuk menampilkan form ubah ulasan
```php
    /**
     * Show the form for editing the specified resource.
     */
    public function edit(CustomerReview $review): View
    {
        return view('admin.reviews.edit', compact('review'));
    }
```
- Arti: Mengikat model `CustomerReview` melalui parameter rute `$review` dan merender view `admin.reviews.edit`.
- Fungsi: Menyediakan data ulasan eksisting untuk disunting di formulir admin (otomatis 404 bila ID tidak valid).
- Kegunaan: Memungkinkan admin memperbaiki ejaan ulasan, memperbarui pekerjaan, rating, atau foto pengulas.
- Manfaat & Dampak: Parameter `$review` persis cocok dengan nama resource `reviews` pada `routes/web.php`, sehingga Implicit Route Model Binding bekerja tanpa konfigurasi tambahan.

#### Baris 84-106: Awal `update()` dengan validasi dan pesan error kustom
```php
    /**
     * Update the specified resource in storage.
     */
    public function update(Request $request, CustomerReview $review): RedirectResponse
    {
        $rules = [
            'nama' => ['required', 'string', 'max:100'],
            'pekerjaan' => ['nullable', 'string', 'max:100'],
            'bintang' => ['required', 'integer', 'min:1', 'max:5'],
            'ulasan' => ['required', 'string', 'max:1000'],
            'foto' => ['nullable', 'image', 'mimes:jpeg,png,jpg,webp', 'max:2048'],
        ];

        $messages = [
            'nama.required' => 'Nama pelanggan wajib diisi.',
            'bintang.required' => 'Rating wajib diisi.',
            'ulasan.required' => 'Isi ulasan wajib diisi.',
            'foto.image' => 'Format file harus berupa JPG/PNG.',
            'foto.mimes' => 'Format file harus berupa JPG/PNG.',
            'foto.max' => 'Ukuran file foto maksimal 2MB.',
        ];

        $validated = $request->validate($rules, $messages);
```
- Arti: Menjalankan aturan validasi yang sama persis dengan `store()` untuk seluruh field pembaruan ulasan.
- Fungsi: Memastikan perubahan rating, teks ulasan, maupun gambar pengganti tetap mematuhi batas tipe data dan ukuran file 2MB.
- Kegunaan: Melindungi integritas data testimoni saat disunting ulang oleh admin.
- Manfaat & Dampak: Karena validasi `store()` dan `update()` identik, nantinya aturan ini sangat mudah diekstrak ke satu FormRequest khusus jika kode ingin diringkas lebih lanjut.

#### Baris 108-123: Penggantian foto sambil hapus file lama atau pertahankan foto lama, lalu update database
```php
        if ($request->hasFile('foto')) {
            // Delete old photo if exists
            if ($review->foto && Storage::disk('public')->exists($review->foto)) {
                Storage::disk('public')->delete($review->foto);
            }
            $path = $request->file('foto')->store('reviews', 'public');
            $validated['foto'] = $path;
        } else {
            // Jangan overwrite foto lama dengan null jika tidak ada upload foto baru
            unset($validated['foto']);
        }

        $review->update($validated);

        return redirect()->route('admin.reviews.index')->with('success', 'Review berhasil diperbarui!');
    }
```
- Arti: Apabila admin mengunggah foto baru, controller menghapus foto lama dari disk `public` (bila ada) lalu menyimpan file baru dan menaruh path-nya di `$validated['foto']`; kalau tidak ada upload baru, key `foto` dihapus lewat `unset()` agar kolom foto lama tidak tertimpa `null`, lalu record di-update dan redirect ke indeks ulasan.
- Fungsi: Mengelola siklus hidup file avatar di storage secara sinkron dengan pembaruan record database.
- Kegunaan: Mengganti foto pengulas tanpa menumpuk file sampah dan menjaga foto lama tetap aman saat admin hanya menyunting isi teks ulasan.
- Manfaat & Dampak: Tanpa blok `else { unset($validated['foto']); }` pada baris 115-118, mengedit teks ulasan tanpa mengunggah ulang foto berisiko mengosongkan kolom `foto` menjadi `null` bila input `foto` ikut terkirim kosong.

#### Baris 125-138: Method `destroy()` untuk menghapus foto fisik dan record ulasan
```php
    /**
     * Remove the specified resource from storage.
     */
    public function destroy(CustomerReview $review): RedirectResponse
    {
        if ($review->foto && Storage::disk('public')->exists($review->foto)) {
            Storage::disk('public')->delete($review->foto);
        }

        $review->delete();

        return redirect()->route('admin.reviews.index')->with('success', 'Review berhasil dihapus!');
    }
}
```
- Arti: Mengecek apakah testimoni memiliki file foto yang masih tersimpan di disk `public`, menghapus file fisiknya terlebih dahulu, lalu menghapus baris `$review` dari database dan mengalihkan admin kembali ke `admin.reviews.index`.
- Fungsi: Membersihkan aset media terkait sebelum mengeksekusi `DELETE` pada tabel `customer_reviews`.
- Kegunaan: Menurunkan testimoni yang sudah tidak ingin ditampilkan dari landing page tanpa meninggalkan file yatim di folder `storage/app/public/reviews`.
- Manfaat & Dampak: Pengecekan `exists()` mencegah masalah jika file di disk sebelumnya sudah terhapus manual dari server.

**Catatan Baris Kritis**
- Baris 115-118: `unset($validated['foto'])` wajib dijaga agar penyuntingan ulasan tanpa upload file baru tidak menimpa foto eksisting menjadi `null`.
- Baris 110-112 & 130-132: Pembersihan file fisik di `Storage::disk('public')` mengasumsikan `$review->foto` selalu berupa path lokal relatif; berbeda dengan `GalleryController`, tidak ada pengecekan `str_starts_with(..., 'http')` karena memang tidak ada input URL eksternal pada modul ulasan.

## `app/Http/Controllers/Admin/ProfileController.php` (148 baris)

**Konteks File**
Controller ini menangani keamanan akun dan pengaturan profil admin pada empat rute di `routes/web.php`: alur wajib ganti password login pertama kali (`admin.force-change-password` dan `admin.force-change-password.update`) serta penyuntingan profil harian admin (`admin.profile.edit` dan `admin.profile.update`). Alur force-change-password bekerja berpasangan dengan middleware `App\Http\Middleware\EnsurePasswordChanged` (alias `ensure.password.changed`), yang mencegat seluruh rute admin lain selama kolom `users.require_password_change` bernilai `true` dan mengecualikan dua rute force-change-password tersebut agar tidak terjadi redirect loop.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\Rules\Password;
use Illuminate\View\View;
use Illuminate\Http\RedirectResponse;

class ProfileController extends Controller
{
```
- Arti: Mendeklarasikan `ProfileController` di bawah namespace admin sambil mengimpor `Request`, facade `Hash`, objek aturan `Password`, `View`, dan `RedirectResponse`.
- Fungsi: Memuat utilitas kriptografi hashing/verifikasi password (`Hash::check`, `Hash::make`) serta aturan kebijakan kekuatan sandi (`Password::min(8)->letters()->numbers()`).
- Kegunaan: Menopang pengelolaan identitas akun admin (nama, WhatsApp, email, password) dan pemaksaan penggantian password default pada login perdana.
- Manfaat & Dampak: Tidak tercampur dengan `App\Http\Controllers\ProfileController` milik pengguna umum/penyewa karena berada pada sub-namespace `Admin` dengan aturan khusus (seperti wajib `@gmail.com` dan normalisasi nomor HP `628`).

#### Baris 14-24: Method `showForceChangePassword()` untuk menampilkan halaman wajib ganti password
```php
    /**
     * Display the first-time password change view.
     */
    public function showForceChangePassword(Request $request): View|RedirectResponse
    {
        if (!$request->user()->require_password_change) {
            return redirect()->route('admin.dashboard');
        }

        return view('auth.admin-force-change-password');
    }
```
- Arti: Mengecek apakah akun admin yang sedang login memang masih memiliki flag `require_password_change` bernilai true; kalau sudah tidak wajib (false), langsung lempar ke `admin.dashboard`, dan kalau masih wajib, tampilkan view `auth.admin-force-change-password`.
- Fungsi: Memakai union return type PHP 8 (`View|RedirectResponse`) untuk menjaga akses halaman khusus login perdana agar tidak bisa dibuka kembali oleh admin yang sudah mengganti password default-nya.
- Kegunaan: Menjadi halaman tujuan pengalihan otomatis dari middleware `EnsurePasswordChanged` saat akun admin baru pertama kali masuk memakai password bawaan seeder.
- Manfaat & Dampak: Guard di baris 19-21 mencegah admin yang sudah aman mengakses ulang endpoint penggantian paksa tanpa memasukkan password lama (cukup diarahkan ke dashboard atau memakai halaman profil normal).

#### Baris 26-50: Awal `updateForcePassword()`, guard flag, dan validasi kebijakan password baru
```php
    /**
     * Update the password for first-time login.
     */
    public function updateForcePassword(Request $request): RedirectResponse
    {
        $user = $request->user();

        if (!$user->require_password_change) {
            return redirect()->route('admin.dashboard');
        }

        $request->validate([
            'password' => [
                'required',
                'string',
                Password::min(8)->letters()->numbers(),
                'confirmed'
            ],
        ], [
            'password.required' => 'Password baru wajib diisi.',
            'password.min' => 'Password baru harus terdiri dari minimal 8 karakter.',
            'password.letters' => 'Password baru harus mengandung setidaknya satu huruf.',
            'password.numbers' => 'Password baru harus mengandung setidaknya satu angka.',
            'password.confirmed' => 'Konfirmasi password baru tidak cocok.',
        ]);
```
- Arti: Mengambil user login saat ini, memastikan flag `require_password_change` masih aktif (jika tidak, redirect ke dashboard), lalu memvalidasi `password` baru minimal 8 karakter, mengandung kombinasi huruf serta angka, dan cocok dengan field `password_confirmation`.
- Fungsi: Menjalankan guard keamanan di sisi POST (supaya tidak bisa ditembak langsung lewat request buatan jika flag sudah false) diikuti validasi kompleksitas kata sandi.
- Kegunaan: Memaksa akun admin baru menggunakan kata sandi yang jauh lebih kuat daripada password bawaan awal sebelum diizinkan mengelola data penghuni dan keuangan kos.
- Manfaat & Dampak: Guard di baris 33-35 adalah titik pertahanan penting pada rute `POST /admin/force-change-password`: tanpa pengecekan ulang di sini, siapa pun yang memperoleh sesi admin sementara bisa memanggil endpoint POST ini secara langsung untuk mengganti password tanpa verifikasi tambahan meski flag sudah mati.

#### Baris 52-64: Tolak password yang sama dengan lama, simpan hash baru, matikan flag, dan redirect
```php
        if (Hash::check($request->password, $user->password)) {
            return back()->withErrors([
                'password' => 'Password baru tidak boleh sama dengan password default/lama Anda.',
            ])->withInput();
        }

        $user->update([
            'password' => Hash::make($request->password),
            'require_password_change' => false,
        ]);

        return redirect()->route('admin.dashboard')->with('success', 'Password Anda berhasil diperbarui. Selamat datang di Dashboard!');
    }
```
- Arti: Membandingkan input password baru dengan hash password lama memakai `Hash::check()`; jika sama, tolak dan kembalikan error, lalu jika berbeda, simpan hash baru lewat `Hash::make()` sekaligus ubah `require_password_change` menjadi `false`, kemudian arahkan admin ke `admin.dashboard`.
- Fungsi: Mencegah admin mengakali aturan login perdana dengan mengetik ulang password default yang sama, sekaligus membuka blokir middleware `EnsurePasswordChanged` melalui pembaruan kolom `require_password_change = false`.
- Kegunaan: Menuntaskan onboarding keamanan akun admin pertama kali agar akses penuh dashboard terbuka.
- Manfaat & Dampak: Catatan keamanan kecil pada baris 55: pemanggilan `->withInput()` ikut mem-flash seluruh input form ke session (meski Laravel secara default mengecualikan field bernama `password` dan `password_confirmation` lewat `$dontFlash` di exception handler, pada manual `back()->withInput()` sebaiknya berhati-hati memakai `except('password', 'password_confirmation')` bila tidak ingin nilai mentah password sempat tersimpan ke flash session).

#### Baris 66-74: Method `edit()` untuk menampilkan form profil admin
```php
    /**
     * Show the admin settings form.
     */
    public function edit(Request $request): View
    {
        return view('admin.profile.edit', [
            'user' => $request->user(),
        ]);
    }
```
- Arti: Mengambil objek user admin yang sedang terautentikasi dari `$request->user()` dan merender halaman `admin.profile.edit`.
- Fungsi: Menjawab rute `GET /admin/profil` (`admin.profile.edit`) dengan data profil akun yang sedang aktif.
- Kegunaan: Menampilkan nama lengkap, nomor WhatsApp, email Gmail, serta form ganti password opsional milik admin.
- Manfaat & Dampak: Mengambil user langsung dari `$request->user()` (bukan dari parameter ID di URL) otomatis menutup celah IDOR karena admin hanya bisa menyunting akun miliknya sendiri lewat halaman ini.

#### Baris 76-90: Awal `update()` dan pra-sanitasi nomor WhatsApp admin
```php
    /**
     * Update the admin's email and password.
     */
    public function update(Request $request): RedirectResponse
    {
        $user = $request->user();

        // SANITASI NOMOR HP SEBELUM VALIDASI
        if ($request->has('no_hp') && is_string($request->input('no_hp'))) {
            $cleaned = preg_replace('/[^0-9]/', '', $request->input('no_hp'));
            if (str_starts_with($cleaned, '08')) {
                $cleaned = '628' . substr($cleaned, 2);
            }
            $request->merge(['no_hp' => $cleaned]);
        }
```
- Arti: Mengambil akun admin yang login, lalu sebelum memvalidasi, membersihkan `no_hp` dari semua karakter non-digit (`preg_replace('/[^0-9]/', '', ...)`), mengubah awalan `08` menjadi `628`, dan menimpanya kembali ke dalam `$request`.
- Fungsi: Menyamakan format nomor HP yang dimasukkan admin (seperti `+62 812-3456-7890` atau `0812 3456 7890`) ke format standar database `628...` sebelum aturan regex dan `unique:users,no_hp` dievaluasi.
- Kegunaan: Menjaga konsistensi format nomor HP pada tabel `users` supaya integrasi notifikasi WhatsApp dan pengecekan duplikasi nomor antar akun tetap akurat.
- Manfaat & Dampak: Menjalankan sanitasi sebelum validasi `unique` juga mencegah duplikasi semu (misalnya akun lain terdaftar dengan `6281234567890`, lalu admin mengetik `0812-3456-7890`: karena sama-sama dikonversi jadi `6281234567890`, aturan `unique` langsung menangkap tabrakannya).

#### Baris 92-132: Validasi profil admin (`nama`, `no_hp`, `email` khusus Gmail, dan `password` opsional)
```php
        $request->validate([
            'nama' => [
                'required',
                'string',
                'max:100',
            ],
            'no_hp' => [
                'required',
                'string',
                'regex:/^628[0-9]{8,12}$/',
                'unique:users,no_hp,' . $user->id,
            ],
            'email' => [
                'required',
                'string',
                'email',
                'max:150',
                'ends_with:@gmail.com',
                'unique:users,email,' . $user->id
            ],
            'password' => [
                'nullable',
                'string',
                Password::min(8)->letters()->numbers(),
                'confirmed'
            ],
        ], [
            'nama.required' => 'Nama lengkap wajib diisi.',
            'nama.max' => 'Nama lengkap maksimal 100 karakter.',
            'no_hp.required' => 'Nomor WhatsApp wajib diisi.',
            'no_hp.regex' => 'Format nomor WhatsApp tidak valid (harus diawali 628 tanpa spasi/karakter khusus).',
            'no_hp.unique' => 'Nomor WhatsApp sudah terdaftar pada akun lain.',
            'email.required' => 'Email wajib diisi.',
            'email.email' => 'Format email tidak valid.',
            'email.ends_with' => 'Email harus menggunakan domain Gmail yang valid (@gmail.com).',
            'email.unique' => 'Email ini sudah terdaftar pada akun lain.',
            'password.min' => 'Password baru harus terdiri dari minimal 8 karakter.',
            'password.letters' => 'Password baru harus mengandung setidaknya satu huruf.',
            'password.numbers' => 'Password baru harus mengandung setidaknya satu angka.',
            'password.confirmed' => 'Konfirmasi password baru tidak cocok.',
        ]);
```
- Arti: Memvalidasi `nama` (wajib, maks 100 karakter), `no_hp` (wajib, cocok regex `^628[0-9]{8,12}$`, unik kecuali milik `$user->id` sendiri), `email` (wajib, format email valid maks 150 karakter, harus berakhiran `@gmail.com`, dan unik kecuali milik `$user->id`), serta `password` (opsional, namun bila diisi harus minimal 8 karakter dengan huruf dan angka plus terkonfirmasi).
- Fungsi: Menerapkan aturan identitas ketat sambil mengecualikan ID user saat ini pada aturan `unique` agar admin bisa menyimpan profil tanpa harus mengganti email atau nomor HP yang sudah dimilikinya.
- Kegunaan: Melindungi kredensial login admin dan memastikan alamat email admin selalu kompatibel dengan kebijakan domain Gmail aplikasi.
- Manfaat & Dampak: Aturan `ends_with:@gmail.com` pada baris 109 membatasi domain email admin ke Gmail saja; apabila kelak kos ingin memakai email domain sendiri (misalnya `admin@asriboardinghouse.com`), aturan inilah yang perlu diubah. Selain itu, aturan `unique:users,no_hp,' . $user->id` pada tabel `users` yang memakai soft delete akan tetap menganggap nomor atau email milik akun yang sudah soft-deleted sebagai terpakai jika tidak ditambah klausul `deleted_at,NULL`.

#### Baris 134-148: Penyusunan payload update, hashing password kondisional, simpan ke DB, dan redirect
```php
        $updates = [
            'nama' => $request->nama,
            'email' => $request->email,
            'no_hp' => $request->no_hp,
        ];

        if ($request->filled('password')) {
            $updates['password'] = Hash::make($request->password);
        }

        $user->update($updates);

        return redirect()->route('admin.profile.edit')->with('success', 'Profil admin berhasil diperbarui!');
    }
}
```
- Arti: Memasukkan `nama`, `email`, dan `no_hp` ke array `$updates`, menambahkan `password` yang sudah di-hash hanya bila field `password` benar-benar diisi, menyimpan pembaruan ke model `$user`, lalu mengalihkan admin kembali ke `admin.profile.edit` dengan pesan sukses.
- Fungsi: Melakukan pembaruan eksplisit hanya pada kolom profil yang diizinkan (tanpa menyertakan `role` atau `require_password_change`) dan mencegah password lama ter-overwrite menjadi hash string kosong ketika admin hanya ingin mengganti nama atau nomor HP.
- Kegunaan: Menyelesaikan pembaruan data profil maupun penggantian password rutin dari halaman pengaturan akun admin.
- Manfaat & Dampak: Membangun array `$updates` secara eksplisit (bukan `$request->all()`) melindungi akun dari celah mass assignment pada kolom sensitif model `User`. Satu catatan keamanan untuk pengerasan di masa depan: method `update()` ini tidak meminta verifikasi `current_password` sebelum mengganti email atau password baru, sehingga keamanan sesi admin di browser yang sedang terbuka harus selalu dijaga (logout saat meninggalkan perangkat).

**Catatan Baris Kritis**
- Baris 19-21 & 33-35: Pengecekan `!$user->require_password_change` di kedua method force-change-password menjaga agar endpoint penggantian sandi paksa tidak bisa disalahgunakan setelah admin selesai melewati login perdana.
- Baris 52-56: Pengecekan `Hash::check` mencegah admin mempertahankan password default; perhatikan `->withInput()` di baris 55 yang sebaiknya menyaring field `password` agar tidak sempat masuk ke flash session.
- Baris 84-90 & 98-111: Sanitasi `no_hp` sebelum validasi menjaga keseragaman format `628...` sekaligus keakuratan pengecekan `unique`, sedangkan aturan `ends_with:@gmail.com` secara keras mengunci domain email admin ke `@gmail.com`.
- Baris 134-144: Perubahan email dan password di `update()` berjalan tanpa validasi `current_password`; jika kebutuhan keamanan ditingkatkan, tambahkan aturan `current_password` saat kolom `email` atau `password` berubah.
