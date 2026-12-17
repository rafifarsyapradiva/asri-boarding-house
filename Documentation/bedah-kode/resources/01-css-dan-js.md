[Kembali ke indeks master resources/](../kode-resources.md)

# Bedah kode `resources/` klaster 01: CSS dan JavaScript

Klaster ini membedah empat file frontend inti di `asri-boarding-house` yang dikompilasi oleh Vite lewat `vite.config.js`. Di sisi tampilan, `resources/css/app.css` mengatur seluruh sistem desain neobrutalisme dan komponen panel admin di atas Tailwind CSS v3. Di sisi perilaku browser, `resources/js/bootstrap.js` dan `resources/js/app.js` menyiapkan instance Axios, toggle dark mode Alpine.js, dan pelindung klik ganda OAuth Google, sedangkan `resources/js/components/guest-chat.js` menggerakkan widget live chat tamu secara mandiri.

## `resources/css/app.css` (352 baris)

**Konteks File**
File ini menjadi stylesheet utama proyek yang didaftarkan sebagai entry point di `vite.config.js`, lalu diproses PostCSS (`tailwindcss` v3 dan `autoprefixer`) dan dimuat lewat `@vite(['resources/css/app.css', 'resources/js/app.js'])` di `layouts/app.blade.php`, `layouts/guest.blade.php`, `layouts/landing.blade.php`, serta `welcome.blade.php`. Seluruh halaman publik dan panel admin bergantung pada file ini untuk token warna border/shadow neobrutalisme, mode gelap berbasis class `.dark` (sesuai `darkMode: 'class'` di `tailwind.config.js`), tipografi `Space Grotesk` dan `Plus Jakarta Sans`, hingga kelas komponen `.admin-*` dan `.neo-*`.

### Bedah Per Baris / Blok Kode

#### Baris 1-3: Direktif layer utama Tailwind CSS
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```
- Arti: Tiga direktif khusus Tailwind CSS v3 yang memerintahkan PostCSS menyuntikkan stylesheet reset dasar (`base`), kelas komponen (`components`), dan kelas utilitas (`utilities`) tepat di posisi masing-masing.
- Fungsi: Saat `npm run dev` atau `npm run build` berjalan, plugin `tailwindcss` mengganti ketiga baris ini dengan CSS hasil pemindaian file Blade dan JS yang terdaftar di `tailwind.config.js`, lalu mengurutkan seluruh `@layer` di bawahnya sesuai prioritas cascade Tailwind.
- Kegunaan: Menjadi fondasi seluruh kelas utilitas seperti `bg-yellow-400`, `border-4`, atau `dark:bg-slate-900` yang dipakai di setiap template Blade dan markup dinamis di `guest-chat.js`.
- Manfaat & Dampak: Urutan `base` -> `components` -> `utilities` menjaga agar kelas utilitas (misalnya `!py-2` atau `w-full` pada tombol admin) tetap bisa menimpa gaya komponen. Kalau salah satu baris dihapus atau urutannya ditukar, styling reset browser hilang atau utilitas Tailwind gagal menimpa komponen kustom.

#### Baris 5-27: Design tokens neobrutalisme pada `:root`
```css
/* =============================================================
 * DESIGN TOKENS (Clean Architecture & Centralized Configuration)
 * Centralized Design System Variables untuk Neobrutalisme Theme
 * ============================================================= */
:root {
    /* Color Tokens */
    --neo-border-color: #000000;
    --neo-focus-ring-color: #2563eb; /* Blue-600 untuk High-Contrast Focus Ring */
    
    /* Border Width & Durasi Animasi Tokens */
    --neo-border-width-sm: 2px;
    --neo-border-width-main: 4px;
    --neo-transition-fast: 150ms ease-in-out;
    --neo-transition-normal: 200ms ease-in-out;

    /* Elevation Shadow Tokens */
    --neo-shadow-1: 1px 1px 0px 0px var(--neo-border-color);
    --neo-shadow-2: 2px 2px 0px 0px var(--neo-border-color);
    --neo-shadow-3: 3px 3px 0px 0px var(--neo-border-color);
    --neo-shadow-4: 4px 4px 0px 0px var(--neo-border-color);
    --neo-shadow-6: 6px 6px 0px 0px var(--neo-border-color);
    --neo-shadow-8: 8px 8px 0px 0px var(--neo-border-color);
}
```
- Arti: Mendefinisikan variabel CSS global (CSS custom properties) di elemen akar dokumen (`<html>`) untuk warna garis tepi hitam pekat, warna cincin fokus biru kontras tinggi, ketebalan border 2px/4px, durasi transisi 150ms/200ms, dan enam tingkat bayangan keras tanpa blur (`0px 0px`).
- Fungsi: Browser menyimpan seluruh nilai variabel di scope `:root` dan mewariskannya ke setiap elemen turunan; setiap token `--neo-shadow-*` merujuk langsung ke `var(--neo-border-color)` sehingga warna bayangan otomatis mengikuti warna border.
- Kegunaan: Memusatkan estetika neobrutalisme (garis tegas + hard offset shadow) untuk semua input, kartu, tombol, badge, dan tabel admin di `asri-boarding-house`.
- Manfaat & Dampak: Mengubah ketebalan garis atau warna fokus cukup dari satu tempat tanpa membongkar puluhan file Blade. Hati-hati saat menghapus atau mengganti nama token `--neo-shadow-*` karena kelas `.admin-input`, `.admin-card`, `.admin-btn-*`, dan `.admin-table-container` langsung memakainya tanpa nilai fallback.

#### Baris 29-33: Pembalikan token otomatis untuk mode gelap
```css
.dark {
    /* Auto-cascading color inversion untuk Dark Mode */
    --neo-border-color: #ffffff;
    --neo-focus-ring-color: #60a5fa; /* Blue-400 */
}
```
- Arti: Menimpa nilai `--neo-border-color` menjadi putih (`#ffffff`) dan `--neo-focus-ring-color` menjadi biru lebih terang (`#60a5fa`) ketika class `.dark` aktif pada elemen.
- Fungsi: Begitu `document.documentElement` mendapat class `.dark` dari toggle tema di `app.js` atau skrip anti-FOUC di `<head>`, browser langsung menghitung ulang warna border dan seluruh `--neo-shadow-*` pada `<html>` lalu menurunkannya ke semua komponen.
- Kegunaan: Menjaga kontras garis tepi dan bayangan keras tetap terbaca jelas di atas latar gelap `bg-slate-800` dan `bg-slate-900` pada mode gelap panel admin maupun landing page.
- Manfaat & Dampak: Semua komponen `.admin-*` dan `.neo-*` otomatis beradaptasi ke dark mode tanpa perlu menulis ulang properti `dark:shadow-[...]` di setiap kelas CSS. Jika blok ini hilang, border dan bayangan hitam akan tenggelam menyatu dengan background gelap.

#### Baris 35-43: Tipografi dasar pada `@layer base`
```css
@layer base {
    h1, h2, h3, h4, h5, h6 {
        font-family: 'Space Grotesk', ui-sans-serif, system-ui, sans-serif;
    }

    body {
        font-family: 'Plus Jakarta Sans', ui-sans-serif, system-ui, sans-serif;
    }
}
```
- Arti: Menetapkan font bawaan `'Space Grotesk'` untuk seluruh elemen judul `h1` sampai `h6`, serta `'Plus Jakarta Sans'` untuk teks isi di `body`, lengkap dengan fallback font sistem.
- Fungsi: Karena ditaruh dalam `@layer base`, aturan ini hanya mengisi default elemen HTML mentah dan tetap kalah prioritas jika ada utilitas font Tailwind tertentu yang dipasang langsung pada elemen.
- Kegunaan: Memberi identitas visual yang konsisten antara judul bergaya geometris tegas dan paragraf yang nyaman dibaca di halaman katalog kos, formulir reservasi, dan dashboard admin; kedua webfont ini dimuat dari Google Fonts di layout Blade.
- Manfaat & Dampak: Developer tidak perlu menempelkan `font-heading` di setiap tag heading. Apabila dihapus, browser kembali memakai font sans-serif default Tailwind atau sistem operasi sehingga karakter visual neobrutalisme berkurang.

#### Baris 45-70: Utilitas bayangan neo-brutalist responsif
```css
@layer utilities {
    /* Neo-Brutalist Elevation Shadow Utilities */
    .neo-card-shadow {
        box-shadow: 4px 4px 0px 0px var(--neo-border-color);
    }
    @screen md {
        .neo-card-shadow {
            box-shadow: 6px 6px 0px 0px var(--neo-border-color);
        }
    }
    .neo-btn-shadow {
        box-shadow: 2px 2px 0px 0px var(--neo-border-color);
    }
    @screen sm {
        .neo-btn-shadow {
            box-shadow: 4px 4px 0px 0px var(--neo-border-color);
        }
    }
    .neo-shadow-sm {
        box-shadow: 1.5px 1.5px 0px 0px var(--neo-border-color);
    }
    @screen sm {
        .neo-shadow-sm {
            box-shadow: 2px 2px 0px 0px var(--neo-border-color);
        }
    }
```
- Arti: Membuat tiga kelas utilitas bayangan kustom yang ukurannya membesar mengikuti breakpoint layar: `.neo-card-shadow` (4px, naik ke 6px di `md`), `.neo-btn-shadow` (2px, naik ke 4px di `sm`), dan `.neo-shadow-sm` (1.5px, naik ke 2px di `sm`).
- Fungsi: Tailwind mengompilasi `@screen sm` menjadi `@media (min-width: 640px)` dan `@screen md` menjadi `@media (min-width: 768px)`, lalu merender hard shadow yang warnanya mengikuti `--neo-border-color`.
- Kegunaan: Dipakai di komponen publik dan autentikasi seperti `cta-whatsapp.blade.php`, `facility-card.blade.php`, serta `components/auth/google-button.blade.php` supaya bayangan di layar HP tidak terpotong atau terlihat terlalu tebal.
- Manfaat & Dampak: Mengurangi duplikasi kelas arbitrary Tailwind seperti `shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]` di markup Blade. Perlu diingat, direktif `@screen` adalah sintaks Tailwind v3; kalau suatu hari proyek bermigrasi penuh ke Tailwind v4, blok ini harus diubah ke `@media` standar agar build tidak error.

#### Baris 72-84: Utilitas animasi tombol interaktif `.neo-btn-interactive`
```css
    /* Interactive Button Transitions */
    .neo-btn-interactive {
        transition: transform var(--neo-transition-fast), box-shadow var(--neo-transition-fast), background-color var(--neo-transition-fast);
    }
    @media (prefers-reduced-motion: no-preference) {
        .neo-btn-interactive:hover:not(:disabled) {
            transform: translate(-2px, -2px);
        }
        .neo-btn-interactive:active:not(:disabled) {
            transform: translate(0px, 0px);
        }
    }
}
```
- Arti: Menambahkan efek gerak tombol khas neobrutalisme yang sedikit terangkat ke kiri atas (`-2px, -2px`) saat kursor mengarah ke tombol dan kembali rata (`0px, 0px`) saat diklik, hanya jika tombol tidak disabled dan pengguna tidak mengaktifkan preferensi pengurangan gerak di OS.
- Fungsi: Properti `transition` membatasi animasi secara spesifik pada `transform`, `box-shadow`, dan `background-color` selama `150ms`, sementara media query `prefers-reduced-motion: no-preference` menahan pergeseran koordinat bagi pengguna yang sensitif terhadap animasi.
- Kegunaan: Dipasang pada tombol OAuth Google (`google-button.blade.php`), tombol toggle tema dan menu profil di `layouts/admin-topbar.blade.php`, serta tombol publik lain yang ingin punya sensasi fisik ditekan.
- Manfaat & Dampak: Membatasi properti transisi jauh lebih ringan dibanding `transition: all` karena tidak memicu animasi yang tidak diinginkan pada perubahan layout. Jika `:not(:disabled)` dihilangkan, tombol nonaktif akan tetap bergerak seolah-olah bisa diklik.

#### Baris 86-101: Komponen label form dan judul seksi admin
```css
@layer components {
    /* ==========================================
     * FORM LABELS & GROUP TITLES
     * ========================================== */
    .admin-label {
        @apply block text-xs font-extrabold uppercase tracking-wider text-slate-900 dark:text-slate-200 mb-1.5 select-none;
    }

    .admin-section-title {
        @apply font-black text-sm text-black dark:text-white uppercase tracking-wider mb-4 pb-1;
        border-bottom: var(--neo-border-width-sm) solid var(--neo-border-color);
    }

    .admin-subtitle {
        @apply text-xs text-slate-700 dark:text-slate-300 mt-1 block font-bold;
    }
```
- Arti: Membuka `@layer components` dan menyusun tiga gaya tipografi khusus formulir admin: `.admin-label` untuk label field huruf kapital tebal yang tidak ikut tersorot saat klik cepat (`select-none`), `.admin-section-title` untuk pemisah kelompok form bergaris bawah 2px, dan `.admin-subtitle` untuk teks bantuan di bawah input atau judul.
- Fungsi: Direktif `@apply` menyalin deklarasi kelas utilitas Tailwind ke dalam satu selector CSS, sedangkan `border-bottom` pada `.admin-section-title` memakai variabel token agar warna garis ikut berubah saat dark mode.
- Kegunaan: Dipakai lintas form CRUD admin seperti pengelolaan kamar, penyewa, pengeluaran, FAQ, galeri, peraturan, dan pengaturan situs.
- Manfaat & Dampak: Semua form di back-office punya hierarki visual yang seragam dan mudah dipindai admin saat mengisi data panjang. Menghapus kelas ini akan membuat label dan teks keterangan di seluruh form admin turun kembali ke gaya HTML polos.

#### Baris 103-139: Komponen input, textarea, select, state fokus, dan modifier
```css
    /* ==========================================
     * INPUTS, TEXTAREAS & SELECTS (Clean Code & Accessibility)
     * ========================================== */
    .admin-input,
    .admin-textarea,
    .admin-select {
        @apply w-full rounded-none border-4 bg-white dark:bg-slate-900 px-4 py-2.5 text-sm font-bold text-slate-950 dark:text-slate-100 outline-none;
        border-color: var(--neo-border-color);
        box-shadow: var(--neo-shadow-3);
        transition: transform var(--neo-transition-fast), box-shadow var(--neo-transition-fast), border-color var(--neo-transition-fast);
    }

    /* Focus State & Focus-Visible Accessibility */
    .admin-input:focus,
    .admin-textarea:focus,
    .admin-select:focus {
        border-color: var(--neo-border-color);
        box-shadow: var(--neo-shadow-4);
    }

    /* Support keyboard navigation focus indicator (WCAG 2.1 AA) */
    .admin-input:focus-visible,
    .admin-textarea:focus-visible,
    .admin-select:focus-visible {
        outline: 2px solid var(--neo-focus-ring-color);
        outline-offset: 2px;
    }

    /* Modifiers */
    .admin-input {
        @apply placeholder-slate-400;
    }

    .admin-textarea {
        @apply placeholder-slate-400 h-24 resize-none;
    }
```
- Arti: Menyeragamkan seluruh field teks, textarea, dan dropdown admin agar bersudut siku (`rounded-none`), berbingkai 4px, punya bayangan 3px yang menebal jadi 4px saat fokus, serta menampilkan cincin fokus biru 2px saat dinavigasi memakai keyboard (`:focus-visible`). Khusus `.admin-textarea`, tinggi awalnya dikunci ke `6rem` (`h-24`) tanpa handle resize manual (`resize-none`).
- Fungsi: `outline-none` menghapus ring fokus bawaan browser saat klik mouse, lalu `:focus-visible` mengembalikannya secara terukur dengan warna kontras tinggi untuk navigasi tombol `Tab`.
- Kegunaan: Menggantikan puluhan kombinasi kelas Tailwind berulang di form input data kamar, profil penyewa, catatan tagihan, dan form CMS admin.
- Manfaat & Dampak: Pengguna keyboard tetap tahu field mana yang aktif (memenuhi standar aksesibilitas WCAG 2.1 AA) tanpa mengganggu estetika tajam saat klik mouse. Catatan kecil: `resize-none` pada `.admin-textarea` menjaga tata letak grid tidak berantakan, tetapi kalau admin butuh mengetik teks panjang seperti deskripsi peraturan, developer harus menimpa tingginya dengan utilitas seperti `h-40` di Blade.

#### Baris 140-159: Varian `.admin-select-sm` dan state `:disabled`
```css
    .admin-select-sm {
        @apply rounded-none border-2 bg-white dark:bg-slate-900 px-3 py-1.5 text-xs font-extrabold cursor-pointer text-slate-950 dark:text-slate-100 outline-none;
        border-color: var(--neo-border-color);
        box-shadow: var(--neo-shadow-2);
        transition: transform var(--neo-transition-fast), box-shadow var(--neo-transition-fast);
    }

    .admin-select-sm:focus-visible {
        outline: 2px solid var(--neo-focus-ring-color);
        outline-offset: 2px;
    }

    /* Input State: Disabled */
    .admin-input:disabled,
    .admin-textarea:disabled,
    .admin-select:disabled {
        @apply opacity-60 cursor-not-allowed bg-slate-100 dark:bg-slate-800 text-slate-500 dark:text-slate-400;
        box-shadow: var(--neo-shadow-1);
        transform: none !important;
    }
```
- Arti: Menyediakan varian dropdown ringkas `.admin-select-sm` dengan border 2px dan bayangan 2px, lalu mendefinisikan tampilan field nonaktif (`:disabled`) yang lebih pudar (`opacity-60`), kursor larangan, latar abu-abu, bayangan mengecil ke 1px, dan gerak dibekukan lewat `transform: none !important`.
- Fungsi: Saat atribut HTML `disabled` aktif pada input/textarea/select standar, browser langsung menurunkan kontras visual dan memblokir transformasi fokus dari blok media query di baris 327.
- Kegunaan: `.admin-select-sm` cocok untuk filter tabel atau pemilih jumlah baris di halaman daftar data admin, sedangkan state `:disabled` dipakai pada field read-only atau saat form sedang diproses.
- Manfaat & Dampak: Memberi sinyal jelas field mana yang tidak boleh diedit. Perhatikan bahwa `.admin-select-sm:disabled` belum masuk ke daftar selector baris 153-155, sehingga dropdown mini yang dinonaktifkan masih memakai gaya default browser dan belum mewarisi `cursor-not-allowed` dari blok ini.

#### Baris 161-177: Komponen `.admin-checkbox`
```css
    /* ==========================================
     * CHECKBOX & RADIO BUTTONS
     * ========================================== */
    .admin-checkbox {
        @apply rounded-none border-4 text-yellow-400 w-5 h-5 cursor-pointer outline-none;
        border-color: var(--neo-border-color);
        box-shadow: var(--neo-shadow-1);
    }

    .admin-checkbox:focus-visible {
        outline: 2px solid var(--neo-focus-ring-color);
        outline-offset: 2px;
    }

    .admin-checkbox:disabled {
        @apply opacity-50 cursor-not-allowed;
    }
```
- Arti: Mengatur tampilan kotak centang berukuran `20px x 20px` (`w-5 h-5`) bersudut tajam, border 4px, warna isi centang kuning (`text-yellow-400`), bayangan 1px, serta state fokus keyboard dan nonaktif.
- Fungsi: Bekerja bersama plugin `@tailwindcss/forms` (terdaftar di `tailwind.config.js`), yang memakai properti `color` (`text-yellow-400`) sebagai warna latar kotak checkbox saat dicentang.
- Kegunaan: Dipakai di form pemilihan fasilitas kamar, opsi status aktif/nonaktif, atau toggle boolean lain di halaman admin.
- Manfaat & Dampak: Ukuran 20px plus border 4px membuat checkbox jauh lebih gampang diklik dan serasi dengan input teks di sebelahnya. Jika plugin `@tailwindcss/forms` suatu saat dilepas dari `tailwind.config.js`, `text-yellow-400` tidak lagi mewarnai checkbox native browser dan perlu diganti ke `accent-yellow-400`.

#### Baris 179-191: Komponen panel kartu `.admin-card` dan `.admin-card-hover`
```css
    /* ==========================================
     * CARD PANELS & CONTAINERS
     * ========================================== */
    .admin-card {
        @apply bg-white dark:bg-slate-800 overflow-hidden rounded-none border-4 p-6 md:p-8;
        border-color: var(--neo-border-color);
        box-shadow: var(--neo-shadow-6);
        transition: transform var(--neo-transition-normal), box-shadow var(--neo-transition-normal);
    }

    .admin-card-hover {
        transition: transform var(--neo-transition-normal), box-shadow var(--neo-transition-normal);
    }
```
- Arti: Mendefinisikan wadah kartu utama admin `.admin-card` dengan latar putih/slate-800, padding responsif `1.5rem` sampai `2rem`, border 4px, dan bayangan besar 6px, sementara `.admin-card-hover` menyiapkan transisi 200ms untuk efek angkat saat di-hover (yang aturan transformnya ada di baris 334-337).
- Fungsi: Memisahkan gaya statis kartu dengan efek hover opt-in agar tidak semua wadah form ikut bergeser saat kursor lewat di atasnya.
- Kegunaan: `.admin-card` membungkus ringkasan statistik dashboard, blok form CRUD, dan detail penyewa/kamar; `.admin-card-hover` ditambahkan hanya pada kartu yang memang interaktif atau bisa diklik.
- Manfaat & Dampak: Memakai `overflow-hidden` pada `.admin-card` menahan elemen anak (seperti header berwarna atau gambar) agar tetap rapi di dalam bingkai 4px. Konsekuensinya, dropdown mengambang di dalam `.admin-card` bisa terpotong bila keluar dari batas kartu.

#### Baris 193-213: Struktur dasar tombol admin dan indikator fokus keyboard
```css
    /* ==========================================
     * BUTTONS (Clean Logic - State Management & Accessibility)
     * ========================================== */
    .admin-btn-primary,
    .admin-btn-secondary,
    .admin-btn-danger,
    .admin-btn-success {
        @apply inline-flex items-center justify-center py-3 px-6 min-h-[44px] border-4 rounded-none text-xs uppercase tracking-wider gap-2 cursor-pointer select-none outline-none;
        border-color: var(--neo-border-color);
        box-shadow: var(--neo-shadow-4);
        transition: transform var(--neo-transition-fast), box-shadow var(--neo-transition-fast), background-color var(--neo-transition-fast);
    }

    /* Button Focus Visible Keyboard Indicator */
    .admin-btn-primary:focus-visible,
    .admin-btn-secondary:focus-visible,
    .admin-btn-danger:focus-visible,
    .admin-btn-success:focus-visible {
        outline: 3px solid var(--neo-focus-ring-color);
        outline-offset: 3px;
    }
```
- Arti: Menyatukan struktur layout keempat varian tombol admin (`primary`, `secondary`, `danger`, `success`) dengan tinggi minimum 44px, border 4px, bayangan 4px, jarak ikon-teks `gap-2`, serta ring fokus keyboard lebih tebal (`3px` dengan jarak `3px`) dibanding input.
- Fungsi: Semua elemen `<button>` atau `<a>` yang memakai salah satu dari empat kelas ini langsung berbentuk flex container rata tengah yang nyaman disentuh di layar sentuh dan mudah dilihat saat dinavigasi memakai keyboard.
- Kegunaan: Dipakai di seluruh aksi CRUD panel admin, mulai dari tombol simpan FAQ, tambah kamar, tambah fasilitas, edit penyewa, sampai submit pengaturan.
- Manfaat & Dampak: Tinggi `min-h-[44px]` mengikuti rekomendasi target sentuh minimum WCAG/Apple HIG agar admin di tablet atau ponsel tidak salah tekan. Karena outline fokus berada di luar border 4px dengan `outline-offset: 3px`, garis fokus biru tidak tertabrak border hitam/putih.

#### Baris 215-243: State hover, active, dan disabled pada tombol admin
```css
    /* Button State: Hover (Non-disabled) */
    .admin-btn-primary:hover:not(:disabled),
    .admin-btn-secondary:hover:not(:disabled),
    .admin-btn-danger:hover:not(:disabled),
    .admin-btn-success:hover:not(:disabled) {
        box-shadow: var(--neo-shadow-6);
    }

    /* Button State: Active / Click (Non-disabled) */
    .admin-btn-primary:active:not(:disabled),
    .admin-btn-secondary:active:not(:disabled),
    .admin-btn-danger:active:not(:disabled),
    .admin-btn-success:active:not(:disabled) {
        box-shadow: var(--neo-shadow-2);
    }

    /* Button State: Disabled */
    .admin-btn-primary:disabled,
    .admin-btn-secondary:disabled,
    .admin-btn-danger:disabled,
    .admin-btn-success:disabled,
    .admin-btn-primary[aria-disabled="true"],
    .admin-btn-secondary[aria-disabled="true"],
    .admin-btn-danger[aria-disabled="true"],
    .admin-btn-success[aria-disabled="true"] {
        @apply opacity-50 cursor-not-allowed pointer-events-none;
        box-shadow: var(--neo-shadow-2);
        transform: none !important;
    }
```
- Arti: Mengatur perubahan kedalaman bayangan tombol berdasarkan interaksi: membesar ke 6px saat di-hover, menyusut ke 2px saat ditekan, dan mengunci tampilan pudar tanpa interaksi klik ketika atribut `disabled` atau `aria-disabled="true"` terpasang.
- Fungsi: Selektor `[aria-disabled="true"]` melengkapi `:disabled` karena tag `<a>` tidak punya atribut `disabled` bawaan HTML, sementara `pointer-events-none` memblokir klik mouse pada tombol nonaktif dan `transform: none !important` membatalkan gerak hover.
- Kegunaan: Memberi umpan balik taktil pada tombol aksi admin sekaligus menampilkan keadaan tombol terkunci saat proses submit atau ketika aksi tidak diizinkan.
- Manfaat & Dampak: Pemisahan perubahan `box-shadow` (di sini) dan perubahan `transform` (di baris 339-351) membuat pengguna dengan `prefers-reduced-motion: reduce` tetap mendapat umpan balik hover/klik lewat bayangan tanpa pusing akibat gerak posisi. Hati-hati pada tautan `<a aria-disabled="true">`: `pointer-events-none` hanya memblokir mouse, bukan tombol `Enter` dari keyboard, jadi logika pencegahan navigasi tetap perlu di sisi Blade/JS.

#### Baris 245-249: Varian warna empat tombol admin
```css
    /* Button Color Variants */
    .admin-btn-primary   { @apply bg-yellow-400 hover:bg-yellow-500 text-black font-black; }
    .admin-btn-secondary { @apply bg-slate-100 hover:bg-slate-200 dark:bg-slate-700 dark:text-slate-200 dark:hover:bg-slate-600 text-slate-900 font-extrabold; }
    .admin-btn-danger    { @apply bg-red-500 hover:bg-red-600 text-white font-extrabold; }
    .admin-btn-success   { @apply bg-emerald-500 hover:bg-emerald-600 text-black font-extrabold; }
```
- Arti: Menetapkan skema warna latar, warna hover, warna teks, dan ketebalan huruf untuk aksi utama (kuning-hitam), sekunder (abu-abu adaptif dark mode), berbahaya/hapus (merah-putih), dan konfirmasi sukses (hijau zamrud-hitam).
- Fungsi: Melengkapi kelas struktur tombol di baris 196-204 dengan identitas warna semantik masing-masing.
- Kegunaan: Membedakan tombol submit utama (`admin-btn-primary`), tombol batal/kembali (`admin-btn-secondary`), tombol hapus data (`admin-btn-danger`), dan tombol persetujuan/lunas (`admin-btn-success`) di seluruh modul admin.
- Manfaat & Dampak: Kombinasi `bg-yellow-400 text-black` dan `bg-emerald-500 text-black` menjaga rasio kontras warna tetap tinggi di light maupun dark mode tanpa perlu kelas `dark:` tambahan pada tiga varian berwarna cerah tersebut.

#### Baris 251-264: Komponen badge status `.admin-badge`
```css
    /* ==========================================
     * BADGE TAGS
     * ========================================== */
    .admin-badge {
        @apply px-2.5 py-1 text-xs font-black rounded-none border-2 inline-flex items-center select-none;
        border-color: var(--neo-border-color);
        box-shadow: var(--neo-shadow-1);
    }

    .admin-badge-success { @apply bg-emerald-400 text-black; }
    .admin-badge-info    { @apply bg-cyan-400 text-black; }
    .admin-badge-warning { @apply bg-amber-400 text-black; }
    .admin-badge-danger  { @apply bg-red-400 text-white; }
    .admin-badge-neutral { @apply bg-slate-200 dark:bg-slate-700 text-slate-900 dark:text-slate-100; }
```
- Arti: Membuat kelas dasar label status `.admin-badge` (border 2px, bayangan 1px, sudut siku) ditambah lima modifier warna: `success`, `info`, `warning`, `danger`, dan `neutral`.
- Fungsi: Memakai pola base + modifier, sehingga di Blade keduanya dipasang berpasangan seperti `class="admin-badge admin-badge-success"`.
- Kegunaan: Menampilkan status kamar (tersedia/terisi/maintenance), status pembayaran tagihan dan reservasi (lunas, pending, ditolak), serta label kategori di tabel admin.
- Manfaat & Dampak: Ukuran kecil dan bayangan 1px membuat badge tidak mengalahkan dominasi tombol utama di baris tabel yang sama. Jika dipakai tanpa `.admin-badge`, kelas modifier hanya mewarnai latar dan teks tanpa border atau padding.

#### Baris 266-296: Wadah tabel, pembatas seksi, dan header tabel admin
```css
    /* ==========================================
     * TABLES (Refactored Border Consistency & High Contrast)
     * ========================================== */
    .admin-table-container {
        @apply overflow-x-auto rounded-none border-4;
        border-color: var(--neo-border-color);
        box-shadow: var(--neo-shadow-4);
    }

    .admin-table {
        @apply min-w-full text-sm border-collapse;
    }
    
    .admin-table > :not([hidden]) ~ :not([hidden]) {
        border-top-width: var(--neo-border-width-main);
        border-color: var(--neo-border-color);
    }

    .admin-table-thead {
        @apply bg-yellow-300 dark:bg-yellow-500 text-black;
    }

    .admin-table-th {
        @apply px-6 py-3.5 text-left text-xs font-black uppercase tracking-wider;
        border-right-width: var(--neo-border-width-sm);
        border-color: var(--neo-border-color);
    }
    
    .admin-table-th:last-child {
        border-right-width: 0px;
    }
```
- Arti: Membungkus tabel dalam container scroll horizontal berborder 4px (`.admin-table-container`), menyatukan border sel lewat `border-collapse`, memberi garis pemisah 4px antar kelompok `<thead>`/`<tbody>`/`<tfoot>` memakai selektor saudara `> :not([hidden]) ~ :not([hidden])`, mewarnai header kuning (`.admin-table-thead`), serta menambahkan garis vertikal 2px antar kolom header kecuali kolom terakhir.
- Fungsi: Selektor `> :not([hidden]) ~ :not([hidden])` (setara pola `divide-y` milik Tailwind) otomatis menggambar border atas 4px pada `<tbody>` atau `<tfoot>` yang mengikuti elemen terlihat sebelumnya; `:last-child` menghapus border kanan kolom paling ujung supaya tidak menumpuk dengan border 4px milik `.admin-table-container`.
- Kegunaan: Menstandarkan seluruh tabel data back-office seperti daftar penyewa, daftar kamar, riwayat tagihan, pengeluaran, review, dan log aktivitas.
- Manfaat & Dampak: Di layar kecil, `overflow-x-auto` memungkinkan tabel digeser ke samping tanpa merusak layout halaman. Menghapus `:last-child { border-right-width: 0px; }` akan memunculkan garis ganda aneh di tepi kanan header tabel.

#### Baris 298-321: Body tabel, baris hover, dan sel data admin
```css
    .admin-table-tbody {
        @apply bg-white dark:bg-slate-800;
    }
    
    .admin-table-tbody > :not([hidden]) ~ :not([hidden]) {
        border-top-width: var(--neo-border-width-sm);
        border-color: var(--neo-border-color);
    }

    .admin-table-tr {
        @apply hover:bg-yellow-50/30 dark:hover:bg-slate-700/40;
        transition: background-color var(--neo-transition-fast);
    }

    .admin-table-td {
        @apply px-6 py-4 whitespace-nowrap align-middle;
        border-right-width: var(--neo-border-width-sm);
        border-color: var(--neo-border-color);
    }

    .admin-table-td:last-child {
        border-right-width: 0px;
    }
}
```
- Arti: Melengkapi struktur tabel untuk bagian `<tbody>` (latar putih/gelap dengan garis pembatas antar `<tr>` setebal 2px), sorotan baris lembut saat hover (`.admin-table-tr`), serta sel data rata tengah vertikal tanpa pemotongan baris otomatis (`.admin-table-td`) bergaris pemisah kanan 2px kecuali kolom terakhir.
- Fungsi: Setiap baris data yang bukan baris pertama otomatis mendapat `border-top-width: 2px`, dan transisi 150ms menghaluskan perubahan warna latar saat admin menyapu kursor menyusuri baris.
- Kegunaan: Mempermudah pembacaan angka tagihan, tanggal jatuh tempo, dan tombol aksi dalam tabel padat pada panel admin.
- Manfaat & Dampak: `whitespace-nowrap` mencegah kolom tanggal atau nominal rupiah terlipat jadi dua baris, tetapi untuk kolom berisi teks deskripsi panjang (seperti isi FAQ atau keluhan) template Blade perlu menambahkan `whitespace-normal` agar tabel tidak melebar berlebihan.

#### Baris 323-352: Media query global `prefers-reduced-motion` untuk komponen admin
```css
/* =============================================================
 * ACCESSIBILITY & PREFERS-REDUCED-MOTION (Clean Logic)
 * Menghentikan gerakan elemen untuk pengguna dengan motion sensitivity
 * ============================================================= */
@media (prefers-reduced-motion: no-preference) {
    .admin-input:focus,
    .admin-textarea:focus,
    .admin-select:focus {
        transform: translate(-1px, -1px);
    }

    .admin-card-hover:hover {
        transform: translate(-2px, -2px);
        box-shadow: var(--neo-shadow-8);
    }

    .admin-btn-primary:hover:not(:disabled),
    .admin-btn-secondary:hover:not(:disabled),
    .admin-btn-danger:hover:not(:disabled),
    .admin-btn-success:hover:not(:disabled) {
        transform: translate(-2px, -2px);
    }

    .admin-btn-primary:active:not(:disabled),
    .admin-btn-secondary:active:not(:disabled),
    .admin-btn-danger:active:not(:disabled),
    .admin-btn-success:active:not(:disabled) {
        transform: translate(0px, 0px);
    }
}
```
- Arti: Menjalankan animasi pergeseran koordinat (`translate`) pada input fokus (`-1px`), kartu hover (`-2px` plus bayangan membesar ke 8px), tombol hover (`-2px`), dan tombol tekan (`0px`) hanya ketika browser melaporkan pengguna tidak menyalakan mode pengurangan gerak.
- Fungsi: Karena blok ini diletakkan di luar `@layer components`, aturan CSS-nya berada di layer unlayered dengan prioritas cascade lebih tinggi dibanding deklarasi di dalam `@layer`, sehingga saat kondisi `no-preference` terpenuhi seluruh efek gerak aktif dengan pasti.
- Kegunaan: Memberi karakter fisik "terangkat saat disentuh, turun saat ditekan" khas neobrutalisme sambil tetap menghormati preferensi aksesibilitas OS pengguna.
- Manfaat & Dampak: Pengguna dengan vestibular disorder terhindar dari elemen yang meloncat-loncat, sementara pengguna reguler tetap merasakan interaksi tajam. Karena posisi blok ini unlayered, tombol `:disabled` dan input `:disabled` di dalam `@layer components` terpaksa memakai `transform: none !important` (baris 158 dan 242) agar tidak kalah oleh aturan fokus/hover di sini.

**Catatan Baris Kritis**
- Baris 21-33: Semua `--neo-shadow-*` memanggil `var(--neo-border-color)` di dalam `:root`. Dalam spesifikasi CSS Custom Properties, ekspresi `var()` dievaluasi pada elemen tempat variabel dideklarasikan. Fitur auto-invert dark mode bekerja karena `app.js` menempelkan `.dark` langsung pada `<html>` (`:root`). Jika suatu saat `.dark` dipasang pada elemen pembungkus anak (misalnya `<div class="dark">`), warna `--neo-shadow-*` tidak akan otomatis berubah menjadi putih kecuali dideklarasikan ulang di `.dark`.
- Baris 50, 58, 66: Pemakaian `@screen md` dan `@screen sm` terikat pada compiler Tailwind CSS v3 (via `postcss.config.js`). Meski `package.json` juga mencantumkan `@tailwindcss/vite` v4, proyek ini saat ini membuild CSS lewat PostCSS v3; jika build dialihkan ke plugin Tailwind v4 tanpa mengganti `@screen` ke `@media`, proses kompilasi CSS akan gagal.
- Baris 153-159: Selektor disabled input mencakup `.admin-input`, `.admin-textarea`, dan `.admin-select`, tetapi belum menyertakan `.admin-select-sm:disabled`.
- Baris 236-243: `.admin-btn-*[aria-disabled="true"]` memakai `pointer-events-none` untuk memblokir klik mouse, tetapi tautan `<a>` dengan atribut tersebut masih bisa diaktifkan lewat tombol `Enter` di keyboard jika tidak dicegah lewat JavaScript atau penghapusan atribut `href`.

## `resources/js/app.js` (132 baris)

**Konteks File**
File ini menjadi entry point JavaScript utama yang dibundel Vite lewat `vite.config.js` dan dimuat bersama `resources/css/app.css` pada `layouts/app.blade.php`, `layouts/guest.blade.php`, `layouts/landing.blade.php`, serta `welcome.blade.php`. Tugas utamanya ada empat: menginisialisasi instance Axios dari `./bootstrap`, mendaftarkan komponen dark mode `themeToggle` ke Alpine.js (yang dipakai tombol tema di `layouts/admin-topbar.blade.php` dan `layouts/navigation-landing.blade.php`), memasang pelindung klik ganda pada tombol login Google OAuth (`components/auth/google-button.blade.php`), lalu menjalankan `Alpine.start()`. Semua fungsi di dalamnya diekspor dengan guard `typeof window !== 'undefined'` agar aman diimpor dan diuji di lingkungan non-browser.

### Bedah Per Baris / Blok Kode

#### Baris 1-2: Impor modul bootstrap Axios dan Alpine.js
```js
import { configureAxios } from './bootstrap';
import Alpine from 'alpinejs';
```
- Arti: Mengimpor factory `configureAxios` dari file lokal `./bootstrap.js` serta objek inti `Alpine` dari paket npm `alpinejs` (`^3.4.2` di `package.json`).
- Fungsi: Vite membundel kedua dependensi ini ke dalam aset JS produksi, sekaligus memisahkan konfigurasi klien HTTP dari orkestrasi UI utama.
- Kegunaan: Menyediakan instance HTTP klien (`window.axios`) dan framework reaktivitas ringan (`window.Alpine`) untuk dropdown, sidebar mobile, modal, dan toggle tema di seluruh halaman Blade.
- Manfaat & Dampak: Menggunakan named import `{ configureAxios }` alih-alih side-effect import `import './bootstrap'` membuat proses inisialisasi Axios bisa dikontrol eksplisit di dalam `try/catch` milik `initializeApp()`. Jika salah satu import gagal atau paket `alpinejs` terhapus, seluruh komponen interaktif berbasis `x-data` berhenti merespons.

#### Baris 4-19: Helper aman pembacaan penyimpanan lokal `getSafeStorage`
```js
/**
 * Helper aman untuk membaca nilai dari localStorage.
 * Mencegah crash jika browser memblokir penyimpanan lokal (Incognito/Security Restriction).
 * 
 * @param {string} key 
 * @param {any} defaultValue 
 * @returns {any}
 */
export function getSafeStorage(key, defaultValue = null) {
    try {
        if (typeof window === 'undefined' || !window.localStorage) return defaultValue;
        return localStorage.getItem(key) ?? defaultValue;
    } catch {
        return defaultValue;
    }
}
```
- Arti: Fungsi pembungkus `localStorage.getItem(key)` yang mengembalikan `defaultValue` bila `window` tidak ada, `localStorage` tidak tersedia, nilai kunci bernilai `null`, atau browser melempar error akses keamanan.
- Fungsi: Mengecek keberadaan lingkungan browser terlebih dahulu, memakai operator nullish coalescing (`??`) agar string kosong tidak tertimpa default secara salah, dan menangkap `SecurityError` di blok `catch` tanpa parameter.
- Kegunaan: Dipanggil oleh `createThemeToggleComponent()` untuk membaca preferensi `'theme'` (`'dark'` atau `'light'`) yang tersimpan sebelumnya.
- Manfaat & Dampak: Di mode privasi ketat, iframe lintas domain, atau browser dengan kebijakan blokir storage, pemanggilan `window.localStorage` bisa langsung melempar exception. Tanpa pembungkus ini, error tersebut akan memutus eksekusi inisialisasi komponen tema.

#### Baris 21-35: Helper aman penulisan penyimpanan lokal `setSafeStorage`
```js
/**
 * Helper aman untuk menyimpan nilai ke localStorage.
 * 
 * @param {string} key 
 * @param {string} value 
 */
export function setSafeStorage(key, value) {
    try {
        if (typeof window !== 'undefined' && window.localStorage) {
            localStorage.setItem(key, value);
        }
    } catch (e) {
        console.warn(`[Storage] Gagal menyimpan key "${key}":`, e);
    }
}
```
- Arti: Fungsi pembungkus `localStorage.setItem(key, value)` yang mengecek kesiapan `window.localStorage` dan hanya mencatat peringatan ke console bila penyimpanan gagal.
- Fungsi: Menyimpan pasangan kunci-nilai ke browser sambil menelan error seperti `QuotaExceededError` atau `SecurityError` supaya alur UI di pemanggilnya tetap berjalan.
- Kegunaan: Menyimpan pilihan tema terbaru saat pengguna menekan tombol toggle gelap/terang.
- Manfaat & Dampak: Kalau penyimpanan lokal penuh atau diblokir, tombol tema tetap bisa mengubah tampilan halaman saat itu juga (baris 55-57) tanpa crash, sementara developer tetap mendapat jejak diagnostik lewat `console.warn`.

#### Baris 37-60: Komponen Alpine `createThemeToggleComponent`
```js
/**
 * Komponen Alpine.js untuk penanganan Mode Gelap / Terang (Theme Toggle).
 */
export function createThemeToggleComponent() {
    return {
        theme: 'light',
        init() {
            const savedTheme = getSafeStorage('theme');
            if (savedTheme) {
                this.theme = savedTheme;
            } else if (typeof window !== 'undefined' && window.matchMedia('(prefers-color-scheme: dark)').matches) {
                this.theme = 'dark';
            }
        },
        toggle() {
            this.theme = this.theme === 'dark' ? 'light' : 'dark';
            setSafeStorage('theme', this.theme);

            if (typeof document !== 'undefined') {
                document.documentElement.classList.toggle('dark', this.theme === 'dark');
            }
        }
    };
}
```
- Arti: Factory yang mengembalikan objek state Alpine dengan properti `theme` (default `'light'`), hook siklus hidup `init()` untuk menyelaraskan state awal dari `localStorage` atau preferensi OS (`prefers-color-scheme: dark`), dan method `toggle()` untuk membalik tema, menyimpannya, lalu menambah/menghapus class `.dark` pada elemen `<html>`.
- Fungsi: Saat Alpine mem-parsing elemen `x-data="themeToggle"`, `init()` berjalan otomatis agar ikon matahari/bulan (`x-show="theme === 'dark'"` / `'light'`) cocok dengan tema aktif; saat tombol diklik (`@click="toggle()"`), `document.documentElement.classList.toggle('dark', ...)` langsung memicu aturan `.dark` di `app.css` dan Tailwind.
- Kegunaan: Menggerakkan tombol ganti tema di `layouts/admin-topbar.blade.php` (baris 25) dan `layouts/navigation-landing.blade.php` (baris 23).
- Manfaat & Dampak: Desain factory function membuat setiap tombol `themeToggle` memiliki salinan objek state sendiri. Perhatikan bahwa `init()` sengaja tidak mengubah class pada `<html>` karena skrip inline anti-FOUC di `<head>` milik `app.blade.php`, `guest.blade.php`, dan `landing.blade.php` sudah lebih dulu memasang class `.dark` sebelum CSS dirender; konsekuensinya, jika sebuah halaman memakai `x-data="themeToggle"` tanpa skrip inline di `<head>`, tampilan visual baru tersinkron setelah `toggle()` ditekan.

#### Baris 62-93: Perlindungan klik ganda tombol Google OAuth `initOAuthProtection`
```js
/**
 * Mencegah klik ganda pada tautan autentikasi Google OAuth.
 * 
 * @param {Document|HTMLElement} targetContext
 */
export function initOAuthProtection(targetContext = typeof document !== 'undefined' ? document : null) {
    if (!targetContext) return;

    const googleAuthLinks = targetContext.querySelectorAll('a[href*="/auth/google"]');
    googleAuthLinks.forEach(link => {
        // Idempotency check: cegah pembacaan & penambahan event listener ganda
        if (link.dataset.oauthProtected === 'true') return;
        link.dataset.oauthProtected = 'true';

        const span = link.querySelector('span');
        if (span && !link.hasAttribute('data-original-text')) {
            link.setAttribute('data-original-text', span.textContent);
        }

        link.addEventListener('click', function (e) {
            if (link.getAttribute('data-clicked') === 'true') {
                e.preventDefault();
                return false;
            }
            link.setAttribute('data-clicked', 'true');
            link.classList.add('opacity-50', 'cursor-not-allowed', 'pointer-events-none');
            if (span) {
                span.textContent = 'Menghubungkan ke Google...';
            }
        });
    });
}
```
- Arti: Mencari semua elemen `<a>` di dalam `targetContext` yang atribut `href`-nya mengandung `/auth/google`, menandainya sekali saja (`data-oauth-protected="true"`), mencadangkan teks label `<span>` ke `data-original-text`, lalu memasang listener klik agar klik pertama langsung menonaktifkan tombol dan mengganti labelnya menjadi `'Menghubungkan ke Google...'`, sementara klik susulan diblokir lewat `e.preventDefault()`.
- Fungsi: Menahan pengiriman dua request redirect OAuth berturut-turut dalam jeda sepersekian detik sambil memberi umpan balik visual dengan kelas Tailwind `opacity-50`, `cursor-not-allowed`, dan `pointer-events-none`.
- Kegunaan: Melindungi komponen `<x-auth.google-button>` di lima halaman autentikasi: `login.blade.php`, `penyewa-login.blade.php`, `register.blade.php`, `reservasi-login.blade.php`, dan `reservasi-register.blade.php`.
- Manfaat & Dampak: Klik ganda pada alur OAuth sering memicu error `InvalidStateException` di Laravel Socialite karena session state OAuth tertimpa oleh request kedua sebelum callback pertama selesai. Pengecekan `oauthProtected` menjaga fungsi tetap idempoten jika dipanggil ulang; namun belum ada listener `pageshow` untuk mengembalikan state tombol bila pengguna menekan tombol Back browser dari halaman login Google (bfcache).

#### Baris 95-126: Orkestrasi inisialisasi aplikasi `initializeApp`
```js
/**
 * Menginisialisasi seluruh pustaka frontend aplikasi secara aman.
 */
export function initializeApp() {
    try {
        // 1. Inisialisasi Axios Instance
        const axiosInstance = configureAxios();

        // 2. Inisialisasi AlpineJS & DOM Bindings hanya di Browser
        if (typeof window !== 'undefined') {
            window.Alpine = Alpine;

            // Registrasi Alpine Data Component
            Alpine.data('themeToggle', createThemeToggleComponent);

            // Inisialisasi DOM OAuth Protection
            if (document.readyState === 'loading') {
                document.addEventListener('DOMContentLoaded', () => initOAuthProtection(document));
            } else {
                initOAuthProtection(document);
            }

            // Jalankan Alpine hanya jika window ada
            Alpine.start();
        }

        return { success: true, Alpine, axios: axiosInstance };
    } catch (error) {
        console.error('Gagal menginisialisasi aplikasi frontend:', error);
        return { success: false, error };
    }
}
```
- Arti: Fungsi utama yang membungkus urutan bootstrap frontend di dalam `try/catch`: membuat instance Axios, mengekspos `window.Alpine`, mendaftarkan komponen `'themeToggle'`, memasang proteksi OAuth sesuai status kesiapan DOM (`loading` vs sudah siap), memanggil `Alpine.start()`, lalu mengembalikan objek hasil `{ success, Alpine, axios }` atau `{ success: false, error }`.
- Fungsi: Memastikan `Alpine.data('themeToggle', ...)` sudah terdaftar sebelum `Alpine.start()` memindai atribut `x-data` di dokumen; pengecekan `document.readyState === 'loading'` menghindari kasus listener `DOMContentLoaded` tidak pernah terpanggil ketika bundle Vite dimuat secara `type="module"` (yang sifatnya deferred dan kadang dieksekusi sesudah DOM selesai diparse).
- Kegunaan: Menjalankan seluruh mesin frontend secara terstruktur pada setiap halaman yang memuat `resources/js/app.js`, sekaligus menyediakan return value yang mudah diinspeksi saat pengujian otomatis.
- Manfaat & Dampak: Jika urutan `Alpine.start()` ditaruh sebelum `Alpine.data('themeToggle', ...)`, tombol dark mode langsung melempar error Alpine `themeToggle is not defined`. Blok `try/catch` mencegah kegagalan inisialisasi menghentikan skrip inline lain di halaman yang sama.

#### Baris 128-131: Auto-run pada lingkungan browser
```js
// Auto-run pada lingkungan browser
if (typeof window !== 'undefined') {
    initializeApp();
}
```
- Arti: Menjalankan `initializeApp()` secara otomatis begitu modul dievaluasi, hanya ketika objek global `window` terdefinisi.
- Fungsi: Menjadi pemicu eksekusi produksi di browser sekaligus mencegah side-effect otomatis apabila modul diimpor di lingkungan Node.js.
- Kegunaan: Membuat layout Blade cukup menulis `@vite(['resources/css/app.css', 'resources/js/app.js'])` tanpa perlu memanggil fungsi bootstrap tambahan di tag `<script>` manual.
- Manfaat & Dampak: Apabila baris ini dihapus, `Alpine.start()` tidak akan pernah jalan dan seluruh komponen Alpine di halaman publik maupun admin mati total.

**Catatan Baris Kritis**
- Baris 43-50: `init()` pada `themeToggle` hanya memperbarui state internal `this.theme` tanpa mengubah class `.dark` di `document.documentElement`. Sinkronisasi awal bergantung pada skrip inline `<head>` di `app.blade.php`, `guest.blade.php`, dan `landing.blade.php`; selain itu, jika ada dua tombol `themeToggle` sekaligus di satu halaman, keduanya tidak berbagi store global (`Alpine.store`) sehingga ikon tombol kedua tidak otomatis berubah saat tombol pertama diklik.
- Baris 70-91: `initOAuthProtection` memasang `data-clicked="true"` dan `pointer-events-none` tanpa reset pada event `window` `pageshow` (`event.persisted`). Jika pengguna membatalkan login Google lalu menekan tombol Back browser dan browser memuat halaman dari bfcache, tombol Google bisa tetap terkunci sampai halaman di-refresh manual.
- Baris 108 & 118: Registrasi `Alpine.data('themeToggle', ...)` wajib selalu berada sebelum `Alpine.start()`. Memindahkannya ke bawah baris 118 atau memanggil `initializeApp()` lebih dari sekali akan memicu kegagalan komponen atau peringatan duplikasi inisialisasi Alpine.

## `resources/js/bootstrap.js` (32 baris)

**Konteks File**
File ini merupakan modul bootstrap HTTP klien yang diimpor langsung oleh `resources/js/app.js` pada baris 1. Alih-alih memakai gaya bawaan template Laravel yang memodifikasi `window.axios.defaults` secara global di top-level, proyek ini merapikannya menjadi fungsi modular `configureAxios(customConfig = {})` yang membuat instance Axios terisolasi via `axios.create()` lalu menempelkannya ke `window.axios` ketika berjalan di browser. Saat ini, skrip AJAX yang aktif di template Blade dan `guest-chat.js` masih banyak memakai `fetch()` native, sehingga `window.axios` disiapkan sebagai klien standar untuk integrasi AJAX lanjutan maupun pengujian unit.

### Bedah Per Baris / Blok Kode

#### Baris 1: Impor pustaka Axios
```js
import axios from 'axios';
```
- Arti: Mengimpor klien HTTP `axios` versi `^1.11.0` dari `node_modules`.
- Fungsi: Menyediakan method `axios.create()` untuk membangun instance klien HTTP baru yang independen.
- Kegunaan: Menjadi dasar pembuatan klien AJAX proyek di `configureAxios()`.
- Manfaat & Dampak: Karena hanya mengimpor modul tanpa langsung menjalankan side-effect, file ini aman diimpor oleh runner test atau bundler dengan tree-shaking yang bersih.

#### Baris 3-23: Factory `configureAxios` dan penggabungan header AJAX
```js
/**
 * Mengonfigurasi dan mengembalikan instansi Axios secara modular.
 * 
 * @param {import('axios').AxiosRequestConfig} customConfig - Konfigurasi tambahan Axios
 * @returns {import('axios').AxiosInstance}
 */
export function configureAxios(customConfig = {}) {
    // Separasi headers dari customConfig agar tidak tertimpa oleh object spread
    const { headers: customHeaders, ...otherConfig } = customConfig;

    const defaultHeaders = {
        'X-Requested-With': 'XMLHttpRequest',
    };

    const instance = axios.create({
        ...otherConfig,
        headers: {
            ...defaultHeaders,
            ...(customHeaders || {}),
        },
    });
```
- Arti: Fungsi yang menerima objek konfigurasi opsional `customConfig`, memisahkan properti `headers` dari opsi lainnya lewat object destructuring, menyetel header default `'X-Requested-With': 'XMLHttpRequest'`, lalu menggabungkannya dengan `customHeaders` sebelum membangun instance baru lewat `axios.create()`.
- Fungsi: Pemisahan `const { headers: customHeaders, ...otherConfig } = customConfig` mencegah shallow spread `{ ...otherConfig }` menimpa habis `defaultHeaders` ketika pemanggil mengirim header tambahan (misalnya `Accept` atau `Authorization`); sementara `'X-Requested-With': 'XMLHttpRequest'` membuat backend Laravel mengenali request via `$request->ajax()` dan mengembalikan error validasi 422 dalam format JSON, bukan redirect HTML.
- Kegunaan: Memberikan instance Axios yang konsisten ke `app.js` serta memungkinkan pemanggil lain membuat klien khusus dengan `baseURL`, `timeout`, atau header kustom tanpa mencemari konfigurasi global Axios.
- Manfaat & Dampak: Jika destructuring baris 11 dihapus dan langsung ditulis `{ headers: defaultHeaders, ...customConfig }`, setiap kali seseorang mengirim `customConfig.headers`, header `'X-Requested-With'` langsung hilang dan Laravel bisa salah mengira request tersebut adalah navigasi form biasa.

#### Baris 25-31: Ekspos `window.axios` di browser dan pengembalian instance
```js
    // Ekspos ke window global hanya di lingkungan browser
    if (typeof window !== 'undefined') {
        window.axios = instance;
    }

    return instance;
}
```
- Arti: Menempelkan `instance` ke `window.axios` hanya jika kode berjalan di browser (`typeof window !== 'undefined'`), lalu mengembalikan `instance` tersebut ke pemanggil fungsi.
- Fungsi: Membuat skrip inline di Blade atau konsol DevTools bisa mengakses `window.axios.get(...)` / `window.axios.post(...)` secara langsung, sementara pemanggil ESM seperti `app.js` tetap menerima referensi instance lewat return value.
- Kegunaan: Menyambungkan konfigurasi modular di `bootstrap.js` dengan ekosistem Blade klasik Laravel yang tidak memakai modul import di tag `<script>` inline.
- Manfaat & Dampak: Pengecekan `typeof window !== 'undefined'` menghindari `ReferenceError: window is not defined` saat fungsi diuji di lingkungan Node. Jika baris penugasan `window.axios = instance` dihapus, skrip Blade mana pun yang bergantung pada global `window.axios` akan melempar `TypeError`.

**Catatan Baris Kritis**
- Baris 13-23 (Penanganan CSRF): File ini sengaja hanya menyuntikkan header `'X-Requested-With': 'XMLHttpRequest'` dan tidak membaca `<meta name="csrf-token">` (meski tag meta tersebut tersedia di `layouts/app.blade.php`, `layouts/guest.blade.php`, dan `layouts/landing.blade.php`) untuk mengisi `X-CSRF-TOKEN`. Untuk request state-changing (`POST`/`PUT`/`PATCH`/`DELETE`) ke route web Laravel, instance Axios ini mengandalkan mekanisme bawaan Axios membaca cookie `XSRF-TOKEN` lalu mengirim header `X-XSRF-TOKEN` pada origin yang sama. Apabila nanti `window.axios` dipakai ke subdomain berbeda atau pada route tanpa cookie `XSRF-TOKEN` (atau bila cookie terblokir), token CSRF harus ditambahkan eksplisit lewat `X-CSRF-TOKEN` dari tag meta agar tidak terkena error `419 Page Expired`.
- Baris 26-28: Setiap pemanggilan `configureAxios()` di browser akan menimpa `window.axios` dengan instance terbaru. Jangan memanggil fungsi ini berulang-ulang dengan konfigurasi khusus (misalnya `baseURL` pihak ketiga) bila tidak ingin mengubah `window.axios` milik seluruh halaman.

## `resources/js/components/guest-chat.js` (450 baris)

**Konteks File**
File ini adalah controller frontend mandiri untuk widget live chat tamu ("Tanya Admin Kost") yang didaftarkan sebagai entry point terpisah di `vite.config.js` dan hanya dimuat oleh `resources/views/components/guest-chat-widget.blade.php` (baris 95). Skrip ini berkomunikasi dengan tiga endpoint publik di `routes/api.php` yang ditangani `App\Http\Controllers\Api\GuestChatApiController`: `POST /api/guest-chat/start` (`throttle:5,1`), `GET /api/guest-chat/messages` (`throttle:guest_chat_limiter`), dan `POST /api/guest-chat/send` (`throttle:guest_chat_limiter`). Di dalamnya terdapat state machine penuh antara layar formulir pendaftaran dan layar obrolan aktif, sinkronisasi token sesi via cookie + `localStorage`, adaptive backoff polling yang peka terhadap visibilitas tab, proteksi klik ganda pengiriman pesan, serta pembangunan node DOM anti-XSS untuk setiap pesan masuk.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Inisialisasi DOMContentLoaded dan pembacaan konfigurasi rute serta CSRF
```js
/**
 * Guest Chat Widget Frontend Controller
 */
document.addEventListener('DOMContentLoaded', function () {
    const widget = document.getElementById('guest-chat-widget');
    if (!widget) return;

    const routes = {
        start: widget.dataset.startRoute,
        messages: widget.dataset.messagesRoute,
        send: widget.dataset.sendRoute,
        csrf: widget.dataset.csrfToken
    };
```
- Arti: Menunggu DOM halaman selesai diparse, mengambil elemen akar `#guest-chat-widget` (keluar lebih awal jika elemen tidak ada di halaman), lalu memetakan atribut `data-start-route`, `data-messages-route`, `data-send-route`, dan `data-csrf-token` ke dalam objek `routes`.
- Fungsi: Membaca URL endpoint hasil helper Laravel `route(...)` dan nilai `csrf_token()` yang disuntikkan Blade di `guest-chat-widget.blade.php` baris 3-6, sehingga kode JS tidak meng-hardcode path API secara kaku.
- Kegunaan: Menyuplai alamat API dan header `X-CSRF-TOKEN` untuk seluruh pemanggilan `fetch()` saat memulai chat, mengambil pesan, maupun mengirim pesan.
- Manfaat & Dampak: Penjagaan `if (!widget) return;` mencegah error `TypeError` jika file JS ini tidak sengaja dimuat di halaman tanpa widget. Perlu diperhatikan bahwa bundle Vite memakai `<script type="module">` (deferred); di halaman normal `DOMContentLoaded` masih menyala setelah module selesai, tetapi jika skrip ini pernah disisipkan secara dinamis sesudah `DOMContentLoaded` lewat, listener ini tidak akan tereksekusi.

#### Baris 15-30: Caching seluruh referensi elemen DOM widget
```js
    const toggleBtn = document.getElementById('guest-chat-toggle');
    const closeBtn = document.getElementById('guest-chat-close');
    const chatWindow = document.getElementById('guest-chat-window');
    
    const formState = document.getElementById('guest-state-form');
    const chatState = document.getElementById('guest-state-chat');
    
    const startBtn = document.getElementById('guest-start-btn');
    const sendBtn = document.getElementById('guest-send-btn');
    
    const guestNameInput = document.getElementById('guest-name');
    const guestPhoneInput = document.getElementById('guest-phone');
    const guestMsgInput = document.getElementById('guest-message-input');
    const msgContainer = document.getElementById('guest-messages-container');
    const formError = document.getElementById('form-error');
    const closedBanner = document.getElementById('guest-closed-banner');
```
- Arti: Mengambil sekali seluruh referensi tombol, jendela panel, container state form/chat, tiga input form, daftar pesan, banner error, dan banner status tertutup ke variabel lokal.
- Fungsi: Menghindari pencarian `document.getElementById` berulang-ulang di dalam loop polling maupun handler klik, sekaligus memetakan kontrak ID antara `guest-chat.js` dan `guest-chat-widget.blade.php`.
- Kegunaan: Menjadi pegangan langsung bagi seluruh fungsi UI di bawahnya untuk menampilkan/menyembunyikan layar, mengunci tombol, membaca input, dan menambahkan gelembung pesan.
- Manfaat & Dampak: Semua ID di sini bersifat ketat; mengganti satu ID saja di `guest-chat-widget.blade.php` tanpa menyamakan nama di sini akan membuat bagian terkait diam saja (karena banyak operasi memakai optional chaining `?.`) atau melempar error pada akses tanpa `?.` seperti `chatWindow.classList`. Khusus `#guest-closed-container` dan `#guest-chat-input-container` baru diambil nanti di dalam `pollMessages()` baris 273-274.

#### Baris 32-39: Variabel state machine, mutex kirim pesan, dan parameter backoff polling
```js
    let lastMsgId = 0;
    let pollTimeout = null;
    let isPolling = false;
    let isSending = false;
    let currentPollInterval = 4000;
    const MIN_POLL_INTERVAL = 4000;
    const MAX_POLL_INTERVAL = 8000;
    let emptyPollCount = 0;
```
- Arti: Menyiapkan delapan variabel pengatur siklus hidup chat: kursor ID pesan terakhir (`lastMsgId`), handle timer `pollTimeout`, flag loop polling (`isPolling`), kunci pengiriman (`isSending`), interval polling aktif yang bergerak dari 4 detik (`MIN_POLL_INTERVAL`) sampai maksimal 8 detik (`MAX_POLL_INTERVAL`), serta penghitung jumlah polling kosong beruntun (`emptyPollCount`).
- Fungsi: Menjaga state mesin polling tetap sinkron selama sesi berlangsung: `lastMsgId` dikirim lewat query `?after=` agar server hanya mengirim pesan baru; `isSending` mencegah dua pesan identik terkirim bersamaan; `emptyPollCount` menentukan kapan interval polling melambat untuk menghemat request.
- Kegunaan: Mengontrol efisiensi jaringan dan konsistensi alur chat live antara browser tamu dan backend Laravel yang dibatasi rate limiter `guest_chat_limiter`.
- Manfaat & Dampak: Tanpa `lastMsgId`, setiap 4 detik browser akan mengunduh ulang seluruh riwayat pesan dan menumpuk duplikat di layar. Jika `MIN_POLL_INTERVAL` diturunkan terlalu agresif (misalnya 500ms), tamu bisa langsung terkena HTTP 429 dari `throttle:guest_chat_limiter`.

#### Baris 41-58: Helper `getCookie` dan sinkronisasi dua arah cookie dengan `localStorage`
```js
    function getCookie(name) {
        let matches = document.cookie.match(new RegExp(
            "(?:^|; )" + name.replace(/([\.$?*|{}\(\)\[\]\\\/\+^])/g, '\\$1') + "=([^;]*)"
        ));
        return matches ? decodeURIComponent(matches[1]) : undefined;
    }

    let cookieToken = getCookie('guest_chat_token');
    let storageToken = localStorage.getItem('guest_chat_token');
    let sessionToken = cookieToken || storageToken || null;

    if (sessionToken) {
        if (!storageToken) localStorage.setItem('guest_chat_token', sessionToken);
        if (!cookieToken) document.cookie = `guest_chat_token=${sessionToken}; path=/; max-age=${60 * 60 * 24 * 30}; SameSite=Lax`;
    } else {
        localStorage.removeItem('guest_chat_token');
        document.cookie = "guest_chat_token=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;";
    }
```
- Arti: Mendefinisikan fungsi pembaca cookie `getCookie(name)` yang meng-escape karakter spesial regex pada nama cookie lalu men-decode nilainya; selanjutnya mengambil `guest_chat_token` dari `document.cookie` maupun `localStorage`, memilih mana yang ada (`cookieToken || storageToken || null`), lalu menyinkronkan keduanya atau membersihkan sisa yang tidak valid bila keduanya kosong.
- Fungsi: Jika salah satu penyimpanan terhapus oleh pengguna atau browser, salinan dari penyimpanan satunya langsung memulihkan token agar riwayat obrolan 30 hari (`60 * 60 * 24 * 30` detik) tetap nyambung dengan `SameSite=Lax` di seluruh path situs (`path=/`).
- Kegunaan: Menjaga identitas tamu (yang tidak punya akun login) tetap konsisten lintas reload halaman dan lintas navigasi publik di situs kos.
- Manfaat & Dampak: Mekanisme cadangan ganda ini punya interaksi menarik dengan backend: `GuestChatApiController::startThread()` baris 84 menyetel cookie `guest_chat_token` dengan flag `httpOnly = true`, sehingga cookie dari server sebenarnya tidak terbaca oleh `document.cookie` di JavaScript. Karena itulah salinan di `localStorage` menjadi penopang agar `sessionToken` tetap hidup di JS dan bisa dikirim lewat header `X-Guest-Chat-Token` (yang juga dibaca backend di `extractToken()`). Risiko yang ada di sini: `localStorage.getItem` dan `setItem` tidak dibungkus `try/catch` (berbeda dengan `getSafeStorage` di `app.js`), sehingga browser yang memblokir `localStorage` akan melempar exception tepat saat inisialisasi widget.

#### Baris 60-69: Listener tombol toggle dan tombol tutup panel
```js
    toggleBtn?.addEventListener('click', function () {
        const isOpen = !chatWindow.classList.contains('pointer-events-none');
        if (isOpen) {
            closeWindow();
        } else {
            openWindow();
        }
    });

    closeBtn?.addEventListener('click', closeWindow);
```
- Arti: Memasang event klik pada tombol mengambang `#guest-chat-toggle` untuk membuka atau menutup panel berdasarkan ada tidaknya class `pointer-events-none` pada `#guest-chat-window`, serta mengaitkan tombol silang `#guest-chat-close` ke `closeWindow`.
- Fungsi: Menjadikan kehadiran class `pointer-events-none` sebagai satu-satunya penanda (single source of truth) apakah jendela chat sedang terbuka atau tertutup di DOM.
- Kegunaan: Memberi kontrol buka-tutup panel dari tombol sudut kanan bawah maupun tombol tutup di header panel kuning.
- Manfaat & Dampak: Tidak perlu memelihara variabel boolean `isOpen` terpisah yang rawan tidak sinkron dengan class CSS. Meski begitu, kalau nanti ada developer yang menghapus class `pointer-events-none` dari markup awal di `guest-chat-widget.blade.php`, logika deteksi ini langsung terbalik.

#### Baris 71-96: Fungsi `openWindow()` dan `closeWindow()`
```js
    function openWindow() {
        chatWindow.classList.remove('pointer-events-none', 'translate-y-10', 'opacity-0');
        chatWindow.classList.add('translate-y-0', 'opacity-100');
        const icon = document.getElementById('toggle-icon');
        if (icon) icon.innerText = '✕';
        
        if (window.innerWidth < 1024) {
            document.body.classList.add('overflow-hidden');
        }
        
        if (sessionToken) {
            showChatState();
        } else {
            showFormState();
        }
    }

    function closeWindow() {
        chatWindow.classList.add('pointer-events-none', 'translate-y-10', 'opacity-0');
        chatWindow.classList.remove('translate-y-0', 'opacity-100');
        const icon = document.getElementById('toggle-icon');
        if (icon) icon.innerText = '💬';
        
        document.body.classList.remove('overflow-hidden');
        stopPolling();
    }
```
- Arti: `openWindow()` memunculkan jendela chat dengan animasi geser ke atas + fade-in, mengganti ikon tombol mengambang menjadi `'✕'`, mengunci scroll halaman pada layar di bawah `1024px`, lalu mengarahkan state ke layar chat bila `sessionToken` ada atau ke formulir awal bila belum ada. `closeWindow()` membalik semua class animasi, mengembalikan ikon `'💬'`, membuka kembali scroll `body`, dan memanggil `stopPolling()`.
- Fungsi: Menghubungkan visibilitas jendela langsung ke siklus hidup jaringan: polling hanya hidup saat tamu benar-benar membuka panel chat dan langsung mati begitu panel ditutup.
- Kegunaan: Menghemat beban server/database dari pengunjung landing page yang tidak membuka chat, sekaligus mencegah background halaman ikut tergeser saat tamu mengetik di layar ponsel atau tablet.
- Manfaat & Dampak: Pemisahan `if (window.innerWidth < 1024)` menjaga pengalaman desktop tetap bisa men-scroll halaman sambil chat terbuka. Apabila `stopPolling()` di baris 95 dihapus, browser akan terus menembak endpoint `/api/guest-chat/messages` di latar belakang meski jendela sudah ditutup.

#### Baris 98-110: Transisi state panel `showFormState()` dan `showChatState()`
```js
    function showFormState() {
        formState?.classList.remove('hidden');
        chatState?.classList.add('hidden');
    }

    function showChatState() {
        formState?.classList.add('hidden');
        chatState?.classList.remove('hidden');
        startPolling();
        setTimeout(() => {
            if (msgContainer) msgContainer.scrollTop = msgContainer.scrollHeight;
        }, 50);
    }
```
- Arti: Dua fungsi perpindahan state UI internal panel: `showFormState()` menampilkan formulir identitas tamu dan menyembunyikan layar chat, sedangkan `showChatState()` melakukan kebalikannya, memulai polling pesan, dan menggulir daftar pesan ke paling bawah setelah jeda 50 milidetik.
- Fungsi: Jeda `50ms` di `setTimeout` memberi waktu browser menyelesaikan reflow layout setelah class `hidden` (`display: none`) dilepas dari `#guest-state-chat`, karena saat masih `display: none` nilai `msgContainer.scrollHeight` masih `0`.
- Kegunaan: Mengatur dua fase utama widget: registrasi tamu baru (State 1) dan percakapan aktif (State 2).
- Manfaat & Dampak: Saat tamu yang sudah punya sesi membuka ulang widget, daftar pesan langsung melompat ke balasan terbaru tanpa perlu scroll manual. Tanpa `setTimeout`, posisi scroll sering mentok di atas saat transisi dari `hidden`.

#### Baris 112-159: Handler `startBtn` untuk validasi form dan memulai sesi chat baru
```js
    startBtn?.addEventListener('click', async function () {
        const name = guestNameInput.value.trim();
        let phone = guestPhoneInput.value.trim();
        phone = phone.replace(/[\s\-\(\)]/g, '');

        if (!name || !phone) {
            showError('Nama dan Nomor WhatsApp wajib diisi.');
            return;
        }

        const phoneRegex = /^(08|628|\+628)[0-9]{8,13}$/;
        if (!phoneRegex.test(phone)) {
            showError('Format nomor WhatsApp tidak valid.');
            return;
        }

        if (formError) formError.classList.add('hidden');
        startBtn.disabled = true;
        startBtn.innerText = 'Menghubungkan...';

        try {
            const response = await fetch(routes.start, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Accept': 'application/json',
                    'X-CSRF-TOKEN': routes.csrf
                },
                body: JSON.stringify({ name: name, no_hp: phone })
            });

            const data = await response.json();
            if (data.success) {
                sessionToken = data.token;
                localStorage.setItem('guest_chat_token', sessionToken);
                document.cookie = `guest_chat_token=${sessionToken}; path=/; max-age=${60 * 60 * 24 * 30}`;
                showChatState();
            } else {
                showError(data.message || 'Gagal memulai chat.');
            }
        } catch (e) {
            console.error(e);
            showError('Terjadi kesalahan koneksi.');
        } finally {
            startBtn.disabled = false;
            startBtn.innerText = 'Mulai Chat 🚀';
        }
    });
```
- Arti: Saat tamu menekan "Mulai Chat", handler memangkas spasi nama, membersihkan karakter spasi/tanda hubung/kurung dari nomor telepon, memeriksa kelengkapan kedua field dan pola nomor WhatsApp Indonesia (`/^(08|628|\+628)[0-9]{8,13}$/`), mengunci tombol, lalu mengirim `POST` JSON `{ name, no_hp }` ke `routes.start` dengan header `X-CSRF-TOKEN`. Bila sukses (`data.success`), token disimpan ke `sessionToken`, `localStorage`, dan `document.cookie` lalu layar pindah ke `showChatState()`; blok `finally` selalu mengembalikan tombol ke keadaan aktif.
- Fungsi: Melakukan validasi cepat di sisi klien (yang regex-nya identik dengan aturan di `GuestChatApiController.php` baris 61) sebelum memakan kuota rate limit `throttle:5,1` milik server, dan mencegah klik ganda selama request berlangsung lewat `startBtn.disabled = true`.
- Kegunaan: Mendaftarkan calon penyewa baru (nama + nomor WA) sehingga admin di back-office punya konteks identitas dan bisa menghubungi balik lewat WhatsApp jika tamu meninggalkan situs.
- Manfaat & Dampak: Pembersihan karakter `[\s\-\(\)]` mempermudah tamu yang menempel nomor dengan format seperti `0812-3456-7890` atau `(+628) 1234 5678`. Ada detail minor yang patut diperhatikan: baris 147 tidak mencantumkan `; SameSite=Lax` (berbeda dengan baris 54), dan `response.json()` dipanggil tanpa cek `response.ok` terlebih dahulu sehingga bila server mengembalikan HTML error 500 atau respons 429 non-JSON, eksekusi masuk ke blok `catch` dengan pesan generik `'Terjadi kesalahan koneksi.'`.

#### Baris 161-165: Helper pesan galat `showError(msg)`
```js
    function showError(msg) {
        if (!formError) return;
        formError.innerText = '⚠️ ' + msg;
        formError.classList.remove('hidden');
    }
```
- Arti: Menampilkan teks pesan galat diawali simbol peringatan ke elemen `#form-error` memakai `.innerText` lalu melepas class `hidden`.
- Fungsi: Karena memakai `innerText` bukan `innerHTML`, pesan error yang berasal dari respons JSON server (`data.message`) tidak akan pernah dieksekusi sebagai markup HTML.
- Kegunaan: Memberi tahu tamu saat validasi nomor WA gagal, rate limit tercapai, atau koneksi terputus.
- Manfaat & Dampak: Aman dari injeksi HTML, tetapi ada kelemahan tata letak yang terlihat saat disandingkan dengan `guest-chat-widget.blade.php` baris 53: elemen `#form-error` berada di dalam `#guest-state-form`. Jadi ketika `sendMessage()` di baris 391 atau 396 memanggil `showError(...)` saat pengguna sudah berada di `#guest-state-chat` (sementara `#guest-state-form` sedang `hidden`), pesan error sebenarnya terisi tetapi tidak tampak di layar chat.

#### Baris 167-210: Builder gelembung pesan anti-XSS `renderMessage(msg)`
```js
    function renderMessage(msg) {
        const isMe = msg.sender_type === 'guest';
        
        const bubble = document.createElement('div');
        bubble.className = `flex ${isMe ? 'justify-end' : 'justify-start'} w-full mb-1`;
        
        const bubbleClass = isMe 
            ? 'bg-yellow-400 text-black border-2 border-black shadow-[2px_2px_0px_0px_#000000]' 
            : 'bg-white text-black border-2 border-black shadow-[2px_2px_0px_0px_#000000]';

        const card = document.createElement('div');
        card.className = `max-w-[80%] px-3 py-2 border-black text-xs font-bold leading-normal ${bubbleClass}`;

        const sender = document.createElement('p');
        sender.className = `text-[9px] uppercase font-black opacity-75 mb-0.5 ${isMe ? 'text-black' : 'text-yellow-600'}`;
        sender.textContent = msg.sender_name;

        const content = document.createElement('p');
        content.className = 'break-words font-medium whitespace-pre-wrap';
        content.textContent = msg.message;

        const time = document.createElement('p');
        time.className = 'text-[8px] text-right font-black opacity-60 mt-1';
        
        let parsedTime = '';
        if (msg.created_at) {
            try {
                const date = new Date(msg.created_at.replace(/-/g, '/'));
                parsedTime = !isNaN(date.getTime())
                    ? date.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', hour12: false })
                    : msg.created_at.substring(11, 16);
            } catch (e) {
                parsedTime = msg.created_at.substring(11, 16) || '--:--';
            }
        }
        time.textContent = parsedTime;

        card.appendChild(sender);
        card.appendChild(content);
        card.appendChild(time);
        bubble.appendChild(card);

        return bubble;
    }
```
- Arti: Membangun satu elemen DOM gelembung chat secara prosedural menggunakan `document.createElement` untuk wadah luar (`bubble`), kartu neobrutalisme (`card`), nama pengirim (`sender`), isi pesan (`content`), dan stempel waktu 24 jam (`time`). Pesan tamu (`sender_type === 'guest'`) diratakan ke kanan berwarna kuning; pesan admin diratakan ke kiri berwarna putih.
- Fungsi: Seluruh data dinamis dari server (`msg.sender_name`, `msg.message`, dan `parsedTime`) dimasukkan secara ketat melalui `.textContent` tanpa satu pun `.innerHTML`, sehingga teks berbahaya seperti `<img src=x onerror=alert(1)>` otomatis diperlakukan browser sebagai teks mentah biasa. Pada bagian waktu (baris 194), karakter `-` pada format Laravel `YYYY-MM-DD HH:mm:ss` diganti menjadi `/` sebelum dilempar ke `new Date(...)` agar mesin JavaScript WebKit/Safari iOS bisa mem-parse tanggal tersebut dengan benar, dengan fallback potongan string `substring(11, 16)` atau `'--:--'`.
- Kegunaan: Merender setiap item pesan dari respons `GET /api/guest-chat/messages` ke dalam `#guest-messages-container` dengan gaya neobrutalisme yang aman dari Stored XSS.
- Manfaat & Dampak: Kelas `whitespace-pre-wrap` menjaga baris baru pada pesan tetap tampil sesuai ketikan pengirim, sementara `break-words` menahan URL panjang agar tidak menjebol lebar panel `360px`. Jangan pernah menyederhanakan fungsi ini menjadi template string + `innerHTML`, karena input `msg.message` berasal langsung dari tamu publik anonim maupun admin sehingga langsung membuka celah eksekusi skrip di browser pengunjung.

#### Baris 212-236: `pollMessages()` bagian 1 - guard loop, request inkremental, dan reset sesi 404
```js
    async function pollMessages() {
        if (!sessionToken || !isPolling) return;

        if (document.visibilityState === 'hidden') {
            pollTimeout = setTimeout(pollMessages, MIN_POLL_INTERVAL);
            return;
        }

        try {
            const res = await fetch(`${routes.messages}?after=${lastMsgId}`, {
                headers: {
                    'Accept': 'application/json',
                    'X-Guest-Chat-Token': sessionToken
                }
            });

            if (res.status === 404) {
                localStorage.removeItem('guest_chat_token');
                document.cookie = "guest_chat_token=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;";
                sessionToken = null;
                showFormState();
                return;
            }

            const data = await res.json();
```
- Arti: Mengecek apakah token sesi masih ada dan polling aktif; jika tab sedang tersembunyi (`visibilityState === 'hidden'`), fungsi menunda 4 detik tanpa melakukan request jaringan. Bila aktif, ia memanggil `GET` ke `routes.messages` dengan query `?after=${lastMsgId}` dan header `X-Guest-Chat-Token`. Kalau server membalas HTTP 404 (thread sudah dihapus admin atau token kedaluwarsa), seluruh jejak token di `localStorage` dan cookie dihapus, `sessionToken` di-null-kan, lalu UI kembali ke formulir awal.
- Fungsi: Menarik hanya pesan yang ID-nya lebih besar dari `lastMsgId` (atau 50 pesan terakhir saat `lastMsgId === 0` sesuai `GuestChatApiController::fetchMessages()` baris 128-141) sambil memberi jalan keluar otomatis bila thread di server sudah tidak ada.
- Kegunaan: Menjaga obrolan tetap sinkron dengan balasan admin tanpa membebani jaringan ketika tab browser berada di latar belakang, serta membersihkan sesi yatim (orphan session) secara otomatis.
- Manfaat & Dampak: Pengiriman `X-Guest-Chat-Token` sebagai header melengkapi cookie `guest_chat_token` yang mungkin tidak ikut terkirim atau di-override. Catatan penting pada blok 404 (baris 228-234): `isPolling` tidak diubah ke `false` dan `lastMsgId` tidak direset ke `0`. Untuk `isPolling`, blok `finally` sempat menjadwalkan satu timer lagi yang langsung gugur di baris 213 karena `sessionToken` sudah `null`, tetapi `lastMsgId` yang tertinggal bisa memengaruhi tampilan bila tamu langsung memulai thread baru tanpa me-refresh halaman.

#### Baris 238-271: `pollMessages()` bagian 2 - render pesan, sentinel penutupan, dan adaptive backoff
```js
            if (data.messages.length > 0) {
                if (lastMsgId === 0 && msgContainer) {
                    msgContainer.innerHTML = '';
                }

                data.messages.forEach(msg => {
                    if (msg.message === '___CHAT_CLOSED___') {
                        const sysMsg = document.createElement('div');
                        sysMsg.className = 'w-full text-center py-1 text-[9px] font-black text-slate-400 uppercase tracking-widest my-1 border-t border-b border-dashed border-slate-300';
                        sysMsg.innerText = '🔒 Chat ditutup oleh Admin';
                        msgContainer?.appendChild(sysMsg);
                    } else {
                        msgContainer?.appendChild(renderMessage(msg));
                    }
                    lastMsgId = msg.id;
                });
                if (msgContainer) msgContainer.scrollTop = msgContainer.scrollHeight;

                currentPollInterval = MIN_POLL_INTERVAL;
                emptyPollCount = 0;
            } else {
                if (lastMsgId === 0 && msgContainer) {
                    if (data.status === 'closed') {
                        msgContainer.innerHTML = '<div class="text-center py-12 text-slate-400 text-xs font-black uppercase tracking-widest">Obrolan ditutup</div>';
                    } else {
                        renderQuickQuestions();
                    }
                }

                emptyPollCount++;
                if (emptyPollCount >= 3) {
                    currentPollInterval = Math.min(currentPollInterval + 2000, MAX_POLL_INTERVAL);
                }
            }
```
- Arti: Ketika ada pesan baru (`data.messages.length > 0`), placeholder awal dibersihkan jika `lastMsgId === 0`, setiap pesan diperiksa apakah berupa string sentinel `'___CHAT_CLOSED___'` (dirender sebagai garis pemisah sistem memakai `innerText`) atau pesan normal (dirender lewat `renderMessage`), kursor `lastMsgId` diperbarui, container digulir ke bawah, dan ritme polling kembali cepat ke 4 detik. Sebaliknya, jika kosong, pada muatan pertama tampilkan status tertutup atau pertanyaan cepat, lalu naikkan `emptyPollCount`; setelah 3 kali polling kosong berturut-turut, interval polling naik bertahap `+2000ms` sampai batas `8000ms`.
- Fungsi: Menerjemahkan pesan sistem `'___CHAT_CLOSED___'` yang disisipkan oleh `App\Http\Controllers\Admin\GuestChatController::closeThread()` (baris 162) menjadi pemberitahuan visual rapi di tengah percakapan, sekaligus menerapkan adaptive polling backoff saat obrolan sedang sepi.
- Kegunaan: Memberi respon cepat (4 detik) saat tamu dan admin aktif saling balas, lalu melonggarkan interval jadi 6 detik dan 8 detik ketika percakapan jeda lama agar query MySQL dan hit rate limit jauh berkurang.
- Manfaat & Dampak: Penggunaan `sysMsg.innerText` menjaga konsistensi anti-XSS, sedangkan `innerHTML` di baris 261 hanya berisi string HTML statis hardcoded. Satu hal menarik: jika seorang tamu nakal mengetik teks persis `___CHAT_CLOSED___` dan mengirimnya, pesan tersebut juga akan terender seperti garis sistem `'🔒 Chat ditutup oleh Admin'` karena pengecekan di baris 244 hanya melihat isi `msg.message` tanpa mengecek `msg.sender_type === 'admin'`.

#### Baris 273-299: `pollMessages()` bagian 3 - penguncian thread tertutup, error backoff, dan penjadwalan rekursif
```js
            const closedContainer = document.getElementById('guest-closed-container');
            const inputContainer = document.getElementById('guest-chat-input-container');
            if (data.status === 'closed') {
                isPolling = false;
                if (pollTimeout) {
                    clearTimeout(pollTimeout);
                    pollTimeout = null;
                }
                inputContainer?.classList.add('hidden');
                closedContainer?.classList.remove('hidden');
                closedBanner?.classList.add('hidden');
                return;
            } else {
                inputContainer?.classList.remove('hidden');
                closedContainer?.classList.add('hidden');
                closedBanner?.classList.add('hidden');
            }

        } catch (e) {
            console.error('Guest Chat polling error:', e);
            currentPollInterval = Math.min(currentPollInterval + 4000, MAX_POLL_INTERVAL);
        } finally {
            if (isPolling) {
                pollTimeout = setTimeout(pollMessages, currentPollInterval);
            }
        }
    }
```
- Arti: Mengecek `data.status` dari respons server: jika `'closed'`, loop polling langsung dihentikan (`isPolling = false`), timer dibersihkan, kotak input pesan disembunyikan, panel informasi penutupan permanen (`#guest-closed-container`) dimunculkan, dan fungsi keluar. Jika masih aktif, kotak input ditampilkan normal. Apabila terjadi error jaringan atau JSON invalid, blok `catch` mempercepat backoff (`+4000ms`, mentok 8 detik); blok `finally` menjadwalkan `pollMessages` berikutnya selama `isPolling` masih `true`.
- Fungsi: Memakai pola `setTimeout` rekursif di dalam `finally` (bukan `setInterval`), sehingga polling berikutnya baru mulai menghitung waktu setelah request sebelumnya benar-benar selesai dan tidak pernah menumpuk request tumpang tindih saat koneksi lambat.
- Kegunaan: Menghentikan lalu lintas HTTP sepenuhnya begitu admin menutup obrolan secara permanen, sejalan dengan mekanisme cache 8 detik untuk thread tertutup di `GuestChatApiController`.
- Manfaat & Dampak: Elemen `#guest-closed-banner` selalu disembunyikan di kedua cabang (peninggalan desain lama yang dulu mengizinkan buka ulang chat) sementara `#guest-closed-container` kini menjadi indikator tunggal penutupan permanen. Tanpa `isPolling = false` di baris 276, blok `finally` tetap akan menjadwalkan polling ulang meski fungsi sudah `return` di baris 284.

#### Baris 301-342: `renderQuickQuestions()` - tombol pertanyaan populer dan delegasi event
```js
    function renderQuickQuestions() {
        if (!msgContainer) return;
        const questions = [
            '🔑 Apakah kamar VIP lantai 1 masih tersedia?',
            '💰 Bagaimana skema pembayaran DP 30%?',
            '🔌 Apakah tipe standar sudah termasuk free listrik?',
            '🛏️ Berapa ukuran kasur tipe Deluxe?',
            '📍 Apakah boleh survei lokasi kost langsung?'
        ];

        let html = `
            <div class="text-center py-6">
                <p class="text-slate-500 text-[11px] font-bold uppercase tracking-wider mb-4 px-4 leading-relaxed">
                    Halo! Silakan tulis pesan Anda atau pilih salah satu pertanyaan populer berikut:
                </p>
                <div class="flex flex-col gap-2.5 px-4 items-center" id="quick-questions-wrapper">
        `;

        questions.forEach(q => {
            html += `
                <button type="button" data-question="${q.replace(/^.+?\s/, '')}"
                        class="quick-q-btn w-full text-left bg-white hover:bg-yellow-400 text-black border-2 border-black font-bold py-1.5 px-3 text-[10px] shadow-[2px_2px_0px_0px_#000000] hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-[1px_1px_0px_0px_#000000] active:translate-x-[2px] active:translate-y-[2px] active:shadow-none transition cursor-pointer">
                    ${q}
                </button>
            `;
        });

        html += `</div></div>`;
        msgContainer.innerHTML = html;

        document.getElementById('quick-questions-wrapper')?.addEventListener('click', function(e) {
            const btn = e.target.closest('.quick-q-btn');
            if (btn && !btn.disabled) {
                const questionText = btn.dataset.question;
                if (questionText) {
                    document.querySelectorAll('.quick-q-btn').forEach(b => b.disabled = true);
                    if (guestMsgInput) guestMsgInput.value = questionText;
                    sendMessage();
                }
            }
        });
    }
```
- Arti: Merender lima tombol pertanyaan cepat khas calon penghuni kos ketika thread baru masih kosong, menyisipkan teks bersih tanpa emoji depan ke atribut `data-question` via `q.replace(/^.+?\s/, '')`, lalu memasang satu listener klik di wadah `#quick-questions-wrapper` memakai event delegation (`e.target.closest('.quick-q-btn')`). Begitu satu tombol diklik, seluruh tombol cepat langsung dinonaktifkan, teks pertanyaan diisikan ke `#guest-message-input`, dan `sendMessage()` langsung dipicu.
- Fungsi: Menyuntikkan markup HTML statis ke `msgContainer.innerHTML` dan memastikan satu kali klik cukup untuk langsung mengirim pertanyaan tanpa klik ganda.
- Kegunaan: Mempercepat percakapan pertama calon penghuni kos untuk pertanyaan paling sering ditanyakan (ketersediaan VIP, DP 30%, listrik tipe standar, ukuran kasur Deluxe, dan jadwal survei).
- Manfaat & Dampak: Pemakaian `innerHTML` di baris 329 aman untuk kondisi saat ini semata karena array `questions` bersifat hardcoded di file JS, bukan data dari user atau database. Kalau nanti daftar pertanyaan ini diambil dari tabel FAQ lewat API, bagian ini wajib direfaktor ke `document.createElement` + `textContent` agar tidak berubah menjadi celah XSS. Perhatikan juga saat thread kosong dan belum ada pesan, polling berikutnya tetap memanggil `renderQuickQuestions()` setiap siklus karena `lastMsgId` masih `0`, sehingga mengganti ulang isi `msgContainer` tiap 4-8 detik sampai pesan pertama dikirim.

#### Baris 344-359: Fungsi pengendali loop `startPolling()` dan `stopPolling()`
```js
    function startPolling() {
        if (isPolling) return;
        isPolling = true;
        if (msgContainer && msgContainer.innerHTML.trim() === '') {
            msgContainer.innerHTML = '<div class="text-center text-slate-400 text-xs py-8">Memuat obrolan...</div>';
        }
        pollMessages();
    }

    function stopPolling() {
        isPolling = false;
        if (pollTimeout) {
            clearTimeout(pollTimeout);
            pollTimeout = null;
        }
    }
```
- Arti: `startPolling()` menjaga idempotensi dengan keluar lebih awal bila `isPolling` sudah `true`, mengaktifkan flag, menampilkan teks `'Memuat obrolan...'` bila container masih kosong melompong, lalu langsung mengeksekusi `pollMessages()` tanpa menunggu 4 detik pertama. `stopPolling()` mematikan flag dan membatalkan timer tertunda lewat `clearTimeout`.
- Fungsi: Menjadi pintu masuk dan pintu keluar tunggal untuk menghidupkan atau mematikan mesin polling secara bersih tanpa bocor timer ganda.
- Kegunaan: Dipanggil oleh `showChatState()`, `closeWindow()`, `sendMessage()`, serta event lifecycle browser (`visibilitychange`, `focus`, `blur`).
- Manfaat & Dampak: Tanpa guard `if (isPolling) return;`, perpindahan fokus tab atau buka-tutup cepat bisa melahirkan dua rantai `setTimeout` paralel yang menggandakan beban server sekaligus membuat urutan pesan berantakan.

#### Baris 361-404: `sendMessage()` - pengiriman pesan, kunci ganda, dan pemulihan teks
```js
    async function sendMessage() {
        if (isSending) return;
        const msg = guestMsgInput?.value.trim();
        if (!msg) return;

        isSending = true;
        if (guestMsgInput) guestMsgInput.disabled = true;
        if (sendBtn) sendBtn.disabled = true;
        if (guestMsgInput) guestMsgInput.value = '';

        try {
            const res = await fetch(routes.send, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Accept': 'application/json',
                    'X-Guest-Chat-Token': sessionToken,
                    'X-CSRF-TOKEN': routes.csrf
                },
                body: JSON.stringify({ message: msg })
            });

            const data = await res.json();
            if (data.success) {
                currentPollInterval = MIN_POLL_INTERVAL;
                emptyPollCount = 0;
                stopPolling();
                isPolling = true;
                pollMessages();
            } else {
                showError(data.message || 'Gagal mengirim pesan.');
                if (guestMsgInput) guestMsgInput.value = msg;
            }
        } catch (e) {
            console.error(e);
            showError('Kesalahan jaringan. Gagal mengirim pesan.');
            if (guestMsgInput) guestMsgInput.value = msg;
        } finally {
            isSending = false;
            if (guestMsgInput) guestMsgInput.disabled = false;
            if (sendBtn) sendBtn.disabled = false;
            guestMsgInput?.focus();
        }
    }
```
- Arti: Memblokir pemanggilan paralel dengan flag `isSending`, memvalidasi bahwa pesan tidak kosong setelah `.trim()`, menonaktifkan input dan tombol kirim sambil langsung mengosongkan kolom input, lalu mengirim `POST` ke `routes.send` membawa `X-Guest-Chat-Token` dan `X-CSRF-TOKEN`. Jika server membalas `data.success`, interval polling direset ke 4 detik dan `pollMessages()` dipaksa jalan saat itu juga agar pesan segera muncul; jika gagal atau putus jaringan, teks `msg` dikembalikan ke kolom input agar tidak hilang. Blok `finally` melepas kunci, mengaktifkan ulang kontrol, dan mengembalikan kursor fokus ke kolom input.
- Fungsi: Menjaga sumber kebenaran pesan tetap dari server (server-canonical rendering lewat `pollMessages()` setelah `POST` sukses) sehingga `lastMsgId` selalu cocok dengan ID database dan tidak pernah muncul gelembung kembar antara optimistic UI dan hasil polling.
- Kegunaan: Menangani seluruh pengiriman pesan manual maupun hasil klik tombol pertanyaan cepat dari calon penyewa ke admin kos.
- Manfaat & Dampak: Pengembalian `guestMsgInput.value = msg` di cabang `else` dan `catch` sangat membantu pengguna yang sudah mengetik pertanyaan panjang saat sinyal mendadak putus. Namun ingat catatan pada `showError()` (baris 161): karena `#form-error` tersembunyi di dalam `#guest-state-form`, pesan alasan kegagalan (misalnya `'Obrolan ini telah ditutup secara permanen oleh Admin.'` dengan HTTP 403) tidak terlihat langsung di panel chat aktif kecuali tamu sadar pesannya kembali ke kotak input.

#### Baris 406-422: Listener klik kirim, tombol Enter, dan percepatan polling saat mengetik
```js
    sendBtn?.addEventListener('click', sendMessage);
    guestMsgInput?.addEventListener('keypress', function (e) {
        if (e.key === 'Enter') {
            sendMessage();
        }
    });

    guestMsgInput?.addEventListener('input', function () {
        if (currentPollInterval > MIN_POLL_INTERVAL) {
            currentPollInterval = MIN_POLL_INTERVAL;
            emptyPollCount = 0;
            if (pollTimeout) {
                clearTimeout(pollTimeout);
                pollTimeout = setTimeout(pollMessages, currentPollInterval);
            }
        }
    });
```
- Arti: Memasang tiga listener interaksi input: klik pada `#guest-send-btn` dan penekanan tombol `Enter` pada `#guest-message-input` sama-sama memanggil `sendMessage()`; sementara event `input` mendeteksi aktivitas mengetik tamu dan segera mereset `currentPollInterval` dari mode lambat (6-8 detik) kembali ke 4 detik beserta penjadwalan ulang `pollTimeout`.
- Fungsi: Mengembalikan responsivitas percakapan sebelum tamu selesai menekan Enter, sehingga bila admin baru saja mengirim balasan saat tamu mulai mengetik, pesan admin masuk lebih cepat.
- Kegunaan: Memberi rasa percakapan yang responsif tanpa harus menyalakan polling cepat terus-menerus ketika tamu sedang diam.
- Manfaat & Dampak: Event `keypress` di baris 407 sebenarnya sudah berstatus deprecated dalam spesifikasi DOM modern (lebih disarankan `keydown`), walau seluruh browser utama masih mendukungnya untuk tombol `Enter`.

#### Baris 424-450: Pengaturan siklus hidup polling pada `visibilitychange`, `focus`, dan `blur`
```js
    document.addEventListener('visibilitychange', function () {
        if (!sessionToken) return;
        const isWindowOpen = !chatWindow.classList.contains('pointer-events-none');
        if (isWindowOpen) {
            if (document.visibilityState === 'hidden') {
                stopPolling();
            } else if (document.visibilityState === 'visible') {
                currentPollInterval = MIN_POLL_INTERVAL;
                emptyPollCount = 0;
                startPolling();
            }
        }
    });

    window.addEventListener('focus', function () {
        const isWindowOpen = !chatWindow.classList.contains('pointer-events-none');
        if (isWindowOpen && sessionToken && !isPolling) {
            currentPollInterval = MIN_POLL_INTERVAL;
            emptyPollCount = 0;
            startPolling();
        }
    });

    window.addEventListener('blur', function () {
        stopPolling();
    });
});
```
- Arti: Menambahkan tiga listener tingkat dokumen/jendela untuk menghemat request saat pengguna tidak sedang melihat halaman: `visibilitychange` menghentikan polling saat tab dipindah dan menyalakannya lagi di interval 4 detik saat tab dibuka kembali (selama sesi ada dan panel chat terbuka); `window focus` menghidupkan ulang polling saat jendela browser kembali aktif; dan `window blur` langsung memanggil `stopPolling()` begitu pengguna klik ke aplikasi lain.
- Fungsi: Memotong request idle ke endpoint `/api/guest-chat/messages` saat pengunjung membuka tab lain atau beralih ke aplikasi lain, lalu langsung menyegarkan percakapan tanpa menunggu backoff saat pengunjung kembali.
- Kegunaan: Menjaga kapasitas server hosting dan batas rate limit `guest_chat_limiter` tetap longgar meskipun puluhan pengunjung membiarkan tab situs kos terbuka di latar belakang.
- Manfaat & Dampak: Tanpa tiga listener ini, satu tab yang ditinggal terbuka sepanjang hari tetap menyedot ribuan hit polling sia-sia. Perhatikan interaksi dengan thread tertutup: jika thread sudah berstatus `'closed'` (`isPolling = false`), berpindah aplikasi lalu kembali ke jendela browser (`focus`) akan memanggil `startPolling()` sekali lagi; request tunggal itu langsung dijawab oleh cache 8 detik backend dengan status `'closed'` lalu kembali mematikan polling.

**Catatan Baris Kritis**
- Baris 49-58 & 146-147 (Sinkronisasi cookie/`localStorage` dan `HttpOnly`): `GuestChatApiController::startThread()` baris 84 mengirim cookie `guest_chat_token` dengan `httpOnly = true` (tidak bisa dibaca `document.cookie`), sementara skrip ini menulis `guest_chat_token` ke `localStorage` dan `document.cookie` sekaligus (baris 147 bahkan belum menyertakan `; SameSite=Lax`, berbeda dengan baris 54). Karena akses `localStorage` di sini tidak dibungkus `try/catch`, browser yang memblokir `localStorage` akan langsung mematahkan inisialisasi widget.
- Baris 161-165 & 391-397 (Error tidak tampak di layar chat aktif): Elemen `#form-error` di `guest-chat-widget.blade.php` (baris 53) berada di dalam `#guest-state-form`. Saat `sendMessage()` gagal di layar chat aktif (`#guest-state-chat`), panggilan `showError(...)` menulis ke elemen yang sedang tersembunyi di dalam container `hidden`, sehingga pengguna tidak melihat teks errornya.
- Baris 167-210 & 329 (Keamanan XSS): `renderMessage()` sudah aman dari Stored XSS karena membangun seluruh node memakai `document.createElement` dan `.textContent`. Sebaliknya, `renderQuickQuestions()` memakai `msgContainer.innerHTML = html`; ini hanya aman selama daftar `questions` murni statis di klien, dan wajib diganti ke DOM API apabila kelak mengambil data dinamis dari backend.
- Baris 228-234 (State reset pada 404): Saat server membalas 404, `sessionToken` dihapus tetapi `lastMsgId` tidak direset kembali ke `0`. Bila tamu langsung mendaftar ulang tanpa reload halaman, kursor `?after=` berisiko masih memakai angka dari thread sebelumnya.
- Baris 244 (Spoofing sentinel penutupan): Pengecekan `msg.message === '___CHAT_CLOSED___'` tidak memverifikasi `msg.sender_type === 'admin'`, sehingga pesan tamu berisi string persis tersebut akan dirender seolah-olah notifikasi penutupan dari admin (meski status thread di database tidak berubah).
