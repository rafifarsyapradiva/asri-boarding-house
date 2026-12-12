# Bedah file dump database Asri Boarding House

File dump SQL ini merupakan hasil ekspor database produksi `u314511924_asri_kost_db` yang dipakai oleh aplikasi `asri-boarding-house`. Kalau kamu mengunduhnya langsung dari phpMyAdmin hosting, nama bawaannya biasanya `u314511924_asri_kost_db.sql`, sedangkan di direktori root repositori ini file yang sama tersimpan sebagai `asri_kost_db.sql` dengan ukuran 869.394 byte (1.744 baris). Di dalamnya sudah lengkap seluruh cetak biru 30 tabel beserta data aslinya, mulai dari 32 kamar sampai isi cache dan sesi pengunjung.

## Asal dump dan kegunaan utamanya

Header file langsung membuka kartu identitas lingkungan produksinya. Dump ini diekspor memakai phpMyAdmin `5.2.2` pada `12 Des 2026` pukul `09.28` (`SET time_zone = "+00:00"`), dari server `12.3.4-MariaDB-log` di host `127.0.0.1:3306` dengan PHP phpMyAdmin `7.2.34`. Prefiks `u314511924_` dan path stack trace di tabel `failed_jobs` (`/home/u314511924/domains/asriboardinghouse.evory.id/asri-core/`) menunjukkan database ini berasal dari server produksi Hostinger untuk domain `asriboardinghouse.evory.id`. Aktivitas terakhir di tabel `sessions` tercatat pada `12 Des 2026 09:24:54 UTC`, sekitar tiga menit sebelum ekspor dijalankan.

Berbeda dengan `database/schema/mysql-schema.sql` yang cuma menyimpan struktur kosong sampai migrasi ke-40, dump ini merekam skema penuh hingga migrasi ke-41 (`2026_09_22_154815_remove_pdf_path_from_pembayaran_table`) sekaligus isi datanya. Dari 30 tabel yang dibuat, 24 tabel sudah terisi data operasional dan 6 tabel lainnya kosong.

Dalam kerja harian tim, file ini paling sering terpakai untuk beberapa kebutuhan konkret:
- Menarik kondisi produksi ke mesin lokal (XAMPP atau Laragon) saat kamu mau mereproduksi bug yang cuma muncul di data sungguhan, misalnya masalah hitungan denda atau tampilan riwayat transaksi.
- Mengaudit status kamar, tagihan, dan pembayaran Midtrans tanpa menyentuh database live.
- Melacak kegagalan background job atau pengiriman notifikasi WhatsApp lewat bukti mentah di `log_notifikasi` dan `failed_jobs`.
- Membandingkan hasil migrasi lokal dengan kondisi aktual di server produksi, termasuk mengecek indeks, kolom virtual, dan collation yang ternyata tidak seragam.

## Daftar tabel dan peran intinya

Semua 30 tabel di dalam dump memakai engine `InnoDB`. Biar gampang dibaca waktu kamu menelusuri isi SQL-nya, tabel-tabel ini bisa dikelompokkan berdasarkan fungsinya di aplikasi.

### Data master kamar, fasilitas, dan pivot (3 tabel)

Kelompok ini menjadi fondasi katalog properti kost. Semua transaksi reservasi dan kontrak hunian selalu bermuara ke unit kamar yang terdaftar di sini.

| Tabel | Baris di dump | Peran utama |
| --- | --- | --- |
| `kamar` | 32 | Daftar seluruh unit kamar (`101`-`116` lantai 1 dan `201`-`216` lantai 2), lengkap dengan tipe, luas, harga bulanan, status ketersediaan, serta kolom virtual `active_nomor_kamar` untuk menjaga keunikan saat soft delete aktif. |
| `fasilitas` | 8 | Master fasilitas kost (AC, Wi-Fi, listrik gratis, kamar mandi dalam/luar, lemari, meja belajar, kasur), lengkap dengan nama ikon, deskripsi, dan status `is_active`. |
| `kamar_fasilitas` | 198 | Tabel pivot many-to-many yang memasangkan `kamar_id` dengan `fasilitas_id` memakai primary key komposit. |

### Pengguna dan kontrak penyewa (2 tabel)

Dua tabel ini memisahkan akun login dari status kontrak hunian. Satu akun pengguna bisa saja punya riwayat kontrak berbeda bila suatu saat keluar lalu menyewa lagi.

| Tabel | Baris di dump | Peran utama |
| --- | --- | --- |
| `users` | 5 | Akun admin (`role = 'admin'`) dan penghuni (`role = 'penyewa'`), menyimpan hash password bcrypt, kontak, biodata NIK serta wali, flag `require_password_change`, dan tiga kolom virtual (`active_email`, `active_no_hp`, `active_nik`). |
| `penyewa` | 4 | Catatan kontrak hunian aktif: menghubungkan `user_id` ke `kamar_id`, mengunci `harga_sewa` saat masuk, mencatat tanggal masuk, target selesai kontrak, tanggal billing, durasi, serta kontak darurat wali. |

### Reservasi, tagihan, pembayaran, dan kas operasional (4 tabel)

Keempat tabel di kelompok ini memakai collation `utf8mb4_0900_ai_ci`, sama seperti `penyewa` dan `notifikasi_khusus`, berbeda dari 24 tabel lain yang memakai `utf8mb4_unicode_ci`.

| Tabel | Baris di dump | Peran utama |
| --- | --- | --- |
| `reservasi` | 4 | Antrean pemesanan kamar online: menyimpan durasi, total harga, skema DP atau lunas penuh, status konfirmasi admin, `snap_token`, `order_id` (`active_order_id`), dan `transaction_id` Midtrans. |
| `tagihan` | 16 | Tagihan sewa per periode bulan/tahun untuk tiap penyewa, termasuk nominal pokok, denda keterlambatan, jumlah bulan telat, dan batas jatuh tempo. |
| `pembayaran` | 16 | Bukti transaksi pelunasan yang mengarah ke `tagihan_id`, menyimpan `transaction_id` unik, kanal bayar, bank, nomor virtual account, `signature_key`, dan payload mentah `response_json` dari webhook Midtrans. |
| `pengeluaran` | 0 | Pencatatan kas keluar operasional kost (maintenance, utilitas, operasional, lainnya). Di dump ini belum ada transaksi pengeluaran yang diinput admin. |

### Komunikasi, keluhan, dan pengumuman (5 tabel)

Kelompok ini menangani obrolan dua arah antara admin dengan pengunjung maupun penghuni, plus tiket komplain fasilitas.

| Tabel | Baris di dump | Peran utama |
| --- | --- | --- |
| `chat_messages` | 8 | Pesan obrolan di halaman detail reservasi antara calon penghuni dan admin, terhubung ke `reservasi_id` dan `sender_id`. |
| `guest_chat_threads` | 1 | Sesi live chat untuk pengunjung landing page yang belum punya akun, diidentifikasi lewat `session_token` unik bersama nama dan nomor HP pengunjung. |
| `guest_chat_messages` | 4 | Isi percakapan di dalam tiap thread live chat publik, dibedakan lewat `sender_type` (`guest` atau `admin`). |
| `keluhan` | 1 | Tiket laporan kendala dari penyewa aktif (kategori kamar, fasilitas bersama, kebersihan, keamanan, lainnya) beserta tanggapan admin dan waktu selesai. |
| `pengumuman` | 0 | Papan pengumuman untuk portal penyewa. Saat dump diambil tabelnya kosong, tetapi nilai `AUTO_INCREMENT=4` menunjukkan sebelumnya pernah ada tiga pengumuman yang kemudian dihapus. |

### Log notifikasi, audit aktivitas, dan analitik WhatsApp (3 tabel)

Tiga tabel ini berguna banget buat tracing saat ada komplain "kok pesan WA gak masuk?" atau "siapa yang ganti status kamar?".

| Tabel | Baris di dump | Peran utama |
| --- | --- | --- |
| `log_notifikasi` | 30 | Riwayat pengiriman pesan keluar ke WhatsApp dan email untuk tiap penyewa (event aktivasi, tagihan baru, denda, eskalasi wali, keluhan, dan broadcast admin), lengkap dengan status sukses/gagal dan `error_msg`. |
| `notifikasi_khusus` | 75 | Audit trail aktivitas sistem dan admin (perubahan status kamar, edit konten CMS, reservasi masuk, tagihan lunas, hingga denda) dengan detail JSON di kolom `data_detail`. |
| `whatsapp_clicks` | 4 | Pelacak klik tombol WhatsApp di landing page: mencatat lokasi tombol (`room_card`, `floating_button`, `unknown`), `kamar_id` terkait bila ada, IP, dan user agent. |

### Konten CMS dan landing page (5 tabel)

Semua teks, aturan, dan media yang tampil di halaman depan dikelola dari database lewat lima tabel mandiri tanpa foreign key.

| Tabel | Baris di dump | Peran utama |
| --- | --- | --- |
| `settings` | 38 | Pasangan key-value CMS untuk identitas kost, teks hero, visi-misi, kontak, embed Google Maps, rekening bank, `durasi_sewa_default`, dan konfigurasi tiga paket promo. |
| `customer_reviews` | 3 | Testimoni penghuni yang ditampilkan di landing page beserta rating bintang dan latar belakang pekerjaan/kampus. |
| `faqs` | 5 | Daftar pertanyaan umum beserta urutan tampil dan flag `is_active`. |
| `peraturan` | 9 | Sembilan poin tata tertib kost (kebersihan, penggunaan listrik, siklus bayar, aturan tamu, larangan merokok, sampai jam malam) lengkap dengan ikon. |
| `galleries` | 3 | Daftar foto showcase kamar untuk galeri depan (VIP, Deluxe, dan Standar). |

### Sistem dan infrastruktur Laravel (8 tabel)

Karena `.env` aplikasi menyetel `CACHE_STORE=database`, `SESSION_DRIVER=database`, dan `QUEUE_CONNECTION=database`, mesin MariaDB yang sama ikut menanggung seluruh state infrastruktur Laravel.

| Tabel | Baris di dump | Peran utama |
| --- | --- | --- |
| `cache` | 64 | Penyimpanan cache aplikasi (koleksi kamar/fasilitas landing page, cache settings, token Snap Midtrans sementara, status reservasi untuk polling chat, dan counter rate limiter). |
| `cache_locks` | 0 | Kunci atomic lock sementara milik Laravel cache. |
| `sessions` | 6 | Sesi aktif pengunjung dan user login lengkap dengan IP, user agent, payload base64, dan timestamp `last_activity`. |
| `password_reset_tokens` | 0 | Token sementara permintaan reset sandi. |
| `jobs` | 0 | Antrean job worker yang sedang menunggu dieksekusi. Meski saat dump kosong, `AUTO_INCREMENT=361` menandakan worker sudah memproses sekitar 360 job di produksi. |
| `job_batches` | 0 | Pelacak batch job Laravel (belum dipakai di aplikasi). |
| `failed_jobs` | 2 | Catatan job antrean yang gagal setelah retry habis, menyimpan payload serialisasi PHP dan stack trace lengkap. |
| `migrations` | 41 | Riwayat 41 file migrasi Laravel yang sudah tereksekusi di server (40 file di `batch 1` dan migrasi penghapusan `pdf_path` di `batch 2`). |

## Gambaran data asli dan aturan bisnis yang terlihat

Isi baris di dump ini memperlihatkan kondisi operasional kost per Desember 2026, mulai dari susunan kamar sampai aturan bisnis dan beberapa kejanggalan pencatatan yang sudah terjadi di server live.

### Inventaris kamar, tarif, dan pemetaan fasilitas

Total ada 32 kamar aktif (`id` 53 sampai 84, tidak ada yang soft-deleted), dibagi rata 16 kamar di lantai 1 (`101`-`116`) dan 16 kamar di lantai 2 (`201`-`216`). Kolom `foto` pada seluruh 32 kamar masih bernilai `NULL`, jadi tampilan gambar depan sementara mengandalkan 3 URL foto Unsplash yang tersimpan di tabel `galleries`.

| Tipe kamar | Jumlah unit | Nomor kamar | Luas | Tarif/bulan | Kondisi saat dump |
| --- | --- | --- | --- | --- | --- |
| `vip` | 6 | `101`-`103` (Lt 1), `201`-`203` (Lt 2) | 24 m2 | Rp 1.400.000 | 1 terisi (`101`), 5 tersedia |
| `deluxe` | 3 | `104` (Lt 1), `204`-`205` (Lt 2) | 18 m2 | Rp 950.000 | 1 terisi (`104`), 2 tersedia |
| `standar` | 23 | `105`-`116` (Lt 1), `206`-`216` (Lt 2) | 12 m2 | Rp 750.000 | 2 terisi (`105`, `106`), 21 tersedia |

Keempat kamar yang berstatus `terisi` semuanya ada di lantai 1 (`101`, `104`, `105`, `106`), 28 kamar sisanya berstatus `tersedia`, dan belum ada kamar berstatus `maintenance`.

Di tabel `fasilitas`, kedelapan fasilitas (`id` 25 sampai 32) semuanya aktif (`is_active = 1`). Kalau kita cocokkan dengan 198 baris di `kamar_fasilitas`, pembagiannya ketat mengikuti tipe kamar:
- Lima fasilitas wajib menempel di seluruh 32 kamar: Wi-Fi High Speed (`26`), Free Listrik (`27`), Lemari Pakaian (`30`), Meja Belajar (`31`), dan Kasur Springbed Queen (`32`).
- Kamar Mandi Dalam (`28`) hanya ada di 9 kamar (semua VIP dan Deluxe), sedangkan 23 kamar Standar mendapat Kamar Mandi Luar/Bersama (`29`).
- Air Conditioner / AC (`25`) cuma terpasang pada 6 kamar VIP. Ada ketidakcocokan kecil dengan konten teks CMS: jawaban FAQ #3 dan deskripsi galeri kamar Standar serta Deluxe di `galleries` masih menyebut AC dan kamar mandi dalam, padahal data relasi asli di `kamar_fasilitas` tidak mendaftarkan AC di tipe Standar maupun Deluxe.

### Aturan promo, pembayaran, denda, dan keanehan data di lapangan

Di `settings`, kost memasang tiga paket promo berdurasi bulanan: `Paket Fleksibel Bulanan` (1 bulan, diskon 0%), `Paket Hemat Triwulan` (3 bulan, diskon 5%), dan `Paket Tahunan Super Promo` (12 bulan, diskon 8,33% setara gratis 1 bulan), plus `durasi_sewa_default = 12` serta rekening `Bank Mandiri` (`123-456-7890`). Pengaturan alamat mengarah ke `Jl. Maera Sari No.1/no.12, Tembalang, Semarang`, dengan kontak WA `62895330031313` dan email `asriboardinghouse@gmail.com`.

Dari 5 baris `users`, hanya satu akun admin (`id 101`, Admin Asep) dan empat penyewa aktif (`id 113`-`116`, seluruhnya `is_active = 1`, `require_password_change = 0`). Seluruh empat kontrak di `penyewa` berstatus `aktif` dengan `tanggal_billing = 1` dan `deposit = 0.00`, dan keempatnya sudah memperlihatkan tiga jalur pembayaran berbeda di `reservasi`, `tagihan`, dan `pembayaran`:

1. Paket tahunan lunas penuh (`reservasi #2`, `penyewa #2`, Nur Haliza di Kamar `101` VIP). Tarif dasar Rp 1.400.000 x 12 bulan didiskon 8,33% menjadi `Rp 15.400.560`, sehingga `penyewa.harga_sewa` terkunci di `Rp 1.283.380`/bulan. Pencatatan keuangannya punya satu celah audit yang perlu kamu tahu: saat reservasi dikonfirmasi pada 26 Sep 2026, sistem mencatat `tagihan #2` dan `pembayaran #2` sebesar penuh `Rp 15.400.560` (`transaction_id = e1360530-c107-4742-8b55-e23fe795550d`). Lalu pada 4 Okt 2026, muncul lagi 11 baris `tagihan #6`-`#16` (periode Okt 2026 sampai Agu 2027) beserta `pembayaran #5`-`#15` (`...-m1` sampai `-m11`), masing-masing `Rp 1.283.380`. Kalau kamu langsung menjalankan `SUM(nominal)` di tabel `pembayaran`, totalnya terbaca `Rp 38.780.240`, padahal Rp 14.117.180 di antaranya adalah pencatatan ulang 11 bulan milik kontrak tahunan yang sama.
2. Skema DP 30% dan denda keterlambatan (`reservasi #3`, `penyewa #3`, Tyas di Kamar `104` Deluxe). Durasi 6 bulan tidak masuk paket promo sehingga totalnya tetap `Rp 5.700.000` (`Rp 950.000`/bulan). Karena memilih `is_dp = 1`, uang muka 30% (`Rp 1.710.000`) dibayar lewat Midtrans reservasi, sedangkan sisa 70% (`Rp 3.990.000`) diterbitkan sebagai `tagihan #3` lalu dilunasi lewat BCA Virtual Account (`pembayaran #3`). Tagihan bulan berikutnya (`tagihan #5`, periode 10/2026, pokok `Rp 950.000`, jatuh tempo `2026-10-10`) sempat tertunggak melewati akhir bulan berjalan. Cron keterlambatan mengenakan denda flat 5% sebesar `Rp 47.500` (`bulan_keterlambatan = 3`, total `Rp 997.500`), yang akhirnya lunas pada 10 Des 2026 lewat BCA Virtual Account (`pembayaran #18`).
3. Paket triwulan diskon 5% (`reservasi #4` oleh Moch Baidhowi di Kamar `105` dan `reservasi #5` oleh Rafif Pradiva di Kamar `106`). Keduanya mengambil kamar Standar 3 bulan (`3 x Rp 750.000 x 95% = Rp 2.137.500`, `harga_sewa = Rp 712.500`/bulan) dengan full payment (`is_dp = 0`) lewat Midtrans. Meski tidak memakai DP, kolom `nominal_dp` (`641.250`) dan `nominal_sisa` (`1.496.250`) di `reservasi` tetap menyimpan hitungan 30%/70% bawaan form.

Satu detail kecil lain terlihat saat membandingkan tanggal selesai di `reservasi` dengan `penyewa.tanggal_keluar_seharusnya`. Untuk `penyewa #3` (durasi 6 bulan) serta `#4` dan `#5` (durasi 3 bulan), kolom `reservasi.tanggal_selesai` cocok dengan durasi paket (`2027-03-26`, `2027-03-09`, `2027-03-10`), tetapi `penyewa.tanggal_keluar_seharusnya` selalu terisi 12 bulan sejak `tanggal_masuk` (`2027-09-26`, `2027-12-09`, `2027-12-10`). Penyebabnya ada di `App\Observers\PenyewaObserver::creating()`, yang mengisi kolom kosong itu memakai `settings.durasi_sewa_default` (`12` bulan).

Selain data aktif, celah nomor ID mengungkap jejak pengujian lama yang pernah dihapus permanen. `kamar` dimulai dari `id 53`, `fasilitas` dari `id 25`, dan `users` melompat dari `101` ke `113`. Di `notifikasi_khusus` baris 7 sampai 12, masih tersisa catatan reservasi dan pembayaran pertama oleh akun bernama "Phantom" di Kamar `105` pada 22 Sep 2026 (`reservasi_id = 1`, `penyewa_id = 1`, `tagihan_id = 1`, `pembayaran_id = 1`) yang baris utamanya sudah tidak ada lagi di tabel transaksi. Hal serupa terjadi pada `tagihan #4` milik Nur Haliza yang sempat terbit 1 Okt 2026 lalu dihapus: di `log_notifikasi` baris 13 dan 14, kolom `tagihan_id` otomatis berubah jadi `NULL` berkat aturan `ON DELETE SET NULL`.

### Isi tabel `cache` dan alasan file dump bengkak

Kalau kamu kaget melihat file SQL berisi sedikit transaksi tapi ukurannya tembus 869 KB, biang keladinya ada di tabel `cache`. Satu baris saja di baris ke-59 (`asri-boarding-house-cache-kamar_aktif_landing`) panjangnya 704.689 karakter (~688 KB), lebih dari 80% total ukuran file. Baris ke-57 (`asri-boarding-house-cache-fasilitas_aktif_landing`) menyumbang 14.221 karakter lagi.

Isi kedua key itu adalah hasil `serialize()` PHP terhadap `Illuminate\Database\Eloquent\Collection` lengkap untuk 32 model `App\Models\Kamar` (termasuk eager load 198 relasi pivot `kamar_fasilitas` dan seluruh atribut internal Eloquent) serta 8 model `App\Models\Fasilitas`. Cache ini dipelihara oleh `KamarObserver` dan `FasilitasObserver` supaya halaman depan tidak berulang kali mengeksekusi query join besar.

Sisa 62 baris di tabel `cache` terbagi ke empat jenis data:
- 41 key berawalan `setting:`: berisi 38 cerminan langsung dari tabel `settings` ditambah 3 key gabungan/turunan (`setting:about`, `setting:promo_section`, dan `setting:google_maps_url`).
- 16 baris ber-hash (8 pasangan key dan `:timer`) dengan nilai integer kecil (`i:1;`, `i:3;`, `i:6;`): jejak rate limiter bawaan Laravel untuk membatasi frekuensi request (seperti login atau pengiriman pesan).
- 3 key `snap_token_*` (`snap_token_reservasi_4_2137500.00`, `snap_token_reservasi_5_2137500.00`, `snap_token_tagihan_5_997500.00`): cache token pembayaran sementara dari `SnapTokenController` agar klik tombol "Bayar" berulang tidak terus-terusan memanggil API Midtrans untuk nominal yang sama.
- 2 key `reservasi_status_3` dan `reservasi_status_4` (keduanya bernilai `dikonfirmasi`): cache ringan dari `ChatController` untuk menekan query polling status reservasi di jendela chat.

### Integrasi eksternal yang terekam di data

Empat integrasi luar meninggalkan jejak konkret langsung di baris-baris dump ini:

1. Midtrans Snap dan webhook callback. Di `pembayaran`, hanya dua baris hasil pembayaran tagihan langsung (`id 3` dan `18`) yang menyimpan payload callback penuh di `response_json`, lengkap dengan `merchant_id: M745549030`, metode `bank_transfer` BCA, `va_number`, `signature_key`, `fraud_status: accept`, dan `transaction_status: settlement`. Empat belas baris lainnya punya `payment_type = 'midtrans'` dengan `bank`, `va_number`, dan `response_json` bernilai `NULL` karena dibuat otomatis dari pelunasan reservasi. Pola `order_id` juga konsisten: `RSV-{id}-{timestamp}` untuk reservasi dan `TGH-{penyewa_id}-{YYYYMM}` (ditambah timestamp saat membuat Snap token baru) untuk tagihan.
2. WhatsApp Gateway (Fonnte) dan Email. Dari 30 baris di `log_notifikasi`, 20 lewat channel `whatsapp` (13 sukses, 7 gagal) dan 10 lewat `email` (semuanya sukses). Tujuh kegagalan WhatsApp terjadi pada 8-9 Des 2026 dengan `error_msg = 'Callback returned false'` (format error dari `NotifikasiService` ketika `FonnteService` gagal), termasuk saat mengirim notifikasi `denda_dikenakan` dan `notifikasi_wali_eskalasi` ke wali Tyas (`Nur`). Hal ini cocok dengan `failed_jobs #2` (`App\Jobs\KirimReminderJatuhTempoJob` pada 9 Des pukul 01:03 UTC) yang gagal setelah 3 kali retry. Malam berikutnya (9 Des 18:01 UTC), pengiriman WA denda dan eskalasi wali tercatat kembali `sukses`. Isi pesan di `log_notifikasi` juga memperlihatkan riwayat migrasi domain: tautan pada September 2026 memakai `asriboardinghouse.weatso.id`, lalu sejak Desember 2026 berganti ke `asriboardinghouse.evory.id`.
3. Google OAuth via Laravel Socialite. Di tabel `sessions`, baris milik `user_id = 116` (Rafif Pradiva) menyimpan key `socialite_login_from = "penyewa"` dan OAuth `state`, tanda bahwa login penyewa berjalan lewat alur Google OAuth. Lima baris sesi lainnya adalah tamu anonim (`user_id = NULL`), termasuk kunjungan `Chrome-Lighthouse` dan crawler `Scrapy/2.20.0`.
4. Jejak transisi lokal ke produksi di `failed_jobs #1`. Baris pertama `failed_jobs` (22 Sep 2026) masih membawa path Windows `C:\laragon\www\asri-boarding-house\` dan database lokal `asri_kost_db`, dengan pesan `Unknown column 'pdf_path' in 'field list'` dari `GeneratePdfNotaListener` tepat setelah migrasi ke-41 menghapus kolom `pdf_path`. Data ini ikut terbawa waktu database lokal dimigrasikan ke server produksi.

## Relasi antar-tabel dan alur datanya

Pada bagian akhir dump (baris 1669 sampai 1739), phpMyAdmin memasang 20 constraint foreign key yang membagi perlindungan integritas data menjadi tiga perilaku penghapusan:

- `ON DELETE RESTRICT` (6 relasi inti finansial dan hunian): `penyewa.user_id -> users.id`, `penyewa.kamar_id -> kamar.id`, `reservasi.user_id -> users.id`, `reservasi.kamar_id -> kamar.id`, `tagihan.penyewa_id -> penyewa.id`, dan `pembayaran.tagihan_id -> tagihan.id`. Selama masih ada riwayat tagihan atau kontrak yang mengacu ke induknya, penghapusan permanen langsung ditolak MySQL. Itu sebabnya `users`, `kamar`, `penyewa`, dan `reservasi` memakai `deleted_at` (soft delete) ditambah 6 kolom virtual `active_*` agar data aktif tetap unik tanpa bentrok dengan data yang sudah dihapus lunak.
- `ON DELETE CASCADE` (8 relasi turunan, pesan, dan pivot): `chat_messages` ke `reservasi` dan `users`, `guest_chat_messages` ke `guest_chat_threads` dan `users`, `kamar_fasilitas` ke `kamar` dan `fasilitas`, `keluhan` ke `penyewa`, serta `log_notifikasi.penyewa_id` ke `penyewa` (satu-satunya FK yang ikut memasang `ON UPDATE CASCADE`).
- `ON DELETE SET NULL` (6 relasi opsional dan audit): `reservasi.dikonfirmasi_oleh -> users.id`, `reservasi.penyewa_id -> penyewa.id`, `pembayaran.dikonfirmasi_oleh -> users.id`, `log_notifikasi.tagihan_id -> tagihan.id`, `notifikasi_khusus.user_id -> users.id`, dan `whatsapp_clicks.kamar_id -> kamar.id`.

Selain 20 FK resmi yang menghubungkan 15 tabel tersebut, 15 tabel lainnya tidak memakai constraint foreign key. Dua di antaranya masih membawa relasi implisit: `sessions.user_id` mengarah ke `users.id` lewat indeks biasa (`sessions_user_id_index`), lalu tabel `cache` (seperti halnya kolom JSON `notifikasi_khusus.data_detail`) menyimpan ID `reservasi`, `tagihan`, `penyewa`, `pembayaran`, dan `kamar` dalam nama key atau payload serialisasi. Tiga belas tabel sisanya (`settings`, `customer_reviews`, `faqs`, `peraturan`, `galleries`, `pengeluaran`, `pengumuman`, `password_reset_tokens`, `jobs`, `job_batches`, `failed_jobs`, `cache_locks`, dan `migrations`) berdiri mandiri tanpa relasi FK sama sekali.

### Diagram relasi antar-tabel (ERD)

```mermaid
erDiagram
    users ||--o{ penyewa : "menghuni (RESTRICT)"
    users ||--o{ reservasi : "memesan (RESTRICT)"
    users ||--o{ reservasi : "konfirmasi (SET NULL)"
    users ||--o{ pembayaran : "konfirmasi (SET NULL)"
    users ||--o{ chat_messages : "kirim pesan (CASCADE)"
    users ||--o{ guest_chat_messages : "balas tamu (CASCADE)"
    users ||--o{ notifikasi_khusus : "pelaku audit (SET NULL)"

    kamar ||--o{ penyewa : "ditempati (RESTRICT)"
    kamar ||--o{ reservasi : "dipesan (RESTRICT)"
    kamar ||--o{ kamar_fasilitas : "punya (CASCADE)"
    fasilitas ||--o{ kamar_fasilitas : "dipakai (CASCADE)"
    kamar ||--o{ whatsapp_clicks : "klik WA (SET NULL)"

    penyewa ||--o{ tagihan : "ditagih (RESTRICT)"
    penyewa ||--o{ keluhan : "lapor (CASCADE)"
    penyewa ||--o{ log_notifikasi : "dikirimi (CASCADE)"
    penyewa ||--o{ reservasi : "asal kontrak (SET NULL)"

    tagihan ||--o{ pembayaran : "dilunasi (RESTRICT)"
    tagihan ||--o{ log_notifikasi : "referensi (SET NULL)"

    reservasi ||--o{ chat_messages : "obrolan (CASCADE)"
    guest_chat_threads ||--o{ guest_chat_messages : "isi chat (CASCADE)"
```

### Alur perpindahan data dari pengunjung sampai lunas

Data di dump ini bergerak mengikuti satu rangkaian siklus hidup penyewa yang cukup rapi:

```mermaid
flowchart LR
    V["Pengunjung Landing Page"] -->|"baca CMS & katalog"| CMS["settings, kamar, fasilitas (via cache)"]
    V -->|"tanya tanpa login"| GC["guest_chat_threads & guest_chat_messages"]
    V -->|"klik tombol WA"| WC["whatsapp_clicks"]

    V -->|"daftar / Google OAuth"| U["users (role: penyewa)"]
    U -->|"pilih kamar tersedia"| R["reservasi (pending) + chat_messages"]
    R -->|"Midtrans Snap (cache snap_token)"| R2["reservasi (dp / lunas)"]
    R2 -->|"admin konfirmasi (TransisiPenyewaService)"| P["penyewa (aktif) dan kamar jadi terisi"]

    P -->|"sisa DP / lunas penuh / cron tgl 1"| T["tagihan (pending / terlambat)"]
    T -->|"Midtrans VA / Cash"| B["pembayaran (settlement) dan tagihan jadi lunas"]
    P -->|"lapor kerusakan"| K["keluhan"]

    R2 -. "event & queue" .-> AUD["notifikasi_khusus & log_notifikasi"]
    T -. "Fonnte WA & Email" .-> AUD
    K -. "notifikasi status" .-> AUD
```

Begitu pengunjung mendaftar atau masuk lewat Google OAuth, datanya masuk ke `users` dan sesi aktif tercatat di `sessions`. Saat ia memilih kamar dari katalog (yang di landing page dilayani lewat cache `kamar_aktif_landing`), aplikasi membuat baris `reservasi` beserta ruang obrolan `chat_messages`. Setelah pembayaran DP atau lunas masuk dari webhook Midtrans dan admin menekan konfirmasi, `TransisiPenyewaService` membentuk baris `penyewa`, `PenyewaObserver` mengubah `kamar.status` menjadi `terisi`, `BillingService` menerbitkan baris awal di `tagihan` (plus `pembayaran` bila lunas penuh), lalu `reservasi.penyewa_id` dikaitkan ke kontrak baru itu. Setiap transisi besar, tagihan jatuh tempo, denda, maupun `keluhan` langsung memicu pencatatan ke `notifikasi_khusus` dan antrean pengiriman pesan ke `log_notifikasi`.

## Catatan penting saat pakai dump ini

Sebelum kamu mengimpor file ini ke laptop lokal atau server uji, ada beberapa jebakan nyata di dalam SQL-nya yang bisa bikin proses import gagal atau malah memicu masalah data.

### Pastikan target database kosong dan jangan sampai salah server

File dump ini sengaja tidak memuat perintah `CREATE DATABASE`, `USE`, maupun `DROP TABLE IF EXISTS`. Efeknya dua arah. Kalau kamu mengimpornya ke database yang sudah berisi tabel, MySQL langsung berhenti di baris ke-30 dengan error `Table 'cache' already exists`. Di sisi lain, karena tidak ada perintah `USE`, seluruh pernyataan akan dieksekusi di database mana pun yang sedang aktif di koneksi kamu. Kalau kamu buru-buru melakukan drop semua tabel sebelum import dan ternyata sesi phpMyAdmin atau CLI sedang mengarah ke database produksi/staging, seluruh data asli langsung hilang.

Selalu buat database lokal baru khusus uji coba (misalnya `asri_kost_dump_local`), pilih database itu secara eksplisit, baru jalankan import ke sana.

### Perbedaan versi MariaDB dan jebakan collation `utf8mb4_0900_ai_ci`

Ini masalah yang paling sering langsung meledak waktu developer mengimpor dump ini ke XAMPP Windows. Server sumber di Hostinger memakai `12.3.4-MariaDB-log`, dan ada 6 tabel yang tercetak memakai `COLLATE=utf8mb4_0900_ai_ci`: `notifikasi_khusus`, `pembayaran`, `pengeluaran`, `penyewa`, `reservasi`, dan `tagihan` (24 tabel sisanya memakai `utf8mb4_unicode_ci`).

Di XAMPP Windows yang umum terpasang (seperti `MariaDB 10.4.32`), collation `utf8mb4_0900_ai_ci` belum dikenal. Import langsung akan berhenti dengan error:

```text
#1273 - Unknown collation: 'utf8mb4_0900_ai_ci'
```

Solusinya, buat salinan file dump dulu lalu ganti string `utf8mb4_0900_ai_ci` menjadi `utf8mb4_unicode_ci` sebelum diimpor. Di Windows PowerShell, pakai `System.IO.File` dengan UTF-8 tanpa BOM agar file asli tetap aman dan `mysql.exe` tidak tersandung byte BOM di baris pertama:

```powershell
$utf8NoBom = [System.Text.UTF8Encoding]::new($false)
$sql = [System.IO.File]::ReadAllText("$PWD\asri_kost_db.sql", $utf8NoBom)
[System.IO.File]::WriteAllText("$PWD\asri_kost_db_local.sql", $sql.Replace('utf8mb4_0900_ai_ci', 'utf8mb4_unicode_ci'), $utf8NoBom)
```

Hal teknis lain soal versi server: empat tabel (`kamar`, `penyewa`, `reservasi`, `users`) memiliki enam kolom `GENERATED ALWAYS AS (...) VIRTUAL`. MariaDB 10.4+ dan MySQL 5.7.6+ sudah mendukung fitur ini tanpa masalah, tetapi mesin database yang lebih tua dari itu akan menolak sintaks `GENERATED ALWAYS`. Untuk `SQL_MODE`, file sudah menyetel `NO_AUTO_VALUE_ON_ZERO` dan `time_zone = "+00:00"` di awal, dan seluruh `ALTER TABLE ... ADD CONSTRAINT` ditaruh di baris paling akhir setelah `INSERT`, jadi urutan foreign key aman selama kamu mengimpor file secara utuh.

### Hati-hati dengan baris `cache` raksasa dan batas import

Baris ke-59 (`INSERT INTO cache ... kamar_aktif_landing`) berukuran 704 KB dalam satu baris tunggal dan memuat escape byte null PHP (`\0*\0`). Dua hal bisa terjadi kalau kamu tidak berhati-hati:
1. Mengimpor lewat tab Import phpMyAdmin atau menyalin-tempel lewat kotak SQL browser rawan lemot, terpotong batas upload PHP, atau gagal dengan `MySQL server has gone away` bila `max_allowed_packet` terlalu kecil (pastikan minimal 16M di `my.ini` kalau sering bekerja dengan dump berisi cache). Cara paling stabil di Windows adalah lewat CLI memakai `cmd /c` (karena operator `<` tidak didukung langsung di PowerShell) atau perintah `source` di dalam klien MySQL:

```powershell
cmd /c "C:\xampp\mysql\bin\mysql.exe -u root asri_kost_dump_local < asri_kost_db_local.sql"
```

2. Membuka dan menyimpan ulang file SQL memakai editor teks yang memotong baris panjang atau menormalkan karakter kontrol bisa merusak payload serialisasi PHP di baris 57 dan 59. Karena isi tabel `cache` memang cuma data sementara, kamu bisa langsung mengosongkannya begitu import lokal selesai:

```powershell
php artisan cache:clear
```

Perintah itu langsung menghapus cache lama produksi (termasuk `snap_token` kedaluwarsa dan rate limiter lama) agar aplikasi lokal membangun ulang cache yang bersih dari data terbaru.

### Data sensitif (PII) dan pencegahan notifikasi nyasar ke penghuni asli

Dump ini menyimpan data pribadi asli milik penghuni dan pengunjung: nama lengkap, alamat email, nomor HP, NIK 16 digit, nama dan nomor HP wali, hash bcrypt password di `users`, nama serta nomor telepon di `guest_chat_threads`, IP address serta sesi login aktif (`user_id = 116`, token CSRF dan state OAuth) di `sessions`, sampai nomor Virtual Account dan `signature_key` Midtrans di `pembayaran.response_json`.

Karena itu, terapkan empat langkah pengamanan ini setiap kali memakai dump di lokal:
- Jangan pernah meng-commit file dump produksi ke repositori Git publik atau membagikannya di luar tim yang berwenang.
- Segera kosongkan `sessions` dan `cache` sesudah import (`TRUNCATE TABLE sessions; TRUNCATE TABLE cache;`) supaya sesi produksi dan token sementara ikut terhapus. Kamu juga boleh membersihkan `failed_jobs` dengan `php artisan queue:flush` kalau tidak sedang menginvestigasi dua error lama tadi.
- Cek `.env` lokal sebelum menyalakan `composer run dev` atau `php artisan queue:listen`. Pastikan `MIDTRANS_IS_PRODUCTION=false` (memakai kunci Sandbox), `FONNTE_TOKEN=` dibiarkan kosong (supaya `FonnteService` masuk mode dry-run dan cuma menulis ke log), dan `MAIL_MAILER=log` (atau Mailpit lokal). Kalau kredensial produksi terpasang sementara scheduler atau queue lokal aktif, aplikasi bisa mengirim email atau pesan WhatsApp sungguhan ke penghuni dan wali yang nomornya ada di dump ini.
- Cek status migrasi dengan `php artisan migrate:status` tanpa menjalankan `migrate:fresh` atau `db:seed`. Seluruh 41 migrasi sudah tercatat di tabel `migrations` dalam dump ini; kamu cukup menjalankan `php artisan storage:link` bila ingin menguji unggah foto baru, dan ingat bahwa file gambar lokal di luar database (seperti `public/images/hero-dummy.png` atau foto keluhan yang mungkin ada di storage server) tidak ikut terbawa di dalam file `.sql`.
