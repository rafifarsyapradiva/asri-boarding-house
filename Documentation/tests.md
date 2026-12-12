# Bedah folder `tests/` Asri Boarding House

Folder `tests/` menampung seluruh pengujian otomatis PHPUnit 11 untuk aplikasi Laravel 12 Asri Boarding House. Totalnya ada 135 file PHP yang terdiri atas 1 kelas dasar `TestCase.php` dan 134 kelas pengujian, mencakup 724 skenario uji saat dicek dengan `php vendor/bin/phpunit --list-tests`. Empat skenario di antaranya sengaja di-skip lewat `markTestSkipped()` karena fitur cetak PDF nota di server sudah dipindah ke `html2pdf.js` di browser sejak commit `919470d`.

Kalau kamu biasa melihat `CreatesApplication.php` di proyek Laravel versi lama, file itu memang tidak ada di sini. Mulai Laravel 11 dan 12, proses bootstrapping aplikasi sudah ditanam langsung di `Illuminate\Foundation\Testing\TestCase`, jadi proyek cukup mewarisinya lewat `tests/TestCase.php`. Pengaturan lingkungan pengujiannya juga berdiri di `phpunit.xml` tanpa file `.env.testing` di root repositori.

Sebelum masuk ke rincian tiap file, ada tiga keunikan di repo ini yang langsung kelihatan kalau kamu membuka kodenya. Pertama, folder `tests/Browser/` tidak memakai Laravel Dusk maupun browser headless; isinya satu file test biasa yang membedah HTML mentah dari `GET /` dan ikut didaftarkan di testsuite `Feature`. Kedua, dari 39 file di dalam `tests/Unit/`, cuma 3 file yang benar-benar murni `PHPUnit\Framework\TestCase`, sementara 36 lainnya ikut membangunkan container Laravel dan 19 di antaranya bahkan menyalakan `RefreshDatabase`. Ketiga, ada satu kebocoran disk yang nyata di `Feature/BusinessPolicyEnforcementTest.php`: skenario checkout mengunggah file palsu tanpa `Storage::fake('public')`, sehingga setiap kali suite jalan, file `.jpg` 0 byte ikut menumpuk di `storage/app/public/nota_pengeluaran/`.

## Daftar isi folder `tests/`

Seluruh 135 file PHP di `c:/xampp/htdocs/asri-boarding-house/tests` tersusun tanpa file non-PHP lain di dalamnya:

```text
tests/
├── TestCase.php                                      (base class, 0 test)
├── Browser/                                          (1 file, 3 test; masuk testsuite Feature)
│   └── WhatsAppFloatingButtonUxTest.php
├── Feature/                                          (94 file total, 536 test)
│   ├── Admin/                                        (2 file, 7 test)
│   │   ├── FasilitasTest.php
│   │   └── TagihanControllerTest.php
│   ├── Api/                                          (1 file, 2 test)
│   │   └── MidtransCallbackSecurityTest.php
│   ├── Auth/                                         (12 file, 71 test)
│   │   ├── AdminPasswordResetTest.php
│   │   ├── AuthenticationTest.php
│   │   ├── AuthenticationViewsTest.php
│   │   ├── EmailVerificationTest.php
│   │   ├── PasswordConfirmationTest.php
│   │   ├── PasswordResetTest.php
│   │   ├── PasswordUpdateTest.php
│   │   ├── PenyewaInitialLoginTest.php
│   │   ├── PenyewaPasswordResetTest.php
│   │   ├── RegistrationTest.php
│   │   ├── SocialiteControllerTest.php
│   │   └── SocialiteLoginTest.php
│   ├── Components/                                   (1 file, 4 test)
│   │   └── AuthComponentsTest.php
│   ├── Mail/                                         (1 file, 4 test)
│   │   └── EmailTemplateTest.php
│   ├── Providers/                                    (1 file, 3 test)
│   │   └── AppServiceProviderTest.php
│   ├── AbhPurgeTrashTest.php                         (root Feature/: 76 file, 445 test)
│   ├── AdminCalendarControllerTest.php
│   ├── AdminDashboardDeepTest.php
│   ├── AdminDashboardTest.php
│   ├── AdminFasilitasCrudTest.php
│   ├── AdminGalleryTest.php
│   ├── AdminKamarCrudTest.php
│   ├── AdminLaporanTest.php
│   ├── AdminNotificationGlobalTest.php
│   ├── AdminNotificationKhususTest.php
│   ├── AdminPaginationTest.php
│   ├── AdminPengeluaranTest.php
│   ├── AdminPenyewaCrudAuditTest.php
│   ├── AdminPenyewaRefactoredViewsTest.php
│   ├── AdminPenyewaSanitizationTest.php
│   ├── AdminPortalSecurityAuditPart2Test.php
│   ├── AdminPortalSecurityAuditTest.php
│   ├── AdminProfileTest.php
│   ├── AdminRefactoredPaginationTest.php
│   ├── AdminReservasiRefactoredViewsTest.php
│   ├── AdminReservasiTest.php
│   ├── AdminReservasiWorkflowTest.php
│   ├── AdminTagihanTest.php
│   ├── BusinessPolicyEnforcementTest.php
│   ├── CaraBookingTest.php
│   ├── ChatPollingTest.php
│   ├── CheckerOptimizationsTest.php
│   ├── ClearOldNotificationLogsTest.php
│   ├── ComponentsTest.php
│   ├── CompositeIndexesTest.php
│   ├── ConsoleCommandsAuditTest.php
│   ├── ContractExpirationReminderTest.php
│   ├── CustomerReviewCrudTest.php
│   ├── EventRegistrationTest.php
│   ├── ExampleTest.php
│   ├── FaqDynamicSystemTest.php
│   ├── FasilitasCacheTest.php
│   ├── FasilitasRenderingTest.php
│   ├── GuestChatOptimizationTest.php
│   ├── GuestChatTest.php
│   ├── KamarDataRevenueAuditTest.php
│   ├── KamarKetersediaanAntiGravityTest.php
│   ├── KamarListRenderingTest.php
│   ├── KeluhanManagementTest.php
│   ├── LandingComponentsTest.php
│   ├── LandingControllerRefactorTest.php
│   ├── LandingControllerTest.php
│   ├── LandingPageContentSettingsTest.php
│   ├── LandingViewsTest.php
│   ├── MarketSegmentationValidationTest.php
│   ├── MiddlewareAuditTest.php
│   ├── MidtransCallbackControllerTest.php
│   ├── MidtransReservasiCallbackControllerTest.php
│   ├── PdfMasterLayoutTest.php
│   ├── PdfViewTest.php
│   ├── PenyewaDashboardAuditTest.php
│   ├── PenyewaNotifikasiViewTest.php
│   ├── PenyewaPeraturanTest.php
│   ├── PenyewaRegistrationValidationTest.php
│   ├── PenyewaTagihanTest.php
│   ├── ProfileTest.php
│   ├── ProfileViewTest.php
│   ├── PromoMarketingDynamicTest.php
│   ├── PublicGalleryTest.php
│   ├── ReservasiControllerTest.php
│   ├── ReservasiEndToEndAntiGravityTest.php
│   ├── ReservasiEventDrivenArchitectureTest.php
│   ├── RouteAccessTest.php
│   ├── SecurePatchesVerificationTest.php
│   ├── SoftDeletesAuditTest.php
│   ├── SoftDeletesTest.php
│   ├── TenantLifecycleFixesTest.php
│   ├── TenantProfileTest.php
│   ├── TentangKamiTest.php
│   ├── TransisiPenyewaFlowTest.php
│   └── WhatsAppNotificationEngineTest.php
└── Unit/                                             (39 file total, 185 test)
    ├── Components/                                   (1 file, 9 test)
    │   └── LayoutComponentsTest.php
    ├── Composers/                                    (1 file, 1 test)
    │   └── LayoutSettingComposerTest.php
    ├── Events/                                       (1 file, 4 test)
    │   └── EventsTest.php
    ├── Listeners/                                    (2 file, 5 test)
    │   ├── GeneratePdfNotaListenerTest.php           (3 test, semuanya di-skip)
    │   └── NotifikasiKhususSubscriberTest.php
    ├── Mail/                                         (1 file, 4 test)
    │   └── MailablesTest.php
    ├── Notifications/                                (1 file, 5 test)
    │   └── ResetPasswordNotificationTest.php
    ├── Requests/                                     (4 file total, 19 test)
    │   ├── Admin/
    │   │   └── AdminRequestsTest.php
    │   ├── Penyewa/
    │   │   └── StoreKeluhanRequestTest.php
    │   ├── LoginRequestTest.php
    │   └── UpdatePenyewaRequestTest.php
    ├── Rules/                                        (3 file, 18 test)
    │   ├── KamarTersediaRuleTest.php
    │   ├── TanpaPenyewaAktifLainRuleTest.php
    │   └── ValidGoogleMapsEmbedTest.php
    ├── Services/                                     (6 file, 20 test)
    │   ├── AdminPenyewaServiceTest.php
    │   ├── AuthRedirectServiceTest.php
    │   ├── DashboardAnalyticsServiceTest.php
    │   ├── PenyewaAuthServiceTest.php
    │   ├── PortalRedirectResolverTest.php
    │   └── TagihanServiceTest.php
    ├── AppServiceProviderTest.php                    (root Unit/: 19 file, 100 test)
    ├── ConfigurationTest.php
    ├── ExampleTest.php
    ├── FasilitasTest.php
    ├── HandlesReservationSessionTest.php
    ├── HasSanitizedInputTest.php
    ├── KamarTest.php
    ├── KeluhanTest.php
    ├── ListenerStaggerTest.php
    ├── NeoBrutalistPaginationTest.php
    ├── PeraturanTest.php
    ├── PoliciesTest.php
    ├── QueueConfigurationTest.php
    ├── ReservasiServiceTest.php
    ├── SanitizerTest.php
    ├── SanitizesCurrencyTest.php
    ├── TagihanBannerTest.php
    ├── TagihanTest.php
    └── UserTest.php
```

Ringkasan sebaran jumlah file dan skenario uji (dihitung dari `phpunit --list-tests`, termasuk ekspansi 4 dataset milik `#[DataProvider]` pada `MidtransCallbackControllerTest`):

| Folder | Jumlah file | Jumlah skenario uji | Keterangan testsuite di `phpunit.xml` |
| --- | --- | --- | --- |
| `tests/TestCase.php` | 1 | 0 | Base class abstrak |
| `tests/Browser/` | 1 | 3 | Masuk ke `Feature` |
| `tests/Feature/` (termasuk 6 subfolder) | 94 | 536 | Masuk ke `Feature` (1 test di-skip) |
| `tests/Unit/` (termasuk 11 subfolder) | 39 | 185 | Masuk ke `Unit` (3 test di-skip) |
| Total | 135 | 724 | 720 aktif, 4 di-skip |

## Fungsi dan skenario tiap file

### Fondasi di `tests/TestCase.php`

Hampir semua file uji (131 dari 134 kelas) mewarisi `Tests\TestCase`. Di dalam `setUp()`, kelas ini menjalankan tiga persiapan wajib sebelum tiap method test dimulai:

1. Memanggil `Cache::flush()` dan `Setting::clearRequestCache()` agar sisa cache CMS landing page atau status thread chat dari test sebelumnya tidak terbawa.
2. Memasang listener `User::creating(...)` yang otomatis mengisi `no_hp`, `nik`, `nama_wali`, dan `no_wali` dengan nilai acak apabila kolom tersebut kosong. Hook ini dibuat karena 67 file test masih memakai `User::create([...])` secara manual tanpa mengisi kolom biodata tambahan yang baru muncul di migrasi belakangan.
3. Memasang `Http::fake()` global pada pola `api.fonnte.com/*` yang membalas HTTP 200 dengan pesan `"Pesan berhasil diisolasikan oleh Anti-Gravity Guard (HP Fisik Aman)"`. Pagar ini mencegah pesan WhatsApp keluar ke HP sungguhan saat listener notifikasi berjalan di tengah test.

### Pengujian tampilan di `tests/Browser/`

Satu-satunya file di sini adalah `Browser/WhatsAppFloatingButtonUxTest.php` (3 skenario). Meskipun disimpan di folder `Browser/`, file ini memakai `Tests\TestCase` dan `RefreshDatabase` biasa, lalu memanggil `FasilitasSeeder` di `setUp()`. Ketiga method-nya mengambil HTML mentah dari `GET /` lalu mengecek elemen `id="wa-floating-button"` lewat regex: class `fixed` untuk posisi menempel di layar, perhitungan ukuran tombol Tailwind `w-*` / `h-*` dikali 4 px agar memenuhi standar sentuh minimal 44 px (WCAG 2.1) di mobile maupun desktop (`sm:`), serta penempatan `z-50`, `bottom-6`, dan `right-6`. Komentar `TODO` untuk simulasi viewport headless browser masih terpasang di baris 36 dan 111.

### Feature test: autentikasi, portal login, dan profil

Aplikasi memisahkan tiga pintu masuk (admin di `/admin/login`, penghuni aktif di `/penyewa/login`, dan calon pemesan di `/reservasi/login`) ditambah login Google OAuth. Enam belas file menguji seluruh alur akses, reset sandi, dan pengelolaan akun:

| File | Test | Fitur yang diuji dan pengecekan utama |
| --- | --- | --- |
| `Feature/Auth/AuthenticationTest.php` | 26 | Ketiga halaman login, pemisahan akses antar-portal (admin otomatis logout jika buka login reservasi dan sebaliknya), login penghuni aktif pakai email atau nomor HP dengan format acak, penolakan penghuni nonaktif, paksaan ganti sandi pertama admin (`require_password_change`), normalisasi huruf kecil/spasi email, input email berupa array agar tidak 500, serta preservation query `tipe_sewa`/`durasi` ke intended URL (`assertAuthenticatedAs`, `assertGuest`, `assertRedirect`, `assertSessionHasErrors`). |
| `Feature/Auth/AuthenticationViewsTest.php` | 7 | Redirect alias `/login` ke `reservasi.login` dan `/register` ke `reservasi.register`, render keempat view autentikasi, dan sanitasi prefix nomor sementara `temp_` pada halaman lengkapi profil (`assertSee`, `assertDontSee`, `assertRedirect`). |
| `Feature/Auth/RegistrationTest.php` | 2 | Render halaman `/reservasi/register` dan registrasi akun calon penyewa baru lalu redirect ke `landing.index` dalam keadaan login (`assertAuthenticated`, `assertRedirect`). |
| `Feature/Auth/PenyewaInitialLoginTest.php` | 3 | Login perdana penyewa yang didaftarkan manual oleh admin memakai nomor HP format `08...` maupun `62...` sebagai kata sandi awal, serta pemastian fallback tersebut mati setelah penghuni mengganti password (`assertAuthenticatedAs`, `assertGuest`). |
| `Feature/Auth/SocialiteControllerTest.php` | 2 | Pemblokiran akun admin agar tidak bisa masuk via Google OAuth dan redirect pengguna Google baru ke `profil.complete` (`Socialite::shouldReceive`, `assertDatabaseHas`, `assertGuest`). |
| `Feature/Auth/SocialiteLoginTest.php` | 10 | Redirect ke `accounts.google.com`, login Google penghuni aktif ke `penyewa.dashboard` (dan penghormatan `url.intended`), user dengan reservasi pending ke `penyewa.reservasi.dashboard`, penolakan admin dan penghuni nonaktif sesuai asal portal `socialite_login_from`, pemblokiran email asing di portal penyewa (whitelist), pendaftaran otomatis dari portal reservasi dengan nomor `temp_*`, sampai pengisian form `profil.complete.store`. |
| `Feature/Auth/AdminPasswordResetTest.php` | 5 | Halaman lupa sandi admin, pengiriman `AdminResetPasswordNotification` lewat `Notification::fake()`, penolakan non-admin, halaman reset, dan ganti sandi dengan token valid (`assertSentTo`, `assertNotSentTo`). |
| `Feature/Auth/PenyewaPasswordResetTest.php` | 6 | Alur lupa dan reset sandi khusus `/penyewa/forgot-password` dengan `PenyewaResetPasswordNotification`, termasuk verifikasi penghuni aktif maupun nonaktif tetap dilayani sementara role non-penyewa ditolak. |
| `Feature/Auth/PasswordResetTest.php` | 4 | Alur reset sandi jalur umum `/forgot-password` dan `/reset-password` memakai `Notification::fake()`. |
| `Feature/Auth/PasswordConfirmationTest.php` | 3 | Render layar `/confirm-password`, konfirmasi sandi benar, dan error session saat sandi salah. |
| `Feature/Auth/PasswordUpdateTest.php` | 2 | Pembaruan sandi melalui `PUT /password` serta penolakan saat `current_password` salah (`assertSessionHasErrorsIn`). |
| `Feature/Auth/EmailVerificationTest.php` | 1 | Placeholder satu baris (`assertTrue(true)`) yang menandai verifikasi email memang dinonaktifkan di aplikasi ini. |
| `Feature/ProfileTest.php` | 7 | Akses `/profile`, update nama/email/HP, penghapusan akun sendiri dengan validasi sandi, rollback transaksi jika listener `User::deleting` melempar exception (`withoutExceptionHandling`), serta pemisahan view `penyewa.kelola-akun` vs `profile.edit` berdasar role. |
| `Feature/ProfileViewTest.php` | 4 | Variabel konteks halaman profil admin dan kelola akun penyewa beserta alert status aksesibel saat profil atau sandi diperbarui (`assertViewIs`, `assertViewHas`). |
| `Feature/TenantProfileTest.php` | 8 | Akses profil oleh penyewa aktif maupun pending, validasi duplikasi email/HP dan format HP, larangan hapus akun jika masih punya kontrak aktif atau riwayat reservasi, serta izin hapus bagi user baru yang bersih. |
| `Feature/AdminProfileTest.php` | 9 | CRUD profil admin di `admin.profile.*`, aturan email wajib Gmail, format dan keunikan nomor HP, update dengan atau tanpa ganti sandi, kecocokan konfirmasi sandi, dan render aman saat `updated_at` bernilai `null`. |

### Feature test: publik, landing page, CMS, dan komponen UI

Dua puluh satu file berikut mengecek halaman yang bisa dilihat pengunjung tanpa login, pengelolaan konten CMS oleh admin, template email, hingga layout cetak PDF:

| File | Test | Fitur yang diuji dan pengecekan utama |
| --- | --- | --- |
| `Feature/ExampleTest.php` | 2 | Smoke test `GET /` dan `GET /tentang-kami` (berbeda dari bawaan Laravel, file ini memakai `RefreshDatabase` dan mengecek teks `PROFIL KOST ASRI`, `VISI KAMI`, `MISI KAMI`). |
| `Feature/CaraBookingTest.php` | 1 | Halaman panduan booking (`landing.caraBooking`) memuat instruksi dan tautan ke katalog kamar (`assertStatus(200)`, `assertSee`). |
| `Feature/TentangKamiTest.php` | 3 | Halaman `landing.tentangKami` untuk tamu, user login, dan perubahan konten dinamis dari tabel `settings`. |
| `Feature/PublicGalleryTest.php` | 4 | Halaman `landing.galeri`: daftar foto aktif, tampilan fallback saat tabel kosong, tombol CTA booking, dan elemen lightbox. |
| `Feature/LandingControllerTest.php` | 7 | Route `landing.index`, `landing.fasilitas`, filter tipe kamar di `landing.kamar`, endpoint AJAX `landing.hitungHarga` (valid dan durasi salah), `landing.cekKetersediaan` untuk sewa harian, dan pencatatan klik WA ke tabel `whatsapp_clicks` lewat `analytics.track-whatsapp`. |
| `Feature/LandingControllerRefactorTest.php` | 4 | Hasil refactor kalkulasi harga yang didelegasikan ke model `Kamar`, batas durasi sewa, pengecualian kamar `maintenance` pada `cekKetersediaan`, dan metadata tombol WhatsApp di landing page. |
| `Feature/LandingViewsTest.php` | 11 | Render seluruh 9 halaman publik plus detail kamar terisi (menyembunyikan form booking) dan komponen kartu `kamar-card`. |
| `Feature/KamarListRenderingTest.php` | 3 | Katalog `landing.kamar` untuk tamu, penyewa login, dan keberadaan elemen filter interaktif. |
| `Feature/FasilitasRenderingTest.php` | 1 | Render emoji ikon fasilitas pada halaman utama, halaman fasilitas, dan detail kamar. |
| `Feature/FasilitasCacheTest.php` | 1 | Invalidasi cache `fasilitas_aktif_landing` otomatis saat data `Fasilitas` berubah (`assertNull`). |
| `Feature/FaqDynamicSystemTest.php` | 4 | Tampilan publik `landing.faq`, batas maksimal 5 FAQ aktif di beranda, CRUD FAQ admin, dan proteksi role. |
| `Feature/CustomerReviewCrudTest.php` | 10 | CRUD testimoni di `admin.reviews.*` dengan atau tanpa unggah foto (pakai `Storage::fake('public')` dan `UploadedFile::fake()->create()`), validasi tipe file, serta render halaman `landing.testimoni`. |
| `Feature/AdminGalleryTest.php` | 4 | Tampilan galeri publik, CRUD `admin.gallery.*` dengan `Storage::fake('public')`, larangan mengosongkan URL foto tanpa file pengganti, dan penolakan tamu/penyewa. |
| `Feature/LandingPageContentSettingsTest.php` | 10 | Pengaturan CMS `admin.settings.*`, sanitasi nomor WA sebelum validasi, validasi iframe Google Maps anti-XSS dan normalisasi atribut, serta invalidasi cache `Setting` saat simpan/hapus. |
| `Feature/PromoMarketingDynamicTest.php` | 5 | Resolusi diskon paket promo dari `Setting`, refleksi diskon di kalkulator AJAX `landing.hitungHarga` dan penyimpanan reservasi, update konfigurasi promo admin, dan batas durasi sesuai `config/reservasi.php`. |
| `Feature/ComponentsTest.php` | 5 | Render Blade component tanpa database: badge status reservasi (termasuk nilai `null`), tombol WA melayang dengan pesan kustom, komponen toast session, dan primary button bergaya neo-brutalist. |
| `Feature/Components/AuthComponentsTest.php` | 4 | Render komponen tombol Google (default dan atribut kustom) serta komponen input password berikut pesan error validasinya. |
| `Feature/LandingComponentsTest.php` | 5 | Render aman `cta-whatsapp`, `facility-card`, `kamar-card` saat relasi fasilitas belum di-eager load, `review-card` saat nama/foto kosong, dan `faq-item`. |
| `Feature/PdfMasterLayoutTest.php` | 3 | Layout induk laporan PDF (`pdf.layouts.master`): slot default, override timestamp `printed_at` yang deterministik untuk test, dan penggantian footer kustom. |
| `Feature/PdfViewTest.php` | 4 | Render template Blade laporan keuangan, pengeluaran, daftar penyewa, dan penanganan periode bulan tidak valid pada template warisan `pdf/nota-pembayaran.blade.php`. |
| `Feature/Mail/EmailTemplateTest.php` | 4 | Render HTML `TagihanBulanMail` dan `NotificationMail` pada mode pengingat, mode denda, dan kondisi data kosong agar tidak melempar error di view. |

### Feature test: reservasi, pembayaran Midtrans, tagihan, dan siklus penyewa

Bagian inti transaksi dan aturan bisnis kost dijaga oleh 19 file. Di sinilah skenario double-booking, webhook Midtrans, transisi calon penghuni menjadi penyewa aktif, denda bertingkat, dan checkout diuji:

| File | Test | Fitur yang diuji dan pengecekan utama |
| --- | --- | --- |
| `Feature/ReservasiControllerTest.php` | 14 | Penolakan double-booking (mem-mock `ReservasiService::buatReservasi` melempar exception), kalkulasi harga AJAX, pembatalan oleh penyewa atau admin, hapus lunak reservasi, indeks reservasi, riwayat pembayaran, halaman chat termasuk untuk reservasi berstatus `dikonfirmasi`/`batal`, dan pemakaian ulang `snap_token` yang belum 24 jam. |
| `Feature/ReservasiEndToEndAntiGravityTest.php` | 3 | Tiga skenario end-to-end dengan `Http::fake()` untuk Fonnte dan Midtrans serta `FasilitasSeeder`: alur lengkap lunas sampai konfirmasi admin dan transisi penyewa, skenario DP 30% dengan tagihan sisa, serta isolasi chat agar user lain tidak bisa mengintip obrolan reservasi (`assertSent`, `assertDatabaseHas`, `assertStatus(403)`). |
| `Feature/ReservasiEventDrivenArchitectureTest.php` | 5 | Dispatch event dan kiriman HTTP Fonnte untuk `ReservasiDibuat` (ke WA admin) dan `ReservasiDibayar` (ke WA penyewa), ditambah verifikasi `TransisiPenyewaService` pada skema DP (injeksi tagihan sisa) dan lunas penuh (injeksi tagihan lunas + record `Pembayaran`). |
| `Feature/TransisiPenyewaFlowTest.php` | 2 | Pengecekan terfokus `TransisiPenyewaService` dengan `Event::fake()` untuk dua skema: DP 30% dan lunas penuh, memastikan `ReservasiDikonfirmasi` dan `PembayaranBerhasil` ter-dispatch tepat sasaran. |
| `Feature/AdminReservasiTest.php` | 3 | Konfirmasi reservasi oleh admin di `admin.reservasi.konfirmasi` yang memicu `ReservasiDikonfirmasi` (`Event::fake()`), penolakan non-admin, dan validasi input konfirmasi. |
| `Feature/AdminReservasiWorkflowTest.php` | 7 | Alur penuh panel reservasi admin: index, detail, validasi NIK 16 digit saat konfirmasi, transisi menjadi penghuni aktif, pembatalan, penghapusan permanen reservasi batal, dan proteksi akses non-admin. |
| `Feature/AdminReservasiRefactoredViewsTest.php` | 3 | Render view `admin.reservasi.index`, ketahanan `admin.reservasi.show` jika relasi `user` bernilai `null`, dan class CSS badge status. |
| `Feature/MidtransCallbackControllerTest.php` | 8 | Webhook tagihan bulanan (`POST /api/midtrans/callback`): penolakan signature salah (403), update status `lunas` + record `pembayaran` + event `PembayaranBerhasil`, idempotency kalau sudah lunas, pencocokan `order_id` berakhiran timestamp, dan ekstraksi `bank`/`va_number` untuk 4 channel (`Permata VA`, `Mandiri Bill`, `Alfamart`, `GoPay/QRIS`) lewat `#[DataProvider('paymentChannelProvider')]`. |
| `Feature/MidtransReservasiCallbackControllerTest.php` | 7 | Webhook reservasi (`POST /api/midtrans/callback-reservasi`): validasi SHA-512 signature, transisi status ke `dp` atau `lunas`, respons 404 saat reservasi tak ditemukan, idempotency, pembatalan pada status `deny`/`cancel`/`expire`, serta regex fallback untuk `order_id` lama `RSV-{id}-{timestamp}`. |
| `Feature/Api/MidtransCallbackSecurityTest.php` | 2 | Pengecekan langsung bahwa kedua endpoint webhook (`/api/midtrans/callback` dan `/api/midtrans/callback-reservasi`) membalas HTTP 403 JSON `Unauthorized` saat `signature_key` palsu. |
| `Feature/AdminTagihanTest.php` | 6 | Indeks dan detail tagihan admin, konfirmasi pembayaran tunai (`admin.tagihan.konfirmasiCash`) yang memicu `PembayaranCashDikonfirmasi`, larangan konfirmasi ulang tagihan yang sudah lunas, dan validasi catatan. |
| `Feature/Admin/TagihanControllerTest.php` | 1 | Pengujian konfirmasi pembayaran tunai di `Admin\TagihanController` sampai record `tagihan` berubah `lunas` dan `pembayaran` tercatat. |
| `Feature/PenyewaTagihanTest.php` | 10 | Daftar dan detail tagihan penghuni aktif, proteksi IDOR antar-penghuni (403), pembuatan Snap Token Midtrans (tagihan dan reservasi) dengan `Http::fake('*midtrans.com/*')`, cetak nota (`penyewa.nota.cetak`), serta pembuktian saldo deposit tidak ikut terhapus ketika denda diterapkan. |
| `Feature/BusinessPolicyEnforcementTest.php` | 14 | File terbesar di folder `tests/` (876 baris). Menguji mesin denda bertingkat kalender (bulan 1 reminder, bulan 2 notifikasi wali, bulan 3+ denda), kewajiban data wali, siklus tagihan tanggal 1 dan jatuh tempo tanggal 10, pembayaran cash & Midtrans, kebijakan kamar tetap `terisi` saat checkout sampai admin membukanya, pencatatan deposit, batas durasi sewa, antrean job notifikasi (`Queue::fake`), pengiriman email (`Mail::fake`), pengecualian penyewa harian/mingguan dari auto-billing bulanan, perpanjangan manual, checkout dengan potongan deposit + pencatatan pengeluaran (bagian yang memicu bocornya upload file palsu ke disk), dan blokir middleware bagi penyewa nonaktif. |
| `Feature/TenantLifecycleFixesTest.php` | 10 | Regresi siklus hidup penyewa menggunakan `Carbon::setTestNow`: larangan penagihan sebelum tanggal masuk, pendaftaran ulang mantan penyewa (returning tenant), blokir checkout jika masih ada tunggakan, pencegahan exploit callback Midtrans lintas bulan, akses riwayat read-only, serta akurasi auto-billing untuk kontrak full-payment dan DP multi-bulan. |
| `Feature/KamarKetersediaanAntiGravityTest.php` | 4 | Siklus status kamar sejak seeding (`KamarSeeder` + `FasilitasSeeder`): kamar tetap `tersedia` selama fase booking/bayar sebelum konfirmasi, otomatis terkunci `terisi` saat admin menyetujui reservasi, dan tetap terkunci pasca-checkout hingga admin mengganti status secara manual. |
| `Feature/KamarDataRevenueAuditTest.php` | 3 | Audit data `KamarSeeder`: total wajib 32 kamar dengan distribusi lantai 1 dan 2, hitungan potensi pendapatan maksimum bulanan, serta batas maksimal durasi sewa offline di `admin.penyewa.store`. |
| `Feature/CheckerOptimizationsTest.php` | 3 | Endpoint `landing.cekKetersediaan`: respons JSON 422 untuk format tanggal salah serta deteksi batas tanggal pas (exact boundary) overlap kontrak penyewa dan reservasi. |
| `Feature/MarketSegmentationValidationTest.php` | 5 | Pemisahan aturan segmen konvensional (offline, durasi fleksibel + deposit) dan digital (online, sewa singkat + event `ReservasiDibuat` ke WA admin), plus verifikasi isolasi `StorePenyewaRequest` vs `StoreReservasiRequest`. |

### Feature test: operasional admin dan portal penyewa

Tujuh belas file mencakup seluruh CRUD back-office, laporan keuangan, paginasi, dan halaman harian penghuni:

| File | Test | Fitur yang diuji dan pengecekan utama |
| --- | --- | --- |
| `Feature/AdminDashboardTest.php` | 2 | Akses `admin.dashboard` oleh admin (200) dan penolakan role non-admin (403). |
| `Feature/AdminDashboardDeepTest.php` | 1 | Kalkulasi mendalam statistik beranda admin: okupansi kamar, total tagihan, pemasukan, pengeluaran, dan reservasi pending. |
| `Feature/AdminKamarCrudTest.php` | 12 | CRUD kamar (`admin.kamar.*`), unggah dan hapus foto kamar via `Storage::fake('public')`, sync relasi fasilitas, filter status, update status terpisah (`updateStatus`), soft delete kamar kosong, dan larangan hapus kamar yang masih punya riwayat penyewa/reservasi. |
| `Feature/AdminFasilitasCrudTest.php` | 7 | Akses daftar fasilitas, tambah/ubah/hapus via AJAX, proteksi role, dan blokir penghapusan fasilitas yang masih menempel di kamar. |
| `Feature/Admin/FasilitasTest.php` | 6 | CRUD AJAX `admin.fasilitas.*`, pengecekan emoji model accessor di halaman index, validasi input kosong/duplikat, dan blokir hapus jika terikat kamar. |
| `Feature/AdminPenyewaCrudAuditTest.php` | 9 | Pendaftaran penyewa offline beserta deposit dan tagihan lunas awal, update deposit, validasi ketersediaan kamar saat reaktivasi, aturan penghapusan lunak, stabilitas `harga_sewa` terhadap perubahan harga kamar, serta ekspor PDF dan CSV dengan kombinasi filter. |
| `Feature/AdminPenyewaRefactoredViewsTest.php` | 4 | Render view `index`, `show` (verifikasi eager-loaded `tagihan_count`), `create`, dan `edit` setelah refactor komponen flash dan form safe-submit. |
| `Feature/AdminPenyewaSanitizationTest.php` | 2 | Normalisasi nomor telepon ke awalan `62` saat simpan penyewa (dengan `Queue::fake()`) dan pencegahan alokasi dua penyewa aktif di kamar yang sama. |
| `Feature/PenyewaRegistrationValidationTest.php` | 2 | Jalur sukses dan gagal validasi form pendaftaran penyewa baru oleh admin (`admin.penyewa.store`). |
| `Feature/AdminPengeluaranTest.php` | 15 | CRUD kas keluar (`admin.pengeluaran.*`) dengan atau tanpa unggah bukti nota (`Storage::fake('public')`), pertahanan nota lama saat edit tanpa file baru, pencarian dan filter kategori, ekspor PDF dan Excel/CSV, serta kontrol akses. |
| `Feature/AdminLaporanTest.php` | 9 | Laporan keuangan (`admin.laporan.*`), filter periode dan status `kadaluarsa`, perhitungan DP dan full payment reservasi terkonfirmasi, ekspor PDF, serta keberadaan BOM UTF-8 pada file CSV agar rapi dibuka di Excel. |
| `Feature/AdminCalendarControllerTest.php` | 3 | Halaman kalender admin (`admin.calendar.index`), blokir penyewa, dan struktur JSON endpoint `admin.calendar.events` yang menggabungkan jadwal reservasi dan jatuh tempo tagihan. |
| `Feature/AdminPaginationTest.php` | 8 | Paginasi dan query pencarian pada 8 halaman admin: dashboard, kamar, fasilitas, penyewa, notifikasi global, notifikasi khusus, peraturan, dan galeri. |
| `Feature/AdminRefactoredPaginationTest.php` | 5 | Paginasi dan pencarian pasca-refactor pada 5 modul lainnya: laporan keuangan (termasuk akurasi ringkasan keseluruhan lintas halaman), ulasan, keluhan, thread guest chat AJAX, dan FAQ. |
| `Feature/PenyewaDashboardAuditTest.php` | 6 | Akses `penyewa.dashboard` bagi penghuni aktif, redirect penghuni nonaktif ke dashboard reservasi, blokir tamu dan admin, variabel grafik tanpa double-counting, dan empty state user tanpa reservasi. |
| `Feature/PenyewaPeraturanTest.php` | 9 | Akses halaman tata tertib (`penyewa.peraturan`) dengan `PeraturanSeeder` untuk penghuni aktif/nonaktif, blokir tamu/admin, serta CRUD penuh tata tertib di `admin.peraturan.*`. |
| `Feature/KeluhanManagementTest.php` | 8 | Tiket keluhan penghuni (`penyewa.keluhan.*` dan `admin.keluhan.*`): unggah foto bukti (`Storage::fake`), proteksi IDOR antar-penghuni, tanggapan dan penyelesaian oleh admin, pengosongan `tanggal_selesai` jika keluhan dibuka ulang, penolakan penyewa nonaktif, serta verifikasi event `KeluhanDibuat`/`KeluhanDitanggapi` dan kiriman WA via `Http::fake()`. |

### Feature test: komunikasi, notifikasi, keamanan, dan perintah Artisan

Dua puluh satu file terakhir di `tests/Feature/` berfokus pada fitur obrolan real-time polling, mesin notifikasi, audit keamanan, soft delete, perintah CLI, dan registrasi provider:

| File | Test | Fitur yang diuji dan pengecekan utama |
| --- | --- | --- |
| `Feature/ChatPollingTest.php` | 11 | Chat per reservasi via rute web (`chat.*`) dan API (`api.chat.*`): proteksi tamu dan IDOR, kirim pesan maks 1000 karakter, batas 50 pesan terbaru, polling inkremental lewat `after_id`, serta penutupan kirim pesan jika status reservasi bukan `pending`. |
| `Feature/GuestChatTest.php` | 16 | Live chat pengunjung anonim (`guest-chat.*` dan `admin.guest-chats.*`): mulai thread dengan token sesi, validasi input, baca pesan + penandaan terbaca di kedua sisi, batas 50 pesan, respons 403 saat thread terhapus, penutupan thread (memblokir tamu tetapi otomatis aktif lagi bila admin membalas), dan hapus permanen. |
| `Feature/GuestChatOptimizationTest.php` | 4 | Caching status thread tertutup, sinkronisasi cache saat aksi admin, idempotency penutupan thread, dan pembersihan thread lama > 90 hari via command `chat-guest:prune`. |
| `Feature/AdminNotificationGlobalTest.php` | 10 | Panel `admin.notifikasi.*`: broadcast pengumuman web, broadcast WA dan email, hapus pengumuman, tampilan pengumuman dan riwayat notifikasi di portal penyewa, serta fitur kirim ulang (`retry`) untuk log gagal maupun sukses. |
| `Feature/AdminNotificationKhususTest.php` | 8 | Audit trail `admin.notifikasi-khusus.*`: filter sumber, kata kunci, dan tanggal, hapus satu entri, bersihkan seluruh log, serta accessor payload detail model `NotifikasiKhusus`. |
| `Feature/PenyewaNotifikasiViewTest.php` | 4 | Halaman riwayat notifikasi penyewa (`penyewa.notifikasi.index`), accessor modal `LogNotifikasi`, tampilan empty state, dan isolasi agar penyewa tidak melihat notifikasi milik orang lain. |
| `Feature/WhatsAppNotificationEngineTest.php` | 7 | Normalisasi nomor di `FonnteService`, interpolasi 9 template WhatsApp di `NotifikasiService` tanpa sisa placeholder `{...}`, ketahanan karakter khusus/nama panjang, format Rupiah, URL anti double-slash, dispatch `KirimWelcomeMessageJob`, dan lemparan `ConnectionException` ketika API Fonnte gagal. |
| `Feature/ContractExpirationReminderTest.php` | 2 | Eksekusi command `kontrak:reminder-habis` dan pengiriman pengingat kontrak H-14 serta H-7 yang tercatat di `log_notifikasi`. |
| `Feature/ClearOldNotificationLogsTest.php` | 2 | Command `log-notifikasi:clear` menghapus log berumur lebih dari 90 hari (dengan `Queue::fake()`) serta verifikasi seluruh jadwal cron terdaftar di scheduler. |
| `Feature/AbhPurgeTrashTest.php` | 3 | Command `abh:purge-trash` menghapus permanen data soft-deleted di atas 90 hari, melewati penyewa yang masih memiliki riwayat tagihan, dan memastikan jadwalnya terdaftar di `routes/console.php`. |
| `Feature/ConsoleCommandsAuditTest.php` | 6 | Audit 6 perintah Artisan: proteksi path traversal `../../.env` dan pengosongan file valid di `log:truncate`, pembatalan reservasi kedaluwarsa per chunk (`reservasi:cancel-expired`), opsi `--days` pada `abh:purge-trash`, cek kesehatan `abh:check-status`, dan penolakan `tagihan:generate-bulanan` jika bukan tanggal 1 tanpa `--force`. |
| `Feature/MiddlewareAuditTest.php` | 23 | Audit kelima middleware kustom memakai rute tiruan `/test/*` yang didaftarkan di `setUp()`: `EnsurePasswordChanged`, `EnsureProfileIsComplete`, `EnsureTenantIsActive`, `RoleMiddleware`, dan `VerifyMidtransSignature` (termasuk hilangnya server key 500, payload kurang 400, format desimal vs bilangan bulat, dan signature salah). |
| `Feature/RouteAccessTest.php` | 3 | Smoke test akses `admin.dashboard` oleh tamu dan penyewa, plus verifikasi rate limiter `throttle:5,1` pada `guest-chat.start`. |
| `Feature/AdminPortalSecurityAuditTest.php` | 3 | Verifikasi signature Midtrans saat `gross_amount` dikirim sebagai integer tanpa `.00`, batas validasi durasi paket promo (bulanan maks 12, mingguan maks 8), dan soft delete NIK 16 digit + suffix `_deleted_` tanpa terpotong. |
| `Feature/AdminPortalSecurityAuditPart2Test.php` | 4 | Penolakan kirim pesan guest chat ke thread tertutup, proteksi IDOR pembacaan lintas thread, uji command pruning log/guest chat, dan normalisasi nomor HP pada update profil admin. |
| `Feature/SecurePatchesVerificationTest.php` | 4 | Verifikasi empat tambalan keamanan: sanitasi mata uang `StorePengeluaranRequest`, penolakan spoofing token mentah tanpa hash pada guest chat, fallback race condition Google OAuth, dan pemblokiran chat reservasi tertutup. |
| `Feature/SoftDeletesTest.php` | 3 | Soft delete dan restore `Kamar`, penghapusan lunak `Penyewa` beserta `User` dengan pelepasan suffix unik, serta soft delete `Reservasi`. |
| `Feature/SoftDeletesAuditTest.php` | 5 | Pelepasan `nomor_kamar`, `email`, dan `no_hp` saat soft delete, ketahanan relasi Eloquent terhadap entitas terhapus lunak (`withTrashed`), perubahan otomatis status penyewa menjadi `nonaktif` saat user dihapus lunak, dan force delete reservasi batal berikut cascade `chat_messages`. |
| `Feature/CompositeIndexesTest.php` | 1 | Inspeksi skema database (`Schema::getIndexes`) untuk memastikan indeks komposit `(reservasi_id, id)` di `chat_messages` dan `(penyewa_id, status)` di `tagihan` benar-benar terpasang. |
| `Feature/EventRegistrationTest.php` | 2 | Memeriksa registrasi auto-discovery 5 pasangan event-listener lewat `ReflectionFunction` pada `Event::getListeners()`. Satu method (`test_manual_listeners_are_registered_correctly`) di-skip karena `GeneratePdfNotaListener` sudah dihapus. |
| `Feature/Providers/AppServiceProviderTest.php` | 3 | Binding `PdfGeneratorInterface` ke `DompdfGenerator`, pengecualian rate limit `guest_chat_limiter` untuk admin (`PHP_INT_MAX`), dan pembatasan 30 permintaan/menit per hash SHA-256 token untuk tamu. |

### Unit test: model, aturan validasi, service, dan infrastruktur

Tiga puluh sembilan file di `tests/Unit/` menguji potongan logika secara langsung tanpa melewati seluruh tumpukan routing HTTP. Pengelompokannya terbagi menjadi empat area utama:

#### Model, komponen layout, dan paginasi (10 file)

- `Unit/KamarTest.php` (5 test, `RefreshDatabase`, `Storage::fake`): accessor `foto_url` (file asli vs fallback Unsplash dari `config/reservasi.php`), `kalkulasiHargaDasar()`, penerapan diskon pada `kalkulasiHargaSewa()`, dan persentase minimal DP.
- `Unit/TagihanTest.php` (7 test, `RefreshDatabase`): accessor `nominal_deposit` (termasuk pencegahan nilai negatif dan 0 untuk full payment multi-bulan), `status_badge_class`, `wa_confirmation_message`, `computed_status` (`terlambat` lewat jatuh tempo), dan `canBeConfirmedManually()`.
- `Unit/TagihanBannerTest.php` (5 test, `RefreshDatabase`): pesan dan gaya banner peringatan tagihan berdasarkan `bulan_keterlambatan` (menunggu, jatuh tempo hari ini, telat 1 bulan, 2 bulan, dan 3+ bulan).
- `Unit/UserTest.php` (6 test, `RefreshDatabase`): `isActiveTenant()`, accessor `initials`, `hasBookingInProgress()`, `dashboard_route`, serta alias atribut `name` yang dipetakan ke kolom `nama`.
- `Unit/FasilitasTest.php` (2 test, `RefreshDatabase`) dan `Unit/KeluhanTest.php` (2 test, `RefreshDatabase`): pemetaan emoji ikon fasilitas beserta fallback-nya, label kategori keluhan, dan class badge status keluhan.
- `Unit/PeraturanTest.php` (3 test, murni `PHPUnit\Framework\TestCase`): class warna badge ikon peraturan beserta fallback dan format slug `ikon_label`.
- `Unit/Components/LayoutComponentsTest.php` (9 test, Mockery) dan `Unit/Composers/LayoutSettingComposerTest.php` (1 test, `RefreshDatabase`, Mockery): logika penentuan header neo-brutalist di `AppLayout` berdasarkan route dan status penyewa, ukuran modal di `GuestLayout`, serta injeksi data `Setting` oleh view composer.
- `Unit/NeoBrutalistPaginationTest.php` (5 test): render template paginasi neo-brutalist untuk `LengthAwarePaginator` (halaman awal, tengah, akhir), `SimplePaginator`, dan penyembunyian navigasi jika cuma 1 halaman.

#### Service bisnis dan otorisasi policy (8 file)

| File | Test | Logika yang diuji |
| --- | --- | --- |
| `Unit/ReservasiServiceTest.php` | 3 | Perhitungan harga sewa, deteksi double-booking pada rentang tanggal bertumpuk, dan pembuatan reservasi berikut perhitungan nominal DP (`RefreshDatabase`). |
| `Unit/Services/AdminPenyewaServiceTest.php` | 3 | Query filter pencarian/status penyewa, pendaftaran penyewa baru + push `KirimWelcomeMessageJob` (`Queue::fake`, mock `BillingService`), dan penolakan bila kamar sudah terisi. |
| `Unit/Services/TagihanServiceTest.php` | 2 | Konfirmasi pembayaran tunai yang men-dispatch `PembayaranCashDikonfirmasi` (`Event::fake()`) serta filter paginasi tagihan. |
| `Unit/Services/DashboardAnalyticsServiceTest.php` | 2 | Metrik okupansi kamar dan struktur array grafik pemasukan/pengeluaran 12 bulan. |
| `Unit/Services/AuthRedirectServiceTest.php` | 4 | Penentuan tujuan redirect pasca-login: profil belum lengkap -> `profil.complete`, penghuni aktif -> `penyewa.dashboard`, reservasi pending -> `penyewa.reservasi.dashboard`, selainnya -> `landing.index`. |
| `Unit/Services/PenyewaAuthServiceTest.php` | 3 | Variasi format nomor telepon (`08` vs `62`) dan pencocokan fallback password awal penyewa offline. |
| `Unit/Services/PortalRedirectResolverTest.php` | 6 | Resolusi redirect tamu dan user terautentikasi yang dipakai `bootstrap/app.php`, termasuk logout otomatis non-admin yang mengakses portal admin memakai mock `StatefulGuard` dan `AuthFactory`. |
| `Unit/PoliciesTest.php` | 4 | Seluruh aturan otorisasi tanpa DB pada 4 policy (`KeluhanPolicy`, `PembayaranPolicy`, `TagihanPolicy`, `ReservasiPolicy`) untuk admin, pemilik data, dan user lain. |

#### FormRequest, aturan validasi kustom, sanitasi, dan trait (11 file)

- `Unit/Requests/Penyewa/StoreKeluhanRequestTest.php` (10 test, `RefreshDatabase`): `authorize()` untuk tamu, non-penyewa, penyewa nonaktif, dan penyewa aktif; aturan panjang judul/deskripsi, whitelist kategori, validasi MIME foto via `UploadedFile::fake()->create()` (hanya lewat `Validator::make()`, tidak menulis ke disk); dan sanitasi HTML di `prepareForValidation()` via `ReflectionMethod`.
- `Unit/Requests/Admin/AdminRequestsTest.php` (4 test, `RefreshDatabase`): otorisasi dan sanitasi angka deposit/nominal pada `KonfirmasiReservasiRequest`, `StorePengeluaranRequest`, dan pewarisan aturan `UpdatePengeluaranRequest`.
- `Unit/Requests/LoginRequestTest.php` (4 test) dan `Unit/Requests/UpdatePenyewaRequestTest.php` (1 test): sanitasi email, pembuatan `throttleKey()`, aturan validasi login, serta sanitasi input pembaruan penyewa.
- `Unit/Rules/KamarTersediaRuleTest.php` (5 test, `RefreshDatabase`), `Unit/Rules/TanpaPenyewaAktifLainRuleTest.php` (5 test, `RefreshDatabase`), dan `Unit/Rules/ValidGoogleMapsEmbedTest.php` (8 test): tiga custom validation rule untuk status kamar, anti-penghuni ganda per kamar (termasuk pengecualian saat edit data sendiri), dan whitelist iframe Google Maps HTTPS anti-XSS.
- `Unit/SanitizerTest.php` (13 test, murni `PHPUnit\Framework\TestCase`), `Unit/SanitizesCurrencyTest.php` (4 test), `Unit/HasSanitizedInputTest.php` (6 test), dan `Unit/HandlesReservationSessionTest.php` (9 test): konversi mata uang format Indonesia/internasional/negatif/whitespace Unicode, normalisasi nomor telepon dan email, batch sanitization trait, serta pengamanan `intended_url` anti open-redirect (termasuk spoofing prefix domain dan self-referencing URL).

#### Event, listener, antrean, email, notifikasi, dan konfigurasi (10 file)

- `Unit/Events/EventsTest.php` (4 test): instansiasi seluruh 11 event proyek, verifikasi properti `readonly` tidak bisa dimutasi, dan fallback relasi `ReservasiDikonfirmasi::getPenyewa()`.
- `Unit/Listeners/NotifikasiKhususSubscriberTest.php` (2 test) dan `Unit/Listeners/GeneratePdfNotaListenerTest.php` (3 test, semuanya di-skip): pemetaan event subscriber audit trail serta peninggalan unit test listener PDF nota lama yang sudah tidak dipakai.
- `Unit/ListenerStaggerTest.php` (6 test, `Queue::fake`, `Carbon::setTestNow`) dan `Unit/QueueConfigurationTest.php` (4 test): mekanisme jeda berjenjang trait `StaggersJobs` (increment 3 detik, reset sesudah threshold 5 detik, isolasi per listener lewat Late Static Binding, override config) dan pengaturan backoff antrean pada trait `QueueConfiguration`.
- `Unit/Mail/MailablesTest.php` (4 test) dan `Unit/Notifications/ResetPasswordNotificationTest.php` (5 test, `RefreshDatabase`): envelope dan konten `TagihanBulanMail`/`NotificationMail`, interface `ShouldQueue` notifikasi reset sandi, serta pembedaan URL reset untuk admin, penyewa aktif, dan penyewa nonaktif.
- `Unit/AppServiceProviderTest.php` (8 test), `Unit/ConfigurationTest.php` (7 test), dan `Unit/ExampleTest.php` (1 test, murni PHPUnit): detail pembuatan key rate limiter `guest_chat_limiter` (cookie, header, input, fallback IP, tahan input array), pengujian langsung file `config/*.php` dengan backup/restore `Env::getRepository()` di `finally`, serta `test_that_true_is_true` bawaan Laravel.

### Catatan soal file yang tumpang tindih dan skenario di-skip

Karena suite ini tumbuh bertahap selama fase pengembangan dan audit, ada beberapa pasangan file yang menguji area berdekatan dengan cakupan berbeda. `Feature/Admin/FasilitasTest.php` dan `Feature/AdminFasilitasCrudTest.php` sama-sama menguji CRUD AJAX fasilitas (yang kedua menambahkan cek redirect tamu dan blokir penyewa). Hal serupa terjadi pada `Feature/Admin/TagihanControllerTest.php` dengan `Feature/AdminTagihanTest.php`, `Feature/Auth/SocialiteControllerTest.php` dengan `Feature/Auth/SocialiteLoginTest.php`, `Feature/SoftDeletesTest.php` dengan `Feature/SoftDeletesAuditTest.php`, serta `Feature/Providers/AppServiceProviderTest.php` dengan `Unit/AppServiceProviderTest.php`. Semuanya tetap valid dijalankan bersama, tapi kalau kamu hendak menambah kasus baru, cukup tambahkan ke versi yang lebih lengkap supaya duplikasi tidak makin melebar.

Sementara itu, 4 skenario yang selalu tampil sebagai `skipped` datang dari dua titik peninggalan fitur PDF nota server-side: 1 method di `Feature/EventRegistrationTest.php` baris 28 (`test_manual_listeners_are_registered_correctly`) dan seluruh 3 method di `Unit/Listeners/GeneratePdfNotaListenerTest.php` baris 19.

## Nyambung ke mana saja

### Lapisan aplikasi di `app/`

Hampir seluruh direktori di `app/` punya pasangan uji langsung di `tests/`:

- Dari 44 controller konkret di `app/Http/Controllers/` (di luar `Controller.php` abstrak), hampir seluruh rute aktif di Public, Auth, Admin, Penyewa, Api, dan Profile diuji lewat request HTTP pada 94 file Feature test, mulai dari `LandingController`, `SocialiteController`, `Admin\PenyewaController`, `Admin\KamarController`, `Admin\LaporanController`, `Penyewa\ReservasiController`, sampai `Api\MidtransCallbackController`, `Api\SnapTokenController`, `Api\ChatController`, dan `Api\GuestChatApiController`. Pengecualiannya ada pada tiga controller verifikasi email bawaan Breeze (`EmailVerificationPromptController`, `VerifyEmailController`, `EmailVerificationNotificationController`) yang fiturnya memang dinonaktifkan.
- Seluruh 21 model Eloquent di `app/Models/` tersentuh: 20 model diimpor langsung lewat `use App\Models\*`, sedangkan `WhatsappClick` diverifikasi melalui `assertDatabaseHas('whatsapp_clicks', ...)` di `LandingControllerTest`.
- Empat belas dari 17 file aktif di `app/Services/` dipanggil atau di-mock langsung (termasuk `ReservasiService`, `BillingService`, `TransisiPenyewaService`, `MidtransService`, `FonnteService`, `NotifikasiService`, `AdminPenyewaService`, `TagihanService`, `DashboardAnalyticsService`, `AuthRedirectService`, `PenyewaAuthService`, `PortalRedirectResolver`, `PdfGeneratorInterface`, dan `DompdfGenerator`). Tiga sisanya (`CalendarStyleHelper`, `SanitizerService`, dan `Notifications\NotificationTemplateBuilder`) teruji secara tidak langsung lewat controller dan service pemakainya, sedangkan satu referensi lama `PdfNotaService` hanya tersisa pada unit test yang di-skip.
- Kelima middleware di `app/Http/Middleware/` (`EnsurePasswordChanged`, `EnsureProfileIsComplete`, `EnsureTenantIsActive`, `RoleMiddleware`, `VerifyMidtransSignature`) dan keempat policy di `app/Policies/` (`KeluhanPolicy`, `PembayaranPolicy`, `TagihanPolicy`, `ReservasiPolicy`) punya suite audit sendiri di `MiddlewareAuditTest` dan `PoliciesTest`.
- Lapisan pendukung lainnya ikut terhubung langsung: FormRequest di `app/Http/Requests/`, 3 rule kustom di `app/Rules/`, 11 event di `app/Events/`, 10 listener aktif (termasuk `NotifikasiKhususSubscriber`) beserta trait `StaggersJobs` di `app/Listeners/`, 5 dari 8 job pengiriman notifikasi beserta trait `QueueConfiguration` di `app/Jobs/`, 2 mailable di `app/Mail/`, 2 notifikasi reset password di `app/Notifications/`, `AppServiceProvider`, komponen Blade `AppLayout`/`GuestLayout` beserta `LayoutSettingComposer`, helper `App\Support\Sanitizer`, trait `HandlesReservationSession` dan `SanitizesCurrency`, hingga perintah CLI di `app/Console/Commands/` (dipanggil lewat `$this->artisan(...)`).

### Rute di `routes/` dan `bootstrap/app.php`

Proyek ini hanya memiliki tiga file rute, dan ketiganya dipakai selama pengujian:

- `routes/web.php` menampung hampir semua rute Feature test: halaman publik (`landing.*`), seluruh autentikasi tiga portal (`admin.login`, `penyewa.login`, `reservasi.login`, Google OAuth, reset sandi), panel `admin.*`, portal `penyewa.*`, profil, serta chat reservasi.
- `routes/api.php` memasok endpoint server-to-server `api.midtrans.callback` dan `api.midtrans.callback-reservasi` (dilindungi `VerifyMidtransSignature`), endpoint `api.cekKetersediaan`, dan tiga rute `guest-chat.*` lengkap dengan middleware `throttle:5,1` dan `throttle:guest_chat_limiter`.
- `routes/console.php` diperiksa di `AbhPurgeTrashTest` dan `ClearOldNotificationLogsTest` untuk memastikan jadwal cron (`tagihan:generate-bulanan`, `tagihan:proses-keterlambatan`, `kontrak:reminder-habis`, `reservasi:cancel-expired`, `log-notifikasi:clear`, `chat-guest:prune`, `session:cleanup`, `log:truncate`, `abh:purge-trash`) benar-benar terdaftar di `Schedule`.
- Khusus `MiddlewareAuditTest`, file ini mendaftarkan sendiri rute sementara (`/test/password/*`, `/test/profile/*`, `/test/tenant/check`, `/test/role/admin-only`, `/test/midtrans/webhook`) di `setUp()` agar tiap middleware bisa diuji terisolasi dari controller asli.

Di sisi bootstrapping, `bootstrap/app.php` menghubungkan alias middleware (`role`, `ensure.profile.complete`, `ensure.tenant.active`, `ensure.password.changed`), resolver redirect `PortalRedirectResolver`, pengecualian CSRF untuk kedua webhook Midtrans, pengecualian enkripsi cookie `guest_chat_token`, serta auto-discovery listener dari `app/Listeners`.

### Database, factory, migrasi, dan seeder di `database/`

Ada satu pola penting yang wajib kamu tahu saat menulis test baru di repo ini: `database/factories/` hanya berisi satu file, yaitu `UserFactory.php` (dengan state `admin()`, `inactive()`, `requirePasswordChange()`, dan `incompleteProfile()`). Tidak ada factory untuk `Kamar`, `Penyewa`, `Reservasi`, `Tagihan`, `Pembayaran`, maupun model lainnya. Akibatnya, hanya 21 file test yang memakai `User::factory()`, sementara 67 file membuat data lewat `User::create([...])` dan `Model::create([...])` secara langsung.

Untuk persiapan skema, 107 kelas pengujian (87 dari 94 file Feature, 1 file Browser, dan 19 file Unit) menggunakan trait `RefreshDatabase`. Karena koneksi saat testing adalah `sqlite` dan di `database/schema/` hanya ada `mysql-schema.sql` (bukan `sqlite-schema.sql`), Laravel menjalankan seluruh 41 file di `database/migrations/` secara berurutan di memori. Migrasi yang mengandung sintaks khusus MySQL, seperti 12 `CHECK` constraints, virtual columns, dan 2 MySQL Scheduled Events di `2026_07_11_160000_optimize_database_performance.php`, dilewati otomatis karena dilindungi kondisi `if ($driver === 'mysql')`.

Enam file test juga memanggil seeder asli dari `database/seeders/`: `WhatsAppFloatingButtonUxTest` dan `ReservasiEndToEndAntiGravityTest` memakai `FasilitasSeeder`, `AdminKamarCrudTest` dan `KamarDataRevenueAuditTest` memakai `KamarSeeder`/`FasilitasSeeder`, `KamarKetersediaanAntiGravityTest` memakai keduanya, sedangkan `PenyewaPeraturanTest` memanggil `PeraturanSeeder`.

### Konfigurasi di `phpunit.xml`, `composer.json`, dan absennya `.env.testing`

Seluruh pengalihan environment pengujian berpusat di blok `<php>` milik `phpunit.xml` karena proyek ini tidak menyimpan file `.env.testing`:

| Variabel di `phpunit.xml` | Nilai testing | Dampak langsung saat pengujian |
| --- | --- | --- |
| `APP_ENV` | `testing` | Mematikan mode dry-run di `FonnteService` dan membiarkan exception HTTP terlempar supaya bisa diuji. |
| `APP_KEY` | Key base64 khusus testing | Memastikan enkripsi sesi dan cookie tetap berjalan meski `.env` belum terisi `APP_KEY`. |
| `DB_CONNECTION` / `DB_DATABASE` / `DB_URL` | `sqlite` / `:memory:` / kosong | Seluruh migrasi dan query berjalan di RAM, terpisah dari MySQL XAMPP lokal. |
| `CACHE_STORE` & `SESSION_DRIVER` | `array` | Tidak menyentuh tabel `cache`/`sessions` di MySQL maupun disk `storage/framework/`. |
| `MAIL_MAILER` | `array` | Email ditampung di memori, tidak pernah dikirim ke SMTP. |
| `QUEUE_CONNECTION` | `sync` | Job dijalankan langsung secara sinkron tanpa worker, kecuali test memanggil `Queue::fake()`. |
| `BCRYPT_ROUNDS` | `4` | Hashing password jauh lebih cepat dibandingkan cost 12 di produksi. |
| `BROADCAST_CONNECTION` | `null` | Menonaktifkan driver broadcast. |
| `APP_MAINTENANCE_DRIVER` | `file` | Sama seperti default aplikasi. |
| `PULSE_ENABLED`, `TELESCOPE_ENABLED`, `NIGHTWATCH_ENABLED` | `false` | Mematikan telemetri agar tidak memperlambat test. |

Variabel yang tidak disebut di `phpunit.xml`, seperti `MIDTRANS_SERVER_KEY`, `MIDTRANS_CLIENT_KEY`, `MIDTRANS_IS_PRODUCTION`, `FONNTE_TOKEN`, `GOOGLE_CLIENT_ID`, dan `GOOGLE_CLIENT_SECRET`, tetap dibaca dari `.env` lokal apabila tidak ditimpa dengan `Config::set(...)` di dalam test. Di sisi runner, script `"test"` di `composer.json` sengaja menjalankan `@php artisan config:clear --ansi` lebih dulu sebelum `@php artisan test` untuk mencegah file cache konfigurasi memaksa PHPUnit memakai database MySQL lokal.

### Mocking dan faking layanan eksternal

Setiap ketergantungan ke jaringan luar atau filesystem diisolasi memakai kombinasi facade Laravel dan Mockery:

| Layanan / sumber daya | Mekanisme isolasi di `tests/` | Contoh file yang memakainya |
| --- | --- | --- |
| Fonnte WhatsApp API | `Http::fake(['api.fonnte.com/*' => ...])` dipasang global di `TestCase::setUp()`, plus override lokal saat perlu simulasi gagal. Di `FonnteService` baris 33, dry-run sengaja dimatikan saat `APP_ENV=testing` agar request tetap melewati HTTP client dan bisa dicek dengan `Http::assertSent()`. | `TestCase.php`, `WhatsAppNotificationEngineTest`, `KeluhanManagementTest`, `ReservasiEventDrivenArchitectureTest` |
| Midtrans Snap & Webhook | Outbound Snap token di-mock lewat `Http::fake(['*midtrans.com/*' => ...])` atau `app.sandbox.midtrans.com/*`. Webhook inbound tidak butuh koneksi internet; test mengeset `Config::set('midtrans.server_key', ...)` lalu menghitung hash `hash('sha512', $orderId . $statusCode . $grossAmount . $serverKey)` sendiri. | `PenyewaTagihanTest`, `ReservasiEndToEndAntiGravityTest`, `MidtransCallbackControllerTest`, `MidtransReservasiCallbackControllerTest`, `Api/MidtransCallbackSecurityTest` |
| Google OAuth (Socialite) | `Socialite::shouldReceive(...)` dipasangkan dengan `Mockery::mock(SocialiteUser::class)` dan `GoogleProvider` untuk menyuntikkan email dan nama akun Google tanpa membuka server OAuth asli. | `Auth/SocialiteControllerTest`, `Auth/SocialiteLoginTest` |
| Email & Notifikasi | `MAIL_MAILER=array` di `phpunit.xml` jadi jaring pengaman dasar; test yang memeriksa pengiriman memakai `Mail::fake()` atau `Notification::fake()` diikuti `assertSent` / `assertSentTo`. | `BusinessPolicyEnforcementTest`, `Auth/AdminPasswordResetTest`, `Auth/PenyewaPasswordResetTest`, `Auth/PasswordResetTest` |
| Upload file (Storage) | `Storage::fake('public')` membelokkan operasi simpan/hapus ke `storage/framework/testing/disks/public`, dipasangkan dengan `UploadedFile::fake()->create('nama.jpg', 100, 'image/jpeg')` (pakai `create()`, bukan `image()`, agar lolos meski ekstensi PHP `gd` belum aktif). | `AdminKamarCrudTest`, `AdminGalleryTest`, `AdminPengeluaranTest`, `CustomerReviewCrudTest`, `KeluhanManagementTest`, `Unit/KamarTest` |
| Event, Queue, & Waktu | `Event::fake()` (10 file) dan `Queue::fake()` (6 file) mencegah efek samping berantai saat menguji satu lapisan saja; `Carbon::setTestNow()` dan `$this->travelTo()` dipakai untuk menguji denda bulanan, batas tanggal 1, dan reset stagger delay. | `BusinessPolicyEnforcementTest`, `TenantLifecycleFixesTest`, `ConsoleCommandsAuditTest`, `Unit/ListenerStaggerTest` |

## Alur eksekusi test dan hubungan antar-file

Saat kamu menjalankan satu test, rangkaian prosesnya bergerak dari pembacaan XML sampai pembersihan transaksi memori:

```mermaid
flowchart TD
    A["CLI: composer test / php artisan test"] --> B["config:clear (opsional via composer test)"]
    B --> C["PHPUnit muat phpunit.xml dan set env testing"]
    C --> D{"Kelas uji mewarisi Tests\\TestCase?"}
    D -- "Tidak (3 file Unit murni)" --> I["Eksekusi langsung method test & asersi"]
    D -- "Ya (131 file)" --> E["Boot Laravel app + TestCase::setUp()"]
    E --> F["Cache::flush, Setting::clearRequestCache, hook User::creating, Http::fake Fonnte"]
    F --> G{"Pakai trait RefreshDatabase?"}
    G -- "Ya (107 file)" --> H["Migrasi 41 file ke SQLite :memory: (sekali) + beginTransaction()"]
    G -- "Tidak (24 file)" --> J["Arrange: siapkan objek, mock, config, atau fake tambahan"]
    H --> J
    J --> K["Act: HTTP request / panggil Service / jalankan Artisan command"]
    K --> L["Assert: status HTTP, isi DB, Event, Queue, HTTP sent, Storage"]
    L --> M["tearDown(): rollback transaksi DB, bersihkan container & Mockery"]
```

Pada langkah `RefreshDatabase`, Laravel 12 menjalankan `migrate:fresh` (seluruh 41 file migrasi) ke SQLite `:memory:` satu kali di awal sesi, lalu menyimpan koneksi PDO-nya di `RefreshDatabaseState::$inMemoryConnections` agar bisa dipakai ulang antar-test. Setiap method test kemudian dibungkus transaksi database (`beginTransaction()` sebelum test dan `rollBack()` saat `tearDown()`), sehingga datanya tetap bersih tanpa mengulang migrasi ratusan kali. Khusus test yang memodifikasi `Env::getRepository()` atau `config()` secara langsung seperti `Unit/ConfigurationTest`, file tersebut menambahkan blok `try ... finally` dan `tearDown()` manual untuk mengembalikan variabel ke nilai semula.

Ketiga folder pengujian (`Unit/`, `Feature/`, dan `Browser/`) saling menutup celah yang tidak dijangkau folder lain. Ambil contoh alur reservasi dan pembayaran online:

1. Di `tests/Unit/`, `SanitizerTest` memverifikasi parsing angka Rupiah dan nomor HP, `KamarTest` menghitung harga sewa dan DP, `ReservasiServiceTest` mengecek deteksi bentrok jadwal, dan `PoliciesTest` memastikan hanya pemilik reservasi yang boleh membayar atau membuka chat. Kecepatannya tinggi dan kalau gagal langsung menunjuk kelas mana yang rusak.
2. Di `tests/Feature/`, potongan-potongan tadi dirangkai melewati rute, middleware, controller, database, dan event: `MiddlewareAuditTest` memeriksa `VerifyMidtransSignature`, `ReservasiControllerTest` mengecek endpoint booking dan reuse `snap_token`, `MidtransReservasiCallbackControllerTest` menguji webhook pembayaran DP/lunas, `TransisiPenyewaFlowTest` menguji perpindahan dari reservasi ke tabel `penyewa` dan `tagihan`, lalu `ReservasiEndToEndAntiGravityTest` menyambungkan seluruh rantai dari buka landing page sampai admin menyetujui reservasi dan mengirim notifikasi WA.
3. Di `tests/Browser/`, `WhatsAppFloatingButtonUxTest` menambahkan pemeriksaan aturan antarmuka WCAG 2.1 dan posisi z-index tombol mengambang di halaman utama yang tidak dicek oleh test fungsional controller.

## Cara menjalankan, isolasi data, dan troubleshooting

### Perintah menjalankan test

Cara paling aman di lokal adalah memakai script Composer karena otomatis membersihkan cache konfigurasi terlebih dulu:

```powershell
# Jalankan seluruh 724 test (otomatis jalankan config:clear dulu)
composer test

# Jalankan langsung via Artisan atau biner PHPUnit
php artisan test
php vendor/bin/phpunit

# Jalankan per testsuite sesuai phpunit.xml
php artisan test --testsuite=Unit
php artisan test --testsuite=Feature

# Jalankan satu file tertentu
php artisan test tests/Feature/MidtransCallbackControllerTest.php

# Jalankan satu method spesifik dengan --filter
php artisan test --filter=test_callback_tagihan_ditolak_jika_signature_tidak_valid

# Berhenti di kegagalan pertama saat debugging cepat
php artisan test --stop-on-failure

# Lihat daftar seluruh kelas dan method tanpa mengeksekusinya
php vendor/bin/phpunit --list-tests
```

### Cara isolasi menjaga database lokal dan produksi

Selama konfigurasi tidak tertimpa cache maupun variabel shell, menjalankan `php artisan test` tidak akan menyentuh database MySQL XAMPP (`asri_kost_db`) atau server produksi. `phpunit.xml` mengarahkan seluruh operasi database ke SQLite di RAM (`:memory:`), memindahkan cache, session, dan email ke driver `array`, lalu `TestCase::setUp()` memblokir panggilan API ke `api.fonnte.com/*`. Begitu proses PHPUnit selesai, database `:memory:` langsung lenyap bersama proses PHP-nya.

Pengecualian tetap ada di sisi disk: `phpunit.xml` tidak mengganti `FILESYSTEM_DISK`, jadi fitur yang memanggil `->store(..., 'public')` akan menulis ke `storage/app/public/` asli kecuali test memanggil `Storage::fake('public')`.

### Masalah umum dan cara mengatasinya

1. Database MySQL lokal ikut terhapus atau error koneksi saat `php artisan test`.
   Penyebab paling sering adalah `bootstrap/cache/config.php` masih ada bekas menjalankan `php artisan config:cache`. Begitu file cache itu eksis, Laravel mengabaikan seluruh `<env>` di `phpunit.xml` dan membaca konfigurasi MySQL dari `.env`, lalu `RefreshDatabase` langsung menjalankan `migrate:fresh` ke database lokalmu. Biasakan selalu menjalankan `php artisan config:clear` dulu, atau cukup panggil `composer test`.

2. File `.jpg` 0 byte terus bertambah di `storage/app/public/nota_pengeluaran/` setiap kali suite dijalankan.
   Sumbernya ada di `tests/Feature/BusinessPolicyEnforcementTest.php` baris 819-849 (`test_tenant_checkout_with_deposit_deduction_and_expense_recording`), yang mengirim `UploadedFile::fake()->create('nota.jpg', 100, 'image/jpeg')` tanpa memanggil `Storage::fake('public')` sebelumnya. Tambahkan `Storage::fake('public');` di awal method tersebut dan hapus file 0 byte sisanya dari `storage/app/public/nota_pengeluaran/`.

3. Override `Http::fake()` untuk skenario gagal Fonnte tidak mempan, atau panggilan Midtrans malah bocor ke internet.
   `TestCase::setUp()` sudah lebih dulu mendaftarkan stub `api.fonnte.com/*` (status 200) tanpa menyalakan `Http::preventStrayRequests()`. Di Laravel 12, panggilan `Http::fake()` kedua hanya menambahkan callback ke daftar `stubCallbacks`, sedangkan `PendingRequest` mengambil hasil pertama yang tidak null (`->filter()->first()`). Akibatnya, kalau kamu menulis `Http::fake(['api.fonnte.com/*' => Http::response(['status' => false], 500)])` di dalam test, respons 200 dari `TestCase` tetap menang. Untuk menguji respons error HTTP Fonnte, reset dulu facade-nya dengan `Http::swap(new \Illuminate\Http\Client\Factory())` sebelum memanggil `Http::fake(...)` (atau lempar exception di dalam closure seperti pola di `WhatsAppNotificationEngineTest`). Di sisi lain, karena `preventStrayRequests()` belum aktif, setiap test yang menyentuh `MidtransService` atau sinkronisasi status Midtrans wajib menambahkan fake `*midtrans.com/*` agar tidak menembak API Midtrans sungguhan.

4. State `User::factory()->incompleteProfile()` malah terisi penuh saat disimpan.
   Hook `User::creating(...)` di `tests/TestCase.php` baris 16-29 otomatis mengisi `no_hp`, `nik`, `nama_wali`, dan `no_wali` jika bernilai kosong (`empty()`). Kalau kamu sedang menulis test untuk middleware `EnsureProfileIsComplete`, pakai pola prefix `temp_` pada `no_hp` (seperti di `SocialiteLoginTest`), gunakan `createQuietly()`, atau lakukan `update()` ke `null` setelah record user terbentuk.

5. Test hijau semua di lokal, tetapi gagal di MySQL atau produksi karena constraint.
   SQLite `:memory:` tidak mengeksekusi blok `if ($driver === 'mysql')` pada `2026_07_11_160000_optimize_database_performance.php`. Dua belas aturan `CHECK` (misalnya nominal non-negatif dan logika tanggal keluar >= tanggal masuk), virtual column `active_*`, serta 2 MySQL Events tidak aktif saat pengujian SQLite. Untuk perubahan besar pada skema atau query raw SQL, uji juga secara manual di database MySQL khusus testing di XAMPP.

6. Konflik variabel lingkungan jika ada `.env.testing` atau env shell yang aktif.
   Semua tag `<env>` di `phpunit.xml` saat ini ditulis tanpa atribut `force="true"`. Kalau di terminal PowerShell atau runner CI sudah terpasang variabel seperti `$env:DB_CONNECTION="mysql"`, nilai dari shell menang atas `phpunit.xml`. Cek dulu isi `$env:DB_CONNECTION` atau tambahkan `force="true"` pada `phpunit.xml` jika ingin pengaturan XML selalu mengalahkan variabel sistem. Demikian pula, hindari menaruh kredensial produksi asli di `.env` lokal karena `MIDTRANS_*`, `FONNTE_TOKEN`, dan `GOOGLE_CLIENT_*` tidak ditimpa oleh `phpunit.xml`.

7. Error `could not find driver` saat pertama kali menjalankan test di Windows XAMPP.
   Penyebabnya ekstensi `pdo_sqlite` belum aktif di `C:\xampp\php\php.ini`. Hapus tanda titik koma di depan `extension=pdo_sqlite` dan `extension=sqlite3`, lalu jalankan ulang `php -m | Select-String sqlite` untuk memastikan driver sudah terbaca. Adapun 4 pesan `skipped` saat suite selesai bukan error konfigurasi; keempatnya memang sengaja dilewati lewat `markTestSkipped()` pada `EventRegistrationTest` dan `GeneratePdfNotaListenerTest`.
