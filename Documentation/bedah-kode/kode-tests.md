# Indeks master bedah kode folder `tests/`

Folder `tests/` menyimpan seluruh suite pengujian otomatis PHPUnit 11 untuk `asri-boarding-house`: **1 base `TestCase`**, **1 file di `tests/Browser/`**, **39 file unit test**, dan **94 file feature test** (total **135 file PHP**, **24.175 baris kode sumber**). Supaya tetap cepat dibuka dan dicari tanpa memotong satu pun method test (`test_*`, `it_*`, `#[Test]`, `setUp`, maupun helper privat), seluruh bedah kode per baris/blok dipecah menjadi **7 dokumen klaster** di subfolder `tests/` (total **28.609 baris dokumentasi**). Setiap file klaster membedah seluruh file sumber di dalamnya secara utuh dari baris pertama sampai terakhir lengkap dengan empat aspek (`Arti`, `Fungsi`, `Kegunaan`, `Manfaat & Dampak`) dan `Catatan Baris Kritis`.

## Gambaran struktur pengujian `tests/`

Seluruh test suite mewarisi `tests/TestCase.php` yang mengeksekusi fake HTTP untuk `api.fonnte.com/*` dan menempelkan hook `User::creating()` untuk mengisi NIK default 16 digit. File di `tests/Browser/WhatsAppFloatingButtonUxTest.php` sendiri tidak memakai Laravel Dusk; isinya tetap `Tests\TestCase` yang memanggil `GET /` dan mengecek pola HTML via regex. Di `tests/Unit/` (39 file), pengujian difokuskan pada helper, model, policy, rule validasi kustom, FormRequest, component, event/listener, mail, notifikasi, dan service terisolasi. Sementara `tests/Feature/` (94 file) menguji siklus HTTP end-to-end memakai `RefreshDatabase`, mulai dari 3 portal autentikasi, Google OAuth, CRUD panel admin, webhook Midtrans, reservasi dan transisi penyewa, penagihan dan denda, live chat tamu, landing page/CMS, sampai audit keamanan middleware dan soft delete.

## Daftar klaster bedah kode `tests/`

| No | Dokumen Klaster | Cakupan Folder / Modul | File Sumber | Baris Dok |
| --- | --- | --- | ---: | ---: |
| 01 | [01-base-browser-dan-unit-inti.md](tests/01-base-browser-dan-unit-inti.md) | `TestCase.php`, `Browser/WhatsAppFloatingButtonUxTest.php`, 19 unit test root `Unit/*.php` | 21 | 3.764 |
| 02 | [02-unit-komponen-request-rule-service.md](tests/02-unit-komponen-request-rule-service.md) | 20 unit test subfolder `Unit/{Components,Composers,Events,Listeners,Mail,Notifications,Requests,Rules,Services}/*` | 20 | 2.899 |
| 03 | [03-feature-auth-admin-api-pendukung.md](tests/03-feature-auth-admin-api-pendukung.md) | 18 feature test subfolder `Feature/{Admin,Api,Auth,Components,Mail,Providers}/*` | 18 | 3.215 |
| 04 | [04-feature-panel-admin.md](tests/04-feature-panel-admin.md) | Seluruh 22 feature test panel admin `Feature/Admin*.php` | 22 | 6.283 |
| 05 | [05-feature-bisnis-reservasi-billing.md](tests/05-feature-bisnis-reservasi-billing.md) | Bisnis inti, reservasi, Midtrans, billing, kamar, lifecycle, WA engine, dan console commands | 18 | 4.185 |
| 06 | [06-feature-chat-landing-cms.md](tests/06-feature-chat-landing-cms.md) | Chat polling, guest chat, landing page, galeri, FAQ, fasilitas, promo, reviews, tentang kami | 18 | 4.168 |
| 07 | [07-feature-penyewa-profil-security-audit.md](tests/07-feature-penyewa-profil-security-audit.md) | Penyewa, keluhan, profil, middleware/security, soft delete, PDF, dan audit optimasi | 18 | 4.095 |
| | **Total `tests/`** | **7 klaster aktif (100% file terbedah)** | **135** | **28.609** |

## Peta cepat seluruh 135 file ke klaster

### Klaster 01: [01-base-browser-dan-unit-inti.md](tests/01-base-browser-dan-unit-inti.md) (21 file)
- `tests/TestCase.php`, `tests/Browser/WhatsAppFloatingButtonUxTest.php`
- `tests/Unit/`: `AppServiceProviderTest`, `ConfigurationTest`, `ExampleTest`, `FasilitasTest`, `HandlesReservationSessionTest`, `HasSanitizedInputTest`, `KamarTest`, `KeluhanTest`, `ListenerStaggerTest`, `NeoBrutalistPaginationTest`, `PeraturanTest`, `PoliciesTest`, `QueueConfigurationTest`, `ReservasiServiceTest`, `SanitizerTest`, `SanitizesCurrencyTest`, `TagihanBannerTest`, `TagihanTest`, `UserTest`

### Klaster 02: [02-unit-komponen-request-rule-service.md](tests/02-unit-komponen-request-rule-service.md) (20 file)
- `Components/LayoutComponentsTest`, `Composers/LayoutSettingComposerTest`, `Events/EventsTest`
- `Listeners/GeneratePdfNotaListenerTest`, `Listeners/NotifikasiKhususSubscriberTest`, `Mail/MailablesTest`, `Notifications/ResetPasswordNotificationTest`
- `Requests/LoginRequestTest`, `Requests/UpdatePenyewaRequestTest`, `Requests/Admin/AdminRequestsTest`, `Requests/Penyewa/StoreKeluhanRequestTest`
- `Rules/KamarTersediaRuleTest`, `Rules/TanpaPenyewaAktifLainRuleTest`, `Rules/ValidGoogleMapsEmbedTest`
- `Services/AdminPenyewaServiceTest`, `Services/AuthRedirectServiceTest`, `Services/DashboardAnalyticsServiceTest`, `Services/PenyewaAuthServiceTest`, `Services/PortalRedirectResolverTest`, `Services/TagihanServiceTest`

### Klaster 03: [03-feature-auth-admin-api-pendukung.md](tests/03-feature-auth-admin-api-pendukung.md) (18 file)
- `Feature/Admin/`: `FasilitasTest`, `TagihanControllerTest`
- `Feature/Api/`: `MidtransCallbackSecurityTest`
- `Feature/Auth/`: `AdminPasswordResetTest`, `AuthenticationTest`, `AuthenticationViewsTest`, `EmailVerificationTest`, `PasswordConfirmationTest`, `PasswordResetTest`, `PasswordUpdateTest`, `PenyewaInitialLoginTest`, `PenyewaPasswordResetTest`, `RegistrationTest`, `SocialiteControllerTest`, `SocialiteLoginTest`
- `Feature/Components/AuthComponentsTest`, `Feature/Mail/EmailTemplateTest`, `Feature/Providers/AppServiceProviderTest`

### Klaster 04: [04-feature-panel-admin.md](tests/04-feature-panel-admin.md) (22 file)
- `tests/Feature/`: `AdminCalendarControllerTest`, `AdminDashboardDeepTest`, `AdminDashboardTest`, `AdminFasilitasCrudTest`, `AdminGalleryTest`, `AdminKamarCrudTest`, `AdminLaporanTest`, `AdminNotificationGlobalTest`, `AdminNotificationKhususTest`, `AdminPaginationTest`, `AdminPengeluaranTest`, `AdminPenyewaCrudAuditTest`, `AdminPenyewaRefactoredViewsTest`, `AdminPenyewaSanitizationTest`, `AdminPortalSecurityAuditPart2Test`, `AdminPortalSecurityAuditTest`, `AdminProfileTest`, `AdminRefactoredPaginationTest`, `AdminReservasiRefactoredViewsTest`, `AdminReservasiTest`, `AdminReservasiWorkflowTest`, `AdminTagihanTest`

### Klaster 05: [05-feature-bisnis-reservasi-billing.md](tests/05-feature-bisnis-reservasi-billing.md) (18 file)
- `tests/Feature/`: `BusinessPolicyEnforcementTest`, `ContractExpirationReminderTest`, `EventRegistrationTest`, `KamarDataRevenueAuditTest`, `KamarKetersediaanAntiGravityTest`, `KamarListRenderingTest`, `MidtransCallbackControllerTest`, `MidtransReservasiCallbackControllerTest`, `PenyewaTagihanTest`, `ReservasiControllerTest`, `ReservasiEndToEndAntiGravityTest`, `ReservasiEventDrivenArchitectureTest`, `TenantLifecycleFixesTest`, `TransisiPenyewaFlowTest`, `WhatsAppNotificationEngineTest`, `AbhPurgeTrashTest`, `ClearOldNotificationLogsTest`, `ConsoleCommandsAuditTest`

### Klaster 06: [06-feature-chat-landing-cms.md](tests/06-feature-chat-landing-cms.md) (18 file)
- `tests/Feature/`: `CaraBookingTest`, `ChatPollingTest`, `ComponentsTest`, `CustomerReviewCrudTest`, `ExampleTest`, `FaqDynamicSystemTest`, `FasilitasCacheTest`, `FasilitasRenderingTest`, `GuestChatOptimizationTest`, `GuestChatTest`, `LandingComponentsTest`, `LandingControllerRefactorTest`, `LandingControllerTest`, `LandingPageContentSettingsTest`, `LandingViewsTest`, `PromoMarketingDynamicTest`, `PublicGalleryTest`, `TentangKamiTest`

### Klaster 07: [07-feature-penyewa-profil-security-audit.md](tests/07-feature-penyewa-profil-security-audit.md) (18 file)
- `tests/Feature/`: `CheckerOptimizationsTest`, `CompositeIndexesTest`, `KeluhanManagementTest`, `MarketSegmentationValidationTest`, `MiddlewareAuditTest`, `PdfMasterLayoutTest`, `PdfViewTest`, `PenyewaDashboardAuditTest`, `PenyewaNotifikasiViewTest`, `PenyewaPeraturanTest`, `PenyewaRegistrationValidationTest`, `ProfileTest`, `ProfileViewTest`, `RouteAccessTest`, `SecurePatchesVerificationTest`, `SoftDeletesAuditTest`, `SoftDeletesTest`, `TenantProfileTest`

## Temuan audit test suite yang menonjol

Selama pembacaan langsung seluruh 135 file test (tanpa mengubah kode test), beberapa catatan kualitas penting ikut didokumentasikan di `Catatan Baris Kritis` masing-masing klaster:

- **Kebocoran side effect & fake yang belum penuh**: `TestCase.php` hanya mem-fake `api.fonnte.com/*` tanpa `Http::preventStrayRequests()` ([Klaster 01](tests/01-base-browser-dan-unit-inti.md)); `ReservasiControllerTest.php:132` menulis `test_response.html` langsung ke root proyek; `WhatsAppNotificationEngineTest.php` memanggil `Http::fake()` sesudah `Penyewa::create()` ([Klaster 05](tests/05-feature-bisnis-reservasi-billing.md)).
- **Kredensial & fixture hardcoded**: Kredensial `asri-asep@gmail.com` / `asriasep48` tertulis di beberapa `setUp()` admin ([Klaster 04](tests/04-feature-panel-admin.md)), sementara `TenantLifecycleFixesTest.php:337-365` menyimpan data fixture menyerupai PII asli ([Klaster 05](tests/05-feature-bisnis-reservasi-billing.md)).
- **Assertion longgar / rawan false positive**: `AdminLaporanTest.php:350` memakai `assertEquals(0, strpos(...))` terhadap BOM UTF-8 ([Klaster 04](tests/04-feature-panel-admin.md)); `FaqDynamicSystemTest.php:83` mengecek `Pertanyaan Ke-6` padahal fixture berjudul `Pertanyaan Aktif Ke-6`; `LandingViewsTest.php` mengisi key `emoji` dan `is_approved` yang tidak ada di `$fillable` ([Klaster 06](tests/06-feature-chat-landing-cms.md)); `SecurePatchesVerificationTest.php` mensimulasikan `DB::transaction` inline untuk Google OAuth race condition dan mengirim `'wrong-token-value'` alih-alih hash token DB ([Klaster 07](tests/07-feature-penyewa-profil-security-audit.md)).
- **Risiko tanggal & deprecations**: `now()->subMonth()` di `TenantLifecycleFixesTest` dan `PenyewaTagihanTest` rawan overflow Carbon pada akhir bulan 29-31 ([Klaster 05](tests/05-feature-bisnis-reservasi-billing.md)); `ConfigurationTest` memiliki properti dinamis `$this->original*` yang tidak dideklarasikan pada PHP 8.2+ ([Klaster 01](tests/01-base-browser-dan-unit-inti.md)).
