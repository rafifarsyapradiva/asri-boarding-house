# Bedah folder `database/` Asri Boarding House

Seluruh cetak biru tabel, data awal, factory pengujian, dan dump skema MySQL Asri Boarding House berkumpul di folder `database/`. Totalnya 56 file: 41 migrasi, 12 seeder, 1 factory, 1 dump SQL, dan 1 `.gitignore`. Jika semuanya dijalankan di database kosong, akan terbentuk 30 tabel yang terdiri atas 22 tabel aplikasi, 7 tabel infrastruktur bawaan Laravel, serta tabel `migrations` milik Artisan.

Di server produksi maupun lokal XAMPP, database menanggung beban lebih dari sekadar data kost. File `.env` menyetel `SESSION_DRIVER=database`, `CACHE_STORE=database`, dan `QUEUE_CONNECTION=database`, sehingga sesi login, cache CMS landing page, rate limiter live chat, sampai antrean pengiriman WhatsApp dan email ikut berjalan di mesin MySQL yang sama.

## Daftar isi folder `database/`

```text
database/
├── .gitignore                 Abaikan file *.sqlite* agar database lokal tidak masuk Git
├── factories/
│   └── UserFactory.php        Factory akun dummy (penyewa, admin, nonaktif, profil kosong)
├── migrations/                41 file migrasi kronologis (3 bawaan Laravel, 38 proyek)
│   ├── 0001_01_01_000000_create_users_table.php
│   ├── 0001_01_01_000001_create_cache_table.php
│   ├── 0001_01_01_000002_create_jobs_table.php
│   ├── 2026_01_01_000001..000010 (10 file inti kamar, penyewa, tagihan, reservasi, chat)
│   ├── 2026_06_04..2026_06_29    (18 file CMS, operasional, soft delete, dan indeks)
│   ├── 2026_07_11..2026_07_20    (9 file analitik WA, optimasi performa, perbaikan constraint)
│   └── 2026_09_22_154815_remove_pdf_path_from_pembayaran_table.php
├── schema/
│   └── mysql-schema.sql       Dump struktur MySQL 30 tabel sampai migrasi ke-40
└── seeders/                   12 file seeder (1 orkestrator, 9 aktif di pipeline, 2 terpisah)
    ├── DatabaseSeeder.php     Titik masuk utama untuk php artisan db:seed
    ├── AdminUserSeeder.php    Akun admin default (dipanggil DatabaseSeeder)
    ├── AdminSeeder.php        Salinan persis AdminUserSeeder (tidak dipanggil DatabaseSeeder)
    ├── UserPenyewaSeeder.php  Akun contoh penyewa portal
    ├── SettingSeeder.php      37 key CMS untuk profil kost, rekening bank, dan promo
    ├── FasilitasSeeder.php    8 master fasilitas kamar
    ├── KamarSeeder.php        32 unit kamar (101-116 lantai 1, 201-216 lantai 2) + pivot fasilitas
    ├── CustomerReviewSeeder.php 3 testimoni awal penghuni
    ├── FaqSeeder.php          5 pertanyaan umum landing page
    ├── PeraturanSeeder.php    9 tata tertib kost
    ├── GallerySeeder.php      3 foto galeri kamar (URL Unsplash)
    └── ReservasiSeeder.php    Akun dummy Rudi + 4 skenario reservasi (di luar DatabaseSeeder)
```

### Ringkasan 30 tabel yang terbentuk

| Kelompok | Tabel | Peran |
| --- | --- | --- |
| Pengguna & hunian | `users`, `kamar`, `fasilitas`, `kamar_fasilitas`, `penyewa` | Akun admin dan penyewa, unit kamar, master fasilitas, pivot kamar-fasilitas, kontrak penghuni |
| Booking & pembayaran | `reservasi`, `tagihan`, `pembayaran`, `pengeluaran` | Pemesanan online, tagihan bulanan dan denda, transaksi Midtrans atau cash, catatan biaya operasional |
| Komunikasi & dukungan | `chat_messages`, `guest_chat_threads`, `guest_chat_messages`, `keluhan`, `pengumuman` | Obrolan per reservasi, live chat pengunjung publik, tiket keluhan penghuni, papan pengumuman |
| Audit & analitik | `log_notifikasi`, `notifikasi_khusus`, `whatsapp_clicks` | Riwayat kirim WA/email, audit trail aktivitas sistem, penghitung klik tombol WhatsApp |
| Konten landing page | `settings`, `customer_reviews`, `faqs`, `peraturan`, `galleries` | CMS key-value, ulasan penghuni, FAQ, daftar aturan kost, galeri foto |
| Infrastruktur Laravel | `password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`, `migrations` | Token reset sandi, sesi login, store cache dan lock, antrean worker, catatan batch migrasi |

## Isi dan peran tiap file

### Migrasi awal bawaan Laravel (3 file)

Tiga file berawalan `0001_01_01_*` menjadi dasar autentikasi dan infrastruktur, walau file pertamanya sudah jauh berbeda dari bawaan Laravel standar.

Di `0001_01_01_000000_create_users_table.php`, kolom `name` diganti menjadi `nama` (`varchar(100)`), primary key memakai `increments('id')` (`unsignedInteger`, bukan `bigIncrements`), lalu `remember_token` dan `email_verified_at` dihilangkan. Sebagai gantinya, tim menambahkan `no_hp` (unik, nullable), `role` (`enum('admin', 'penyewa')` dengan indeks `idx_role`), `foto`, dan `is_active` (`tinyInteger`, default `1`). File ini juga membuat `password_reset_tokens` (PK `email`) dan `sessions` dengan `user_id` bertipe `unsignedInteger` agar cocok dengan `users.id`.

Dua file setelahnya masih standar Laravel 12. `0001_01_01_000001_create_cache_table.php` membuat `cache` dan `cache_locks` (PK `key`, indeks `expiration`), lalu `0001_01_01_000002_create_jobs_table.php` membuat `jobs` (indeks `queue`), `job_batches`, dan `failed_jobs` (dengan `uuid` unik).

### Migrasi inti bisnis kost (`2026_01_01_000001` sampai `000010`)

Sepuluh file berawalan `2026_01_01_*` membentuk tabel inti operasional kost, mulai dari daftar kamar sampai pesan obrolan per reservasi.

| File migrasi | Tabel | Kolom utama dan aturan database |
| --- | --- | --- |
| `000001_create_kamar_table` | `kamar` | PK `unsignedInteger`; `nomor_kamar` unik (awalnya 10 char), `lantai`, `tipe` (`standar`/`deluxe`/`vip`), `luas_m2` (decimal 5,2), `harga_bulan` (decimal 12,2), `status` (`tersedia`/`terisi`/`maintenance`, indeks `idx_status`) |
| `000002_create_fasilitas_table` & `000010_add_fields_to_fasilitas_table` | `fasilitas` | Awalnya hanya `nama` unik (100 char), `ikon`, dan `created_at`; file ke-10 menyusulkan `deskripsi`, `is_active` (boolean terindeks), serta `updated_at` (`useCurrentOnUpdate`) |
| `000003_create_kamar_fasilitas_table` | `kamar_fasilitas` | Pivot many-to-many ber-PK komposit `(kamar_id, fasilitas_id)`; kedua FK ke `kamar` dan `fasilitas` memakai `ON DELETE CASCADE` |
| `000004_create_penyewa_table` | `penyewa` | `user_id` (awalnya unik, FK `users` `RESTRICT`), `kamar_id` (FK `kamar` `RESTRICT`), `nik` (awalnya unik 20 char), `tanggal_masuk`, `tanggal_keluar`, `status` (`aktif`/`nonaktif`), `tanggal_billing` (default `1`), `tipe_sewa` (`harian`/`mingguan`/`bulanan`), `durasi`, `deposit`, `nama_wali`, `no_wali`, `catatan` |
| `000005_create_tagihan_table` | `tagihan` | `penyewa_id` (FK `penyewa` `RESTRICT`), `order_id` unik, `periode_bulan`/`periode_tahun` (unik komposit `uq_periode` bersama `penyewa_id`), `nominal_pokok`/`nominal_denda`/`nominal_total`, `bulan_keterlambatan`, `status` (awalnya `pending`/`lunas`/`gagal`/`kadaluarsa`), `metode_pembayaran` (`midtrans`/`cash`/`''`), indeks `idx_tagihan_cron_keterlambatan` pada `(status, tanggal_jatuh_tempo)` |
| `000006_create_pembayaran_table` | `pembayaran` | `tagihan_id` (FK `tagihan` `RESTRICT`), `transaction_id` unik, `payment_type`, `bank`, `va_number`, `nominal`, `status_midtrans`, `dikonfirmasi_oleh` (FK `users` `SET NULL`), `signature_key`, `response_json` (JSON), `tanggal_bayar`, `pdf_path` (kemudian dihapus di migrasi ke-41) |
| `000007_create_log_notifikasi_table` | `log_notifikasi` | `penyewa_id` (awalnya hanya `onUpdate('cascade')`, delete `RESTRICT`), `tagihan_id` nullable tanpa FK (keduanya diperbaiki Juli 2026), `channel` (`whatsapp`/`email`/`system`), `event`, `status` (`sukses`/`gagal`), `pesan`, `error_msg`, `created_at` tanpa `updated_at` |
| `000008_create_reservasi_table` | `reservasi` | PK `unsignedBigInteger`, empat FK `unsignedInteger` (`user_id` dan `kamar_id` `RESTRICT`; `dikonfirmasi_oleh` dan `penyewa_id` `SET NULL`); `tipe_sewa`, `tanggal_mulai`/`tanggal_selesai`, `durasi`, `total_harga`, `is_dp`, `nominal_dp`, `nominal_sisa`, `status` (`pending`/`dp`/`lunas`/`dikonfirmasi`/`batal`), `metode_pembayaran` (`midtrans`/`cash`), `snap_token`, `order_id` unik nullable, `transaction_id`; indeks pada `status`, `kamar_id`, dan `(tanggal_mulai, tanggal_selesai)` |
| `000009_create_chat_messages_table` | `chat_messages` | `reservasi_id` (`unsignedBigInteger`) dan `sender_id` (`unsignedInteger`), keduanya `ON DELETE CASCADE`, `message`, `is_read`, `created_at` tanpa `updated_at` |

### Migrasi CMS, operasional, dan analitik (11 file pembuatan tabel)

Sebelas file antara 4 Juni sampai 11 Juli 2026 menambahkan 12 tabel baru di luar transaksi inti kost:

| File migrasi | Tabel | Kolom utama dan catatan |
| --- | --- | --- |
| `2026_06_04_085600_create_settings_table` | `settings` | Key-value CMS; PK memakai string `key` tanpa kolom `id`, dipasangkan dengan `value` nullable |
| `2026_06_04_091000_create_customer_reviews_table` | `customer_reviews` | Testimoni landing page: `nama`, `pekerjaan`, `bintang` (`unsignedTinyInteger`, default `5`), `ulasan`, `foto` |
| `2026_06_07_110145_create_pengeluaran_table` | `pengeluaran` | Catatan kas keluar: `nama_pengeluaran`, `kategori` (`maintenance`/`utilitas`/`operasional`/`lainnya`), `nominal`, `tanggal_pengeluaran`, `bukti_nota`, `keterangan` |
| `2026_06_07_182742_create_faqs_table` | `faqs` | Daftar FAQ (`urutan`, `is_active`); saat pertama dibuat kolom pertanyaannya salah ketik menjadi `pertanyaaan` (tiga huruf `a`) |
| `2026_06_07_183800_create_keluhan_table` | `keluhan` | Tiket komplain penghuni: `penyewa_id` (FK `penyewa` `CASCADE`), `judul`, `kategori` (`kamar`/`fasilitas_bersama`/`kebersihan`/`keamanan`/`lainnya`), `deskripsi`, `foto_bukti`, `status` (`pending`/`diproses`/`selesai`), `tanggapan_admin`, `tanggal_selesai` |
| `2026_06_09_000000_create_peraturan_table` | `peraturan` | Tata tertib kost: `judul`, `deskripsi`, `ikon`, `urutan` |
| `2026_06_09_064203_create_galleries_table` | `galleries` | Galeri foto landing page: `judul`, `deskripsi`, `foto`, `urutan`, `is_active` |
| `2026_06_12_000000_create_guest_chats_tables` | `guest_chat_threads` & `guest_chat_messages` | Live chat pengunjung belum login: `session_token` unik terindeks, `name`, `no_hp`, `status` (`active`/`closed`); pesan terhubung ke thread (`CASCADE`) dan `sender_id` admin di `users` (`CASCADE`, nullable) dengan `sender_type` (`guest`/`admin`) |
| `2026_06_17_000000_create_pengumuman_table` | `pengumuman` | Info portal penyewa: `judul`, `isi`, `is_active` |
| `2026_06_17_062439_create_notifikasi_khusus_table` | `notifikasi_khusus` | Audit trail aktivitas: `sumber` dan `tipe_aktivitas` terindeks, `deskripsi`, `data_detail` (JSON), `user_id` (FK `users` `SET NULL`) |
| `2026_07_11_100325_create_whatsapp_clicks_table` | `whatsapp_clicks` | Pelacak klik tombol WA: `source`, `kamar_id` nullable (FK `kamar` `SET NULL`), `ip_address`, `user_agent` |

### Migrasi perubahan skema, indeks, dan optimasi (17 file `Schema::table`)

Sisa 17 migrasi bukan membuat tabel baru, melainkan menambah kolom, melakukan backfill data lama, memasang indeks, dan menyetel aturan MySQL di atas tabel yang sudah ada.

#### Penambahan fitur, backfill data, dan perbaikan kolom (7 file)

`2026_06_04_081826_add_require_password_change_to_users_table.php` menambah flag boolean `require_password_change` (default `false`) buat memaksa ganti sandi pada login pertama akun buatan admin. Sebulan lebih kemudian, `2026_07_11_134300_add_profile_fields_to_users_table.php` menambah `nik` (unik, 20 char), `nama_wali`, dan `no_wali` ke tabel `users` supaya user yang daftar mandiri lewat Google OAuth bisa melengkapi biodata sebelum memesan kamar.

Di tabel `penyewa`, ada dua migrasi kolom yang langsung menyertakan backfill data eksisting. `2026_06_12_054323_add_harga_sewa_to_penyewa_table.php` menambah `harga_sewa` (decimal 12,2 nullable) agar kenaikan tarif di `kamar.harga_bulan` tidak mengubah harga kontrak penghuni lama, lalu mengisinya lewat subquery dari `kamar.harga_bulan` yang aman jalan di MySQL maupun SQLite. Selanjutnya `2026_06_23_100000_add_tanggal_keluar_seharusnya_to_penyewa_table.php` menambah target selesai kontrak `tanggal_keluar_seharusnya` dan menghitungkan nilainya dengan Carbon untuk setiap penyewa `aktif` sesuai `tanggal_masuk`, `tipe_sewa`, dan `durasi`.

Tiga migrasi lainnya membereskan perubahan di tengah pengembangan: `2026_07_13_080000_rename_pertanyaaan_to_pertanyaan_in_faqs_table.php` memperbaiki typo nama kolom di `faqs`; `2026_07_20_102435_add_terlambat_to_tagihan_status.php` menambahkan opsi `'terlambat'` ke enum `tagihan.status` (dan saat `down()` mengembalikan baris `'terlambat'` ke `'pending'` dulu); lalu `2026_09_22_154815_remove_pdf_path_from_pembayaran_table.php` menghapus `pdf_path` dari `pembayaran` setelah cetak kwitansi PDF pindah ke client-side rendering.

#### Soft delete dan pelonggaran constraint unik (4 file)

Penerapan hapus lunak dimulai dari `2026_06_21_074556_add_soft_deletes_to_essential_tables.php` yang menambahkan kolom `deleted_at` berindeks ke `users`, `kamar`, `penyewa`, dan `reservasi`. Karena controller dan `User::anonymizeAndDelete()` menempelkan suffix `_deleted_<timestamp>` saat menghapus data, panjang kolom unik lama langsung sempit. `2026_06_21_150000_increase_nomor_kamar_length.php` melebarkan `kamar.nomor_kamar` dari 10 ke 50 karakter, diikuti `2026_07_12_170000_increase_unique_fields_length_for_soft_deletes.php` yang melebarkan `users.no_hp`, `users.nik`, dan `penyewa.nik` dari 20 ke 50 karakter.

Di akhir Juli, `2026_07_20_102144_fix_penyewa_unique_constraints.php` mencopot constraint unik `penyewa_user_id_unique` dan `uq_penyewa_active_nik`, lalu menggantinya dengan indeks biasa pada `user_id` dan `nik` (sambil melepas dan memasang ulang FK `penyewa_user_id_foreign` di MySQL). Perubahan ini memungkinkan satu akun `users` yang pernah checkout menyewa lagi dan memiliki lebih dari satu riwayat baris di `penyewa`. Indeks uniknya dilepas, sementara kolom virtual `active_nik` di tabel `penyewa` dibiarkan tetap ada.

#### Indeks kueri dan migrasi optimasi besar (6 file)

Lima file indeks menargetkan kueri paling sering jalan di aplikasi:
- `2026_06_21_160000_add_indexes_to_chat_messages_and_tagihan_tables.php` memasang indeks `(reservasi_id, created_at)` di `chat_messages` (sambil membuang indeks FK tunggal `chat_messages_reservasi_id_foreign`) dan `(penyewa_id, status)` di `tagihan`, lengkap dengan cek `Schema::getIndexes()`.
- `2026_06_29_100000_optimize_chat_messages_indexes.php` mengganti indeks `chat_messages` tadi dengan `chat_messages_reservasi_id_id_index` pada `(reservasi_id, id)` untuk polling pesan setelah `last_id`, plus `chat_messages_reservasi_read_status_index` pada `(reservasi_id, is_read, sender_id)` untuk update status terbaca.
- `2026_06_29_101500_add_composite_indexes_for_soft_deletes_and_performance.php` memasang 10 indeks komposit dengan `deleted_at` di belakang pada `kamar` (`status`, `tipe`, `lantai`), `penyewa` (`status`, `kamar_id`, `user_id`), `reservasi` (`status`, `kamar_id`, `user_id`), dan `users` (`role`).
- `2026_07_11_103429_add_indexes_for_overlap_check.php` menambah `idx_penyewa_overlap_check` pada `penyewa(kamar_id, status, tanggal_masuk, tanggal_keluar)` dan `idx_reservasi_overlap_check` pada `reservasi(kamar_id, status, tanggal_mulai, tanggal_selesai)`.
- `2026_07_12_130000_add_composite_index_to_keluhan_table.php` menambah `idx_keluhan_penyewa_status` pada `keluhan(penyewa_id, status)`.

File terbesar di folder ini adalah `2026_07_11_160000_optimize_database_performance.php` (365 baris). Di dalamnya terjadi lima rombakan sekaligus:

1. Mengganti unique biasa menjadi generated virtual column yang bernilai `NULL` saat `deleted_at` terisi, lalu memasang unique index di atasnya: `users` (`active_email`, `active_no_hp`, `active_nik`), `kamar` (`active_nomor_kamar`), `penyewa` (`active_nik`), dan `reservasi` (`active_order_id`). Nomor kamar, email, atau NIK milik data yang sudah dihapus lunak otomatis bebas dipakai ulang oleh baris aktif baru.
2. Membuang indeks tunggal lama yang sudah ter-cover indeks komposit (`idx_role`, `idx_status`, `idx_penyewa_user_deleted_at`, `reservasi_status_index`, `reservasi_kamar_id_index`).
3. Menambah 5 indeks baru pada `guest_chat_messages(guest_chat_thread_id, id)`, `notifikasi_khusus(user_id, created_at)`, `pengeluaran(tanggal_pengeluaran)`, `pembayaran(status_midtrans, tanggal_bayar)`, dan `whatsapp_clicks(created_at)`.
4. Memperbaiki `log_notifikasi` (mengubah FK `penyewa_id` ke `ON DELETE CASCADE ON UPDATE CASCADE` serta menambahkan indeks dan FK `tagihan_id` `ON DELETE SET NULL`) dan mengecilkan `sessions.payload` dari `longText` ke `mediumText`.
5. Khusus driver `mysql`, menambahkan 12 `CHECK` constraints non-negatif dan logika tanggal (`tagihan` 3 aturan, `reservasi` 4, `pembayaran` 1, `pengeluaran` 1, `penyewa` 3), menyalakan `SET GLOBAL event_scheduler = ON`, lalu membuat 2 MySQL Scheduled Events harian: `ev_purge_expired_sessions` (hapus sesi lewat 7 hari) dan `ev_purge_old_notification_logs` (hapus `log_notifikasi` lewat 90 hari).

### File dump skema (`database/schema/mysql-schema.sql`) dan `.gitignore`

`database/schema/mysql-schema.sql` merupakan hasil `php artisan schema:dump` MySQL berisi 30 definisi `CREATE TABLE` lengkap dengan 40 baris `INSERT INTO migrations`. Saat `php artisan migrate` dijalankan di MySQL kosong, Laravel langsung memuat file ini tanpa mengeksekusi ulang 40 file migrasi pertama, lalu baru menjalankan migrasi ke-41 (`2026_09_22_154815_remove_pdf_path_from_pembayaran_table.php`).

Ada dua selisih nyata di dalam `mysql-schema.sql`. Pertama, migrasi ke-41 belum ikut ter-dump, jadi kolom `pdf_path` masih tertulis di baris 321 pada definisi tabel `pembayaran` (dan baru dicopot ketika migrasi ke-41 berjalan sesudah load schema). Kedua, 12 `CHECK` constraints finansial/tanggal dan 2 MySQL Events dari migrasi ke-35 tidak terekam di dump ini; yang ada di dalam file SQL hanya constraint `json_valid` pada `notifikasi_khusus` dan `pembayaran`. Database MySQL baru yang dibangun lewat dump skema berarti belum memiliki 12 aturan `CHECK` dan event MySQL tersebut.

Di root folder, `database/.gitignore` cuma berisi satu baris: `*.sqlite*`. Tujuannya agar file seperti `database/database.sqlite` tidak ikut terdorong ke Git kalau ada anggota tim yang mencobanya di lokal.

### Seluruh seeder (`database/seeders/`)

`DatabaseSeeder.php` memanggil 9 seeder berurutan. Dua seeder lainnya (`AdminSeeder.php` dan `ReservasiSeeder.php`) tersimpan di folder yang sama tetapi tidak dipanggil otomatis.

| File seeder | Masuk `DatabaseSeeder`? | Data yang dimasukkan | Dampak bila dijalankan ulang |
| --- | --- | --- | --- |
| `AdminUserSeeder.php` | Ya (urutan 1) | 1 akun admin (`Admin Asep`, `asri-asep@gmail.com`, sandi `asriasep48`) | `updateOrInsert` pada `role = admin`, menimpa data admin yang ada |
| `UserPenyewaSeeder.php` | Ya (urutan 2) | 1 akun penyewa (`rafif.arsya.pradiva@gmail.com`, sandi `rapipap27`) | Cek email; kalau ada, mereset nama, sandi, dan status aktif tanpa mengubah `no_hp` |
| `SettingSeeder.php` | Ya (urutan 3) | 37 key CMS: branding, hero, alamat Semarang, Maps iframe, Bank Mandiri, 3 paket promo, visi-misi | `updateOrCreate` per `key`, menimpa ubahan admin di panel CMS |
| `FasilitasSeeder.php` | Ya (urutan 4) | 8 fasilitas aktif (AC, Wi-Fi High Speed, Free Listrik, KM Dalam, KM Luar, Lemari, Meja Belajar, Springbed Queen) | `updateOrCreate` per `nama` (idempoten) |
| `KamarSeeder.php` | Ya (urutan 5) | 32 kamar: lantai 1 (`101`-`116`: 3 VIP, 1 Deluxe, 12 Standar) dan lantai 2 (`201`-`216`: 3 VIP, 2 Deluxe, 11 Standar), tarif Rp 1.400.000 / Rp 950.000 / Rp 750.000, plus `sync()` ke `kamar_fasilitas` | `updateOrCreate` per `nomor_kamar`, mereset `status` balik ke `'tersedia'` dan harga ke default |
| `CustomerReviewSeeder.php` | Ya (urutan 6) | 3 testimoni bintang 5 (Rian Hidayat, Amelia Putri, Bagas Saputra) | `create()` langsung; setiap pengulangan menambah 3 baris duplikat |
| `FaqSeeder.php` | Ya (urutan 7) | 5 FAQ utama (booking online, listrik all-in, fasilitas, akses 24 jam, bayar tagihan) | `Faq::truncate()` lalu `create()`; menghapus seluruh FAQ lama |
| `PeraturanSeeder.php` | Ya (urutan 8) | 9 tata tertib kost beserta nama ikon Heroicons | `Peraturan::truncate()` lalu `create()`; menghapus seluruh aturan lama |
| `GallerySeeder.php` | Ya (urutan 9) | 3 foto galeri kamar (URL Unsplash) | `create()` langsung; menggandakan foto tiap kali dijalankan ulang |
| `AdminSeeder.php` | Tidak | Identik 100% dengan `AdminUserSeeder.php` | `updateOrInsert` pada `role = admin` |
| `ReservasiSeeder.php` | Tidak | 1 user dummy (`rudi@example.com`, sandi `password123`) dan 4 reservasi (`RSV-PENDING-RUDI`, `RSV-DP-RUDI`, `RSV-LUNAS-RUDI`, `RSV-BATAL-RUDI`) untuk kamar `101`-`104` | `updateOrCreate` per `email` dan `order_id`; wajib jalan setelah `KamarSeeder` |

`AdminSeeder.php` dan `AdminUserSeeder.php` memiliki kode yang sama persis; buang salah satunya saat merapikan repositori supaya tidak membingungkan rekan tim baru. Di `SettingSeeder.php`, nilai `logo_icon` memakai karakter emoji UTF-8, jadi koneksi MySQL wajib menggunakan `utf8mb4` agar tidak rusak menjadi tanda tanya.

### Factory pengujian (`database/factories/UserFactory.php`)

Satu-satunya file di `factories/` adalah `UserFactory.php`. Secara default factory ini membuat akun `penyewa` lengkap dengan `nama`, `email` unik, `no_hp` unik (`08##########`), `nik` unik 16 digit, `nama_wali`, `no_wali`, `password` `'password'` (di-cache di properti statis `$password` agar bcrypt tidak dijalankan berulang kali selama test), `is_active = 1`, dan `require_password_change = false`.

Ada empat state method yang disediakan: `admin()` untuk `User::ROLE_ADMIN`, `inactive()` untuk `is_active = 0`, `requirePasswordChange()` untuk memaksa ubah sandi, dan `incompleteProfile()` yang mengosongkan `no_hp`, `nik`, `nama_wali`, serta `no_wali` guna menguji middleware `ensure.profile.complete`.

Model lain (`Kamar`, `Penyewa`, `Tagihan`, `Reservasi`, dan sisanya) sudah memasang trait `HasFactory`, tetapi belum mempunyai file factory sendiri. Akibatnya, test di folder `tests/` menyusun data selain user lewat `Model::create(...)` langsung atau memanggil seeder tertentu seperti `$this->seed(FasilitasSeeder::class)`, `$this->seed(KamarSeeder::class)`, dan `$this->seed(PeraturanSeeder::class)`.

## Nyambung ke mana saja

### Koneksi, environment, dan Composer

Koneksi aplikasi ke seluruh tabel di atas dikendalikan dari `config/database.php`, `.env`, dan `phpunit.xml`:

- Di `config/database.php` dan `.env.example`, default `DB_CONNECTION` masih `sqlite` (mengarah ke `database/database.sqlite` dengan `foreign_key_constraints = true`).
- Di `.env` lokal XAMPP, koneksi diarahkan ke `mysql` (port `3306`, database `u314511924_asri_kost_db`, `utf8mb4_unicode_ci`, `strict => true`), bersamaan dengan `SESSION_DRIVER=database`, `CACHE_STORE=database`, dan `QUEUE_CONNECTION=database`.
- Di `phpunit.xml`, seluruh pengujian otomatis beralih ke `DB_CONNECTION=sqlite` dengan `DB_DATABASE=:memory:`, sedangkan cache, session, dan queue dipindahkan ke `array` dan `sync`. Menjalankan `composer run test` jadi cepat dan sama sekali tidak menyentuh MySQL lokal.
- Di `composer.json`, `Database\Factories\` dan `Database\Seeders\` didaftarkan di PSR-4 autoload. Tiga script pintas juga menyentuh folder ini langsung: `composer run setup` (`migrate --force`), `composer run db:fresh-seed` (`migrate:fresh --seed`), dan `composer run db:seed` (`db:seed`).

### Pemetaan tabel ke Model, Observer, Service, Controller, dan Command

Dari 22 tabel bisnis, 21 tabel dipetakan satu-ke-satu ke 21 class di `app/Models/`, sedangkan `kamar_fasilitas` bekerja sebagai pivot `belongsToMany` antara `Kamar` dan `Fasilitas`. Beberapa model menyesuaikan perilakunya dengan skema tabel: `Setting` menyetel `$primaryKey = 'key'` dan `$incrementing = false`; `User` menonaktifkan `remember_token` (meng-override `getRememberTokenName()` menjadi `''`) dan memetakan atribut `name` ke kolom `nama`; lalu `Fasilitas`, `ChatMessage`, dan `LogNotifikasi` menyetel `$timestamps = false` karena tabelnya tidak memiliki pasangan timestamps standar Eloquent.

#### Alur reservasi dan pembayaran DP/lunas

`Public\LandingController` dan `Penyewa\ReservasiController` membaca `kamar`, `fasilitas`, `kamar_fasilitas`, dan `settings` (melalui cache). Begitu calon penghuni mengirim form booking, `ReservasiService::buatReservasi()` mengunci baris `kamar` dengan `lockForUpdate()`, mengecek bentrok jadwal di `reservasi` dan `penyewa` memakai indeks `idx_*_overlap_check`, lalu menyimpan baris baru di `reservasi`. Setelah itu `Api\SnapTokenController::generateReservasi()` meminta token ke `MidtransService` dan menuliskan `snap_token` serta `order_id`. Saat webhook Midtrans masuk ke `Api\MidtransReservasiCallbackController::handle()`, controller memverifikasi hash SHA-512, mengunci baris `reservasi`, mengecek ulang anti-double-booking, lalu memperbarui `status` (`dp` atau `lunas`), `transaction_id`, `metode_pembayaran`, dan `tanggal_konfirmasi`.

#### Konversi reservasi menjadi penghuni aktif

Ketika admin mengonfirmasi booking di `Admin\ReservasiController`, `TransisiPenyewaService::transisi()` membungkus prosesnya dalam `DB::transaction()`. Service ini mengecek apakah `user_id` tersebut pernah punya baris di `penyewa` (termasuk yang soft-deleted); kalau ketemu di-`restore()` dan diperbarui, kalau belum ada dibuat baru. `PenyewaObserver` lalu otomatis menghitung `tanggal_keluar_seharusnya` dari `settings.durasi_sewa_default` dan mengubah `kamar.status` menjadi `'terisi'`. Bila reservasi berupa DP dengan sisa pembayaran, `BillingService::injectSisaDp()` membuat tagihan pelunasan di `tagihan`; bila sudah lunas penuh, `BillingService::injectLunasPenuh()` langsung mencatat `tagihan` berstatus `lunas` beserta rekam `pembayaran`. Untuk input penghuni manual tanpa reservasi online, alur paralelnya dikerjakan `AdminPenyewaService::registerPenyewa()` dan `BillingService::injectManualPenyewaLunas()`.

#### Penagihan bulanan, denda, dan webhook tagihan

Setiap tanggal 1 pukul 00:05 WIB, cron `tagihan:generate-bulanan` (`GenerateBulananTagihan`) di `routes/console.php` memanggil `BillingService::generateTagihanBulanan()` untuk menerbitkan baris baru di `tagihan` dengan jatuh tempo tanggal 10 (dijaga dari duplikasi oleh `uq_periode`). Setiap pukul 01:00 WIB, `tagihan:proses-keterlambatan` (`ProsesKeterlambatanTagihan`; tersedia juga command manual `abh:proses-keterlambatan` di `ProsesKeterlambatanCommand`) memindai `tagihan` lewat `idx_tagihan_cron_keterlambatan`, menaikkan `bulan_keterlambatan`, mengubah status ke `'terlambat'`, dan mengenakan denda 5% mulai keterlambatan bulan ke-3. Untuk pembayaran online, `Api\SnapTokenController::generate()` dan `Api\MidtransCallbackController::handle()` memperbarui `tagihan` lalu menjalankan `Pembayaran::updateOrCreate()` berdasarkan `transaction_id` lengkap dengan `response_json` dan `signature_key`. Untuk pembayaran tunai, `TagihanService::confirmCashPayment()` menyimpan baris `pembayaran` dengan `dikonfirmasi_oleh = $adminId`.

#### Komunikasi, audit, analitik, dan pembersihan rutin

Obrolan reservasi di `chat_messages` dilayani `Api\ChatController`, sementara live chat tamu di `guest_chat_threads` dan `guest_chat_messages` ditangani `Api\GuestChatApiController` serta `Admin\GuestChatController`. Laporan penghuni di `keluhan` diatur `Penyewa\KeluhanController` dan `Admin\KeluhanController`. Setiap pengiriman WhatsApp atau email dari `NotifikasiService` masuk ke `log_notifikasi`, sedangkan perubahan data penting dari `KamarObserver`, `PenyewaObserver`, `PengeluaranObserver`, `SettingObserver`, dan `NotifikasiKhususSubscriber` ditulis ke `notifikasi_khusus`.

Di sisi laporan, `DashboardAnalyticsService` dan `Admin\LaporanController` mengagregasi `pembayaran`, `reservasi`, `pengeluaran`, `kamar`, dan `whatsapp_clicks`. Sementara untuk menahan pertumbuhan tabel, `routes/console.php` menjadwalkan empat command pembersih: `session:cleanup` (01:30 WIB, hapus `sessions` kedaluwarsa), `log-notifikasi:clear` (02:00 WIB, hapus `log_notifikasi` > 90 hari), `chat-guest:prune` (03:00 WIB, hapus `guest_chat_threads` `closed` > 90 hari beserta pesannya lewat cascade), dan `abh:purge-trash` (bulanan, `forceDelete()` data soft-deleted > 90 hari dari child ke parent).

## Hubungan antar-tabel dan alur datanya

### Kebijakan relasi dan foreign key

Skema ini membagi perilaku penghapusan relasi menjadi tiga kelompok sesuai seberapa penting riwayat datanya.

Relasi yang menyangkut riwayat keuangan dan hunian memakai `ON DELETE RESTRICT`: `users` ke `penyewa`, `kamar` ke `penyewa`, `users` ke `reservasi`, `kamar` ke `reservasi`, `penyewa` ke `tagihan`, dan `tagihan` ke `pembayaran`. Itu sebabnya `User`, `Kamar`, `Penyewa`, dan `Reservasi` memakai `SoftDeletes`; menghapus barisnya secara permanen di MySQL bakal langsung ditolak selama masih ada tagihan atau pembayaran yang merujuk ke sana.

Relasi yang sifatnya turunan atau pesan memakai `ON DELETE CASCADE`: `penyewa` ke `keluhan`, `penyewa` ke `log_notifikasi`, `reservasi` ke `chat_messages`, `users` ke `chat_messages`, `guest_chat_threads` ke `guest_chat_messages`, `users` ke `guest_chat_messages`, serta relasi many-to-many `kamar` dan `fasilitas` melalui pivot `kamar_fasilitas`. Kalau induknya benar-benar dihapus permanen, seluruh anak dan baris pivotnya ikut terhapus.

Relasi referensi opsional atau audit memakai `ON DELETE SET NULL`: `users` ke `pembayaran.dikonfirmasi_oleh`, `users` ke `reservasi.dikonfirmasi_oleh`, `penyewa` ke `reservasi.penyewa_id`, `tagihan` ke `log_notifikasi.tagihan_id`, `users` ke `notifikasi_khusus.user_id`, dan `kamar` ke `whatsapp_clicks.kamar_id`.

Ada satu catatan menarik pada relasi `users` dan `penyewa`. Setelah migrasi `2026_07_20_102144_fix_penyewa_unique_constraints` mencopot `penyewa_user_id_unique`, satu `users.id` bisa memiliki lebih dari satu baris di tabel `penyewa` (`1:N`). Di kode Eloquent, `User::penyewa()` masih didefinisikan sebagai `hasOne(Penyewa::class)` dan `TransisiPenyewaService` memilih me-`restore()` lalu menimpa baris `penyewa` terakhir milik user tersebut ketika eks-penghuni masuk lagi. Bila kelak kamu ingin menyimpan banyak baris riwayat kontrak terpisah untuk satu akun, pastikan relasi `User::penyewa()` ikut disesuaikan agar selalu menunjuk kontrak yang sedang aktif.

### Diagram relasi antar-tabel utama (ERD)

```mermaid
erDiagram
    users ||--o{ penyewa : "menghuni (RESTRICT)"
    users ||--o{ reservasi : "memesan (RESTRICT)"
    users ||--o{ reservasi : "dikonfirmasi_oleh (SET NULL)"
    users ||--o{ pembayaran : "dikonfirmasi_oleh (SET NULL)"
    users ||--o{ chat_messages : "mengirim (CASCADE)"
    users ||--o{ guest_chat_messages : "membalas (CASCADE)"
    users ||--o{ notifikasi_khusus : "memicu (SET NULL)"

    kamar ||--o{ penyewa : "ditempati (RESTRICT)"
    kamar ||--o{ reservasi : "dipesan (RESTRICT)"
    kamar ||--o{ kamar_fasilitas : "punya (CASCADE)"
    fasilitas ||--o{ kamar_fasilitas : "dipakai (CASCADE)"
    kamar ||--o{ whatsapp_clicks : "sumber klik (SET NULL)"

    penyewa ||--o{ tagihan : "ditagih (RESTRICT)"
    penyewa ||--o{ keluhan : "melapor (CASCADE)"
    penyewa ||--o{ log_notifikasi : "dikirimi (CASCADE)"
    penyewa ||--o{ reservasi : "asal kontrak (SET NULL)"

    tagihan ||--o{ pembayaran : "dilunasi (RESTRICT)"
    tagihan ||--o{ log_notifikasi : "terkait (SET NULL)"

    reservasi ||--o{ chat_messages : "obrolan (CASCADE)"
    guest_chat_threads ||--o{ guest_chat_messages : "pesan (CASCADE)"
```

Tabel mandiri tanpa foreign key (`settings`, `customer_reviews`, `faqs`, `peraturan`, `galleries`, `pengeluaran`, `pengumuman`, dan 8 tabel infrastruktur Laravel) tidak dimasukkan ke ERD agar garis relasinya tetap bersih.

### Alur data transaksi dan urutan eksekusi

```mermaid
flowchart LR
    subgraph SEED["Urutan Migrasi & Seeder Awal"]
        M1["41 Migrasi (atau mysql-schema.sql + migrasi ke-41)"] --> S1["AdminUserSeeder & UserPenyewaSeeder"]
        S1 --> S2["SettingSeeder & FasilitasSeeder"]
        S2 --> S3["KamarSeeder (sync kamar_fasilitas)"]
        S3 --> S4["Review, FAQ, Peraturan, Gallery"]
        S3 -. "opsional tes lokal" .-> S5["ReservasiSeeder (kamar 101-104)"]
    end

    subgraph FLOW["Alur Data Operasional"]
        U["users + kamar"] --> R["reservasi (pending)"]
        R -- "Webhook Midtrans" --> R2["reservasi (dp / lunas)"]
        R2 -- "TransisiPenyewaService" --> P["penyewa (aktif) & kamar (terisi)"]
        P -- "Cron tgl 1 / Inject DP" --> T["tagihan (pending / terlambat)"]
        T -- "Midtrans / Cash Admin" --> B["pembayaran + tagihan (lunas)"]
        T -. "Queue Worker" .-> N["log_notifikasi & notifikasi_khusus"]
    end

    SEED --> FLOW
```

Laravel mengeksekusi migrasi mengikuti urutan alfabetis prefix tanggal nama file. Karena itu `users`, `kamar`, dan `fasilitas` dibuat dulu sebelum `kamar_fasilitas` dan `penyewa`, lalu `penyewa` sebelum `tagihan`, `keluhan`, `log_notifikasi`, dan `reservasi`, kemudian `tagihan` sebelum `pembayaran`, serta `reservasi` sebelum `chat_messages`. Di sisi seeder, ketergantungan ketat ada pada dua pasangan: `FasilitasSeeder` wajib jalan sebelum `KamarSeeder` (karena `KamarSeeder` mencari ID fasilitas lewat namanya), dan `KamarSeeder` wajib jalan sebelum `ReservasiSeeder` (karena `ReservasiSeeder` langsung mengambil kamar `101` sampai `104`).

## Development vs production, integritas data, dan troubleshooting

### Perbedaan perlakuan di lokal, testing, dan production

| Aspek | Lokal (XAMPP) | Testing (`phpunit.xml`) | Production |
| --- | --- | --- | --- |
| Mesin database | MySQL (`utf8mb4_unicode_ci`) | SQLite `:memory:` | MySQL (user terbatas, backup rutin) |
| Cara bangun skema | `php artisan migrate` (memuat `mysql-schema.sql` + migrasi 41) | `RefreshDatabase` menjalankan 41 migrasi PHP dari awal (`mysql-schema.sql` dilewati SQLite) | `php artisan migrate --force` (hanya menjalankan migrasi baru yang belum tercatat) |
| CHECK & MySQL Events | Aktif hanya jika migrasi 35 dijalankan langsung tanpa dump | Tidak dipasang (blok `if ($driver === 'mysql')` dilewati) | Perlu dicek manual bila deploy awal memakai `mysql-schema.sql` |
| Menjalankan `db:seed` | Aman lewat `composer run db:fresh-seed` untuk reset data uji | Panggil seeder spesifik per test saja | Jangan jalankan `DatabaseSeeder` atau `migrate:fresh` saat sudah ada data asli |

Ada empat aturan keras saat berurusan dengan database production yang sudah berisi data penghuni asli:

1. Jangan pernah menjalankan `php artisan migrate:fresh` atau `composer run db:fresh-seed`. Keduanya langsung me-drop seluruh tabel beserta seluruh riwayat pembayaran.
2. Jangan menjalankan `php artisan db:seed` penuh tanpa memilih class tertentu. `FaqSeeder` dan `PeraturanSeeder` memanggil `truncate()`, `SettingSeeder` menimpa profil dan rekening bank kost, `KamarSeeder` mengembalikan status semua kamar `101`-`216` ke `'tersedia'` (termasuk kamar berpenghuni), `AdminUserSeeder` dan `UserPenyewaSeeder` mereset password ke bawaan repo, lalu `CustomerReviewSeeder` dan `GallerySeeder` menggandakan konten landing page.
3. Ganti password admin default (`asriasep48`) dan hapus atau nonaktifkan akun demo `rafif.arsya.pradiva@gmail.com` begitu instalasi live pertama kali selesai.
4. Kalau suatu saat kamu memperbarui `database/schema/mysql-schema.sql` lewat `php artisan schema:dump`, jalankan `composer run test` (SQLite) dan uji di MySQL lokal dulu, lalu ingat bahwa `schema:dump` tidak mengekspor MySQL Events secara default.

### Cara proyek menjaga konsistensi data

Semua jalur yang rentan race condition, mulai dari buat reservasi, webhook Midtrans untuk tagihan maupun reservasi, generate Snap Token, konfirmasi cash, perpindahan kamar, sampai hitung denda keterlambatan, dibungkus dalam `DB::transaction()` ditambah `lockForUpdate()`. Karena `config/queue.php` menyetel `QUEUE_AFTER_COMMIT=true`, worker notifikasi baru akan membaca dan mengeksekusi job setelah transaksi database selesai di-commit.

Untuk fitur `SoftDeletes` pada `User`, `Kamar`, `Penyewa`, dan `Reservasi`, proyek memasang dua lapis pengaman sekaligus. Di sisi aplikasi, controller dan `User::anonymizeAndDelete()` menempelkan suffix `_deleted_<timestamp>` pada kolom unik (`email`, `no_hp`, `nik`, `nomor_kamar`, `order_id`) lalu mengupasnya lagi saat data di-restore. Di sisi database, kolom virtual `active_*` berubah otomatis menjadi `NULL` begitu `deleted_at` terisi sehingga indeks unik hanya mengikat baris yang masih aktif.

Penghapusan permanen data sampah dilakukan command bulanan `App\Console\Commands\AbhPurgeTrash` (`abh:purge-trash`) terhadap baris soft-deleted yang lewat 90 hari per 100 baris (`chunkById`). Urutannya sengaja dari child ke parent agar tidak terganjal `RESTRICT`: mulai dari `Reservasi` (hapus `chatMessages` dulu), lanjut `Penyewa` (hanya yang tidak punya `tagihan`, sambil bersihkan `log_notifikasi`), lalu `User` (tidak punya `penyewa` maupun `reservasi`), dan terakhir `Kamar` (tidak punya `penyewa` maupun `reservasi`, sambil `detach()` pivot fasilitas).

Pembersihan `sessions` dan `log_notifikasi` juga disiapkan ganda. Selain MySQL Events (`ev_purge_expired_sessions` 7 hari dan `ev_purge_old_notification_logs` 90 hari), `routes/console.php` menjalankan `session:cleanup` (memakai batas `SESSION_LIFETIME`) dan `log-notifikasi:clear` (90 hari). Jadi walaupun penyedia hosting mematikan MySQL Event Scheduler, pembersihan harian tetap berjalan lewat cron `php artisan schedule:run`.

### Troubleshooting masalah yang sering muncul

#### Error privilege `SUPER` atau `SYSTEM_VARIABLES_ADMIN` saat migrasi di hosting

Baris `DB::statement("SET GLOBAL event_scheduler = ON")` di `2026_07_11_160000_optimize_database_performance.php` butuh privilege tinggi yang biasanya ditolak user non-root di shared hosting atau managed MySQL. Muat skema awal dari `database/schema/mysql-schema.sql` lalu jalankan `php artisan migrate --force` (karena migrasi ke-35 sudah tercatat di tabel `migrations` dalam file dump), dan andalkan jadwal Laravel (`session:cleanup` serta `log-notifikasi:clear`) sebagai pengganti MySQL Event.

#### Error `Cannot delete or update a parent row: a foreign key constraint fails` (SQLSTATE 23000)

Pesan ini muncul saat menjalankan `forceDelete()` atau `DELETE FROM` langsung pada `kamar`, `users`, `penyewa`, atau `tagihan` yang masih punya anak dengan relasi `RESTRICT`. Hindari mematikan `FOREIGN_KEY_CHECKS` di production; gunakan soft delete lewat panel admin, atau pastikan seluruh data anak (tagihan, pembayaran, reservasi) memang sudah bersih sebelum `forceDelete()`.

#### `ReservasiSeeder` gagal dengan `Attempt to read property "id" on null`

`ReservasiSeeder` langsung membaca `$kamar101->id` sampai `$kamar104->id` tanpa pengecekan null. Jalankan `FasilitasSeeder` dan `KamarSeeder` terlebih dulu sebelum memanggil `php artisan db:seed --class=ReservasiSeeder`.

#### Testimoni atau foto galeri menjadi dobel sesudah menjalankan `php artisan db:seed`

`CustomerReviewSeeder` dan `GallerySeeder` memakai `create()` polos tanpa mengecek data yang sudah ada. Di lokal, pakai `php artisan migrate:fresh --seed` untuk menyegarkan database dari nol, atau panggil seeder tertentu saja memakai `--class=...`.

#### Kolom `pdf_path` masih ada setelah impor manual `mysql-schema.sql`, atau error `Column not found: pdf_path` saat rollback

File `mysql-schema.sql` baru merekam sampai migrasi ke-40. Begitu selesai mengimpor file ini secara manual lewat phpMyAdmin atau CLI MySQL, jalankan `php artisan migrate` supaya migrasi ke-41 (`remove_pdf_path_from_pembayaran_table`) ikut tereksekusi.

#### Error panjang string pada kolom virtual `active_no_hp` atau `active_nik` di MySQL

Migrasi `2026_07_12_170000_increase_unique_fields_length_for_soft_deletes.php` melebarkan `users.no_hp`, `users.nik`, dan `penyewa.nik` ke `varchar(50)`, sementara kolom virtual `active_no_hp` dan `active_nik` yang dibuat sehari sebelumnya masih `varchar(20)`. Untuk data yang sudah di-soft-delete ini aman karena kolom virtualnya bernilai `NULL`, tetapi input baris aktif yang panjangnya melewati 20 karakter bakal memicu error truncation di MySQL. Pertahankan validasi panjang maksimal 20 karakter di FormRequest, atau ubah definisi kolom virtual tersebut ke `varchar(50)` jika suatu saat format nomor butuh ruang lebih panjang.

#### Kueri agregasi tanggal jalan di MySQL tapi gagal di PHPUnit (SQLite)

MySQL menggunakan `YEAR()` dan `MONTH()`, sedangkan SQLite menggunakan `strftime('%Y', ...)` dan `strftime('%m', ...)`. Contoh percabangan drivernya sudah ada di `App\Services\DashboardAnalyticsService` lewat pengecekan `DB::connection()->getDriverName() === 'sqlite'`. Terapkan pola yang sama tiap kali menulis raw SQL di migrasi atau service baru (seperti subquery pada `add_harga_sewa_to_penyewa_table`) supaya test suite SQLite tidak patah.
