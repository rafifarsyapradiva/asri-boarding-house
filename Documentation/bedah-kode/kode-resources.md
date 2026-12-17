# Indeks master bedah kode folder `resources/`

Folder `resources/` menampung seluruh lapisan antarmuka `asri-boarding-house`: **1 file CSS**, **3 file JavaScript**, dan **143 template Blade** (total **147 file**, **21.751 baris kode sumber**). Supaya tetap ringan dibuka di editor tanpa memotong satu pun directive Blade, script inline, atau catatan keamanan, seluruh bedah kode per baris/blok dipecah menjadi **10 dokumen klaster** di subfolder `resources/` (total **27.517 baris dokumentasi**). Setiap klaster membedah file sumber di dalamnya secara utuh dari baris pertama sampai baris terakhir lengkap dengan empat aspek (`Arti`, `Fungsi`, `Kegunaan`, `Manfaat & Dampak`) dan `Catatan Baris Kritis`.

## Gambaran alur antarmuka `resources/`

Aset `resources/css/app.css`, `resources/js/app.js`, dan `resources/js/components/guest-chat.js` dikompilasi Vite (Tailwind CSS v3 + Alpine.js + Axios) lalu dimuat lewat directive `@vite(...)` pada 9 file layout utama (`layouts/landing.blade.php` untuk halaman publik, `layouts/app.blade.php` bersama sidebar/topbar untuk panel admin dan portal penyewa, `layouts/guest.blade.php` untuk autentikasi, serta `layouts/email.blade.php` untuk surel HTML). Komponen reusable di `views/components/` (termasuk modal, toast, input-error, tombol Google OAuth, badge status reservasi, kartu kamar/fasilitas/FAQ/ulasan, dan widget live chat tamu) menjaga gaya visual neo-brutalist tetap seragam. Data pengaturan CMS seperti nama kos, nomor WhatsApp, rekening, dan embed Google Maps disuntikkan otomatis ke layout oleh `LayoutSettingComposer`, sementara seluruh dokumen cetak ditangani terpisah oleh `nota/cetak.blade.php` (`html2pdf.js`) dan 5 template PDF Dompdf di `views/pdf/`.

## Daftar klaster bedah kode `resources/`

| No | Dokumen Klaster | Cakupan Folder / Modul | File Sumber | Baris Dok |
| --- | --- | --- | ---: | ---: |
| 01 | [01-css-dan-js.md](resources/01-css-dan-js.md) | `css/app.css` (1), `js/app.js`, `js/bootstrap.js`, `js/components/guest-chat.js` (3) | 4 | 1.345 |
| 02 | [02-layouts.md](resources/02-layouts.md) | `views/layouts/*` (9), `views/dashboard.blade.php`, `views/welcome.blade.php` | 11 | 2.418 |
| 03 | [03-components-dan-pagination.md](resources/03-components-dan-pagination.md) | `views/components/*` (26), `views/vendor/pagination/neo-brutalist.blade.php` (1) | 27 | 1.775 |
| 04 | [04-auth-dan-profile.md](resources/04-auth-dan-profile.md) | `views/auth/*` (16), `views/profile/*` (4) | 20 | 3.040 |
| 05 | [05-landing-dan-reservasi.md](resources/05-landing-dan-reservasi.md) | `views/landing/*` (9), `views/reservasi/*` (3) | 12 | 3.530 |
| 06 | [06-penyewa.md](resources/06-penyewa.md) | Seluruh halaman portal penghuni di `views/penyewa/*` | 13 | 2.572 |
| 07 | [07-emails-nota-pdf.md](resources/07-emails-nota-pdf.md) | `views/emails/*` (6), `views/nota/cetak.blade.php` (1), `views/pdf/*` (5) | 12 | 2.410 |
| 08 | [08-admin-operasional.md](resources/08-admin-operasional.md) | Admin Dashboard, Calendar, Kamar, Fasilitas, Penyewa, Reservasi | 17 | 4.164 |
| 09 | [09-admin-keuangan-dan-layanan.md](resources/09-admin-keuangan-dan-layanan.md) | Admin Tagihan, Pengeluaran, Laporan, Keluhan, Guest Chats, Notifikasi, Notifikasi Khusus | 13 | 3.513 |
| 10 | [10-admin-cms-dan-profil.md](resources/10-admin-cms-dan-profil.md) | Admin FAQ, Gallery, Peraturan, Reviews, Settings, Profile | 18 | 2.750 |
| | **Total `resources/`** | **10 klaster aktif (100% file terbedah)** | **147** | **27.517** |

## Peta cepat seluruh 147 file ke klaster

### Klaster 01: [01-css-dan-js.md](resources/01-css-dan-js.md) (4 file)
- `resources/css/app.css`
- `resources/js/app.js`, `bootstrap.js`, `components/guest-chat.js`

### Klaster 02: [02-layouts.md](resources/02-layouts.md) (11 file)
- `resources/views/layouts/`: `landing.blade.php`, `navigation-landing.blade.php`, `app.blade.php`, `navigation.blade.php`, `admin-sidebar.blade.php`, `admin-topbar.blade.php`, `penyewa.blade.php`, `guest.blade.php`, `email.blade.php`
- `resources/views/`: `dashboard.blade.php`, `welcome.blade.php`

### Klaster 03: [03-components-dan-pagination.md](resources/03-components-dan-pagination.md) (27 file)
- `resources/views/components/`: `application-logo`, `auth-session-status`, `danger-button`, `dropdown-link`, `dropdown`, `flash-message`, `guest-chat-widget`, `icon`, `input-error`, `input-label`, `modal`, `nav-link`, `primary-button`, `reservation-status-badge`, `responsive-nav-link`, `secondary-button`, `text-input`, `toast`, `wa-float-button`
- `resources/views/components/auth/`: `google-button`, `password-input`
- `resources/views/components/landing/`: `cta-whatsapp`, `facility-card`, `faq-item`, `kamar-card`, `review-card`
- `resources/views/vendor/pagination/`: `neo-brutalist.blade.php`

### Klaster 04: [04-auth-dan-profile.md](resources/04-auth-dan-profile.md) (20 file)
- `resources/views/auth/`: `admin-login`, `admin-force-change-password`, `admin-forgot-password`, `admin-reset-password`, `penyewa-login`, `penyewa-forgot-password`, `penyewa-reset-password`, `reservasi-login`, `reservasi-register`, `complete-profile`, `login`, `register`, `forgot-password`, `reset-password`, `confirm-password`, `verify-email`
- `resources/views/profile/`: `edit`, `partials/update-profile-information-form`, `partials/update-password-form`, `partials/delete-user-form`

### Klaster 05: [05-landing-dan-reservasi.md](resources/05-landing-dan-reservasi.md) (12 file)
- `resources/views/landing/`: `index`, `kamar-list`, `show`, `fasilitas`, `galeri`, `cara-booking`, `testimoni`, `tentang-kami`, `faq`
- `resources/views/reservasi/`: `index`, `show`, `chat-box`

### Klaster 06: [06-penyewa.md](resources/06-penyewa.md) (13 file)
- `resources/views/penyewa/`: `dashboard`, `dashboard-pending`, `chat`, `kelola-akun`, `peraturan`, `riwayat-chat`, `riwayat-pembayaran`
- `resources/views/penyewa/keluhan/`: `index`, `create`, `show`
- `resources/views/penyewa/notifikasi/`: `index`
- `resources/views/penyewa/tagihan/`: `index`, `show`

### Klaster 07: [07-emails-nota-pdf.md](resources/07-emails-nota-pdf.md) (12 file)
- `resources/views/emails/`: `broadcast-kustom`, `pembayaran-sukses`, `reset-password`, `tagihan-baru`, `tagihan-reminder`, `welcome-penyewa`
- `resources/views/nota/`: `cetak`
- `resources/views/pdf/`: `layouts/master`, `laporan-keuangan`, `laporan-pengeluaran`, `laporan-penyewa`, `nota-pembayaran`

### Klaster 08: [08-admin-operasional.md](resources/08-admin-operasional.md) (17 file)
- `resources/views/admin/`: `dashboard`, `calendar/index`
- `resources/views/admin/kamar/`: `index`, `create`, `edit`, `show`, `partials/facilities-checkboxes`, `partials/facility-modal`
- `resources/views/admin/fasilitas/`: `index`, `partials/modal`
- `resources/views/admin/penyewa/`: `index`, `create`, `edit`, `show`, `checkout`
- `resources/views/admin/reservasi/`: `index`, `show`

### Klaster 09: [09-admin-keuangan-dan-layanan.md](resources/09-admin-keuangan-dan-layanan.md) (13 file)
- `resources/views/admin/tagihan/`: `index`, `show`
- `resources/views/admin/pengeluaran/`: `index`, `create`, `edit`, `show`, `_form`
- `resources/views/admin/laporan/`: `index`
- `resources/views/admin/keluhan/`: `index`, `show`
- `resources/views/admin/guest-chats/`: `index`
- `resources/views/admin/notifikasi/`: `index`
- `resources/views/admin/notifikasi-khusus/`: `index`

### Klaster 10: [10-admin-cms-dan-profil.md](resources/10-admin-cms-dan-profil.md) (18 file)
- `resources/views/admin/faq/`: `index`, `create`, `edit`, `_form`
- `resources/views/admin/gallery/`: `index`, `create`, `edit`, `partials/form`
- `resources/views/admin/peraturan/`: `index`, `create`, `edit`, `_form`
- `resources/views/admin/reviews/`: `index`, `create`, `edit`, `partials/form`
- `resources/views/admin/settings/`: `index`
- `resources/views/admin/profile/`: `edit`

## Titik paling sensitif di seluruh `resources/`

- **Integrasi Midtrans Snap JS & alur pembayaran**: Berada di `reservasi/show.blade.php` ([Klaster 05](resources/05-landing-dan-reservasi.md)), `penyewa/dashboard.blade.php`, dan `penyewa/tagihan/show.blade.php` ([Klaster 06](resources/06-penyewa.md)), termasuk perbedaan guard `typeof window.snap` serta handling callback `onError`.
- **Polling live chat & sanitasi XSS sisi klien**: `resources/js/components/guest-chat.js` ([Klaster 01](resources/01-css-dan-js.md)) memakai `textContent`, sedangkan `admin/guest-chats/index.blade.php` ([Klaster 09](resources/09-admin-keuangan-dan-layanan.md)) memakai helper `escapeHtml()` dan `reservasi/chat-box.blade.php` ([Klaster 05](resources/05-landing-dan-reservasi.md)) menangani sinkronisasi chat reservasi.
- **Sinkronisasi cookie & `@props` / `@include`**: Ketidaksesuaian cookie `HttpOnly` backend vs `document.cookie` di `guest-chat.js` ([Klaster 01](resources/01-css-dan-js.md)), serta pemakaian `@props` pada partial profil yang dipanggil lewat `@include` ([Klaster 04](resources/04-auth-dan-profile.md)).
- **Render HTML/CDN & skrip eksternal**: Pemakaian Chart.js CDN di `admin/dashboard.blade.php` dan grid kalender custom Alpine.js 6x7 (bukan FullCalendar) di `admin/calendar/index.blade.php` ([Klaster 08](resources/08-admin-operasional.md)), serta `html2pdf.js` tanpa SRI di `nota/cetak.blade.php` ([Klaster 07](resources/07-emails-nota-pdf.md)).
