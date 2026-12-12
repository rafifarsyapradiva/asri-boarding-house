# Bedah folder `app/` Asri Boarding House

Folder `app/` adalah mesin utama proyek Laravel 12 ini. Di dalamnya ada 172 file PHP yang tersebar di 17 subfolder tingkat atas, menangani urusan operasional kos dari halaman landing publik, booking kamar, pembayaran lewat Midtrans, penagihan bulanan otomatis, sampai obrolan tamu dan pelaporan keuangan.

Kalau kamu baru buka repo ini pertama kali, pola yang dipakai di sini sebenarnya cukup familiar: controller di `app/Http/Controllers` dibiarkan tipis untuk urusan HTTP, sementara logika bisnis beratnya (hitung harga, cegah double booking, bikin tagihan bulanan, integrasi Midtrans dan WhatsApp) ditaruh di `app/Services`. Efek samping seperti hapus cache, audit log, dan pengiriman notifikasi jalan di belakang lewat `Observers`, `Events`, `Listeners`, dan `Jobs`.

## Peta isi folder `app/`

Secara garis besar, seluruh 172 file di dalam `app/` terbagi ke struktur direktori berikut:

```text
app/
├── Console/Commands/                  (11 file) Cron penagihan, denda, reminder, dan bersih-bersih DB/log
├── Events/                            (11 file) Event domain: reservasi, tagihan, pembayaran, keluhan
├── Helpers/                           (1 file)  Normalisasi nomor HP Indonesia
├── Http/
│   ├── Controllers/                   (45 file) 4 root, 1 Public, 19 Admin, 5 Api, 11 Auth, 5 Penyewa
│   ├── Middleware/                    (5 file)  Guard role, profil, password awal, status aktif, signature Midtrans
│   ├── Requests/                      (15 file) 14 FormRequest (Admin, Auth, Penyewa, root) + 1 Trait sanitasi
│   └── View/Composers/                (1 file)  Injeksi konfigurasi konten ke layout Blade
├── Jobs/                              (9 file)  8 queued job notifikasi + 1 Trait konfigurasi queue
├── Listeners/                         (13 file) 11 listener, 1 audit subscriber, + 1 Trait stagger delay
├── Mail/                              (2 file)  Mailable tagihan bulanan dan email notifikasi generik
├── Models/                            (21 file) Representasi tabel Eloquent beserta relasi dan helper bisnis
├── Notifications/                     (3 file)  Template email reset password (base, admin, penyewa)
├── Observers/                         (5 file)  Invalidasi cache, sinkronisasi status kamar, dan audit trail
├── Policies/                          (4 file)  Otorisasi kepemilikan data (anti-IDOR)
├── Providers/                         (1 file)  Binding Dompdf, observer, rate limiter chat, dan view composer
├── Rules/                             (3 file)  Custom validation rule kamar dan embed Google Maps
├── Services/                          (17 file) 15 service inti + Auth/PortalRedirectResolver + Notifications/TemplateBuilder
├── Support/                           (1 file)  Parser mata uang, nomor HP, dan email
├── Traits/                            (2 file)  Session reservasi saat login dan helper sanitasi rupiah
└── View/Components/                   (2 file)  Komponen layout Blade untuk halaman aplikasi dan tamu
```

## `app/Models/` (21 file)

Lapisan model di sini lumayan pintar karena sebagian kalkulasi bisnis ringan (seperti hitung harga sewa, status terlambat tagihan, atau cek bentrok tanggal kamar) langsung menempel di model terkait. Empat model memakai `SoftDeletes` (`Kamar`, `Penyewa`, `Reservasi`, `User`) agar riwayat transaksi tidak ikut hilang saat data dihapus admin; relasi dari model lain ke empat tabel ini hampir semuanya pakai `->withTrashed()` supaya halaman detail dan laporan lama tetap bisa dibaca tanpa error null.

| File | Tabel | Tugas & fungsi utama |
| --- | --- | --- |
| `User.php` | `users` | Model autentikasi utama (`ROLE_ADMIN` dan `ROLE_PENYEWA`, memakai `Notifiable` dan `SoftDeletes`). Menampung relasi `penyewa`, `reservasi`, dan `chatMessages`, serta banyak helper status: `isProfileComplete()`, `isActiveTenant()`, `hasActiveReservations()`, `hasBookingInProgress()`, `getDashboardRouteName()`, dan `isDeletable()`. Meng-override `sendPasswordResetNotification()` agar admin dan penyewa dapat link reset ke portal masing-masing, serta punya `anonymizeAndDelete()` untuk mengacak `email`, `no_hp`, dan `nik` dengan suffix `_deleted_{timestamp}` sebelum soft-delete. Saat user di-soft-delete, hook `booted()` otomatis mengubah status `Penyewa` terkait menjadi `nonaktif`. Kolom `remember_token` sengaja dinonaktifkan (override return `null`). |
| `Kamar.php` | `kamar` | Master unit kamar (`SoftDeletes`). Relasi ke `fasilitas` (many-to-many), `penyewaAktif`, `penyewa`, `reservasi`, dan `reservasiAktif`. Menyimpan rumus dasar sewa lewat `kalkulasiHargaDasar()` (harian dibagi 30, mingguan dibagi 4, bulanan dikali durasi), `kalkulasiHargaSewa()` (sudah termasuk diskon dari `Setting`), `kalkulasiMinimalDp()` (default 30% dari `config('reservasi.dp_percentage')`), accessor `foto_url` dengan fallback gambar Unsplash di `config/reservasi.php`, dan `promo_packages` untuk 3 paket promo. |
| `Fasilitas.php` | `fasilitas` | Master fasilitas kamar (`$timestamps = false`). Terhubung many-to-many ke `Kamar` lewat tabel pivot `kamar_fasilitas`. Punya scope `aktif()` dan accessor `emoji` yang memetakan nama ikon (seperti `wifi`, `snowflake`, `bath`) menjadi emoji bawaan. |
| `Penyewa.php` | `penyewa` | Profil kontrak penghuni (`SoftDeletes`). Relasi ke `user`, `kamar`, `tagihan`, `keluhan`, dan `reservasi`. Method `hasActiveFullPayment()` dan `hasActiveCoveredContract()` dipakai oleh cron billing agar penyewa yang sudah bayar lunas di muka atau DP multi-bulan tidak ditagih ulang sebelum kontraknya habis. Punya accessor `is_overdue`, `is_full_payment`, dan `durasi_formatted`. |
| `Reservasi.php` | `reservasi` | Data pemesanan kamar dari calon penyewa (`SoftDeletes`). Relasi ke `user`, `kamar`, `dikonfirmasiOleh` (`User`), `penyewa`, `chatMessages`, dan `latestMessage` (alias `latestChatMessage`). Method statis `isKamarTerbooking()` dipakai di banyak tempat untuk mengecek bentrok tanggal terhadap reservasi aktif (`pending`, `dp`, `lunas`) maupun penyewa aktif. Hook `booted()` otomatis menghapus cache `reservasi_status_{id}` dan `reservasi_chat_closed_{id}` setiap kali record dibuat, diubah, atau dihapus. |
| `Tagihan.php` | `tagihan` | Tagihan bulanan, sisa DP, atau perpanjangan kontrak. Relasi ke `penyewa` dan `pembayaran`. Status asli di DB tidak selalu langsung diubah saat melewati jatuh tempo; accessor `computed_status` menghitung status `terlambat` secara dinamis jika raw status masih `pending` dan `tanggal_jatuh_tempo` sudah lewat. Juga menyediakan `banner_status` (info eskalasi 3 tahap keterlambatan di dashboard penyewa), `wa_confirmation_message`, `nominal_deposit`, `canBeConfirmedManually()`, dan `pembayaran_terkonfirmasi`. |
| `Pembayaran.php` | `pembayaran` | Catatan transaksi pembayaran yang menempel ke `Tagihan` (baik dari webhook Midtrans maupun konfirmasi tunai admin lewat `dikonfirmasiOleh`). Menyimpan `transaction_id`, `payment_type`, `bank`, `va_number`, `status_midtrans`, `signature_key`, dan mentahan `response_json` sebagai array. |
| `Keluhan.php` | `keluhan` | Laporan kendala atau kerusakan fasilitas dari penyewa aktif. Relasi `belongsTo` ke `Penyewa`. Accessor `kategori_label` merapikan format kategori dan `status_badge_class` mengatur warna badge di UI. |
| `ChatMessage.php` | `chat_messages` | Pesan obrolan di dalam ruang chat reservasi antara calon penyewa dan admin (`$timestamps = false`, hanya `created_at`). Relasi ke `Reservasi` dan `sender` (`User`). |
| `GuestChatThread.php` | `guest_chat_threads` | Sesi live chat publik untuk pengunjung tanpa akun. Menyimpan hash SHA-256 `session_token`, `name`, `no_hp`, dan `status` (`active`/`closed`). Relasi `messages` dan `latestMessage` ke `GuestChatMessage`. |
| `GuestChatMessage.php` | `guest_chat_messages` | Isi tiap pesan pada live chat publik. Relasi ke `thread` (`GuestChatThread`) dan `sender` (`User` bila pengirimnya admin). |
| `Pengeluaran.php` | `pengeluaran` | Catatan biaya operasional, utilitas, perawatan, atau pengembalian deposit saat checkout. Tanpa relasi ke model lain; cast `nominal` ke `decimal:2` dan `tanggal_pengeluaran` ke `date`. |
| `Pengumuman.php` | `pengumuman` | Pengumuman singkat yang diposting admin agar tampil di dashboard portal penyewa. |
| `Peraturan.php` | `peraturan` | Daftar tata tertib kos. Accessor `badge_color_class` memetakan 9 pilihan ikon ke warna Tailwind dan `ikon_label` memformat nama ikon untuk tampilan. |
| `Faq.php` | `faqs` | Daftar pertanyaan umum di landing page. Punya scope `aktif()` yang memfilter `is_active = true` terurut naik berdasarkan `urutan`. |
| `Gallery.php` | `galleries` | Foto galeri kos di landing page. Scope `aktif()` mengurutkan berdasarkan `urutan`, sedangkan accessor `foto_url` membedakan antara URL eksternal (`http`/`https`) dan file unggahan lokal di `storage/`. |
| `CustomerReview.php` | `customer_reviews` | Testimoni pelanggan untuk landing page. Accessor `foto_url` memanggil `Storage::url()`, `initials` mengambil huruf depan nama untuk avatar fallback, dan `pekerjaan_formatted` memberi default `Penyewa Kost`. |
| `Setting.php` | `settings` | Penyimpanan key-value CMS landing page, kontak, rekening, dan 3 paket promo (PK string non-increment `key`). `Setting::get()` memakai cache dua lapis: memori per request (`$requestCache`) dan Laravel Cache 24 jam (`setting:{key}`), lalu fallback ke `config/settings.php`. Juga menyediakan `getDiscountForDuration()`, `formatWhatsapp()`, dan wrapper `sanitizeGoogleMapsEmbed()`. |
| `LogNotifikasi.php` | `log_notifikasi` | Riwayat audit pengiriman WA dan Email (`$timestamps = false`). Relasi ke `Penyewa` dan `Tagihan`. Punya `toModalPayload()` untuk merakit data modal detail di halaman admin serta accessor format waktu dan nama event. |
| `NotifikasiKhusus.php` | `notifikasi_khusus` | Log aktivitas internal (audit trail) dari sumber `reservasi`, `tagihan`, `keluhan`, dan `admin`. Static helper `NotifikasiKhusus::log()` dipanggil oleh observer dan subscriber untuk merekam perubahan data beserta `data_detail` JSON. |
| `WhatsappClick.php` | `whatsapp_clicks` | Pelacak klik tombol WhatsApp dari pengunjung landing page (`source`, `kamar_id`, `ip_address`, `user_agent`) untuk analitik di dashboard admin. Relasi opsional `belongsTo` ke `Kamar`. |

## `app/Observers/` (5 file)

Semua observer didaftarkan secara eksplisit di `AppServiceProvider::registerObservers()`. Tugas utamanya cuma tiga: menghapus cache biar tampilan publik nggak basi, menjaga status kamar tetap sinkron, dan mencatat perubahan ke tabel audit `NotifikasiKhusus`. Tidak ada satu pun observer yang menghapus file fisik di storage; penghapusan foto tetap diurus controller masing-masing.

| File | Model | Event & efek sampingnya |
| --- | --- | --- |
| `FasilitasObserver.php` | `Fasilitas` | Mendengarkan `saved` dan `deleted`, lalu menghapus cache `fasilitas_aktif_landing` dan `kamar_aktif_landing`. |
| `KamarObserver.php` | `Kamar` | Mendengarkan `created`, `updated`, `deleted`, `restored`, dan `forceDeleted`. Pada kelima event, cache `kamar_aktif_landing` dan `fasilitas_all` dihapus, lalu perubahan dicatat ke `NotifikasiKhusus` (membedakan antara update status kamar vs update atribut lain). |
| `PengeluaranObserver.php` | `Pengeluaran` | Mendengarkan `created` dan `deleted` untuk mencatat log `pengeluaran_dicatat` dan `pengeluaran_dihapus` ke `NotifikasiKhusus` dengan format Rupiah. |
| `PenyewaObserver.php` | `Penyewa` | Pada `creating`, otomatis menghitung `tanggal_keluar_seharusnya` dari `tanggal_masuk` ditambah `durasi_sewa_default` (default 12 bulan) jika belum diisi. Pada `created` dan saat `updated` kembali menjadi `aktif`, status `Kamar` terkait diubah ke `terisi` (yang otomatis memicu `KamarObserver`). Pada `updating` menjadi `nonaktif`, otomatis mengisi `tanggal_keluar` dengan tanggal hari ini, lalu pada `updated` menulis log `penyewa_checkout` ke `NotifikasiKhusus`. |
| `SettingObserver.php` | `Setting` | Pada `saved` dan `deleted`, menghapus cache `setting:{key}` dan memanggil `LayoutSettingComposer::resetCache()`. Khusus `saved`, mencatat audit `pengaturan_konten_diubah` ke `NotifikasiKhusus`. |

## `app/Services/` (17 file)

Di sinilah logika inti aplikasi tinggal. Ada 15 service di root folder `app/Services/` ditambah dua subfolder kecil untuk auth redirect dan template pesan. Tidak satu pun service di sini menyentuh `Cache` atau `Storage` secara langsung; urusan database transaksional, integrasi API luar, dan perhitungan bisnis dipusatkan di sini.

| File | Dependensi utama | Tugas & fungsi utama |
| --- | --- | --- |
| `AdminPenyewaService.php` | `BillingService` | Dipakai `Admin\PenyewaController` untuk menyusun query pencarian/filter penyewa (`getPenyewaQuery()`) dan registrasi penyewa manual (`registerPenyewa()`). Di dalam transaksi DB, service ini mengunci baris `Kamar` dengan `lockForUpdate()`, membuat `User` baru dengan password default nomor HP (`require_password_change = true`), membuat `Penyewa`, menyuntikkan tagihan awal lunas lewat `BillingService::injectManualPenyewaLunas()`, lalu men-dispatch `KirimWelcomeMessageJob` setelah transaksi selesai. |
| `BillingService.php` | Model `Penyewa`, `Tagihan`, `Pembayaran`, `Reservasi` | Mesin penagihan utama. `generateTagihanBulanan()` berjalan per batch 100 (`chunkById`) pada tanggal 1 untuk penyewa aktif bulanan yang tidak sedang tercakup kontrak penuh/multi-bulan, lalu memicu `TagihanDibuat`. `prosesKeterlambatan()` mengecek tagihan lewat tanggal 10 dengan `lockForUpdate()`: jika masih bulan periode berjalan, status jadi `terlambat` dan memicu `ReminderPenyewa`; kalau sudah ganti bulan dan belum kena denda, dikenakan denda flat 5% (`DENDA_RATE = 0.05`) dan memicu `DendaDikenakan`. Menyediakan juga `terapkanDendaDirect()`, `injectSisaDp()`, `injectLunasPenuh()`, `injectManualPenyewaLunas()`, dan `perpanjangKontrakManual()` khusus sewa harian/mingguan. |
| `ReservasiService.php` | Model `Kamar`, `Reservasi`, `Setting`, `Penyewa` | Menghitung rincian harga sewa (`hitungHarga()`), mengecek bentrok jadwal kamar (`cekDoubleBooking()`), membuat reservasi baru secara atomik (`buatReservasi()`), dan membatalkannya (`batalkanReservasi()`). Saat `buatReservasi()`, baris `Kamar` dan query `Reservasi` dikunci pakai `lockForUpdate()`, harga dihitung ulang di sisi server agar tidak bisa dimanipulasi dari form, `order_id` dibuat (`RSV-{userId}-{time}-{rand}`), lalu memicu event `ReservasiDibuat`. |
| `TransisiPenyewaService.php` | `BillingService` | Mengubah `Reservasi` yang sudah dibayar (`dp` atau `lunas`) menjadi `Penyewa` aktif saat admin klik konfirmasi. Kalau user sebelumnya pernah jadi penyewa (bahkan yang sudah di-soft-delete), record lamanya dipulihkan dan NIK-nya dibersihkan dari suffix `_deleted_`. Setelah itu, service memanggil `injectSisaDp()` atau `injectLunasPenuh()`, menandai reservasi sebagai `dikonfirmasi`, dan memicu `ReservasiDikonfirmasi` setelah transaksi commit. |
| `TagihanService.php` | Model `Tagihan`, `Pembayaran` | Membantu `Admin\TagihanController` untuk menampilkan daftar tagihan berfilter/paginasi (`getFilteredPaginatedTagihan()`) dan mencatat konfirmasi pembayaran tunai (`confirmCashPayment()`). Pembayaran cash dicatat dalam transaksi DB dengan ID `CASH-{id}-{time}`, mengubah tagihan menjadi `lunas`, lalu memicu `PembayaranCashDikonfirmasi`. |
| `DashboardAnalyticsService.php` | Model `Kamar`, `Tagihan`, `Pembayaran`, `Reservasi`, `Pengeluaran`, `WhatsappClick` | Merakit semua metrik dashboard admin (`getDashboardMetrics()`): okupansi kamar, total pemasukan bulan berjalan (gabungan pembayaran lunas + DP/lunas reservasi), total pengeluaran, laba bersih, breakdown keterlambatan tagihan (pending, 1 bulan, 2 bulan, 3+ bulan), pelacakan klik WA, serta grafik keuangan 12 bulan terakhir. Kuerinya punya cabang SQL untuk MySQL (`YEAR`/`MONTH`) dan SQLite (`strftime`) agar unit test SQLite tetap jalan. |
| `MidtransService.php` | Model `Tagihan`, `Reservasi`, `Http` | Menembak langsung Midtrans Snap API v1 (`POST /snap/v1/transactions`) via HTTP Basic Auth memakai `config('midtrans.server_key')` tanpa SDK PHP tambahan. `createSnapToken()` membuat token pembayaran tagihan dengan rekonsiliasi nominal `item_details` dan batas expiry mentok akhir bulan; `createSnapTokenReservasi()` membuat token untuk DP atau pelunasan reservasi dan menyimpan `order_id` + `snap_token` ke DB. Header `X-Override-Notification` ikut dikirim supaya webhook diarahkan ke endpoint callback yang tepat. |
| `FonnteService.php` | `PhoneNumberHelper`, `Http` | Gateway WhatsApp ke `POST https://api.fonnte.com/send` menggunakan token di `config('fonnte.token')`. Menormalisasi nomor tujuan ke format `62...`, memasang timeout ketat (`timeout(5)`, `connectTimeout(3)`), serta mengirim parameter `delay: '2'` ke sisi Fonnte. Jika dijalankan di lokal dengan token kosong atau placeholder `'fonnte-token'`, otomatis masuk mode dry-run (hanya log payload dan return `true`). |
| `NotifikasiService.php` | `FonnteService`, `NotificationTemplateBuilder`, `Mail` | Pusat orkestrasi seluruh pengiriman WA dan Email plus pencatatan audit ke `LogNotifikasi`. Menangani notifikasi tagihan baru, welcome penyewa, keluhan dibuat/ditanggapi, transisi aktif, pembayaran berhasil, reminder jatuh tempo (termasuk eskalasi WA ke wali saat `bulan_keterlambatan > 1`), broadcast admin, retry log gagal (`kirimUlangNotifikasi()`), dan reminder habis kontrak H-14/H-7 (`prosesReminderHabisKontrak()`). Menerapkan pengecekan anti-duplikasi terhadap baris `LogNotifikasi` yang sudah berstatus `sukses`. |
| `Notifications/NotificationTemplateBuilder.php` | Model `Tagihan`, `Penyewa`, `Pembayaran`, `Reservasi` | Builder terpusat yang menghasilkan 10 template teks WhatsApp (tagihan baru, pembayaran sukses, reminder kontrak, reminder jatuh tempo, notifikasi wali, denda, welcome penyewa, reservasi dibuat, reservasi dibayar, reservasi dikonfirmasi) lengkap dengan tautan dari `config('app.url')`. |
| `PdfGeneratorInterface.php` | - | Interface kontrak `generate($view, $data, $paper, $orientation): string` agar controller tidak terikat langsung ke pustaka PDF tertentu. |
| `DompdfGenerator.php` | `Dompdf\Dompdf` | Implementasi `PdfGeneratorInterface` yang didaftarkan sebagai singleton di `AppServiceProvider`. Merender view Blade ke HTML lalu mengembalikan raw binary PDF lewat Dompdf dengan pengaturan default (remote URL nonaktif). |
| `AuthRedirectService.php` | Model `User`, `Reservasi` | Menentukan tujuan redirect pasca login atau register calon penyewa (`resolvePostAuthRedirect()`): cek kelengkapan `no_hp` dulu, lalu `url.intended` yang aman (disaring dari `/admin` dan rute `/penyewa` terkunci), lalu dashboard penyewa aktif, lalu dashboard reservasi, dan terakhir `landing.index`. |
| `Auth/PortalRedirectResolver.php` | `AuthFactory`, `User` | Dipanggil langsung dari `bootstrap/app.php` untuk `redirectGuestsTo` dan `redirectUsersTo`. Memastikan tamu yang nyasar ke rute terproteksi dilempar ke halaman login portal yang pas (`admin.login`, `penyewa.login`, atau `reservasi.login`). Kalau user yang sudah login mencoba buka halaman login portal lain yang tidak cocok dengan role/statusnya, resolver langsung memaksa logout dan meregenerasi sesi. |
| `PenyewaAuthService.php` | `PhoneNumberHelper`, `Hash` | Menangani fallback login penyewa yang masih pakai password awal berupa nomor HP. Kalau admin dulu mendaftarkan nomornya sebagai `62812...` tapi si penyewa mengetik `0812...` sebagai password, service ini mengecek kecocokan hash terhadap variasi format nomor HP tersebut (hanya aktif jika `require_password_change` masih `true` atau hash DB terbukti cocok dengan variasi nomor HP-nya). |
| `SanitizerService.php` | `DOMDocument` | Mem-parsing HTML embed Google Maps agar atribut `<iframe>` dibatasi pada daftar aman (`src`, `width`, `height`, `style`, `class`, `allowfullscreen`, `loading`, `referrerpolicy`, `title`) dan dipaksa tampil responsif `width="100%" height="100%" loading="lazy"`. |
| `CalendarStyleHelper.php` | - | Helper statis murni yang menerjemahkan tipe event kalender (`survey`, `check-in`, `check-out`, `tagihan`) dan tingkat keterlambatan menjadi class warna Tailwind CSS untuk FullCalendar di panel admin. |

## `app/Console/Commands/` (11 file)

Sembilan dari sebelas command di sini dijadwalkan rutin di `routes/console.php` dengan zona waktu `Asia/Jakarta` dan flag `withoutOverlapping()->runInBackground()`. Satu command bersifat utilitas CLI manual (`abh:check-status`), dan satu lagi merupakan alias lama yang sudah deprecated.

| File | Signature | Jadwal | Tugas & fungsi utama |
| --- | --- | --- | --- |
| `GenerateBulananTagihan.php` | `tagihan:generate-bulanan {--force}` | Tanggal 1, 00:05 | Memanggil `BillingService::generateTagihanBulanan()`. Punya pengaman yang menolak jalan jika hari ini bukan tanggal 1 kecuali dipaksa dengan flag `--force`. |
| `ProsesKeterlambatanTagihan.php` | `tagihan:proses-keterlambatan` | Harian, 01:00 | Implementasi aktif utama yang memanggil `BillingService::prosesKeterlambatan()` untuk mengirim reminder jatuh tempo dan menerapkan denda 5% bagi tagihan yang melewati bulan periode. |
| `ProsesKeterlambatanCommand.php` | `abh:proses-keterlambatan` | Tidak dijadwalkan | Wrapper deprecated demi kompatibilitas ke belakang. Isinya hanya menampilkan warning di terminal lalu meneruskan eksekusi ke `tagihan:proses-keterlambatan`. |
| `ReminderHabisKontrakCommand.php` | `kontrak:reminder-habis` | Harian, 08:00 | Memanggil `NotifikasiService::prosesReminderHabisKontrak()` untuk mengirim pengingat WA dan Email ke penyewa aktif yang masa sewanya tinggal 14 hari atau 7 hari lagi. |
| `CancelExpiredReservations.php` | `reservasi:cancel-expired` | Setiap jam | Mengubah status `Reservasi` yang masih `pending` dan umurnya lewat batas `config('reservasi.expire_hours', 24)` menjadi `batal` per batch 100 baris. Memakai `$reservasi->update()` agar hook invalidasi cache pada model tetap berjalan. |
| `ClearOldNotificationLogs.php` | `log-notifikasi:clear` | Harian, 02:00 | Menghapus permanen baris `LogNotifikasi` yang lebih tua dari 90 hari agar tabel log tidak membengkak. |
| `PruneClosedGuestChats.php` | `chat-guest:prune` | Harian, 03:00 | Menghapus `GuestChatThread` berstatus `closed` yang sudah tidak diperbarui selama 90 hari. |
| `DatabaseSessionCleanup.php` | `session:cleanup` | Harian, 01:30 | Menghapus baris session kadaluarsa di tabel `sessions` bila `session.driver` memakai `database`. |
| `TruncateLogFile.php` | `log:truncate {filename=laravel.log}` | Mingguan | Mengosongkan isi file log di `storage/logs` tanpa menghapus file fisiknya. Dilengkapi `basename()` dan verifikasi `realpath()` untuk mencegah path traversal. |
| `AbhPurgeTrash.php` | `abh:purge-trash {--days=90}` | Bulanan | Membersihkan permanen (`forceDelete`) data soft-deleted yang usianya melewati batas retensi dalam transaksi DB per 100 record, berurutan dari `Reservasi` (+ chat), `Penyewa` (yang tidak punya tagihan, + log notifikasi), `User` (tanpa penyewa/reservasi), sampai `Kamar` (tanpa penyewa/reservasi, + detach fasilitas). |
| `CheckSystemHealthCommand.php` | `abh:check-status` | Manual CLI | Alat diagnostik di terminal untuk mengecek status config/route cache, menghitung jumlah file Blade terkompilasi, dan menguji bahwa rute ekspor `/admin/penyewa/export-pdf` serta `export-csv` tidak ketabrak wildcard resource. |

## `app/Events/`, `app/Policies/`, `app/Providers/`, `app/Rules/`, `app/Helpers/`, `app/Support/`, `app/Traits/`

Tujuh folder penopang berikut jumlah filenya sedikit, tapi hampir semua alur besar di proyek ini bergantung ke sini.

### `app/Events/` (11 file)

Semua class event memakai `declare(strict_types=1);`, trait `Dispatchable` dan `SerializesModels`, serta properti `public readonly`.

| File | Payload | Dipicu saat |
| --- | --- | --- |
| `ReservasiDibuat.php` | `Reservasi $reservasi` | Calon penyewa berhasil membuat booking baru di `ReservasiService::buatReservasi()`. |
| `ReservasiDibayar.php` | `Reservasi $reservasi` | Pembayaran DP atau full payment reservasi dikonfirmasi lewat `MidtransReservasiCallbackController` atau fallback sync di `Penyewa\ReservasiController`. |
| `ReservasiDikonfirmasi.php` | `Reservasi $reservasi`, `?Penyewa $penyewa = null` | Admin mengonfirmasi reservasi menjadi penyewa aktif lewat `TransisiPenyewaService::transisi()`. Punya helper `getPenyewa()`. |
| `TagihanDibuat.php` | `Tagihan $tagihan` | Tagihan baru dibuat di `BillingService` (cron bulanan, sisa DP 70%, atau perpanjangan manual harian/mingguan). |
| `PembayaranBerhasil.php` | `Pembayaran $pembayaran` | Tagihan lunas lewat `MidtransCallbackController` atau `BillingService::injectLunasPenuh()`. |
| `PembayaranCashDikonfirmasi.php` | `Pembayaran $pembayaran` | Admin mengonfirmasi pembayaran tunai di `TagihanService::confirmCashPayment()` atau registrasi penyewa manual di `BillingService::injectManualPenyewaLunas()`. |
| `ReminderPenyewa.php` | `Tagihan $tagihan` | Tagihan melewati jatuh tempo tanggal 10 namun masih dalam bulan periode berjalan (masa tenggang tanpa denda) atau sudah pernah kena denda sebelumnya di `BillingService::prosesKeterlambatan()`. |
| `DendaDikenakan.php` | `Tagihan $tagihan` | Denda 5% pertama kali dikenakan pada tagihan yang melewati bulan periode (`prosesKeterlambatan()` atau `terapkanDendaDirect()`). |
| `NotifikasiWali.php` | `Tagihan $tagihan` | Dirancang untuk memicu notifikasi ke wali/orang tua; namun pada kode saat ini event ini belum pernah di-dispatch dari mana pun karena eskalasi wali dijalankan langsung di dalam `NotifikasiService::kirimReminderJatuhTempo()`. |
| `KeluhanDibuat.php` | `Keluhan $keluhan` | Penyewa mengirim laporan keluhan baru di `Penyewa\KeluhanController::store()`. |
| `KeluhanDitanggapi.php` | `Keluhan $keluhan` | Admin memberi tanggapan atau mengubah status keluhan di `Admin\KeluhanController::update()`. |

### `app/Policies/` (4 file)

Seluruh policy otomatis dikenali oleh Laravel 12 auto-discovery tanpa registrasi manual. Keempatnya bertugas menjaga agar penyewa tidak bisa mengintip, membayar, atau membatalkan data milik penyewa lain.

| File | Method otorisasi | Aturan akses |
| --- | --- | --- |
| `ReservasiPolicy.php` | `view`, `chat`, `pay`, `update` | Admin dan pemilik reservasi (`$user->id === $reservasi->user_id`) boleh `view` dan `chat`; aksi `pay` dan `update` (batal) hanya untuk pemilik reservasi. |
| `TagihanPolicy.php` | `view`, `pay` | Admin dan pemilik tagihan (`$tagihan->penyewa?->user_id === $user->id`) boleh `view`; aksi `pay` khusus pemilik tagihan. |
| `PembayaranPolicy.php` | `downloadNota` | Admin atau penyewa yang `tagihan->penyewa_id`-nya cocok dengan `$user->penyewa?->id`. |
| `KeluhanPolicy.php` | `view` | Admin atau penyewa pemilik keluhan (`$keluhan->penyewa?->user_id === $user->id`). |

### `app/Providers/` (1 file), `app/Rules/` (3 file), `app/Helpers/` (1 file), `app/Support/` (1 file), `app/Traits/` (2 file)

| Folder & File | Tugas & fungsi utama |
| --- | --- |
| `Providers/AppServiceProvider.php` | Mendaftarkan binding singleton `PdfGeneratorInterface` ke `DompdfGenerator`, menempelkan 5 model observer, mendefinisikan rate limiter `guest_chat_limiter` (bebas limit untuk admin; 30 request/menit berbasis SHA-256 token atau IP untuk tamu), dan memasang `LayoutSettingComposer` pada 9 pola view layout dan portal. |
| `Rules/KamarTersediaRule.php` | Validasi ketersediaan kamar saat admin menambah atau mengedit penyewa. Mengizinkan kamar tetap sama saat mengedit penyewa aktif, tetapi menolak jika mencoba mengaktifkan kembali penyewa nonaktif ke kamar yang sudah tidak `tersedia` atau memindahkannya ke kamar terisi/maintenance. |
| `Rules/TanpaPenyewaAktifLainRule.php` | Mencegah satu kamar memiliki dua penyewa berstatus `aktif` sekaligus saat admin mengubah status penyewa. |
| `Rules/ValidGoogleMapsEmbed.php` | Validasi ketat embed iframe Google Maps di pengaturan konten admin. Mem-parsing markup memakai `DOMDocument` dan `DOMXPath`, menolak tag selain struktur dasar + tepat satu `<iframe>`, melarang komentar HTML, melarang teks di luar iframe, membatasi atribut ke allowlist, dan mewajibkan `src` memakai HTTPS ke domain `google.com` atau `google.co.id` dengan path `/maps/...`. |
| `Helpers/PhoneNumberHelper.php` | Menyediakan `formatInternational()` untuk menormalisasi nomor HP ke `62...` (valid 10 sampai 15 digit) dan `getPhoneVariations()` untuk menghasilkan varian `08...` dan `628...` (dipakai `FonnteService` dan `PenyewaAuthService`). |
| `Support/Sanitizer.php` | Utilitas pembersih statis untuk tiga jenis input: `currency()` (mengurai format rupiah Indonesia maupun internasional seperti `Rp 1.500.000,50` atau `(500.000)` menjadi float), `phoneNumber()` (menormalisasi ke `628xxx`), dan `email()` (trim + lowercase). |
| `Traits/HandlesReservationSession.php` | Dipakai `ReservasiAuthController` dan `SocialiteController` untuk menyimpan pilihan `tipe_sewa`, `durasi`, dan `url.intended` ke session sebelum user login/register. Dilengkapi pengecekan host dan port secara ketat (`shouldSaveIntendedUrl()`) untuk mencegah celah open redirect serta daftar hitam rute auth agar tidak terjadi redirect loop. |
| `Traits/SanitizesCurrency.php` | Wrapper tipis di atas `Sanitizer::currency()` yang menyediakan `sanitizeCurrency()` dan `sanitizeCurrencyFields()` untuk FormRequest dan `Admin\PenyewaController`. |

## `app/Http/` (66 file)

Folder `app/Http/` menampung hampir 40% isi `app/`. Di sini semua request masuk disaring lewat middleware, divalidasi lewat FormRequest, lalu diarahkan ke controller yang sesuai portalnya.

### `app/Http/Controllers/` (45 file)

#### Root & public controllers (5 file)

| File | Tugas & fungsi utama |
| --- | --- |
| `Controller.php` | Abstract base controller yang membawa trait `AuthorizesRequests` sehingga semua controller turunannya bisa memanggil `$this->authorize()`. |
| `DashboardRedirectController.php` | Rute `/dashboard` universal; mengecek user yang login lalu mengalihkannya sesuai hasil `$user->getDashboardRouteName()` (admin, penyewa aktif, calon penyewa, atau landing). |
| `ProfileCompletionController.php` | Form lengkapi data wajib (`no_hp`, `nik`, `nama_wali`, `no_wali`) setelah registrasi atau Google OAuth (`auth.complete-profile`). Menyimpan update ke `users` sekaligus menyinkronkannya ke `penyewa` dalam `DB::transaction()`, lalu mengembalikan user ke `url.intended` beserta query `tipe_sewa` dan `durasi` dari session (dengan filter agar tidak mengarah ke `/admin`). |
| `ProfileController.php` | Pengelolaan akun mandiri (`edit`, `update`, `destroy`). Merender `penyewa.kelola-akun` untuk penyewa atau `profile.edit` untuk akun lain, menyinkronkan perubahan ke `Penyewa` di dalam transaksi DB, dan saat hapus akun memverifikasi `current_password`, mengecek `$user->isDeletable()`, lalu memanggil `anonymizeAndDelete()` dan memutus sesi. |
| `Public/LandingController.php` | Menyajikan 9 halaman publik (`landing.index`, `fasilitas`, `kamar-list`, `cara-booking`, `testimoni`, `show`, `tentang-kami`, `faq`, `galeri`) ditambah 3 endpoint AJAX: simulasi `hitungHarga()` via `ReservasiService`, `cekKetersediaan()` lewat `CekKetersediaanRequest`, dan `trackWhatsappClick()` untuk mencatat `WhatsappClick`. Memakai cache 1 jam (`kamar_aktif_landing` dan `fasilitas_aktif_landing`) dan merekam `url.intended` saat tamu membuka detail kamar. |

#### Admin controllers (19 file di `Http/Controllers/Admin/`)

| File | Dependensi utama | Tugas & fungsi utama |
| --- | --- | --- |
| `DashboardController.php` | `DashboardAnalyticsService` | Thin controller untuk `/admin/dashboard`; mengambil paket metrik dari `DashboardAnalyticsService::getDashboardMetrics()` dan meneruskannya ke `admin.dashboard`. |
| `AdminCalendarController.php` | `CalendarStyleHelper` | Menyajikan kalender operasional (`admin.calendar.index`) dan endpoint JSON `getEvents()` untuk FullCalendar yang menggabungkan jadwal survei, check-in, check-out, dan jatuh tempo tagihan terurut berdasarkan prioritas. |
| `KamarController.php` | `StoreKamarRequest`, `UpdateKamarRequest` | CRUD kamar, grid per lantai, statistik okupansi single-query, ubah status manual (`updateStatus()`), dan pemulihan soft-delete (`restore()`). Operasi simpan/ubah/hapus dibungkus `DB::transaction()` (termasuk sync `fasilitas` dan penambahan suffix `_deleted_{timestamp}` pada `nomor_kamar`), menolak hapus jika kamar punya `penyewaAktif`/`reservasiAktif`, menyimpan foto ke `storage/app/public/kamar`, dan menghapus cache `fasilitas_all`. |
| `FasilitasController.php` | Model `Fasilitas`, `Kamar` | CRUD master fasilitas yang bisa melayani form HTML biasa maupun request JSON/AJAX, plus endpoint `listHtml()` untuk me-render ulang checkbox fasilitas di form kamar. Menolak hapus jika masih dipakai kamar, dan menghapus cache `fasilitas_all` serta `fasilitas_aktif_landing`. |
| `PenyewaController.php` | `AdminPenyewaService`, `BillingService`, `PdfGeneratorInterface`, `StorePenyewaRequest`, `UpdatePenyewaRequest` | Mengelola seluruh siklus hidup penyewa: daftar, registrasi manual via `AdminPenyewaService`, detail, edit dan pindah kamar (memakai `lockForUpdate()` dengan ID kamar terurut demi menghindari deadlock), soft-delete (menolak jika masih ada tagihan belum lunas, menambahkan suffix `_deleted_` ke NIK/email/HP), `restore()`, `perpanjang()` kontrak harian/mingguan lewat `BillingService`, ekspor PDF (`pdf.laporan-penyewa`) dan CSV streaming (`cursor()`), serta alur checkout (`checkoutForm()`, `processCheckout()`) dengan rekonsiliasi potongan deposit, upload bukti nota kerusakan, dan pencatatan `Pengeluaran`. |
| `ReservasiController.php` | `TransisiPenyewaService`, `KonfirmasiReservasiRequest` | Mengelola reservasi masuk: daftar (termasuk terhapus), detail beserta riwayat chat, `konfirmasi()` (mengunci baris `Kamar` dulu di dalam `DB::transaction()` sebelum memanggil `TransisiPenyewaService::transisi()`), `batal()`, `destroy()` (hard-delete beserta chat jika sudah `batal`, atau soft-delete dengan suffix `_deleted_` pada `order_id`), dan `restore()`. |
| `TagihanController.php` | `TagihanService`, `KonfirmasiCashRequest` | Daftar tagihan terfilter, halaman detail, konfirmasi pembayaran tunai lewat `TagihanService::confirmCashPayment()` (dengan guard `canBeConfirmedManually()`), dan `cetakNota()` yang merender view `nota.cetak` untuk konversi PDF di sisi browser (`html2pdf.js`). |
| `PengeluaranController.php` | `StorePengeluaranRequest`, `UpdatePengeluaranRequest` | CRUD biaya operasional kos dengan upload `bukti_nota` ke disk `public/nota_pengeluaran`, ekspor CSV (`laporan-pengeluaran.csv`), dan ekspor PDF (`pdf.laporan-pengeluaran`). Khusus di sini, PDF dibuat dengan `new \Dompdf\Dompdf()` langsung, belum lewat `PdfGeneratorInterface`. |
| `LaporanController.php` | `PdfGeneratorInterface` | Menyajikan laporan arus kas gabungan (`Tagihan` lunas + `Reservasi` DP/lunas melawan `Pengeluaran`) di `admin.laporan.index`, ekspor PDF landscape via `PdfGeneratorInterface` (`pdf.laporan-keuangan`), dan ekspor CSV (`laporan-keuangan.csv`). |
| `KeluhanController.php` | Model `Keluhan`, Event `KeluhanDitanggapi` | Daftar keluhan penyewa berfilter, halaman detail, dan `update()` tanggapan/status (`diproses` atau `selesai`, otomatis mengisi `tanggal_selesai`) lalu memicu `KeluhanDitanggapi`. |
| `GuestChatController.php` | `GuestChatThread`, `GuestChatMessage` | Panel live chat admin untuk membalas pengunjung anonim: `index()`, daftar thread, polling pesan baru (`?after=<id>`), `sendMessage()`, `closeThread()` (menyisipkan pesan sentinel `___CHAT_CLOSED___` dan men-seed cache 8 detik), serta `destroy()`. Mutasi thread memakai `DB::transaction()` + `lockForUpdate()`. |
| `NotifikasiController.php` | `NotifikasiService`, `KirimNotifikasiKustomJob` | Menampilkan log audit pengiriman dan daftar pengumuman (`admin.notifikasi.index`), mengirim broadcast manual ke WA/Email/Web (Job WA & Email di-delay bertahap +2 detik per target), `retry()` log yang gagal lewat `NotifikasiService::kirimUlangNotifikasi()`, serta menghapus pengumuman. |
| `NotifikasiKhususController.php` | Model `NotifikasiKhusus` | Menampilkan log audit internal berdasarkan whitelist sumber (`reservasi`, `tagihan`, `admin`), menghapus satu baris (`destroy()`), atau mengosongkan tabel lewat `clearAll()` (`truncate()`). |
| `SettingController.php` | Model `Setting`, `ValidGoogleMapsEmbed` | Pengaturan CMS landing page (`admin.settings.index`): logo, hero + upload `hero_image` ke `public/settings`, alamat, nomor WA, rekening bank, 3 paket promo, Tentang Kami, serta embed Google Maps yang divalidasi `ValidGoogleMapsEmbed` dan dibersihkan lewat `Setting::sanitizeGoogleMapsEmbed()`. |
| `CustomerReviewController.php` | Model `CustomerReview` | CRUD testimoni pelanggan untuk landing page dengan upload dan pembersihan foto di disk `public/reviews`. |
| `FaqController.php` | Model `Faq` | CRUD item FAQ beserta urutan tampil dan status aktifnya. |
| `GalleryController.php` | Model `Gallery` | CRUD galeri foto kos; mendukung upload file ke disk `public/galleries` maupun input URL gambar eksternal (`http`/`https`). |
| `PeraturanController.php` | Model `Peraturan` | CRUD tata tertib kos dengan pilihan whitelist 9 ikon dan urutan tampil. |
| `ProfileController.php` | Model `User` | Halaman wajib ganti password login pertama admin (`showForceChangePassword()`, `updateForcePassword()` yang menolak password sama dengan password lama lalu mereset `require_password_change = false`) serta edit profil admin (mewajibkan email `@gmail.com` dan menormalisasi `no_hp` ke `628...`). |

#### Auth controllers (11 file di `Http/Controllers/Auth/`)

Aplikasi ini sengaja memecah pintu masuk autentikasi menjadi tiga portal (Admin, Penyewa Aktif, dan Reservasi/Calon Penyewa) ditambah Google OAuth.

| File | Tugas & fungsi utama |
| --- | --- |
| `AdminLoginController.php` | Login dan logout khusus admin (`/admin/login`). Memaksa `$credentials['role'] = 'admin'` di `Auth::attempt()`, meregenerasi session, dan membatasi redirect `url.intended` hanya ke rute yang mengandung `/admin`. |
| `AdminPasswordResetController.php` | Lupa dan reset password khusus admin (`/admin/forgot-password`, `/admin/reset-password`). Memverifikasi `role === 'admin'` pada tahap kirim link maupun simpan password baru, sekaligus mematikan flag `require_password_change`. |
| `PenyewaLoginController.php` | Login dan logout khusus penyewa yang sudah aktif (`/penyewa/login`). Menerima email atau nomor HP (dinormalisasi ke varian `0...`, `62...`, `+62...`), mengecek `role === 'penyewa'` dan `penyewa->status === 'aktif'` sebelum `Auth::attempt()`, lalu memakai `PenyewaAuthService::attemptInitialPasswordFallback()` bila masih memakai password awal nomor HP. |
| `PenyewaPasswordResetController.php` | Lupa dan reset password bersama untuk portal `/penyewa/*` dan `/forgot-password` (reservasi). Memilih view dan tujuan redirect secara dinamis berdasarkan prefix URL sambil tetap mewajibkan `role === 'penyewa'`. |
| `ReservasiAuthController.php` | Login, registrasi, dan logout portal calon penyewa (`/reservasi/login`, `/reservasi/register`). Memakai `HandlesReservationSession` agar pilihan durasi/tipe sewa tidak hilang sebelum login, memaksa `role = 'penyewa'` tanpa syarat aktif, lalu mendelegasikan redirect pasca-login ke `AuthRedirectService`. |
| `SocialiteController.php` | Integrasi Google OAuth via Laravel Socialite (`/auth/google`, `/auth/google/callback`). Menolak akun admin/non-penyewa, membatasi login dari portal `penyewa` hanya bagi penyewa aktif, dan membuat akun calon penyewa baru secara atomik (`DB::transaction` + `lockForUpdate`) dengan `no_hp = 'temp_...'` agar user diarahkan melengkapi profil. |
| `ConfirmablePasswordController.php` | Halaman konfirmasi ulang password (pola Laravel Breeze) sebelum aksi sensitif; menyimpan `auth.password_confirmed_at` di session. |
| `PasswordController.php` | Mengganti password bagi user yang sedang login (`PUT /password`), memverifikasi `current_password`, melarang password sama (`different:current_password`), dan mereset `require_password_change = false`. |
| `EmailVerificationPromptController.php` | Invokable controller yang menampilkan `auth.verify-email` jika email user belum diverifikasi. |
| `VerifyEmailController.php` | Invokable controller yang memproses tautan bertanda tangan (`/verify-email/{id}/{hash}`) dan menandai email terverifikasi. |
| `EmailVerificationNotificationController.php` | Mengirim ulang tautan verifikasi email dengan batas `throttle:6,1`. |

#### Penyewa controllers (5 file di `Http/Controllers/Penyewa/`)

| File | Tugas & fungsi utama |
| --- | --- |
| `DashboardController.php` | Menyajikan 3 halaman: `index()` untuk penyewa aktif (`penyewa.dashboard`, lengkap dengan agregasi tagihan, grafik bayar 12 bulan, dan pengumuman aktif), `dashboardPending()` untuk calon penyewa yang masih dalam proses booking (`penyewa.dashboard-pending`), serta `peraturan()` (`penyewa.peraturan`). |
| `ReservasiController.php` | Mengelola reservasi di sisi penyewa: daftar (`index`), buat booking baru lewat `ReservasiService` (`store`), batal (`batal`), riwayat pembayaran gabungan reservasi + tagihan (`riwayatPembayaran`), ruang chat (`chat`), dan daftar chat (`riwayatChat`). Pada `show()`, jika status masih `pending` dan `midtrans.sync_fallback_enabled` aktif, controller juga memanggil langsung Midtrans Status API v2 (`syncStatusFromMidtrans()`) sebagai cadangan bila webhook terlambat masuk, lengkap dengan transaksi DB, `lockForUpdate()`, cek nominal, dan cek double-booking. |
| `TagihanController.php` | Khusus penyewa aktif: daftar tagihan (`index`), detail (`show` via `TagihanPolicy`), dan `cetakNota()` (`PembayaranPolicy::downloadNota`) yang merender view `nota.cetak` untuk dicetak PDF di browser. |
| `KeluhanController.php` | Daftar keluhan milik penyewa (`index`), form buat (`create` dengan cek status aktif), simpan keluhan + upload `foto_bukti` ke `public/keluhan` di dalam transaksi DB (file otomatis dihapus lagi jika transaksi gagal) lalu dispatch `KeluhanDibuat` (`store`), dan halaman detail (`show` via `KeluhanPolicy`). |
| `NotifikasiController.php` | Menampilkan riwayat `LogNotifikasi` milik penyewa yang sedang login (`penyewa.notifikasi.index`); bila kolom `pesan` kosong, isinya dirakit ulang lewat `NotifikasiService::formatLogMessage()`. |

#### API & webhook controllers (5 file di `Http/Controllers/Api/`)

| File | Endpoint utama | Tugas & fungsi utama |
| --- | --- | --- |
| `MidtransCallbackController.php` | `POST /api/midtrans/callback` | Webhook pelunasan tagihan dari Midtrans. Memverifikasi ulang signature SHA-512 (`hash_equals`), menangani ping test Midtrans, melakukan pengecekan idempotency ganda, mengunci `Tagihan` dan `Pembayaran` dalam transaksi DB, memvalidasi `gross_amount` (mengizinkan penghapusan denda otomatis hanya jika nominal sama dengan `nominal_pokok` dan token dibuat di bulan berjalan), mencegah penurunan status `terlambat` ke `pending`, mengurai detail VA/bank/cstore, menyimpan `Pembayaran`, dan memicu `PembayaranBerhasil`. |
| `MidtransReservasiCallbackController.php` | `POST /api/midtrans/callback-reservasi` | Webhook pembayaran DP/pelunasan reservasi dari Midtrans. Memverifikasi signature SHA-512, mengunci `Reservasi` dalam transaksi DB (mendukung fallback ekstraksi ID dari `RSV-{id}` saat retry), mengecek idempotency dan `gross_amount`, mengabaikan callback gagal dari `order_id` lama, serta mengecek double-booking via `Reservasi::isKamarTerbooking()`. Jika ternyata bentrok, status diset `batal` dengan catatan refund manual; jika aman, status naik ke `dp`/`lunas` dan memicu `ReservasiDibayar`. |
| `SnapTokenController.php` | `POST /penyewa/pembayaran/{tagihan}/token` & `POST /penyewa/reservasi/{reservasi}/token` | Menghasilkan Midtrans Snap Token on-demand lewat `MidtransService` dengan otorisasi `Gate::authorize('pay', ...)`. Meng-cache token berdasarkan nominal agar otomatis basi jika denda berubah; pada `generateReservasi()` mengunci `Kamar` dulu baru `Reservasi` (mencegah deadlock) lalu mengecek ulang bentrok jadwal kamar. |
| `ChatController.php` | `GET/POST /chat-box/{reservasi}` | Polling dan kirim pesan chat reservasi (dilindungi session + CSRF di `routes/web.php`). Memverifikasi akses lewat `Gate::authorize('chat', $reservasi)`, meng-cache status reservasi 60 detik, otomatis menandai pesan lawan bicara terbaca, dan membersihkan pesan masuk dengan `strip_tags()`. |
| `GuestChatApiController.php` | `POST /api/guest-chat/start`, `GET .../messages`, `POST .../send` | Live chat publik tanpa login. `startThread()` membuat UUID v4, menyimpan hash SHA-256 ke `GuestChatThread`, dan menyetel cookie `guest_chat_token` (`httpOnly = true`, 30 hari). `fetchMessages()` memakai cache 8 detik untuk thread yang sudah `closed`, sementara `sendMessage()` mengunci thread lewat `lockForUpdate()` di dalam transaksi DB agar tidak bentrok dengan admin yang menutup thread. |

### `app/Http/Middleware/` (5 file)

Empat middleware pertama didaftarkan sebagai alias di `bootstrap/app.php`, sementara `VerifyMidtransSignature` dipasang langsung ke grup route webhook di `routes/api.php`.

| File | Alias / Pemasangan | Tugas & fungsi utama |
| --- | --- | --- |
| `RoleMiddleware.php` | `role` | Mengecek autentikasi user dan mencocokkan `$user->role` dengan argumen rute (`role:admin` atau `role:penyewa`). Mengembalikan JSON `401`/`403` untuk request API atau redirect/abort `403` untuk web. |
| `EnsureProfileIsComplete.php` | `ensure.profile.complete` | Khusus role `penyewa`: menahan akses ke fitur portal dan mengalihkan ke `profil.complete` jika `no_hp` (non-`temp_`), `nik`, `nama_wali`, atau `no_wali` belum lengkap. |
| `EnsurePasswordChanged.php` | `ensure.password.changed` | Jika `require_password_change` masih `true`, memaksa admin pindah ke `admin.force-change-password` dan memaksa penyewa ke `profile.edit?tab=password`, sambil mengecualikan rute ganti password dan logout. |
| `EnsureTenantIsActive.php` | `ensure.tenant.active` | Mengunci rute dashboard tagihan, nota, dan token pembayaran tagihan agar hanya bisa dibuka oleh penyewa yang benar-benar berstatus `aktif`; calon penyewa yang masih proses reservasi dilempar ke `penyewa.reservasi.dashboard`. |
| `VerifyMidtransSignature.php` | Langsung di `routes/api.php` | Pintu depan webhook Midtrans. Meloloskan ping test (`payment_notif_test_`, `test_`, `notif_test`) dengan status `200`, mengecek keberadaan `midtrans.server_key` dan 4 field wajib payload, lalu membandingkan hash SHA-512 menggunakan `hash_equals()` terhadap format desimal 2 angka maupun raw amount. |

### `app/Http/Requests/` (15 file)

Folder ini berisi 1 trait sanitasi dan 14 FormRequest. Ada satu hal unik yang perlu kamu tahu sejak awal: `Auth/LoginRequest.php` merupakan file bawaan Laravel Breeze yang saat ini tidak dipanggil oleh controller login mana pun (ketiga controller login melakukan validasi langsung dan memakai rate limiter route `throttle:5,1`).

| File | Dipakai di | Validasi utama & sanitasi |
| --- | --- | --- |
| `Traits/HasSanitizedInput.php` | `ProfileCompletionRequest`, `ProfileUpdateRequest`, `StorePenyewaRequest`, `UpdatePenyewaRequest` | Menyediakan `sanitizeInputs()` untuk membersihkan input di `prepareForValidation()` lewat `App\Support\Sanitizer` (tipe `currency`, `phone`, `email`, `trim`, atau callable kustom). |
| `Admin/KonfirmasiReservasiRequest.php` | `Admin\ReservasiController::konfirmasi` | Otorisasi role `admin`, sanitasi `deposit` via `SanitizesCurrency`, validasi `nik` 16 digit unik (mengecualikan user reservasi ini & `withoutTrashed`), `nama_wali`, `no_wali`, dan `catatan_admin`. |
| `Admin/StorePengeluaranRequest.php` | `Admin\PengeluaranController::store` | Otorisasi role `admin`, sanitasi `nominal` via `SanitizesCurrency`, validasi `nama_pengeluaran`, whitelist 4 `kategori`, `tanggal_pengeluaran`, dan gambar `bukti_nota` maks 2 MB. |
| `Admin/UpdatePengeluaranRequest.php` | `Admin\PengeluaranController::update` | Subclass langsung dari `StorePengeluaranRequest` yang mewarisi seluruh aturan, pesan error, dan sanitasi mata uang. |
| `Auth/LoginRequest.php` | Tidak dipakai controller (hanya unit test) | Validasi `email`/`password` plus `RateLimiter` 5 percobaan per menit dan event `Lockout`. |
| `Penyewa/StoreKeluhanRequest.php` | `Penyewa\KeluhanController::store` | `authorize()` mewajibkan penyewa berstatus `aktif` (bila gagal, redirect ke `penyewa.keluhan.index` dengan flash error). Membersihkan `judul` dan `deskripsi` dengan `trim(strip_tags(...))`, memvalidasi whitelist 5 `kategori` dan opsional `foto_bukti` maks 2 MB. |
| `CekKetersediaanRequest.php` | `Public\LandingController::cekKetersediaan` | Validasi `tanggal_masuk` (`Y-m-d`, minimal hari ini), `durasi` (min 1), dan `tipe_sewa`. Mengembalikan respons JSON `422` terstruktur untuk request AJAX/API. |
| `KonfirmasiCashRequest.php` | `Admin\TagihanController::konfirmasiCash` | Otorisasi role `admin` dan validasi opsional `catatan` maks 500 karakter. |
| `ProfileCompletionRequest.php` | `ProfileCompletionController::store` | Wajib login; validasi `no_hp` unik, `nik` 16 digit unik, `nama_wali`, dan `no_wali` sambil me-merge fallback data `Penyewa` lama. Memasang trait `HasSanitizedInput`, namun panggilan `$this->sanitizeInputs([])` di dalamnya saat ini masih berargumen array kosong. |
| `ProfileUpdateRequest.php` | `ProfileController::update` | Menyinkronkan alias field `name` dan `nama`, membersihkan `email` via `HasSanitizedInput`, serta memvalidasi keunikan `email` dan `no_hp` (mengabaikan user saat ini). |
| `StoreKamarRequest.php` | `Admin\KamarController::store` | Validasi `nomor_kamar` unik, `lantai`, whitelist `tipe` (`standar`, `deluxe`, `vip`), `luas_m2`, `harga_bulan`, `foto` maks 2 MB, dan `status`. |
| `UpdateKamarRequest.php` | `Admin\KamarController::update` | Sama seperti `StoreKamarRequest` dengan pengecualian unique `nomor_kamar` untuk ID kamar yang sedang diedit. |
| `StorePenyewaRequest.php` | `Admin\PenyewaController::store` | Sanitasi `email`, `no_hp`, `no_wali`, `deposit`, dan `harga_sewa` lewat `HasSanitizedInput`; memakai `KamarTersediaRule` pada `kamar_id` dan batas `max_durasi` dari `config/reservasi.php`. |
| `UpdatePenyewaRequest.php` | `Admin\PenyewaController::update` | Seperti `StorePenyewaRequest` dengan unique ignore, `deposit` & `harga_sewa` wajib diisi, plus dua custom rule: `KamarTersediaRule` dan `TanpaPenyewaAktifLainRule`. |
| `StoreReservasiRequest.php` | `Penyewa\ReservasiController::store` | Wajib login; memvalidasi `kamar_id` ada di tabel `kamar`, `tipe_sewa`, `tanggal_mulai` minimal hari ini, `durasi` sesuai batas `config/reservasi.php`, dan flag `is_dp`. |

### `app/Http/View/Composers/` (1 file) & `app/View/Components/` (2 file)

| File | Tugas & fungsi utama |
| --- | --- |
| `Http/View/Composers/LayoutSettingComposer.php` | Ditempel lewat `AppServiceProvider` ke 9 pola view (`layouts.*`, `landing.*`, `penyewa.*`, `auth.*`). Membaca 18 key konten CMS dari `Setting::get()` (nomor WA, logo, hero, alamat, peta, visi-misi, judul promo) lalu menyimpannya di static cache per request agar tidak memicu query berulang. Direset otomatis oleh `SettingObserver`. |
| `View/Components/AppLayout.php` | Komponen `<x-app-layout>` yang merender `layouts.app` sambil menghitung flag `$isBrutalistHeader` berdasarkan override properti, pola nama route (`reservasi.*`, `penyewa.*`, `admin.*`, `profile.*`), atau status penyewa nonaktif. |
| `View/Components/GuestLayout.php` | Komponen `<x-guest-layout>` yang merender `layouts.guest` dengan validasi ukuran kontainer (`sm`, `md`, `lg`, `xl`, `full`, fallback `md`). |

## `app/Listeners/` (13 file), `app/Jobs/` (9 file), `app/Mail/` (2 file), `app/Notifications/` (3 file)

Bagian inilah yang membuat pengiriman WhatsApp, Email, dan pencatatan audit tidak menghambat kecepatan respons HTTP. Semua listener dan subscriber mengimplementasikan `ShouldQueue` dengan `$afterCommit = true`, sehingga baru dijalankan worker setelah transaksi database selesai commit.

### `app/Listeners/` (13 file)

Event auto-discovery aktif di `bootstrap/app.php` untuk seluruh folder `app/Listeners/`. Empat listener yang sering berjalan secara massal dari cron memakai trait `StaggersJobs` agar job tidak menumpuk dan memicu pemblokiran rate limit pada Fonnte atau SMTP.

| File | Event target | Tugas & fungsi utama |
| --- | --- | --- |
| `Traits/StaggersJobs.php` | - | Menghitung delay bertingkat (`0s, 3s, 6s, ...`, plafon 1800s dari `config/queue.php` key `queue.stagger.*`) per class listener; otomatis reset ke `0` bila jeda antar-dispatch lebih dari 5 detik. |
| `HandleTagihanDibuat.php` | `TagihanDibuat` | Men-dispatch `KirimNotifikasiTagihanJob` dengan stagger delay. |
| `HandleReminderPenyewa.php` | `ReminderPenyewa` | Men-dispatch `KirimReminderJatuhTempoJob` dengan stagger delay. |
| `HandleDendaDikenakan.php` | `DendaDikenakan` | Men-dispatch `KirimReminderJatuhTempoJob` dengan stagger delay (template otomatis beralih ke pesan denda saat `nominal_denda > 0`). |
| `HandleNotifikasiWali.php` | `NotifikasiWali` | Men-dispatch `KirimNotifikasiWaliJob` dengan stagger delay (terdaftar aktif, menunggu ada pemanggil `NotifikasiWali`). |
| `HandleReservasiDibuat.php` | `ReservasiDibuat` | Men-dispatch `KirimNotifikasiAdminReservasiJob` agar admin menerima WA booking baru. |
| `HandleReservasiDibayar.php` | `ReservasiDibayar` | Men-dispatch `KirimNotifikasiUserReservasiJob` (`type = 'dibayar'`). |
| `HandleReservasiDikonfirmasi.php` | `ReservasiDikonfirmasi` | Men-dispatch `KirimNotifikasiUserReservasiJob` (`type = 'dikonfirmasi'`). |
| `KirimEmailPembayaranCashListener.php` | `PembayaranCashDikonfirmasi` | Men-dispatch `KirimNotifikasiPembayaranJob` (mengirim WA dan Email sekaligus, meski nama class-nya hanya menyebut Email). |
| `KirimNotifikasiKeluhanDibuat.php` | `KeluhanDibuat` | Memanggil langsung `NotifikasiService::kirimNotifikasiKeluhanDibuat()` untuk mengirim WA ke admin. |
| `KirimNotifikasiKeluhanDitanggapi.php` | `KeluhanDitanggapi` | Memanggil langsung `NotifikasiService::kirimNotifikasiKeluhanDitanggapi()` untuk mengirim WA tanggapan ke penyewa. |
| `ProsesTransisiPenyewa.php` | `ReservasiDikonfirmasi` | Memanggil langsung `NotifikasiService::kirimNotifikasiTransisiPenyewa()` agar penyewa yang baru aktif menerima WA dan email `welcome-penyewa`. |
| `NotifikasiKhususSubscriber.php` | 10 event (`Registered`, `ReservasiDibuat`, `ReservasiDibayar`, `ReservasiDikonfirmasi`, `PembayaranBerhasil`, `PembayaranCashDikonfirmasi`, `KeluhanDibuat`, `KeluhanDitanggapi`, `TagihanDibuat`, `DendaDikenakan`) | Menulis ringkasan aktivitas ke tabel `notifikasi_khusus` untuk halaman audit admin tanpa mengirim WA atau Email. Tidak mendengarkan `ReminderPenyewa` dan `NotifikasiWali`. |

### `app/Jobs/` (9 file)

Delapan job memakai trait bersama `QueueConfiguration` dan masuk ke queue default (`database` driver, queue `'default'`, `after_commit = true` sesuai `config/queue.php`). Semuanya meng-inject `NotifikasiService` pada `handle()` dan mencatat error ke log Laravel lewat `failed()`.

| File | Tugas & fungsi utama |
| --- | --- |
| `Traits/QueueConfiguration.php` | Konfigurasi standar seluruh job: `tries = 3`, `timeout = 60` detik, `backoff = [30, 60, 120]` detik (0 saat unit test), serta `$deleteWhenMissingModels = true`. |
| `KirimNotifikasiTagihanJob.php` | Memanggil `NotifikasiService::kirimNotifikasiTagihan($tagihan, true)` untuk mengirim WA + `TagihanBulanMail` dan me-retry jika gagal. |
| `KirimNotifikasiPembayaranJob.php` | Memanggil `NotifikasiService::kirimNotifikasiPembayaran($pembayaran, true)` untuk mengirim WA + email `emails.pembayaran-sukses`. |
| `KirimReminderJatuhTempoJob.php` | Memanggil `NotifikasiService::kirimReminderJatuhTempo($tagihan, true)` untuk mengirim WA + email `emails.tagihan-reminder` ke penyewa, plus eskalasi WA ke wali jika `bulan_keterlambatan > 1`. |
| `KirimNotifikasiWaliJob.php` | Memanggil `NotifikasiService::kirimNotifikasiWali($tagihan, true)` untuk mengirim WA langsung ke nomor wali penyewa. |
| `KirimWelcomeMessageJob.php` | Di-dispatch dari `AdminPenyewaService` setelah registrasi penyewa manual; memanggil `NotifikasiService::kirimNotifikasiWelcomePenyewa($penyewa, true)` (WA + email `emails.welcome-penyewa`). |
| `KirimNotifikasiKustomJob.php` | Di-dispatch dari `Admin\NotifikasiController::broadcast()` untuk mengirim pesan broadcast admin per target ke WA atau email (`emails.broadcast-kustom`). |
| `KirimNotifikasiAdminReservasiJob.php` | Memanggil `NotifikasiService::kirimNotifikasiReservasiBaru($reservasi)` untuk mengirim WA info reservasi baru ke nomor admin. |
| `KirimNotifikasiUserReservasiJob.php` | Memanggil `NotifikasiService::kirimNotifikasiUserReservasi($reservasi, $type)` untuk mengirim WA status reservasi (`dibayar` atau `dikonfirmasi`) ke calon penyewa. |

### `app/Mail/` (2 file) & `app/Notifications/` (3 file)

Seluruh Mailable dan Notification di sini berjalan lewat antrean (`ShouldQueue`) dan tidak melampirkan file PDF fisik; nota pembayaran dibagikan dalam bentuk tautan unduh di isi email.

| Folder & File | View Blade | Tugas & fungsi utama |
| --- | --- | --- |
| `Mail/TagihanBulanMail.php` | `emails.tagihan-baru` | Email khusus tagihan bulanan (`tries = 3`, `backoff = 30`). Memuat relasi `penyewa.user` dan `penyewa.kamar`, memisahkan nominal deposit dari total, lalu mengirim rincian tagihan dan tautan `penyewa.login`. |
| `Mail/NotificationMail.php` | Dinamis (`emails.welcome-penyewa`, `emails.pembayaran-sukses`, `emails.tagihan-reminder`, `emails.broadcast-kustom`) | Mailable serbaguna (`tries = 3`, `backoff = 30`) yang dipakai `NotifikasiService` untuk semua email non-tagihan-baru. |
| `Notifications/BaseResetPasswordNotification.php` | `emails.reset-password` | Abstract base class turunan `Illuminate\Auth\Notifications\ResetPassword` (channel `mail`) yang membakukan subject, masa berlaku token (`auth.passwords.users.expire`, default 60 menit), dan template Blade, sambil menyerahkan nama rute ke subclass. |
| `Notifications/AdminResetPasswordNotification.php` | `emails.reset-password` | Subclass untuk admin; selalu mengarahkan tautan reset ke route `admin.password.reset`. |
| `Notifications/PenyewaResetPasswordNotification.php` | `emails.reset-password` | Subclass untuk penyewa; secara dinamis memilih route `penyewa.password.reset` bagi penyewa aktif atau `password.reset` bagi calon penyewa / penyewa nonaktif. |

## Nyambung ke mana saja?

### Koneksi di dalam proyek

Pintu masuk paling awal ada di `bootstrap/app.php`. File itu mendaftarkan empat alias middleware (`role`, `ensure.profile.complete`, `ensure.tenant.active`, `ensure.password.changed`), menyambungkan `PortalRedirectResolver` ke `redirectGuestsTo` dan `redirectUsersTo`, membuka pengecualian CSRF untuk `/api/midtrans/callback` dan `/api/midtrans/callback-reservasi`, membiarkan cookie `guest_chat_token` tidak terenkripsi, mengaktifkan event auto-discovery pada `app/Listeners`, menyetel `trustProxies(at: '*')`, dan menerjemahkan error HTTP `419` menjadi redirect beserta pesan sesi kedaluwarsa.

Urusan jalur request dan jadwal rutin dipisah ke tiga file di `routes/`. `routes/web.php` membagi rute menjadi lima kelompok besar: landing publik, tiga portal autentikasi tamu, portal admin, portal penyewa, serta rute bersama untuk user login termasuk `/chat-box/{reservasi}`. `routes/api.php` menampung dua webhook Midtrans, endpoint cek ketersediaan publik, dan tiga endpoint `guest-chat`. Sementara itu, `routes/console.php` menjadwalkan sembilan Artisan command rutin memakai zona waktu `Asia/Jakarta`.

Di lapisan tampilan (`resources/views/`), controller serta mailable di `app/` merender sepuluh kelompok Blade: `landing/*`, `auth/*`, `admin/*`, `penyewa/*`, `reservasi/*`, `profile/*`, `nota/cetak.blade.php`, tiga template laporan di `pdf/*` (`laporan-keuangan`, `laporan-pengeluaran`, `laporan-penyewa`), lima template email di `emails/*`, dan kerangka `layouts/*` (`app`, `guest`, `landing`, `navigation`, `navigation-landing`, `admin-sidebar`) yang otomatis diisi variabel konten oleh `LayoutSettingComposer`.

Lapisan data (`database/migrations/`) dipetakan oleh 21 model ke tabel domain kos: `users`, `kamar`, `fasilitas`, pivot `kamar_fasilitas`, `penyewa`, `reservasi`, `tagihan`, `pembayaran`, `keluhan`, `chat_messages`, `guest_chat_threads`, `guest_chat_messages`, `pengeluaran`, `pengumuman`, `peraturan`, `faqs`, `galleries`, `customer_reviews`, `settings`, `log_notifikasi`, `notifikasi_khusus`, dan `whatsapp_clicks`, bersama empat tabel bawaan Laravel (`sessions`, `cache`, `jobs`, `failed_jobs`). Untuk pengaturan dan unggahan lokal, kode membaca `config/midtrans.php`, `config/fonnte.php`, `config/reservasi.php`, `config/services.php`, `config/settings.php`, `config/queue.php`, `config/mail.php`, dan `config/session.php`; file unggahan disimpan di disk `public` (`storage/app/public/`) pada folder `kamar/`, `reviews/`, `galleries/`, `nota_pengeluaran/`, `keluhan/`, dan `settings/`.

### Koneksi ke layanan luar

| Layanan luar | Titik integrasi di `app/` | Konfigurasi & cara kerja |
| --- | --- | --- |
| Midtrans (Payment Gateway) | `MidtransService`, `SnapTokenController`, `VerifyMidtransSignature`, `MidtransCallbackController`, `MidtransReservasiCallbackController`, `Penyewa\ReservasiController` | Pembuatan token menembak langsung Snap API v1 (`https://app[.sandbox].midtrans.com/snap/v1/transactions`) via HTTP Basic Auth (`config/midtrans.php`) dengan header `X-Override-Notification`. Pembayaran masuk lewat dua webhook server-to-server berverifikasi SHA-512, ditambah fallback polling ke Transaction Status API v2 (`v2/{orderId}/status`) saat penyewa membuka halaman detail reservasi. |
| Fonnte WhatsApp API | `FonnteService`, `NotifikasiService`, `NotificationTemplateBuilder`, seluruh Job notifikasi WA | Mengirim `POST https://api.fonnte.com/send` memakai token di `config/fonnte.php` (timeout 5 detik, connect timeout 3 detik, parameter `delay: 2`). Saat token belum diisi di lokal, berjalan sebagai dry-run di log. |
| Google OAuth (Socialite) | `Auth\SocialiteController` | Menggunakan paket `laravel/socialite` dengan kredensial di `config/services.php` (`google.client_id`, `client_secret`, `redirect` ke `/auth/google/callback`) untuk login dan registrasi otomatis calon penyewa. |
| SMTP / Mailer | `NotifikasiService`, `TagihanBulanMail`, `NotificationMail`, `BaseResetPasswordNotification` + 2 subclass-nya | Mengirim email lewat konfigurasi `config/mail.php` (default `log` di dev, `smtp` atau `failover` di produksi). Semua email berjalan asinkron melalui queue worker. |
| Dompdf | `PdfGeneratorInterface`, `DompdfGenerator`, `Admin\LaporanController`, `Admin\PenyewaController`, `Admin\PengeluaranController` | Merender view `pdf.*` menjadi file PDF binary di server menggunakan paket `dompdf/dompdf` (`^3.1`). Cetak nota pembayaran (`Admin\TagihanController::cetakNota` dan `Penyewa\TagihanController::cetakNota`) berjalan berbeda: keduanya merender HTML `nota.cetak` lalu menyerahkan konversi PDF ke `html2pdf.js` di browser tanpa melewati Dompdf. |
| Unsplash & Google Maps Embed | `Kamar::getFotoUrlAttribute()`, `ValidGoogleMapsEmbed`, `SanitizerService` | `config/reservasi.php` menyediakan URL gambar Unsplash sebagai fallback foto kamar kosong, sedangkan peta lokasi di `Setting` menerima iframe HTTPS resmi dari `google.com/maps/...` atau `google.co.id/maps/...`. |

## Hubungan antar-kode dan alur kerjanya

### Peta besar interaksi lapisan `app/`

```mermaid
flowchart LR
    Routes["routes/web.php & api.php"] --> MW["Http/Middleware (5)"]
    MW --> Req["Http/Requests & Rules"]
    Req --> Ctrl["Http/Controllers (45)"]

    Ctrl --> Svc["Services (17)"]
    Cron["Console/Commands (11)"] --> Svc
    Ctrl --> Policy["Policies (4)"]

    Svc --> Model["Models (21)"]
    Model --> Obs["Observers (5)"]
    Obs --> CacheAudit["Cache Forget & NotifikasiKhusus"]

    Svc --> Evt["Events (11)"]
    Ctrl --> Evt
    Evt --> List["Listeners & Subscriber (13)"]
    List --> Job["Jobs Queue (8)"]
    Job --> NotifSvc["NotifikasiService"]
    List --> NotifSvc

    NotifSvc --> Fonnte["Fonnte WA API"]
    NotifSvc --> Mailer["Mail / SMTP"]
    Svc --> Midtrans["Midtrans Snap & Status API"]
    Svc --> Dompdf["Dompdf PDF"]
```

### Relasi inti antar-Model

Tulang punggung data kos berpusat di `User`, `Kamar`, `Reservasi`, `Penyewa`, `Tagihan`, dan `Pembayaran`. Model lain seperti `Faq`, `Gallery`, `CustomerReview`, `Peraturan`, `Pengumuman`, `Pengeluaran`, dan `Setting` berdiri mandiri tanpa foreign key ke tabel transaksi.

```mermaid
erDiagram
    USER ||--o| PENYEWA : "punya profil sewa"
    USER ||--o{ RESERVASI : "membuat"
    USER ||--o{ CHAT_MESSAGE : "mengirim"
    USER ||--o{ NOTIFIKASI_KHUSUS : "pemicu audit"

    KAMAR }o--o{ FASILITAS : "kamar_fasilitas"
    KAMAR ||--o{ PENYEWA : "dihuni"
    KAMAR ||--o{ RESERVASI : "dipesan"
    KAMAR ||--o{ WHATSAPP_CLICK : "dilacak"

    RESERVASI ||--o{ CHAT_MESSAGE : "punya obrolan"
    PENYEWA ||--o{ RESERVASI : "asal konfirmasi"
    PENYEWA ||--o{ TAGIHAN : "ditagih"
    PENYEWA ||--o{ KELUHAN : "melaporkan"
    PENYEWA ||--o{ LOG_NOTIFIKASI : "riwayat kirim"

    TAGIHAN ||--o{ PEMBAYARAN : "dibayar lewat"
    TAGIHAN ||--o{ LOG_NOTIFIKASI : "terkait"

    GUEST_CHAT_THREAD ||--o{ GUEST_CHAT_MESSAGE : "berisi pesan"
```

### Alur 1: dari tamu sampai menjadi penyewa aktif

Alur booking online menyambungkan hampir seluruh lapisan `app/` dari ujung depan hingga antrean background:

```mermaid
flowchart TD
    A["Tamu buka LandingController"] --> B["Login / Register / Google OAuth"]
    B --> C["EnsureProfileIsComplete -> ProfileCompletionController"]
    C --> D["Penyewa ReservasiController store -> ReservasiService buatReservasi"]
    D --> D1["Lock Kamar & cek double booking -> status pending"]
    D1 --> E["Event ReservasiDibuat -> KirimNotifikasiAdminReservasiJob -> WA Admin"]

    D1 --> F["SnapTokenController generateReservasi -> MidtransService"]
    F --> G["User bayar di Midtrans Snap"]
    G --> H["MidtransReservasiCallbackController atau Fallback Sync"]
    H --> H1["Verify SHA-512, cek nominal & bentrok -> status dp atau lunas"]
    H1 --> I["Event ReservasiDibayar -> KirimNotifikasiUserReservasiJob -> WA User"]

    H1 --> J["Admin ReservasiController konfirmasi -> TransisiPenyewaService"]
    J --> J1["Buat / restore Penyewa -> PenyewaObserver set Kamar terisi -> KamarObserver hapus cache"]
    J1 --> J2["BillingService: injectSisaDp atau injectLunasPenuh"]
    J2 --> K["Event ReservasiDikonfirmasi -> WA + Email welcome aktif"]
```

Di tahap konfirmasi ada efek berantai antar-observer: begitu `TransisiPenyewaService` menyimpan `Penyewa`, `PenyewaObserver` otomatis memperbarui status `Kamar` menjadi `terisi`, yang langsung memicu `KamarObserver::updated()` untuk menghapus cache landing page (`kamar_aktif_landing`) dan menulis audit `kamar_status_diperbarui` ke `NotifikasiKhusus`.

### Alur 2: siklus penagihan bulanan, keterlambatan, dan checkout

Setiap tanggal 1 pukul 00:05 WIB, `GenerateBulananTagihan` memanggil `BillingService::generateTagihanBulanan()`. Penyewa aktif bertipe `bulanan` yang tidak sedang tercakup kontrak penuh/multi-bulan dibuatkan `Tagihan` baru dengan jatuh tempo tanggal 10, lalu `TagihanDibuat` memicu `HandleTagihanDibuat` untuk memasukkan `KirimNotifikasiTagihanJob` ke queue dengan delay bertingkat (`StaggersJobs`: 0s, 3s, 6s, dst.).

Jika tagihan belum dibayar setelah tanggal 10, `ProsesKeterlambatanTagihan` berjalan tiap jam 01:00 WIB lewat `BillingService::prosesKeterlambatan()`:
- Selama masih berada di bulan periode yang sama (masa keringanan), status tagihan masuk `terlambat` tanpa denda dan memicu `ReminderPenyewa` ke `KirimReminderJatuhTempoJob`. Jika `bulan_keterlambatan` sudah lebih dari 1, `NotifikasiService::kirimReminderJatuhTempo()` otomatis mengirim eskalasi WA ke nomor wali (`no_wali`).
- Begitu berganti bulan dan `nominal_denda` masih `0`, tagihan dikenakan denda flat 5% (`DENDA_RATE = 0.05`) dengan `lockForUpdate()`, lalu memicu `DendaDikenakan` ke job pengingat yang sama.

Pelunasan tagihan berjalan lewat dua jalur:
- Jalur online: `SnapTokenController::generate()` -> `MidtransService::createSnapToken()` -> `MidtransCallbackController::handle()` -> `PembayaranBerhasil`.
- Jalur tunai: `Admin\TagihanController::konfirmasiCash()` -> `TagihanService::confirmCashPayment()` -> `PembayaranCashDikonfirmasi` -> `KirimEmailPembayaranCashListener` -> `KirimNotifikasiPembayaranJob` (WA + Email).

Saat penyewa akhirnya keluar, `Admin\PenyewaController::processCheckout()` menolak proses bila masih ada tagihan `pending` atau `terlambat`, menghitung pemotongan kerusakan vs sisa deposit, mencatat `Pengeluaran` terkait, mengubah status penyewa jadi `nonaktif`, dan memicu `PenyewaObserver` untuk mengisi `tanggal_keluar` serta mencatat audit `penyewa_checkout`.

## Pembagian akses dan pengamanan data

### Pemisahan 4 lapis pengguna

Pengunjung anonim atau tamu bebas membuka seluruh halaman `LandingController`, menghitung simulasi sewa, mengecek ketersediaan kamar, dan memulai live chat publik lewat `/api/guest-chat/*`. Identitas sesi chat tamu diikat lewat UUID v4 pada cookie atau header, sementara database hanya menyimpan hash SHA-256-nya.

Lapisan kedua adalah user reservasi (calon penyewa atau mantan penyewa yang sudah checkout). Mereka punya akun `users.role = 'penyewa'`, tapi belum punya record `Penyewa` berstatus `aktif`. Jalur masuknya lewat `/reservasi/login` atau Google OAuth (`/auth/google`). Begitu melengkapi profil di `ProfileCompletionController` (dipaksa oleh `EnsureProfileIsComplete`), mereka bisa membuat reservasi, chatting soal booking, dan membayar DP/pelunasan di `penyewa.reservasi.dashboard`; kalau nekat membuka URL dashboard tagihan atau nota, `EnsureTenantIsActive` langsung mengembalikan mereka ke dashboard reservasi.

Begitu admin mengonfirmasi booking atau mendaftarkan penghuni secara manual, status mereka naik menjadi penyewa aktif (`role = 'penyewa'` dan `Penyewa.status = 'aktif'`). Mereka bisa login lewat pintu khusus `/penyewa/login` memakai email atau nomor HP, termasuk fallback variasi format nomor HP di `PenyewaAuthService` saat pertama login. Untuk akun buatan admin, `EnsurePasswordChanged` menahan semua fitur portal sampai password bawaan diganti.

Lapisan teratas adalah admin (`role = 'admin'`). Pintu masuknya cuma satu, yaitu `/admin/login`, karena `SocialiteController` menolak akun non-penyewa yang mencoba masuk lewat Google OAuth. Admin juga wajib mengganti password awal lewat `EnsurePasswordChanged`, dan semua rute `/admin/*` dikunci oleh `RoleMiddleware` (`role:admin`). Jika admin membuka halaman login penyewa atau sebaliknya, `PortalRedirectResolver` langsung memutus sesi (`logout`, `invalidate`, `regenerateToken`) agar tidak ada kebocoran sesi lintas portal.

### Lapisan pengamanan data di dalam `app/`

Penjagaan pertama dimulai dari validasi dan sanitasi input. Empat belas `FormRequest` bekerja bersama `HasSanitizedInput`, `SanitizesCurrency`, dan `Support\Sanitizer` untuk menormalisasi angka rupiah, nomor telepon, dan email sebelum menyentuh controller. Untuk input HTML yang rawan XSS, `ValidGoogleMapsEmbed` membedah struktur DOM memakai `DOMDocument` dan `DOMXPath` agar hanya satu `<iframe>` HTTPS ke `google.com/maps` atau `google.co.id/maps` yang bisa lolos; `ChatController` dan `StoreKeluhanRequest` membersihkan teks dengan `strip_tags()`; sedangkan `TruncateLogFile` memakai `basename()` dan `realpath()` untuk menutup celah path traversal pada file log.

Untuk mencegah user mengintip atau memanipulasi data orang lain (IDOR), seluruh rute detail di portal penyewa memanggil Policy (`ReservasiPolicy`, `TagihanPolicy`, `PembayaranPolicy`, `KeluhanPolicy`), sementara halaman daftar (`index`, `dashboard`, `riwayatPembayaran`, `riwayatChat`, `notifikasi`) langsung memfilter query dengan `Auth::id()` atau `$user->penyewa->id`. Pada alur simpan URL sebelum login, `HandlesReservationSession` mengecek kesesuaian host dan port agar parameter redirect tidak bisa dibelokkan ke domain luar.

Di sisi integritas transaksi, operasi yang rawan balapan request dibungkus `DB::transaction()` dan `lockForUpdate()`, mencakup booking kamar, konfirmasi reservasi, pembuatan Snap Token reservasi, pindah kamar, checkout, webhook Midtrans, penerapan denda, registrasi Google OAuth, serta balas dan tutup guest chat. Untuk mencegah deadlock pada penguncian dua tabel, `SnapTokenController::generateReservasi()` dan `Admin\ReservasiController::konfirmasi()` menjaga urutan kunci `Kamar` dulu baru `Reservasi` agar sejalan dengan `ReservasiService::buatReservasi()`, sementara pindah kamar di `Admin\PenyewaController::update()` mengurutkan ID kamar sebelum mengunci barisnya.

Webhook Midtrans mendapat pengamanan berlapis. `VerifyMidtransSignature` dan kedua callback controller sama-sama memverifikasi hash SHA-512 memakai `hash_equals()` agar kebal terhadap timing attack. Sebelum melunasi tagihan atau reservasi, callback mencocokkan `gross_amount`, menjalankan dual idempotency check untuk menangkis webhook ganda, dan mengecek ulang bentrok tanggal kamar saat pembayaran reservasi masuk.

Sebagai pagar terakhir, aplikasi memasang rate limiting per fungsi: `throttle:5,1` untuk login, register, dan mulai guest chat; `throttle:15,1` untuk Snap Token; `120/menit` (fetch) dan `30/menit` (send) untuk chat reservasi; plus `guest_chat_limiter` (30 req/menit per SHA-256 token atau IP) untuk live chat publik. Saat data dihapus, akun, kamar, reservasi, dan penyewa memakai `SoftDeletes` sambil menambahkan suffix `_deleted_{timestamp}` pada kolom unik (`email`, `no_hp`, `nik`, `nomor_kamar`, `order_id`) supaya riwayat audit tetap utuh namun nomor atau email yang sama masih bisa didaftarkan lagi. Seluruh jejak mutasi dan pengiriman pesan tercatat di `NotifikasiKhusus` dan `LogNotifikasi`.

### Catatan teknis yang perlu diwaspadai tim

Ada beberapa perilaku kode dan celah kecil yang patut kamu tandai sebelum menyentuh area terkait atau menjadwalkan hardening:

1. Event `PembayaranBerhasil` (dari Midtrans callback dan `injectLunasPenuh()`) baru didengarkan `NotifikasiKhususSubscriber` untuk log audit internal, belum ada listener yang men-dispatch `KirimNotifikasiPembayaranJob` sehingga pelunasan online belum mengirim WA dan Email seperti jalur tunai (`PembayaranCashDikonfirmasi`).
2. `Events/NotifikasiWali`, `Listeners/HandleNotifikasiWali`, dan `Jobs/KirimNotifikasiWaliJob` sudah saling terhubung di `event:list`, tetapi belum pernah di-dispatch dari mana pun karena eskalasi wali dijalankan langsung di dalam `NotifikasiService::kirimReminderJatuhTempo()`.
3. `ProfileCompletionRequest` memasang trait `HasSanitizedInput`, namun baris pemanggilannya masih `$this->sanitizeInputs([])` dengan array kosong sehingga belum ada field yang benar-benar disanitasi lewat trait itu.
4. `GuestChatApiController::sendMessage()` belum menjalankan `strip_tags()` seperti `ChatController::send()`, dan cookie `guest_chat_token` diset `httpOnly = true` sehingga frontend hanya bisa membaca token dari respons JSON endpoint `/start`.
5. Blok `catch` di `Admin\PenyewaController` menuliskan `$request->all()` ke log saat error terjadi (berisiko mencatat data sensitif). Di sisi antrean, `NotifikasiService::kirimNotifikasiReservasiBaru()`, `kirimNotifikasiUserReservasi()`, dan blok email `kirimNotifikasiWelcomePenyewa()` menangkap exception secara diam-diam tanpa re-throw, sehingga mekanisme retry 3x pada job terkait tidak aktif saat pengiriman gagal.
6. Di sisi autentikasi dan audit: `SocialiteController` memakai `->stateless()` pada callback Google OAuth; `AdminPasswordResetController` dan `PenyewaPasswordResetController` mengembalikan pesan error spesifik saat email tidak cocok role (bisa dimanfaatkan untuk enumerasi akun); `NotifikasiKhususSubscriber::handleKeluhanDitanggapi()` membaca `$keluhan->tanggapan` padahal kolom aslinya `tanggapan_admin`, dan `resolveActorId()` jatuh ke `null` saat subscriber berjalan di queue worker; terakhir, `Auth\LoginRequest` dan `ProsesKeterlambatanCommand` sudah tidak dipakai di alur produksi dan aman dihapus pada sprint bersih-bersih berikutnya.
