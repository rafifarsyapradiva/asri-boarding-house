# Indeks master bedah kode folder `app/`

Folder `app/` adalah dapur utama backend Laravel 12 di `asri-boarding-house`. Di dalamnya tersimpan **172 file PHP** dengan total **16.724 baris kode sumber** yang tersebar di 17 subfolder tingkat atas. Supaya file dokumentasi tetap ringan dibuka di editor tanpa memotong satu baris pun penjelasan teknis, bedah kode per baris/blok untuk folder ini dipecah menjadi **11 dokumen klaster** di subfolder `app/` (total **25.044 baris dokumentasi**). Setiap klaster membedah seluruh file sumber di dalamnya secara utuh dari baris 1 sampai baris akhir lengkap dengan empat aspek (`Arti`, `Fungsi`, `Kegunaan`, `Manfaat & Dampak`) dan `Catatan Baris Kritis`.

## Gambaran alur arsitektur `app/`

Request HTTP yang sudah lolos dari `bootstrap/app.php` dan `routes/` pertama kali disaring oleh lapisan `Http/Middleware` (cek role, kelengkapan profil, ganti password awal, status penghuni aktif, atau tanda tangan Midtrans) dan divalidasi sekaligus disanitasi lewat `Http/Requests` bersama `Rules` kustom. Controller di `Http/Controllers` dibiarkan fokus mengatur input-output HTTP serta otorisasi kepemilikan data lewat `Policies`, sementara urusan berat seperti kalkulasi harga, penguncian kamar (`lockForUpdate`), penagihan bulanan, transaksi Midtrans, dan pengiriman WhatsApp/Email diserahkan ke `Services`. Di lapisan data, 21 `Models` menampung relasi Eloquent, `SoftDeletes`, dan helper status bisnis, sedangkan pekerjaan sampingan seperti hapus cache landing, audit log `notifikasi_khusus`, dan antrean notifikasi dijalankan secara event-driven oleh `Observers`, `Events`, `Listeners`, `Jobs`, serta 11 perintah terjadwal di `Console/Commands`.

## Daftar klaster bedah kode `app/`

| No | Dokumen Klaster | Cakupan Folder / Modul | File Sumber | Baris Dok |
| --- | --- | --- | ---: | ---: |
| 01 | [01-fondasi-dan-aturan.md](app/01-fondasi-dan-aturan.md) | `Providers` (1), `Helpers` (1), `Support` (1), `Traits` (2), `Rules` (3), `Policies` (4) | 12 | 1.473 |
| 02 | [02-models.md](app/02-models.md) | Seluruh Eloquent Models di `app/Models/` | 21 | 2.715 |
| 03 | [03-event-dan-antrean.md](app/03-event-dan-antrean.md) | `Observers` (5), `Events` (11), `Listeners` & Trait (13), `Jobs` & Trait (9) | 38 | 2.981 |
| 04 | [04-mail-notifikasi-console-view.md](app/04-mail-notifikasi-console-view.md) | `Mail` (2), `Notifications` (3), `Console/Commands` (11), `Http/View/Composers` (1), `View/Components` (2) | 19 | 2.046 |
| 05 | [05-services-bisnis.md](app/05-services-bisnis.md) | Services inti: Billing, Reservasi, Transisi, AdminPenyewa, Tagihan, DashboardAnalytics, Midtrans, Fonnte, PDF | 10 | 2.063 |
| 06 | [06-services-notifikasi-auth-helper.md](app/06-services-notifikasi-auth-helper.md) | `NotifikasiService`, `NotificationTemplateBuilder`, `PortalRedirectResolver`, `AuthRedirectService`, `PenyewaAuthService`, `CalendarStyleHelper`, `SanitizerService` | 7 | 2.183 |
| 07 | [07-middleware-dan-requests.md](app/07-middleware-dan-requests.md) | `Http/Middleware` (5), `Http/Requests` & Trait `HasSanitizedInput` (15) | 20 | 2.087 |
| 08 | [08-controllers-auth-root-publik.md](app/08-controllers-auth-root-publik.md) | Controllers root (4), `Public/LandingController` (1), `Auth/*` (11) | 16 | 2.339 |
| 09 | [09-controllers-api-dan-penyewa.md](app/09-controllers-api-dan-penyewa.md) | `Api/*` Midtrans/Snap/Chat/GuestChat (5), `Penyewa/*` (5) | 10 | 2.315 |
| 10 | [10-controllers-admin-operasional.md](app/10-controllers-admin-operasional.md) | Admin Dashboard, Calendar, Kamar, Fasilitas, Penyewa, Reservasi, Tagihan, Pengeluaran, Laporan | 9 | 2.700 |
| 11 | [11-controllers-admin-layanan-cms.md](app/11-controllers-admin-layanan-cms.md) | Admin Keluhan, GuestChat, Notifikasi, NotifikasiKhusus, Setting, Faq, Gallery, Peraturan, CustomerReview, Profile | 10 | 2.142 |
| | **Total `app/`** | **11 klaster aktif (100% file terbedah)** | **172** | **25.044** |

## Peta cepat seluruh 172 file ke klaster

### Klaster 01: [01-fondasi-dan-aturan.md](app/01-fondasi-dan-aturan.md) (12 file)
- `app/Providers/AppServiceProvider.php`
- `app/Helpers/PhoneNumberHelper.php`
- `app/Support/Sanitizer.php`
- `app/Traits/HandlesReservationSession.php`, `app/Traits/SanitizesCurrency.php`
- `app/Rules/KamarTersediaRule.php`, `app/Rules/TanpaPenyewaAktifLainRule.php`, `app/Rules/ValidGoogleMapsEmbed.php`
- `app/Policies/KeluhanPolicy.php`, `app/Policies/PembayaranPolicy.php`, `app/Policies/ReservasiPolicy.php`, `app/Policies/TagihanPolicy.php`

### Klaster 02: [02-models.md](app/02-models.md) (21 file)
- `app/Models/User.php`, `Kamar.php`, `Fasilitas.php`, `Penyewa.php`, `Reservasi.php`, `Tagihan.php`, `Pembayaran.php`, `Keluhan.php`, `ChatMessage.php`, `GuestChatThread.php`, `GuestChatMessage.php`, `Pengeluaran.php`, `Pengumuman.php`, `Peraturan.php`, `Faq.php`, `Gallery.php`, `CustomerReview.php`, `Setting.php`, `LogNotifikasi.php`, `NotifikasiKhusus.php`, `WhatsappClick.php`

### Klaster 03: [03-event-dan-antrean.md](app/03-event-dan-antrean.md) (38 file)
- `app/Observers/`: `FasilitasObserver.php`, `KamarObserver.php`, `PengeluaranObserver.php`, `PenyewaObserver.php`, `SettingObserver.php`
- `app/Events/`: `DendaDikenakan.php`, `KeluhanDibuat.php`, `KeluhanDitanggapi.php`, `NotifikasiWali.php`, `PembayaranBerhasil.php`, `PembayaranCashDikonfirmasi.php`, `ReminderPenyewa.php`, `ReservasiDibayar.php`, `ReservasiDibuat.php`, `ReservasiDikonfirmasi.php`, `TagihanDibuat.php`
- `app/Listeners/`: `Traits/StaggersJobs.php`, `HandleDendaDikenakan.php`, `HandleNotifikasiWali.php`, `HandleReminderPenyewa.php`, `HandleReservasiDibayar.php`, `HandleReservasiDibuat.php`, `HandleReservasiDikonfirmasi.php`, `HandleTagihanDibuat.php`, `KirimEmailPembayaranCashListener.php`, `KirimNotifikasiKeluhanDibuat.php`, `KirimNotifikasiKeluhanDitanggapi.php`, `ProsesTransisiPenyewa.php`, `NotifikasiKhususSubscriber.php`
- `app/Jobs/`: `Traits/QueueConfiguration.php`, `KirimNotifikasiAdminReservasiJob.php`, `KirimNotifikasiKustomJob.php`, `KirimNotifikasiPembayaranJob.php`, `KirimNotifikasiTagihanJob.php`, `KirimNotifikasiUserReservasiJob.php`, `KirimNotifikasiWaliJob.php`, `KirimReminderJatuhTempoJob.php`, `KirimWelcomeMessageJob.php`

### Klaster 04: [04-mail-notifikasi-console-view.md](app/04-mail-notifikasi-console-view.md) (19 file)
- `app/Mail/`: `NotificationMail.php`, `TagihanBulanMail.php`
- `app/Notifications/`: `BaseResetPasswordNotification.php`, `AdminResetPasswordNotification.php`, `PenyewaResetPasswordNotification.php`
- `app/Console/Commands/`: `AbhPurgeTrash.php`, `CancelExpiredReservations.php`, `CheckSystemHealthCommand.php`, `ClearOldNotificationLogs.php`, `DatabaseSessionCleanup.php`, `GenerateBulananTagihan.php`, `ProsesKeterlambatanCommand.php`, `ProsesKeterlambatanTagihan.php`, `PruneClosedGuestChats.php`, `ReminderHabisKontrakCommand.php`, `TruncateLogFile.php`
- `app/Http/View/Composers/`: `LayoutSettingComposer.php`
- `app/View/Components/`: `AppLayout.php`, `GuestLayout.php`

### Klaster 05: [05-services-bisnis.md](app/05-services-bisnis.md) (10 file)
- `app/Services/`: `AdminPenyewaService.php`, `BillingService.php`, `ReservasiService.php`, `TransisiPenyewaService.php`, `TagihanService.php`, `DashboardAnalyticsService.php`, `MidtransService.php`, `FonnteService.php`, `PdfGeneratorInterface.php`, `DompdfGenerator.php`

### Klaster 06: [06-services-notifikasi-auth-helper.md](app/06-services-notifikasi-auth-helper.md) (7 file)
- `app/Services/`: `NotifikasiService.php`, `Notifications/NotificationTemplateBuilder.php`, `Auth/PortalRedirectResolver.php`, `AuthRedirectService.php`, `PenyewaAuthService.php`, `CalendarStyleHelper.php`, `SanitizerService.php`

### Klaster 07: [07-middleware-dan-requests.md](app/07-middleware-dan-requests.md) (20 file)
- `app/Http/Middleware/`: `EnsurePasswordChanged.php`, `EnsureProfileIsComplete.php`, `EnsureTenantIsActive.php`, `RoleMiddleware.php`, `VerifyMidtransSignature.php`
- `app/Http/Requests/`: `Traits/HasSanitizedInput.php`, `CekKetersediaanRequest.php`, `KonfirmasiCashRequest.php`, `ProfileCompletionRequest.php`, `ProfileUpdateRequest.php`, `StoreKamarRequest.php`, `StorePenyewaRequest.php`, `StoreReservasiRequest.php`, `UpdateKamarRequest.php`, `UpdatePenyewaRequest.php`, `Admin/KonfirmasiReservasiRequest.php`, `Admin/StorePengeluaranRequest.php`, `Admin/UpdatePengeluaranRequest.php`, `Auth/LoginRequest.php`, `Penyewa/StoreKeluhanRequest.php`

### Klaster 08: [08-controllers-auth-root-publik.md](app/08-controllers-auth-root-publik.md) (16 file)
- `app/Http/Controllers/`: `Controller.php`, `DashboardRedirectController.php`, `ProfileCompletionController.php`, `ProfileController.php`
- `app/Http/Controllers/Public/`: `LandingController.php`
- `app/Http/Controllers/Auth/`: `AdminLoginController.php`, `AdminPasswordResetController.php`, `PenyewaLoginController.php`, `PenyewaPasswordResetController.php`, `ReservasiAuthController.php`, `SocialiteController.php`, `ConfirmablePasswordController.php`, `PasswordController.php`, `EmailVerificationPromptController.php`, `VerifyEmailController.php`, `EmailVerificationNotificationController.php`

### Klaster 09: [09-controllers-api-dan-penyewa.md](app/09-controllers-api-dan-penyewa.md) (10 file)
- `app/Http/Controllers/Api/`: `MidtransCallbackController.php`, `MidtransReservasiCallbackController.php`, `SnapTokenController.php`, `ChatController.php`, `GuestChatApiController.php`
- `app/Http/Controllers/Penyewa/`: `DashboardController.php`, `ReservasiController.php`, `TagihanController.php`, `KeluhanController.php`, `NotifikasiController.php`

### Klaster 10: [10-controllers-admin-operasional.md](app/10-controllers-admin-operasional.md) (9 file)
- `app/Http/Controllers/Admin/`: `DashboardController.php`, `AdminCalendarController.php`, `KamarController.php`, `FasilitasController.php`, `PenyewaController.php`, `ReservasiController.php`, `TagihanController.php`, `PengeluaranController.php`, `LaporanController.php`

### Klaster 11: [11-controllers-admin-layanan-cms.md](app/11-controllers-admin-layanan-cms.md) (10 file)
- `app/Http/Controllers/Admin/`: `KeluhanController.php`, `GuestChatController.php`, `NotifikasiController.php`, `NotifikasiKhususController.php`, `SettingController.php`, `FaqController.php`, `GalleryController.php`, `PeraturanController.php`, `CustomerReviewController.php`, `ProfileController.php`

## Titik paling sensitif di seluruh `app/`

- **Verifikasi pembayaran & idempotensi webhook**: Terpusat di `VerifyMidtransSignature` ([Klaster 07](app/07-middleware-dan-requests.md)), `MidtransService` ([Klaster 05](app/05-services-bisnis.md)), serta `MidtransCallbackController` dan `MidtransReservasiCallbackController` ([Klaster 09](app/09-controllers-api-dan-penyewa.md)).
- **Anti-double-booking & penguncian baris database (`lockForUpdate`)**: Diterapkan di `ReservasiService`, `BillingService`, `AdminPenyewaService`, dan `TransisiPenyewaService` ([Klaster 05](app/05-services-bisnis.md)) bersama `Reservasi::isKamarTerbooking()` ([Klaster 02](app/02-models.md)).
- **Otorisasi lintas akun (anti-IDOR) & isolasi 3 portal**: Dijaga oleh 4 Policy ([Klaster 01](app/01-fondasi-dan-aturan.md)), `PortalRedirectResolver` ([Klaster 06](app/06-services-notifikasi-auth-helper.md)), serta 4 middleware akses di `Http/Middleware` ([Klaster 07](app/07-middleware-dan-requests.md)).
- **Privasi data & penghapusan akun**: Anonimisasi email/HP/NIK pada `User::anonymizeAndDelete()` ([Klaster 02](app/02-models.md)), pembersihan permanen oleh `AbhPurgeTrash` ([Klaster 04](app/04-mail-notifikasi-console-view.md)), dan sanitasi iframe Google Maps pada `ValidGoogleMapsEmbed` ([Klaster 01](app/01-fondasi-dan-aturan.md)).
