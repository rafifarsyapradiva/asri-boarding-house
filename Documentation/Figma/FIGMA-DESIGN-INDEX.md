# Indeks Desain Figma Resmi — Asri Boarding House (Opsi B Full Coverage)

Dokumen ini memetakan secara 1-ke-1 seluruh aset **Design System** dan **91 layar antarmuka editable** yang dibangun di file Figma resmi proyek **Asri Boarding House** terhadap rute Laravel (`routes/web.php`) dan template Blade (`resources/views/`).

## Informasi File Figma
- **URL Utama**: https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=0-1
- **File Key**: `UPNfZdqHg4XOu2YGxaPSGt`
- **Token JSON Sinkron**: [figma-design-tokens.json](file:///c:/xampp/htdocs/asri-boarding-house/Documentation/Figma/figma-design-tokens.json)
- **Design Brief Acuan**: [DBD-Asri-Boarding-House.md](file:///c:/xampp/htdocs/asri-boarding-house/Documentation/DBD-Asri-Boarding-House.md)
- **Statistik Terverifikasi**: **9.223 node editable** • **91 layar unik** • **157 Figma Variables** (4 Collections, 0 `ALL_SCOPES`) • **11 Text Styles** • **11 Hard-Shadow Effect Styles** • **17 Component Sets + 1 Landing Footer + 25 Codebase SVG Icons** • **181 Component Instances**

---

## 1. Page `00 - Design System & Cover` (`0:1`)

Tautan halaman: https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=0-1

| Section / Aset | Node ID | Deep Link Figma | Deskripsi |
| :--- | :---: | :--- | :--- |
| `00A — Cover & Site Map` | `12:2` | [Buka Section](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=12-2) | Cover (`12:3`) & Peta Arsitektur 91 Layar (`12:36`) |
| `00B — Foundations` | `12:101` | [Buka Section](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=12-101) | Colors & OLED Matrix (`12:102`), Typography (`12:274`), Shadows & Borders (`12:327`) |
| `00C — Icons (25 SVG)` | `13:2` | [Buka Section](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=13-2) | 24 Heroicons + 1 WhatsApp SVG dari codebase (`13:3`–`13:101`) |
| `00D — Core Control Sets` | `13:105` | [Buka Section](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=13-105) | `Button` (`13:142`), `Input Field` (`13:211`), `Badge` (`13:226`), `Checkbox` (`13:238`), `Toast` (`13:251`), `Alert Banner` (`13:264`), `Modal Confirm` (`13:283`) |
| `00E — Composites & Shells` | `15:2` | [Buka Section](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=15-2) | `Admin Card` (`15:11`), `KPI Stat Card` (`15:76`), `Kamar Card` (`15:135`), `Public Content Card` (`15:156`), `5-Step Stepper` (`15:256`), `Data Table` (`15:401`), `Landing Navbar` (`15:450`), `Portal Sidebar` (`15:613`), `Mobile Bottom Nav` (`15:646`), `Portal Topbar` (`15:661`), `Landing Footer` (`15:662`) |
| `00F — Media Assets` | `15:685` | [Buka Section](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=15-685) | Foto Hero (`hero-dummy.png`) & 3 Foto Interior Kamar (`GallerySeeder.php`) |

---

## 2. Page `01 - Public, Auth & Penyewa` (`3:4`) — 49 Layar

Tautan halaman: https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=3-4

### Section `1A — Public Website Desktop 1440px` (`18:2`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `01.A1` | Landing Home (Beranda Lengkap) | `18:3` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=18-3) | `/` — `landing/index.blade.php` |
| `01.A2` | Fasilitas Kost | `18:230` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=18-230) | `/fasilitas` — `landing/fasilitas.blade.php` |
| `01.A3` | Katalog Unit Kamar | `18:316` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=18-316) | `/kamar` — `landing/kamar-list.blade.php` |
| `01.A4` | Detail Kamar & Kalkulator Promo | `18:546` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=18-546) | `/kamar/{kamar}` — `landing/show.blade.php` |
| `01.A5` | Cara Booking (5 Tahapan) | `18:668` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=18-668) | `/cara-booking` — `landing/cara-booking.blade.php` |
| `01.A6` | Galeri Foto Kost (+ Lightbox) | `19:456` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=19-456) | `/galeri` — `landing/galeri.blade.php` |
| `01.A7` | Testimoni Penyewa Kost | `19:516` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=19-516) | `/testimoni` — `landing/testimoni.blade.php` |
| `01.A8` | Tentang Kami (Visi, Misi & Peta) | `19:612` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=19-612) | `/tentang-kami` — `landing/tentang-kami.blade.php` |
| `01.A9` | FAQ (Tanya Jawab Accordion) | `19:665` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=19-665) | `/faq` — `landing/faq.blade.php` |

### Section `1B — Mobile Responsive 390px & OLED Dark Mode` (`19:725`)
| Kode | Nama Layar | Node ID | Deep Link | Referensi |
| :---: | :--- | :---: | :--- | :--- |
| `01.B1` | Landing Home Mobile (`390px`) | `19:726` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=19-726) | `layouts/landing.blade.php` (Mobile Bottom Nav + FAB) |
| `01.B2` | Detail Kamar Mobile (`390px`) | `19:764` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=19-764) | `landing/show.blade.php` (Mobile) |
| `01.B3` | Landing Home (OLED Dark `#030712`) | `19:791` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=19-791) | `.dark` OLED Dark Mode Showcase |
| `01.B4` | Guest Live Chat Widget (Open State) | `19:836` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=19-836) | `components/guest-chat-widget.blade.php` |

### Section `1C — Authentication & Security Portals` (`21:681`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `01.C1` | Login Reservasi (Split + Google) | `21:682` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-682) | `/reservasi/login` — `auth/reservasi-login.blade.php` |
| `01.C2` | Register Reservasi (Split) | `21:715` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-715) | `/reservasi/register` — `auth/reservasi-register.blade.php` |
| `01.C3` | Lupa Kata Sandi (User/Penyewa) | `21:752` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-752) | `/forgot-password` — `auth/forgot-password.blade.php` |
| `01.C4` | Atur Ulang Kata Sandi (User/Penyewa) | `21:769` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-769) | `/reset-password/{token}` — `auth/reset-password.blade.php` |
| `01.C5` | Login Penyewa Aktif | `21:793` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-793) | `/penyewa/login` — `auth/penyewa-login.blade.php` |
| `01.C6` | Login Admin Portal | `21:826` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-826) | `/admin/login` — `auth/admin-login.blade.php` |
| `01.C7` | Lupa Kata Sandi Admin | `21:855` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-855) | `/admin/forgot-password` — `auth/admin-forgot-password.blade.php` |
| `01.C8` | Atur Ulang Kata Sandi Admin | `21:871` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-871) | `/admin/reset-password/{token}` — `auth/admin-reset-password.blade.php` |
| `01.C9` | Admin Force Change Password | `21:895` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-895) | `/admin/force-change-password` — `auth/admin-force-change-password.blade.php` |
| `01.C10` | Lengkapi Profil (OAuth Onboarding) | `21:919` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-919) | `/profil/complete` — `auth/complete-profile.blade.php` |
| `01.C11` | Verifikasi Email | `21:943` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-943) | `/verify-email` — `auth/verify-email.blade.php` |
| `01.C12` | Konfirmasi Kata Sandi | `21:956` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=21-956) | `/confirm-password` — `auth/confirm-password.blade.php` |

### Section `1D — Portal Calon Penyewa & Penyewa Aktif` (`22:681`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `01.D1` | Dashboard Reservasi (Pending) | `22:682` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=22-682) | `/penyewa/reservasi-dashboard` — `penyewa/dashboard-pending.blade.php` |
| `01.D2` | Dashboard Penyewa Aktif (Light) | `22:777` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=22-777) | `/penyewa/dashboard` — `penyewa/dashboard.blade.php` |
| `01.D3` | Dashboard Penyewa (OLED Dark) | `22:908` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=22-908) | Varian OLED Dark `#030712` |
| `01.D4` | Riwayat Pemesanan Kamar | `22:1048` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=22-1048) | `/penyewa/reservasi/pemesanan` — `reservasi/index.blade.php` |
| `01.D5` | Pembayaran Reservasi (5-Step + Chat) | `22:1171` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=22-1171) | `/penyewa/reservasi/{id}` — `reservasi/show.blade.php` |
| `01.D6` | Obrolan Reservasi (Full Chat) | `22:1267` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=22-1267) | `/penyewa/reservasi/{id}/chat` — `penyewa/chat.blade.php` |
| `01.D7` | Riwayat Chat Penyewa | `22:1334` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=22-1334) | `/penyewa/reservasi/riwayat-chat` — `penyewa/riwayat-chat.blade.php` |
| `01.D8` | Riwayat Pembayaran | `22:1457` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=22-1457) | `/penyewa/reservasi/pembayaran` — `penyewa/riwayat-pembayaran.blade.php` |
| `01.D9` | Tagihan Saya (List) | `23:1295` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=23-1295) | `/penyewa/tagihan` — `penyewa/tagihan/index.blade.php` |
| `01.D10` | Detail Tagihan & Bayar Midtrans | `23:1428` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=23-1428) | `/penyewa/tagihan/{id}` — `penyewa/tagihan/show.blade.php` |
| `01.D11` | Keluhan & Pengaduan Saya (List) | `23:1509` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=23-1509) | `/penyewa/keluhan` — `penyewa/keluhan/index.blade.php` |
| `01.D12` | Buat Keluhan Baru (Form + Foto) | `23:1634` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=23-1634) | `/penyewa/keluhan/create` — `penyewa/keluhan/create.blade.php` |
| `01.D13` | Detail Keluhan & Tanggapan Admin | `23:1707` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=23-1707) | `/penyewa/keluhan/{id}` — `penyewa/keluhan/show.blade.php` |
| `01.D14` | Peraturan & Tata Tertib Kost | `23:1769` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=23-1769) | `/penyewa/peraturan` — `penyewa/peraturan.blade.php` |
| `01.D15` | Notifikasi Saya | `23:1844` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=23-1844) | `/penyewa/notifikasi` — `penyewa/notifikasi/index.blade.php` |
| `01.D16` | Pengaturan Akun & Profil Penyewa | `23:1910` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=23-1910) | `/profile` — `profile/edit.blade.php` |

### Section `1E — Nota PDF A5, Laporan PDF & Email Transaksional` (`24:1789`)
| Kode | Nama Layar | Node ID | Deep Link | Sumber Blade |
| :---: | :--- | :---: | :--- | :--- |
| `01.E1` | Kuitansi / Nota Pembayaran PDF A5 (LUNAS) | `24:1790` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=24-1790) | `nota/cetak.blade.php` & `pdf/nota-pembayaran.blade.php` |
| `01.E2` | PDF Laporan Keuangan & Penagihan | `24:1834` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=24-1834) | `pdf/laporan-keuangan.blade.php` |
| `01.E3` | PDF Laporan Pengeluaran & Penyewa | `24:1857` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=24-1857) | `pdf/laporan-pengeluaran.blade.php` & `pdf/laporan-penyewa.blade.php` |
| `01.E4` | Email — Welcome Penyewa Baru | `24:1880` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=24-1880) | `emails/welcome-penyewa.blade.php` |
| `01.E5` | Email — Tagihan Baru Bulanan | `24:1891` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=24-1891) | `emails/tagihan-baru.blade.php` |
| `01.E6` | Email — Pengingat Jatuh Tempo | `24:1902` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=24-1902) | `emails/tagihan-reminder.blade.php` |
| `01.E7` | Email — Pembayaran Sukses | `24:1913` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=24-1913) | `emails/pembayaran-sukses.blade.php` |
| `01.E8` | Email — Reset Password & Broadcast | `24:1924` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=24-1924) | `emails/reset-password.blade.php` & `emails/broadcast-kustom.blade.php` |

---

## 3. Page `02 - Admin Console` (`3:5`) — 42 Layar

Tautan halaman: https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=3-5

### Section `2A — Overview & Control Center` (`25:2`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `02.A1` | Dashboard Admin (Light — 8 KPI + Charts) | `25:3` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=25-3) | `/admin/dashboard` — `admin/dashboard.blade.php` |
| `02.A2` | Dashboard Admin (OLED Dark `#030712`) | `25:166` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=25-166) | Varian OLED Dark Mode |
| `02.A3` | Kalender Kontrol Visual (42-Sel + 8 Legenda) | `25:329` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=25-329) | `/admin/kalender` — `admin/calendar/index.blade.php` |

### Section `2B — Master Data Properti: Kamar & Fasilitas` (`26:161`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `02.B1` | Manajemen Kamar (Index) | `26:162` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-162) | `/admin/kamar` — `admin/kamar/index.blade.php` |
| `02.B2` | Tambah Kamar Baru (Create) | `26:308` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-308) | `/admin/kamar/create` — `admin/kamar/create.blade.php` |
| `02.B3` | Edit Data Kamar (Edit) | `26:412` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-412) | `/admin/kamar/{kamar}/edit` — `admin/kamar/edit.blade.php` |
| `02.B4` | Detail Kamar (Show) | `26:516` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-516) | `/admin/kamar/{kamar}` — `admin/kamar/show.blade.php` |
| `02.B5` | Kelola Master Fasilitas (Index) | `26:594` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-594) | `/admin/fasilitas` — `admin/fasilitas/index.blade.php` |
| `02.B6` | Modal Master Fasilitas (Overlay) | `26:729` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-729) | `admin/fasilitas/partials/modal.blade.php` |

### Section `2C — Operasional Penyewa, Checkout & Reservasi` (`26:807`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `02.C1` | Manajemen Penyewa (Index + Export) | `26:808` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-808) | `/admin/penyewa` — `admin/penyewa/index.blade.php` |
| `02.C2` | Registrasi Penyewa Baru Offline (Create) | `26:947` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-947) | `/admin/penyewa/create` — `admin/penyewa/create.blade.php` |
| `02.C3` | Edit Data Penyewa (Edit) | `26:1049` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-1049) | `/admin/penyewa/{penyewa}/edit` — `admin/penyewa/edit.blade.php` |
| `02.C4` | Detail Penyewa & Perpanjang Kontrak | `26:1151` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-1151) | `/admin/penyewa/{penyewa}` — `admin/penyewa/show.blade.php` |
| `02.C5` | Prosedur Checkout Penyewa (Deposit & Karantina) | `26:1244` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-1244) | `/admin/penyewa/{penyewa}/checkout` — `admin/penyewa/checkout.blade.php` |
| `02.C6` | Daftar Reservasi Kamar (Index) | `26:1330` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-1330) | `/admin/reservasi` — `admin/reservasi/index.blade.php` |
| `02.C7` | Detail Reservasi & Aktivasi (+ Modal Confirm) | `26:1462` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=26-1462) | `/admin/reservasi/{reservasi}` — `admin/reservasi/show.blade.php` |

### Section `2D — Keuangan, Tagihan, Pengeluaran & Laporan` (`27:1142`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `02.D1` | Daftar Tagihan Kost (Index) | `27:1143` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-1143) | `/admin/tagihan` — `admin/tagihan/index.blade.php` |
| `02.D2` | Detail Tagihan & Konfirmasi Cash | `27:1288` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-1288) | `/admin/tagihan/{tagihan}` — `admin/tagihan/show.blade.php` |
| `02.D3` | Pencatatan Pengeluaran (Index + Export) | `27:1383` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-1383) | `/admin/pengeluaran` — `admin/pengeluaran/index.blade.php` |
| `02.D4` | Tambah Pengeluaran Baru (Create) | `27:1522` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-1522) | `/admin/pengeluaran/create` — `admin/pengeluaran/create.blade.php` |
| `02.D5` | Edit Pencatatan Pengeluaran (Edit) | `27:1615` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-1615) | `/admin/pengeluaran/{pengeluaran}/edit` — `admin/pengeluaran/edit.blade.php` |
| `02.D6` | Detail Pencatatan Pengeluaran (Show) | `27:1708` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-1708) | `/admin/pengeluaran/{pengeluaran}` — `admin/pengeluaran/show.blade.php` |
| `02.D7` | Laporan Penagihan & Keuangan Bulanan | `27:1792` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-1792) | `/admin/laporan` — `admin/laporan/index.blade.php` |

### Section `2E — Layanan Komunikasi & Pusat Notifikasi` (`27:1939`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `02.E1` | Manajemen Keluhan & Pengaduan (Index) | `27:1940` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-1940) | `/admin/keluhan` — `admin/keluhan/index.blade.php` |
| `02.E2` | Tanggapi Keluhan Penyewa (Show) | `27:2072` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-2072) | `/admin/keluhan/{keluhan}` — `admin/keluhan/show.blade.php` |
| `02.E3` | Obrolan Guest Real-time Console (2-Pane) | `27:2156` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-2156) | `/admin/guest-chats` — `admin/guest-chats/index.blade.php` |
| `02.E4` | Notifikasi & Pengumuman Global (Broadcast) | `27:2243` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-2243) | `/admin/notifikasi` — `admin/notifikasi/index.blade.php` |
| `02.E5` | Pusat Pemantauan & Notifikasi Khusus | `27:2396` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=27-2396) | `/admin/notifikasi-khusus` — `admin/notifikasi-khusus/index.blade.php` |

### Section `2F — CMS Konten, Pengaturan & Profil Admin` (`28:2204`)
| Kode | Nama Layar | Node ID | Deep Link | Rute & Template Blade |
| :---: | :--- | :---: | :--- | :--- |
| `02.F1` | Manajemen Review Pelanggan (Index) | `28:2205` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-2205) | `/admin/reviews` — `admin/reviews/index.blade.php` |
| `02.F2` | Tambah Review Pelanggan (Create) | `28:2339` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-2339) | `/admin/reviews/create` — `admin/reviews/create.blade.php` |
| `02.F3` | Ubah Review Pelanggan (Edit) | `28:2427` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-2427) | `/admin/reviews/{review}/edit` — `admin/reviews/edit.blade.php` |
| `02.F4` | Kelola Peraturan & Tata Tertib (Index) | `28:2510` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-2510) | `/admin/peraturan` — `admin/peraturan/index.blade.php` |
| `02.F5` | Tambah Peraturan Kost (Create) | `28:2644` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-2644) | `/admin/peraturan/create` — `admin/peraturan/create.blade.php` |
| `02.F6` | Edit Peraturan Kost (Edit) | `28:2727` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-2727) | `/admin/peraturan/{peraturan}/edit` — `admin/peraturan/edit.blade.php` |
| `02.F7` | Manajemen Galeri Foto (Index) | `28:2810` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-2810) | `/admin/gallery` — `admin/gallery/index.blade.php` |
| `02.F8` | Tambah Foto Galeri (Create) | `28:2944` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-2944) | `/admin/gallery/create` — `admin/gallery/create.blade.php` |
| `02.F9` | Edit Foto Galeri (Edit) | `28:3028` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-3028) | `/admin/gallery/{gallery}/edit` — `admin/gallery/edit.blade.php` |
| `02.F10` | Manajemen FAQ (Index) | `28:3112` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-3112) | `/admin/faq` — `admin/faq/index.blade.php` |
| `02.F11` | Tambah FAQ Baru (Create) | `28:3246` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-3246) | `/admin/faq/create` — `admin/faq/create.blade.php` |
| `02.F12` | Edit FAQ (Edit) | `28:3329` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-3329) | `/admin/faq/{faq}/edit` — `admin/faq/edit.blade.php` |
| `02.F13` | Pengaturan Konten Landing Page (CMS) | `28:3412` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-3412) | `/admin/pengaturan-konten` — `admin/settings/index.blade.php` |
| `02.F14` | Pengaturan Akun & Keamanan Admin | `28:3504` | [Buka](https://www.figma.com/design/UPNfZdqHg4XOu2YGxaPSGt/asri-boarding-house?node-id=28-3504) | `/admin/profil` — `admin/profile/edit.blade.php` |
