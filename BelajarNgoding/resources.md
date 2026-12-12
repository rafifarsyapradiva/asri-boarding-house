# Bedah folder `resources/` Asri Boarding House

Semua bahan mentah antarmuka di proyek Laravel 12 ini tinggal di dalam `resources/`. Total ada 147 file di sini: 1 stylesheet CSS, 3 file JavaScript, dan 143 template Blade. Browser tidak pernah mengambil file di folder ini secara langsung. Template Blade dikompilasi ke PHP di `storage/framework/views/`, sedangkan CSS dan JS diproses Vite terlebih dulu lalu keluar sebagai bundle ber-hash di `public/build/`.

Kalau kamu sempat mencari folder `lang/` untuk terjemahan, folder itu memang tidak ada, baik di `resources/lang/` maupun di root `lang/`. Aplikasi masih memakai teks bawaan framework Laravel 12, sementara pemanggilan helper `__('...')` di beberapa view mengembalikan string aslinya langsung karena teks UI sudah ditulis dalam bahasa Indonesia (dengan sedikit sisa label Inggris bawaan Laravel Breeze).

## Daftar isi folder `resources/`

Struktur folder `resources/` terbagi menjadi tiga direktori utama: `css/`, `js/`, dan `views/`. Di dalam `views/`, template dikelompokkan berdasarkan area akses dan format output.

```text
resources/
├── css/
│   └── app.css                                    (352 baris) Tailwind v3 + token tema Neo-Brutalisme & kelas .admin-*
├── js/
│   ├── app.js                                     (132 baris) Entry point Vite: Axios, Alpine.js, themeToggle, guard OAuth
│   ├── bootstrap.js                               (32 baris)  Konfigurasi instance Axios (window.axios)
│   └── components/
│       └── guest-chat.js                          (450 baris) Engine live chat pengunjung publik (cookie, localStorage, polling)
└── views/                                         (143 file Blade)
    ├── dashboard.blade.php                        Sisa Breeze; tidak dipanggil controller karena /dashboard langsung redirect
    ├── welcome.blade.php                          Sisa bawaan Laravel 12; tidak terpakai
    ├── layouts/                                   (9 file) Kerangka utama halaman, sidebar, topbar, navbar, email
    │   ├── app.blade.php                          Shell utama Admin & Penyewa (Alpine, modal konfirmasi, toast, formatter Rupiah)
    │   ├── admin-sidebar.blade.php                Sidebar kiri bersama Admin, Penyewa Aktif, dan Penyewa Pending
    │   ├── admin-topbar.blade.php                 Header sticky atas (hamburger mobile, toggle tema, dropdown akun)
    │   ├── guest.blade.php                        Layout halaman autentikasi (login, register, reset password, profil awal)
    │   ├── landing.blade.php                      Shell publik (navbar, footer, WA float, guest chat, bottom bar, GSAP, tracking WA)
    │   ├── navigation-landing.blade.php           Navbar sticky landing page + menu hamburger mobile
    │   ├── navigation.blade.php                   Navbar atas fallback lama untuk layouts/app saat role bukan admin/penyewa
    │   ├── penyewa.blade.php                      Wrapper 9 baris menuju <x-app-layout> (saat ini belum dipakai view mana pun)
    │   └── email.blade.php                        Layout tabel XHTML inline-CSS untuk semua email notifikasi
    ├── components/                                (26 file) Komponen Blade anonim (<x-...>)
    │   ├── auth/
    │   │   ├── google-button.blade.php            Tombol "Masuk dengan Google" (tema neobrutalism / modern)
    │   │   └── password-input.blade.php           Input kata sandi dengan toggle lihat/sembunyikan berbasis Alpine
    │   ├── landing/
    │   │   ├── cta-whatsapp.blade.php             Blok ajakan booking + tombol chat WhatsApp
    │   │   ├── facility-card.blade.php            Kartu fasilitas kost (emoji, judul, deskripsi)
    │   │   ├── faq-item.blade.php                 Item akordeon FAQ berbasis Alpine
    │   │   ├── kamar-card.blade.php               Kartu unit kamar (foto shimmer, status, fasilitas, tombol pesan/WA)
    │   │   └── review-card.blade.php              Kartu testimoni penyewa (rating bintang 1-5, avatar/inisial)
    │   ├── application-logo.blade.php             SVG logo rumah & daun "ASRI BOARDING HOUSE"
    │   ├── auth-session-status.blade.php          Kotak status sesi di halaman auth
    │   ├── dropdown.blade.php                     Menu dropdown Alpine (@click.outside)
    │   ├── dropdown-link.blade.php                Tautan item di dalam dropdown
    │   ├── flash-message.blade.php                Banner flash session success, error, dan list $errors validasi
    │   ├── guest-chat-widget.blade.php            Tombol & panel live chat tamu + muat guest-chat.js via @vite
    │   ├── icon.blade.php                         Peta 9 ikon SVG inline lewat prop name
    │   ├── input-error.blade.php                  Daftar pesan error validasi di bawah input
    │   ├── modal.blade.php                        Modal dialog Alpine dengan focus trap (dipakai hapus akun)
    │   ├── nav-link.blade.php                     Link navigasi desktop untuk layouts/navigation.blade.php
    │   ├── reservation-status-badge.blade.php     Badge status reservasi (pending, dp, lunas, dikonfirmasi, batal)
    │   ├── responsive-nav-link.blade.php          Link navigasi mobile untuk layouts/navigation.blade.php
    │   ├── toast.blade.php                        Toast mengambang Alpine dari session flash (hilang otomatis 4,5 detik)
    │   ├── wa-float-button.blade.php              Tombol WhatsApp mengambang kanan bawah pada landing page
    │   └── [sisa Breeze belum terpakai]           danger-button, input-label, primary-button, secondary-button, text-input
    ├── landing/                                   (9 file) Halaman publik tanpa wajib login
    │   ├── index.blade.php                        Beranda lengkap (hero, filter/cek ketersediaan AJAX, promo, FAQ, Google Maps)
    │   ├── kamar-list.blade.php                   Katalog kamar dengan filter tipe & pencarian server-side + pagination
    │   ├── show.blade.php                         Detail kamar, pilih paket promo, kalkulator harga AJAX, form booking
    │   ├── fasilitas.blade.php                    Daftar fasilitas kost
    │   ├── cara-booking.blade.php                 Panduan langkah pemesanan + FAQ singkat
    │   ├── testimoni.blade.php                    Daftar lengkap ulasan penyewa
    │   ├── tentang-kami.blade.php                 Profil kost, visi misi, dan galeri tipe kamar
    │   ├── faq.blade.php                          Halaman FAQ lengkap dengan akordeon
    │   └── galeri.blade.php                       Galeri foto kost dengan pencarian lokal & modal lightbox keyboard
    ├── auth/                                      (16 file) Portal autentikasi terpisah per peran
    │   ├── reservasi-login.blade.php              Login publik/calon penyewa + tombol Google OAuth
    │   ├── reservasi-register.blade.php           Registrasi akun calon penyewa + tombol Google OAuth
    │   ├── penyewa-login.blade.php                Login khusus portal penyewa + tombol Google OAuth
    │   ├── penyewa-forgot-password.blade.php      Form lupa password jalur /penyewa/*
    │   ├── penyewa-reset-password.blade.php       Form reset password jalur /penyewa/*
    │   ├── admin-login.blade.php                  Login khusus admin (tanpa Google OAuth)
    │   ├── admin-forgot-password.blade.php        Form lupa password admin
    │   ├── admin-reset-password.blade.php         Form reset password admin
    │   ├── admin-force-change-password.blade.php  Paksa ganti password pertama kali bagi admin
    │   ├── complete-profile.blade.php             Lengkapi profil (nama/no HP) pasca login Google atau akun belum lengkap
    │   ├── forgot-password.blade.php              Form lupa password jalur umum /forgot-password
    │   ├── reset-password.blade.php               Form reset password jalur umum /reset-password/{token}
    │   ├── confirm-password.blade.php             Konfirmasi ulang password sebelum aksi sensitif
    │   ├── verify-email.blade.php                 Pemberitahuan verifikasi email
    │   └── [sisa Breeze belum terpakai]           login.blade.php, register.blade.php
    ├── admin/                                     (48 file) Konsol manajemen pengelola kost
    │   ├── dashboard.blade.php                    Ringkasan KPI, grafik Chart.js 12 bulan & okupansi, tagihan terbaru
    │   ├── calendar/index.blade.php               Kalender kontrol 42 sel (Alpine + AJAX events, filter 4 kategori)
    │   ├── kamar/                                 index, create, edit, show + partials/{facilities-checkboxes, facility-modal}
    │   ├── fasilitas/                             index + partials/modal (CRUD fasilitas berbasis AJAX)
    │   ├── penyewa/                               index, create, edit, show, checkout (pengembalian deposit & denda)
    │   ├── reservasi/                             index, show (detail booking + @include('reservasi.chat-box'))
    │   ├── tagihan/                               index, show (verifikasi bayar cash & tautan cetak nota)
    │   ├── pengeluaran/                           index, create, edit, show, _form (catatan biaya operasional + foto nota)
    │   ├── laporan/index.blade.php                Laporan pemasukan & pengeluaran dengan tombol ekspor PDF/Excel
    │   ├── keluhan/                               index, show (tanggapan & perubahan status keluhan penyewa)
    │   ├── guest-chats/index.blade.php            Inbox live chat tamu dua kolom dengan polling adaptif
    │   ├── notifikasi/index.blade.php             Broadcast pengumuman WA/Email & log pengiriman dengan tombol retry
    │   ├── notifikasi-khusus/index.blade.php      Log notifikasi internal khusus admin
    │   ├── reviews/                               index, create, edit + partials/form (CMS testimoni)
    │   ├── gallery/                               index, create, edit + partials/form (CMS foto galeri)
    │   ├── faq/                                   index, create, edit, _form (CMS FAQ)
    │   ├── peraturan/                             index, create, edit, _form (CMS tata tertib kost)
    │   ├── settings/index.blade.php               CMS branding, hero, kontak WA/Maps, rekening, promo, Tentang Kami
    │   └── profile/edit.blade.php                 Profil & keamanan akun admin
    ├── penyewa/                                   (13 file) Portal penyewa aktif & calon penyewa pending
    │   ├── dashboard.blade.php                    Dashboard penyewa aktif (Chart.js, info kamar, bayar tagihan Midtrans)
    │   ├── dashboard-pending.blade.php            Dashboard tunggu bagi penyewa yang reservasinya belum aktif
    │   ├── tagihan/{index, show}.blade.php        Daftar tagihan bulanan & detail bayar via Midtrans Snap / transfer manual
    │   ├── keluhan/{index, create, show}.blade.php Pelaporan keluhan fasilitas (dengan upload foto) & pantau status
    │   ├── notifikasi/index.blade.php             Riwayat pengumuman & notifikasi untuk penyewa
    │   ├── peraturan.blade.php                    Daftar peraturan & tata tertib kost
    │   ├── riwayat-pembayaran.blade.php           Rekap histori pembayaran reservasi dan tagihan bulanan
    │   ├── riwayat-chat.blade.php                 Daftar ruang diskusi reservasi milik penyewa
    │   ├── chat.blade.php                         Halaman ruang chat mandiri (memuat @include('reservasi.chat-box'))
    │   └── kelola-akun.blade.php                  Pengaturan akun penyewa bertab Alpine (Profil Saya & Ubah Password)
    ├── reservasi/                                 (3 file) Alur transaksi reservasi & ruang diskusi
    │   ├── index.blade.php                        Daftar riwayat pemesanan milik penyewa
    │   ├── show.blade.php                         Stepper 5 tahap, rincian DP/lunas, chat-box, tombol bayar Midtrans Snap
    │   └── chat-box.blade.php                     Partial kotak chat diskusi reservasi (dipakai admin & penyewa)
    ├── profile/                                   (4 file) Form profil bersama
    │   ├── edit.blade.php                         Halaman profil non-penyewa (menyusun 3 partial secara vertikal)
    │   └── partials/                              update-profile-information-form, update-password-form, delete-user-form
    ├── emails/                                    (6 file) Template body email turunan layouts/email.blade.php
    │   └── broadcast-kustom, pembayaran-sukses, reset-password, tagihan-baru, tagihan-reminder, welcome-penyewa
    ├── pdf/                                       (5 file) Template ekspor PDF server-side via DomPDF
    │   ├── layouts/master.blade.php               Master HTML/CSS PDF Neo-Brutalist (header, tabel, badge, nomor halaman)
    │   └── laporan-keuangan, laporan-pengeluaran, laporan-penyewa, nota-pembayaran (lama, masih dites di PdfViewTest)
    ├── nota/
    │   └── cetak.blade.php                        Pratinjau nota HTML + generator PDF A5 langsung di browser via html2pdf.js
    └── vendor/
        └── pagination/
            └── neo-brutalist.blade.php            Template pagination kustom bergaya Neo-Brutalist (dipakai di 21 halaman)
```

## Isi dan fungsi tiap lapisan

### Styling Tailwind CSS dan tema Neo-Brutalisme (`resources/css/app.css`)

Seluruh tampilan web memakai gaya Neo-Brutalisme: sudut kotak tajam (`rounded-none`), garis tepi tebal 2px sampai 4px berwarna hitam pekat, bayangan solid tanpa blur (`box-shadow: 4px 4px 0px 0px`), dan aksen kuning (`#facc15`). Di `resources/css/app.css`, warna border dan bayangan dikendalikan lewat CSS custom properties pada `:root` (`--neo-border-color`, `--neo-focus-ring-color`, `--neo-shadow-1` sampai `--neo-shadow-8`). Saat class `.dark` aktif di elemen `<html>`, nilai `--neo-border-color` otomatis dibalik dari `#000000` ke `#ffffff` dan ring fokus keyboard berubah ke biru muda (`#60a5fa`).

File `app.css` memakai direktif Tailwind v3 (`@tailwind base`, `@tailwind components`, `@tailwind utilities`), diproses lewat PostCSS (`postcss.config.js`) dan konfigurasi `tailwind.config.js` yang memasang `darkMode: 'class'` serta plugin `@tailwindcss/forms`. Di dalam `@layer base`, semua heading (`h1` sampai `h6`) diarahkan ke font `Space Grotesk`, sementara isi teks memakai `Plus Jakarta Sans`. Di `@layer utilities` ada class elevasi responsif (`.neo-card-shadow`, `.neo-btn-shadow`, `.neo-shadow-sm`, `.neo-btn-interactive`), sedangkan `@layer components` menampung komponen siap pakai untuk panel internal: `.admin-label`, `.admin-section-title`, `.admin-input`, `.admin-textarea`, `.admin-select`, `.admin-checkbox`, `.admin-card`, empat varian tombol `.admin-btn-{primary,secondary,danger,success}`, lima varian `.admin-badge-*`, sampai satu set kelas tabel `.admin-table*`.

Ada perhatian aksesibilitas yang rapi di bagian bawah `app.css`. Semua efek geser saat hover atau fokus dibungkus `@media (prefers-reduced-motion: no-preference)`, dan setiap input maupun tombol punya indikator `:focus-visible` kontras tinggi supaya navigasi keyboard tetap jelas.

### JavaScript frontend (`resources/js/`) dan interaksi per halaman

Proyek ini jalan tanpa Vue maupun React. Urusan interaksi di browser ditangani oleh bundle Vite di `resources/js/`, Alpine.js 3 yang ditulis langsung di atribut Blade, plus beberapa blok Vanilla JS memakai `fetch()` bawaan browser pada halaman tertentu.

Isi folder `resources/js/` sendiri ringkas, cuma tiga file:
- `resources/js/bootstrap.js` mengekspor `configureAxios()` yang membuat instance Axios dengan header default `X-Requested-With: XMLHttpRequest` lalu menaruhnya di `window.axios`. Uniknya, seluruh panggilan AJAX aktif di proyek sekarang justru memakai `fetch()`, jadi `window.axios` baru sebatas terpasang dan siap pakai.
- `resources/js/app.js` menjadi entry point utama yang dimuat lewat `@vite` di layout web. Begitu halaman terbuka, `initializeApp()` memanggil `configureAxios()`, menghidupkan Alpine.js (`window.Alpine = Alpine`), mendaftarkan komponen Alpine `themeToggle` (membaca dan menyimpan preferensi tema lewat helper aman `getSafeStorage`/`setSafeStorage` supaya tidak error di mode Incognito yang memblokir `localStorage`), lalu memasang `initOAuthProtection()` untuk mengunci klik ganda pada semua tautan `a[href*="/auth/google"]` sembari mengganti teks tombol menjadi `"Menghubungkan ke Google..."`.
- `resources/js/components/guest-chat.js` menggerakkan widget live chat pengunjung publik di landing page. Vite membundelnya terpisah supaya hanya ikut terunduh saat `<x-guest-chat-widget />` dirender. Di dalamnya ada logika buka-tutup panel, sinkronisasi token `guest_chat_token` antara cookie (berlaku 30 hari) dan `localStorage`, validasi format nomor HP Indonesia (`08`/`628`/`+628`), 5 tombol pertanyaan cepat, kirim pesan, serta polling adaptif. Jeda polling mulai di 4 detik; kalau 3 putaran berturut-turut tidak ada balasan masuk, jedanya melambat bertahap tiap 2 detik sampai mentok di 8 detik, dan langsung berhenti begitu tab disembunyikan (`visibilitychange`) atau jendela kehilangan fokus (`blur`).

Di luar `resources/js/`, beberapa halaman Blade menyisipkan script inline atau CDN supaya beban halaman lain tetap ringan.

Untuk ruang obrolan terautentikasi, `reservasi/chat-box.blade.php` dan inbox `admin/guest-chats/index.blade.php` memakai pola polling adaptif yang sejenis dengan `guest-chat.js`. Di `chat-box.blade.php`, interval polling merentang antara 4 sampai 20 detik, menangani status HTTP 401, 403, 404, dan 419 (otomatis reload sekali memakai flag `sessionStorage` kalau sesi habis), lalu berhenti saat tab ditutup atau tidak aktif (`visibilitychange`, `blur`, `beforeunload`, `pagehide`). Di `admin/guest-chats/index.blade.php`, polling isi pesan berjalan 4 sampai 8 detik dengan penghitung `pollGeneration` untuk membuang respons lama ketika admin cepat berpindah thread, sementara daftar thread di kolom kiri disegarkan tiap 10 detik selama tab terbuka.

Kalender kontrol di `admin/calendar/index.blade.php` juga ditulis sendiri pakai Alpine.js (`calendarController`) tanpa library kalender eksternal. Komponen ini menyusun grid 42 sel (6 baris x 7 kolom), menarik data agenda lewat `fetch()`, otomatis menempelkan pin radar tanggal 1 (generate tagihan) dan tanggal 10 (jatuh tempo), menyediakan 4 filter checkbox (`check-in`, `check-out`, `survey`, `tagihan`), serta membuka modal detail saat tanggal diklik.

Untuk visualisasi angka, `admin/dashboard.blade.php` dan `penyewa/dashboard.blade.php` memuat Chart.js dari `cdn.jsdelivr.net` lewat `@push('scripts')`. Dashboard admin menampilkan grouped bar chart pemasukan vs pengeluaran 12 bulan terakhir dan grafik okupansi kamar, sedangkan dashboard penyewa menampilkan bar chart pengeluaran sewa 12 bulan serta doughnut chart status tagihan.

Di sisi halaman publik, `layouts/landing.blade.php` memuat GSAP 3.12.5 beserta ScrollTrigger dari `cdn.jsdelivr.net` untuk animasi hero, tombol magnetik khusus desktop (`>= 1024px`), dan scroll reveal kartu. `landing/galeri.blade.php` menambah filter pencarian lokal dan modal lightbox yang mendukung navigasi tombol panah kiri/kanan serta `Escape`. Sementara itu, `landing/index.blade.php` mengecek kamar kosong lewat `fetch()` + `AbortController` sambil menyinkronkan query URL lewat `history.replaceState`, `landing/show.blade.php` menghitung estimasi harga dan minimal DP 30% secara langsung saat tipe sewa atau durasi diganti, dan manajemen fasilitas (`admin/fasilitas/index.blade.php` serta `admin/kamar/partials/facility-modal.blade.php`) memakai modal AJAX untuk tambah/edit/hapus fasilitas lalu menyegarkan daftar checkbox di form kamar tanpa membuang isian lain. Terakhir, `nota/cetak.blade.php` memuat `html2pdf.js` 0.10.1 dari `cdnjs.cloudflare.com` untuk mengubah kontainer `#nota-container` menjadi file PDF A5 portrait langsung di browser.

### Pembagian template Blade dan komponen UI (`resources/views/`)

Layout utama di `resources/views/layouts/` memang dibuat berbeda-beda menyesuaikan target tampilannya. `layouts/app.blade.php` dipakai bersama oleh konsol admin dan portal penyewa. Di dalamnya sudah terpasang script anti-flicker dark mode di `<head>`, penyesuaian kontras OLED dark mode, pemformat angka otomatis untuk input `.rupiah-input` (menyinkronkan angka mentah ke input hidden lewat atribut `data-target`), modal konfirmasi global `window.brutalistConfirm()` yang otomatis mencegat submit form beratribut `data-confirm`, serta helper `window.showToast()`.

Ada satu penamaan yang sering bikin developer baru bingung: `layouts/admin-sidebar.blade.php` dan `layouts/admin-topbar.blade.php` memang berawalan `admin-`, padahal keduanya melayani admin sekaligus penyewa. Di `admin-sidebar.blade.php`, daftar menu otomatis bercabang sesuai akun yang login: menu lengkap pengelola untuk `$user->isAdmin()`, menu penyewa aktif untuk `$user->isActiveTenant()`, atau menu ringkas khusus calon penyewa yang masih menunggu aktivasi kamar.

Dari 26 file di `resources/views/components/`, 14 di antaranya komponen buatan proyek sendiri: `auth/google-button`, `auth/password-input`, lima komponen `landing/*` (`cta-whatsapp`, `facility-card`, `faq-item`, `kamar-card`, `review-card`), `guest-chat-widget`, `wa-float-button`, `flash-message`, `toast`, `icon`, `reservation-status-badge`, dan `application-logo`. Tujuh komponen bawaan Breeze masih dipakai setelah gayanya diubah ke Neo-Brutalisme (`dropdown`, `dropdown-link`, `auth-session-status`, `input-error`, `modal` pada form hapus akun, serta `nav-link` dan `responsive-nav-link` pada fallback `layouts/navigation.blade.php`). Sisanya, lima komponen bawaan Breeze (`danger-button`, `input-label`, `primary-button`, `secondary-button`, `text-input`) sudah tidak dipanggil view mana pun karena form di aplikasi pindah ke kelas `.admin-btn-*`, `.admin-label`, dan `.admin-input` di `app.css`.

Untuk form CRUD admin yang dipakai bersama halaman create dan edit, proyek memakai partial `@include`: `admin/faq/_form`, `admin/pengeluaran/_form`, `admin/peraturan/_form`, `admin/gallery/partials/form`, `admin/reviews/partials/form`, `admin/fasilitas/partials/modal`, serta `admin/kamar/partials/facilities-checkboxes` dan `facility-modal`. Di daftar tabel, 21 halaman di area admin, penyewa, dan reservasi memanggil `->links('vendor.pagination.neo-brutalist')` (total 23 pemanggilan karena laporan admin dan riwayat pembayaran penyewa punya dua tabel paginasi) agar tombol navigasi halaman tetap kotak tegas.

Dua kelompok template dokumen di luar tampilan browser sengaja tidak memuat `@vite` maupun Tailwind. Enam template di `resources/views/emails/` mewarisi `layouts/email.blade.php` berbasis tabel XHTML dan inline CSS supaya tidak berantakan di Gmail atau Outlook. Sementara itu, folder `resources/views/pdf/` (4 template isi + `pdf/layouts/master.blade.php`) memakai CSS ramah DomPDF lengkap dengan `@page` dan `counter(page)`. Ketiga laporan admin (`laporan-keuangan`, `laporan-pengeluaran`, `laporan-penyewa`) diekspor server-side lewat `DompdfGenerator`, sedangkan cetak nota pembayaran sekarang sudah beralih ke `nota/cetak.blade.php` (`html2pdf.js`); file `pdf/nota-pembayaran.blade.php` tersisa sebagai template lama yang masih diuji di `PdfViewTest.php`.

## Nyambung ke mana saja

Isi folder `resources/` terhubung langsung ke lapisan backend Laravel, pipeline kompilasi Vite, dan beberapa integrasi pihak ketiga di sisi browser.

### Koneksi ke routes, controllers, view composer, mail, dan PDF

Hampir semua rute GET di `routes/web.php` berakhir di `return view(...)` milik controller.

| Area view di `resources/views/` | Controller / class pemanggil | Rute utama di `routes/web.php` atau pemicu |
| --- | --- | --- |
| `landing/*` (9 view) | `Public\LandingController` | `/`, `/kamar`, `/kamar/{kamar}`, `/fasilitas`, `/cara-booking`, `/testimoni`, `/tentang-kami`, `/faq`, `/galeri` |
| `auth/*` (14 view aktif) | `ReservasiAuthController`, `AdminLoginController`, `PenyewaLoginController`, `AdminPasswordResetController`, `PenyewaPasswordResetController`, `Admin\ProfileController`, `ProfileCompletionController`, `ConfirmablePasswordController`, `EmailVerificationPromptController` | `/reservasi/{login,register}`, `/admin/{login,forgot-password,reset-password,force-change-password}`, `/penyewa/{login,forgot-password,reset-password}`, `/forgot-password`, `/reset-password/{token}`, `/profil/complete`, `/confirm-password`, `/verify-email` |
| `admin/*` (48 view) | 19 controller di `App\Http\Controllers\Admin\*` | Grup prefix `/admin` dengan middleware `auth`, `role:admin`, `ensure.profile.complete`, `ensure.password.changed` |
| `penyewa/*` & `reservasi/*` (16 view) | `Penyewa\DashboardController`, `Penyewa\ReservasiController`, `Penyewa\TagihanController`, `Penyewa\KeluhanController`, `Penyewa\NotifikasiController`, `ProfileController` | Grup prefix `/penyewa` (sebagian dilindungi `ensure.tenant.active`) serta `/profile` dan `/penyewa/profile` |
| `profile/*` (4 view) | `ProfileController` (merender `penyewa.kelola-akun` untuk penyewa, `profile.edit` untuk non-penyewa) | `/profile`, `/penyewa/profile` |
| `nota/cetak.blade.php` | `Admin\TagihanController::cetakNota()`, `Penyewa\TagihanController::cetakNota()` | `/admin/nota/{pembayaran}/cetak`, `/penyewa/nota/{pembayaran}/cetak` |
| `emails/*` (6 view) | `App\Mail\TagihanBulanMail`, `App\Mail\NotificationMail` (via `NotifikasiService`), `App\Notifications\BaseResetPasswordNotification` | Dipicu antrean job notifikasi (`KirimNotifikasi*Job`, `KirimWelcomeMessageJob`, broadcast admin) dan reset password |
| `pdf/*` (3 laporan aktif) | `Admin\LaporanController::exportPdf()`, `Admin\PenyewaController::exportPdf()`, `Admin\PengeluaranController::exportPdf()` via `DompdfGenerator` / `Dompdf` | `/admin/laporan/export-pdf`, `/admin/penyewa/export-pdf`, `/admin/pengeluaran/export-pdf` |

Selain kiriman data dari controller, ada dua pemasok otomatis dari dalam `app/`. Pertama, `App\Http\View\Composers\LayoutSettingComposer` yang didaftarkan di `AppServiceProvider::registerViewComposers()` untuk 9 pola view (`layouts.landing`, `layouts.navigation-landing`, `layouts.guest`, `layouts.navigation`, `layouts.app`, `layouts.admin-sidebar`, `landing.*`, `penyewa.*`, `auth.*`). Composer ini menyuntikkan 18 variabel CMS seperti `$waNumber`, `$logoText`, `$logoIcon`, `$heroTitle`, `$heroImage`, `$contactAddress`, `$googleMapsEmbed`, teks Tentang Kami, dan judul promo. Nilainya disimpan di properti statis per-request supaya query `Setting` tidak berulang di tiap partial.

Kedua, dua class View Component di `app/View/Components/`: `AppLayout` dan `GuestLayout`. Saat `<x-app-layout>` dipanggil, `AppLayout::shouldUseBrutalistHeader()` otomatis menentukan `$isBrutalistHeader` sehingga rute `reservasi.*`, `penyewa.*`, `admin.*`, `profile.*`, dan penyewa non-aktif mendapat header kuning Neo-Brutalist. Sementara `<x-guest-layout size="lg">` divalidasi oleh `GuestLayout` terhadap daftar `['sm', 'md', 'lg', 'xl', 'full']` dengan fallback `md` sebelum merender `layouts/guest.blade.php`.

### Pipeline kompilasi aset Vite

Konfigurasi di `vite.config.js` memakai `laravel-vite-plugin` dengan `refresh: true` dan mendaftarkan 3 entry point:
- `resources/css/app.css` -> `public/build/assets/app-[hash].css`
- `resources/js/app.js` -> `public/build/assets/app-[hash].js`
- `resources/js/components/guest-chat.js` -> `public/build/assets/guest-chat-[hash].js`

Saat memindai kelas CSS yang dipakai, `tailwind.config.js` membaca `./resources/views/**/*.blade.php`, `./resources/js/**/*.js`, dan template pagination bawaan Laravel di `./vendor/laravel/framework/src/Illuminate/Pagination/resources/views/*.blade.php`. Output akhirnya dipetakan di `public/build/manifest.json` agar directive `@vite(...)` di `layouts/app.blade.php`, `layouts/landing.blade.php`, `layouts/guest.blade.php`, dan `components/guest-chat-widget.blade.php` selalu mencetak tag `<link>` dan `<script>` yang menunjuk ke file ber-hash terbaru.

### Integrasi di sisi browser (Midtrans, Google OAuth, dan endpoint AJAX)

Untuk pembayaran online, Midtrans Snap.js dimuat pada tiga halaman. `penyewa/dashboard.blade.php` dan `penyewa/tagihan/show.blade.php` membaca URL dari `config('midtrans.snap_url')` bersama `config('midtrans.client_key')`, sedangkan `reservasi/show.blade.php` memilih URL sandbox atau production berdasarkan `config('midtrans.is_production')`. Ketika tombol bayar ditekan, script menembak `POST /penyewa/pembayaran/{tagihan}/token` atau `POST /penyewa/reservasi/{reservasi}/token` (`Api\SnapTokenController`) untuk meminta `snap_token`, lalu membuka popup lewat `window.snap.pay(data.snap_token, ...)`.

Di jalur login pihak ketiga, tombol `<x-auth.google-button />` (pada `reservasi-login`, `reservasi-register`, dan `penyewa-login`, ditambah tombol manual di `landing/show.blade.php`) mengarah ke `GET /auth/google` (`SocialiteController::redirectToGoogle()`) sebelum kembali lewat `/auth/google/callback`. Di sisi klien, `initOAuthProtection()` pada `resources/js/app.js` mencegah klik berulang yang sering memicu error state mismatch.

Untuk pertukaran data tanpa reload halaman, view dan JS di `resources/` memanggil endpoint berikut:

| Endpoint | Sumber pemanggil | Kegunaan |
| --- | --- | --- |
| `POST /cek-ketersediaan` (`landing.cekKetersediaan`) | `landing/index.blade.php` | Cek kamar tersedia sesuai tanggal masuk dan durasi |
| `POST /kamar/{kamar}/hitung-harga` (`landing.hitungHarga`) | `landing/show.blade.php` | Hitung estimasi total sewa, diskon promo, dan DP 30% |
| `POST /analytics/track-whatsapp` (`analytics.track-whatsapp`) | `layouts/landing.blade.php` | Rekam klik tautan `wa.me` lewat `fetch(..., { keepalive: true })` |
| `POST /api/guest-chat/start`, `GET .../messages`, `POST .../send` | `resources/js/components/guest-chat.js` | Mulai sesi, polling pesan, dan kirim chat tamu publik (`routes/api.php`) |
| `GET /admin/guest-chats/threads`, `GET .../messages`, `POST .../send`, `POST .../close`, `DELETE /admin/guest-chats/{thread}` | `admin/guest-chats/index.blade.php` | Refresh daftar thread, polling pesan, balas, tutup, dan hapus obrolan tamu |
| `GET /chat-box/{reservasi}` & `POST /chat-box/{reservasi}` | `reservasi/chat-box.blade.php` | Polling dan kirim pesan diskusi reservasi antara admin dan penyewa |
| `GET /admin/kalender/events` (`admin.calendar.events`) | `admin/calendar/index.blade.php` | Ambil daftar agenda check-in, check-out, survei, dan tagihan per bulan |
| `GET /admin/fasilitas-list` & `POST/PUT/DELETE /admin/fasilitas` | `admin/fasilitas/index.blade.php`, `admin/kamar/partials/facility-modal.blade.php` | CRUD fasilitas master via modal dan refresh HTML checkbox kamar |

## Hubungan antar-tampilan dan alur render

Template Blade di proyek ini memakai dua gaya pewarisan sesuai area halamannya. Halaman publik, email, dan PDF menggunakan pola klasik `@extends` dengan `@section` / `@yield`, sementara halaman autentikasi, admin, penyewa, reservasi, dan profil memakai pola Blade Component berbasis slot (`<x-app-layout>`, `<x-guest-layout>`, `<x-slot name="header">`, dan `{{ $slot }}`).

Di jalur publik, kesembilan view di `landing/*` mewarisi `layouts/landing.blade.php`. Layout induknya memuat `@include('layouts.navigation-landing')`, menaruh isi halaman di `@yield('content')`, lalu memasang footer, `<x-wa-float-button>`, `<x-guest-chat-widget>` (yang turut memuat `resources/js/components/guest-chat.js` lewat `@vite`), bottom bar navigasi mobile, GSAP, dan pelacak klik WhatsApp.

Di jalur autentikasi, seluruh view di `auth/*` membungkus kontennya dalam `<x-guest-layout>`. Sebagian besar halaman login, register, dan reset password memakai `size="lg"` untuk kartu split dua kolom, sedangkan `complete-profile`, `confirm-password`, dan `verify-email` memakai ukuran bawaan `md`. Komponen yang rutin dipakai di dalamnya adalah `<x-auth.password-input>`, `<x-auth.google-button>`, `<x-auth-session-status>`, dan `<x-input-error>`.

Di konsol admin dan portal penyewa, setiap halaman dibungkus `<x-app-layout>`. Class `AppLayout` menghitung `$isBrutalistHeader` lalu merender `layouts/app.blade.php`. Karena role user aktifnya `admin` atau `penyewa`, layout menyertakan `@include('layouts.admin-sidebar')` dan `@include('layouts.admin-topbar')`, menaruh judul di `{{ $header }}`, memasukkan badan halaman ke `{{ $slot }}`, lalu mencetak modal konfirmasi global, kontainer toast, dan `@stack('scripts')` tempat halaman anak menyuntikkan Chart.js, kalender, atau Snap.js lewat `@push('scripts')`.

Beberapa partial juga dipakai lintas peran. `reservasi/chat-box.blade.php` di-`@include` di tiga tempat berbeda (`admin/reservasi/show.blade.php`, `reservasi/show.blade.php`, dan `penyewa/chat.blade.php`), sementara tiga partial di `profile/partials/*` dipakai bersama oleh `profile/edit.blade.php` (disusun vertikal) dan `penyewa/kelola-akun.blade.php` (dipecah jadi tab Alpine).

### Alur render dari request sampai browser

```mermaid
flowchart TD
    REQ["Request Browser (GET / POST)"] --> ROUTE["routes/web.php & Middleware"]
    ROUTE --> CTRL["Controller (Landing / Auth / Admin / Penyewa)"]

    CTRL --> BLADE["Blade View Engine"]
    VCOMP["LayoutSettingComposer (18 variabel CMS)"] --> BLADE
    COMPCLASS["AppLayout / GuestLayout Component"] --> BLADE

    BLADE --> L_LAND["layouts/landing.blade.php"]
    BLADE --> L_APP["layouts/app.blade.php"]
    BLADE --> L_GUEST["layouts/guest.blade.php"]
    BLADE --> L_DOC["layouts/email, pdf/layouts/master, nota/cetak"]

    L_LAND --> LAND_PARTS["navigation-landing + landing/* + x-landing.* + x-guest-chat-widget + GSAP"]
    L_APP --> APP_PARTS["admin-sidebar + admin-topbar + admin/* / penyewa/* / reservasi/* + @stack('scripts')"]
    L_GUEST --> GUEST_PARTS["auth/* + x-auth.google-button + x-auth.password-input"]

    VITE_SRC["resources/css/app.css + resources/js/*"] --> VITE{"Mode Vite?"}
    VITE -- "Dev: ada public/hot" --> HMR["Vite Dev Server (localhost:5173 HMR)"]
    VITE -- "Prod: npm run build" --> BUILD["public/build/manifest.json + assets/*-[hash]"]

    LAND_PARTS --> BROWSER["Render HTML di Browser"]
    APP_PARTS --> BROWSER
    GUEST_PARTS --> BROWSER
    HMR --> BROWSER
    BUILD --> BROWSER

    BROWSER --> INTERACT["Interaksi Client-Side: Alpine.js, fetch() AJAX/Polling, Midtrans Snap.js, Chart.js, Google OAuth"]
```

Di server, Laravel mengecek apakah file PHP hasil kompilasi template sudah ada dan belum kadaluarsa di `storage/framework/views/`. Kalau belum ada atau `.blade.php` baru diubah, Blade mengompilasinya sekali lalu mengeksekusinya dengan variabel dari controller dan `LayoutSettingComposer`. Browser menerima HTML beserta tag aset dari `@vite`, menjalankan script anti-flicker tema sebelum paint pertama, lalu mengaktifkan Alpine.js serta script interaktif lain setelah DOM siap.

## Development vs production, keamanan tampilan, dan troubleshooting

### Menjalankan aset saat development vs production

Saat coding di laptop, nyalakan `npm run dev` (atau langsung jalankan `composer run dev` supaya `php artisan serve`, `php artisan queue:listen`, dan `npm run dev` berjalan serentak lewat `concurrently`). Begitu dev server Vite menyala, `laravel-vite-plugin` membuat file sementara `public/hot`. Selama file itu ada, directive `@vite` mengarahkan browser ke server Vite (`http://127.0.0.1:5173` atau `[::1]:5173`) sehingga perubahan pada `resources/css/app.css`, `resources/js/*`, maupun file `.blade.php` langsung tampil lewat Hot Module Replacement tanpa perlu build ulang.

Saat mau deploy ke production (atau ingin mencoba mode build lokal pakai `npm run prod`), matikan `npm run dev` dulu lalu jalankan:

```powershell
npm run build
php artisan view:cache
```

Perintah `npm run build` membundel dan meminifikasi CSS serta JS ke `public/build/assets/` lengkap dengan hash konten di nama file, lalu menulis petanya ke `public/build/manifest.json`. Di server production, `php artisan view:cache` (otomatis ikut jalan saat `php artisan optimize`) mengompilasi seluruh 143 file Blade di awal deploy supaya server tidak perlu mengompilasi template di tengah trafik pengunjung. Karena `/public/build` dan `/public/hot` ada di `.gitignore`, proses deploy ke server baru selalu wajib menjalankan `npm ci && npm run build` di server atau pipeline CI/CD.

### Keamanan di lapisan Blade dan JavaScript

Blade mengamankan output variabel secara default lewat `{{ $variabel }}` yang menjalankan `htmlspecialchars()`. Output mentah `{!! ... !!}` di seluruh 143 file Blade hanya dipakai pada 6 titik:

1. `admin/pengeluaran/show.blade.php` (baris 93): `{!! nl2br(e($pengeluaran->keterangan)) ... !!}` aman karena teks tetap di-escape dulu lewat `e()` sebelum `nl2br()` mengubah baris baru menjadi `<br>`.
2. `components/landing/faq-item.blade.php` (baris 34): `{!! nl2br(e($jawaban)) !!}` memakai pola `e()` lalu `nl2br()`.
3. `emails/broadcast-kustom.blade.php` (baris 12): `{!! nl2br(e($pesan ?? '...')) !!}` juga memanggil `e()` sebelum `nl2br()`.
4. `components/icon.blade.php` (baris 18): `{!! $icons[$name] ?? '' !!}` hanya mengambil string `<path>` SVG statis dari array lokal di dalam komponen.
5. `reservasi/show.blade.php` (baris 86): `{!! $isCompleted ? '✓' : $stepNum !!}` hanya mencetak tanda centang atau angka langkah internal 1 sampai 5.
6. `landing/index.blade.php` (baris 438): `{!! $mapsEmbed !!}` mencetak tag `<iframe>` Google Maps dari pengaturan CMS. Sebelum masuk database, nilainya disaring ketat di `Admin\SettingController::update()` memakai rule `App\Rules\ValidGoogleMapsEmbed`. Rule itu mem-parsing HTML lewat `DOMDocument` dan `DOMXPath`, mewajibkan tepat satu tag `<iframe>` tanpa elemen anak, tanpa komentar HTML, dan tanpa teks di luar iframe, hanya meloloskan 11 atribut aman (menolak atribut event seperti `onload` atau `onerror`), lalu memastikan `src` memakai `https://` pada domain resmi `google.com` atau `google.co.id` dengan path `/maps/`.

Untuk urusan CSRF, semua form pengubah data (`POST`, `PUT`, `PATCH`, `DELETE`) membawa `@csrf` dan `@method(...)` bila diperlukan. Layout web juga meletakkan `<meta name="csrf-token" content="{{ csrf_token() }}">` di `<head>`, lalu seluruh panggilan `fetch()` ke rute web meneruskan nilai itu di header `X-CSRF-TOKEN`. Khusus endpoint `POST /api/guest-chat/*` di `routes/api.php`, jalurnya memang stateless tanpa session CSRF, tetapi dipagari rate limiter `throttle:5,1` (saat mulai sesi) dan `guest_chat_limiter` (30 request per menit per hash token atau IP).

Di sisi JavaScript, `resources/js/components/guest-chat.js` dan `window.showToast()` di `layouts/app.blade.php` membangun elemen pesan memakai `document.createElement()` dan `textContent` sehingga teks tidak pernah ditafsirkan sebagai HTML. Sementara itu, `reservasi/chat-box.blade.php` dan `admin/guest-chats/index.blade.php` menyaring seluruh string dari server lewat fungsi `escapeHtml()` sebelum memasukkannya ke `innerHTML`.

### Masalah umum dan cara menanganinya

Error `Vite manifest not found at: .../public/build/manifest.json` muncul ketika `npm run dev` sedang mati dan kamu belum pernah menjalankan `npm run build` (biasanya setelah clone repo baru). Solusinya cukup jalankan `npm install` lalu `npm run build`, atau hidupkan `npm run dev` kalau masih di lokal.

Kalau halaman mendadak tampil polos tanpa CSS dan console browser penuh error `ERR_CONNECTION_REFUSED` ke port `5173`, cek apakah file `public/hot` masih tertinggal. File ini sering nyangkut kalau terminal Vite ditutup paksa atau laptop sempat sleep. Hapus `public/hot` secara manual, atau nyalakan sebentar `npm run dev` lalu tutup normal dengan `Ctrl+C`.

Kalau perubahan kelas Tailwind di Blade atau `app.css` tidak kelihatan di browser, kemungkinan kamu tidak menyalakan `npm run dev` sehingga browser masih mengambil bundle lama di `public/build/assets/`. Jalankan ulang `npm run build`, dan cek array `content` di `tailwind.config.js` kalau kamu baru menambahkan folder baru. Hindari juga merakit kelas Tailwind dengan memotong string PHP seperti `'bg-' . $warna . '-400'` karena scanner Tailwind tidak akan menangkapnya; tulis nama kelas lengkap seperti yang dipakai `components/reservation-status-badge.blade.php`.

Error `View [nama.view] not found` di server production padahal di XAMPP lokal jalan lancar hampir selalu disebabkan perbedaan kapitalisasi huruf nama folder atau file, karena filesystem Linux case-sensitive sedangkan Windows tidak. Periksa juga penulisan pemisah titik (`.`) pada `view('admin.kamar.index')`, lalu bersihkan cache view dengan `php artisan view:clear`. Perintah yang sama (diikuti `php artisan view:cache` di production) juga menyelesaikan kasus teks Blade yang tidak berubah setelah deploy.

Kalau popup Midtrans Snap tidak muncul saat tombol bayar ditekan, buka tab Network di DevTools. Dua penyebab terseringnya adalah ekstensi AdBlock memblokir script `snap.js`, atau nilai `MIDTRANS_IS_PRODUCTION` di `.env` tertukar dengan pasangan `MIDTRANS_CLIENT_KEY` dan `MIDTRANS_SERVER_KEY`. Sementara kalau bagian hero di landing page tampak putih kosong, cek koneksi ke `cdn.jsdelivr.net`: class `.gsap-reveal` di `layouts/landing.blade.php` menyembunyikan elemen hero (`opacity: 0; visibility: hidden`) sampai GSAP selesai dimuat dan menjalankan `gsap.set(...)`, sehingga saat mesin lokal offline total elemen hero tetap tersembunyi.

### Ketidaksinkronan kecil di `resources/` saat ini

Ada enam hal kecil di folder `resources/` sekarang yang layak masuk daftar beres-beres tim supaya tidak bikin kaget saat maintenance:

1. Enam halaman landing mengirim prop `:cleanWa="$waNumber"` ke komponen yang mengharapkan `waNumber`: `landing/index.blade.php` dan `landing/kamar-list.blade.php` pada `<x-landing.kamar-card>`, serta `landing/cara-booking.blade.php`, `landing/faq.blade.php`, `landing/galeri.blade.php`, dan `landing/tentang-kami.blade.php` pada `<x-landing.cta-whatsapp>`. Akibatnya kedua komponen selalu jatuh ke fallback `config('reservasi.admin_wa')` dan mengabaikan nomor WhatsApp yang diubah admin di halaman Pengaturan Konten. Mengganti atributnya menjadi `:wa-number="$waNumber"` langsung menutup bug ini.
2. Di `layouts/app.blade.php` baris 293, helper `window.toggleScrollLock()` mencari elemen `document.querySelector('.brutalist-sidebar')` untuk mengunci scroll layar mobile ketika sidebar terbuka, tetapi kontainer sidebar di `layouts/admin-sidebar.blade.php` belum memiliki class `brutalist-sidebar`.
3. Dari 22 halaman yang memakai paginasi, tinggal `landing/kamar-list.blade.php` (baris 59) yang masih memanggil `{{ $kamarList->links() }}` standar Laravel daripada `->links('vendor.pagination.neo-brutalist')`.
4. Sebanyak 11 file di `resources/views/` sudah tidak dipanggil rute aplikasi aktif: `welcome.blade.php`, `dashboard.blade.php`, `auth/login.blade.php`, `auth/register.blade.php`, `layouts/penyewa.blade.php`, lima komponen Breeze (`primary-button`, `secondary-button`, `danger-button`, `input-label`, `text-input`), dan `pdf/nota-pembayaran.blade.php` (khusus file nota PDF ini masih dipertahankan karena dicek oleh `tests/Feature/PdfViewTest.php`).
5. `admin/fasilitas/index.blade.php` (baris 138 sampai 160) serta fallback di `admin/kamar/partials/facility-modal.blade.php` (baris 98 sampai 113) masih memakai fungsi `showToast` lokal yang menyambungkan `${message}` langsung ke `innerHTML`, padahal `layouts/app.blade.php` sudah menyediakan `window.showToast()` yang aman memakai `textContent`.
6. File `package.json` mencantumkan `@tailwindcss/vite` (`^4.0.0`) berdampingan dengan `tailwindcss` (`^3.1.0`), namun `vite.config.js` tidak mengimpornya sehingga build tetap memakai Tailwind v3 lewat PostCSS. Selain itu, di `layouts/email.blade.php` (baris 109), fallback alamat ketika `Setting::get('contact_address')` kosong masih tertulis `Jl. Asri No. 42, Sleman, Yogyakarta`, belum seragam dengan alamat Semarang di `config/settings.php` dan `LayoutSettingComposer`.
