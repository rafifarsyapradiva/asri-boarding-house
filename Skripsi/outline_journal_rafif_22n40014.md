# OUTLINE DAN BEDAH LENGKAP NASKAH JURNAL INGGRIS
**Judul Artikel Jurnal:** BOARDING HOUSE MANAGEMENT INFORMATION SYSTEM INTEGRATED WITH PAYMENT GATEWAY AT ASRI BOARDING HOUSE  
**Penulis 1:** Rafif Arsya Pradiva (`22.N4.0014` / `rafif.arsya.pradiva@gmail.com`)  
**Penulis 2:** Andre Kurniawan Pamudji (`andre.kurniawan@unika.ac.id`)  
**Penulis 3:** Erdhi Widyarto Nugroho (`erdhi@unika.ac.id`)  
**Afiliasi:** Department of Information Systems, Faculty of Computer Science, Soegijapranata Catholic University, Semarang, Indonesia  
**Berkas Acuan Utama:** `Skripsi/journal_inggris_Rafif_Arsya_Pradiva_22.N4.0014.md`  

---

## TAHAP 1: PENGATURAN HALAMAN DAN TATA LETAK UMUM (*PAGE SETUP*)
Bagian pembuka naskah menetapkan aturan tata letak cetak standar jurnal ilmiah kampus:
1. **Ukuran Kertas:** A-4 (*portrait*, $21{,}0\text{ cm} \times 29{,}7\text{ cm}$).
2. **Batas Tepi (*Margin*):** $2{,}5\text{ cm}$ rata di sisi atas, bawah, kiri, dan kanan.
3. **Format Kolom Isi:** Dua kolom (*two columns*) dengan jarak antarkolom $0{,}5\text{ cm}$.
4. **Tipografi dan Spasi Utama:** Huruf *Times New Roman* ukuran `12 pt Regular` berspasi tunggal (`1.0`).
5. **Spesifikasi Ukuran Huruf Khusus:**
   * `16 pt Bold`: Judul utama artikel.
   * `12 pt Bold & Italic`: Subjudul *Abstract* dan label *Keywords*.
   * `12 pt Bold`: Isi paragraf abstrak beserta judul bab dan sub-bab.
   * `12 pt Regular`: Baris nama penulis, afiliasi, surel, daftar kata kunci, dan paragraf isi artikel.
   * `12 pt Italic`: Istilah fungsi teknis pada badan naskah (`lockForUpdate()`, `hash_equals()`, `withoutOverlapping()`).
   * `10 pt Bold`: Penomoran gambar (`Figure 1.` sampai `Figure 5.`).
   * `10 pt Regular`: Teks keterangan gambar berhuruf kapital penuh rata tengah (*centered in ALL CAPS*) serta isi daftar pustaka (*References*).
   * `10 pt Italic`: Nama jurnal dan judul buku pada daftar pustaka (*References*) berformat IEEE.
6. **Batas dan Realisasi Panjang Naskah:** Terealisasi tepat **7 halaman** cetak PDF A-4 dua kolom (aman di bawah batas maksimal **8 halaman**). Naskah final memuat **5 kelompok *Figure* utama**, **0 tabel**, dan **3.005 kata total** dari seluruh teks tampil (`38` kata kepala artikel, `185` kata bagian abstrak dan kata kunci, `495` kata Bab I, `354` kata Bab II termasuk keterangan `Figure 1`, `1.011` kata Bab III termasuk keterangan `Figure 2` sampai `Figure 5`, `212` kata Bab IV, `65` kata ucapan terima kasih, serta `645` kata daftar pustaka; tercatat `3.119` kata pada ekstraksi dokumen PDF Turnitin yang turut menghitung pemenggalan kata berpenghubung dan teks di dalam gambar).

---

## TAHAP 2: BAGIAN KEPALA ARTIKEL (*HEADER*)
Seluruh elemen kepala artikel (`38 kata`) ditempatkan rata tengah (*center*) di bagian atas halaman pertama sebelum masuk ke area dua kolom:
1. **Judul Artikel (`16 pt Bold`):**  
   `BOARDING HOUSE MANAGEMENT INFORMATION SYSTEM INTEGRATED WITH PAYMENT GATEWAY AT ASRI BOARDING HOUSE`
2. **Baris Penulis (`12 pt Regular` dengan Superskrip):**  
   `¹Rafif Arsya Pradiva, ²Andre Kurniawan Pamudji, ³Erdhi Widyarto Nugroho`
3. **Baris Afiliasi Bahasa Inggris (2 Baris, `12 pt Regular`):**  
   * Baris 1: `Department of Information Systems, Faculty of Computer Science`
   * Baris 2: `Soegijapranata Catholic University, Semarang, Indonesia`
4. **Baris Alamat Surel (`12 pt Regular` dengan Superskrip):**  
   `¹rafif.arsya.pradiva@gmail.com, ²andre.kurniawan@unika.ac.id, ³erdhi@unika.ac.id`

---

## TAHAP 3: ABSTRAK DAN KATA KUNCI (*ABSTRACT & KEYWORDS*)
Intisari naskah ditulis dalam satu paragraf rata kanan-kiri (*justify*) sepanjang **170 kata** (`6 kalimat`, aman di bawah batas 200 kata; total keseluruhan bagian abstrak dan kata kunci berjumlah **185 kata**), tanpa sitasi, tanpa nama individu, dan tanpa tanda pisah panjang:
1. **Judul Abstrak (`12 pt Bold Italic`):** `Abstract`
2. **Alur Isi Abstrak (`12 pt Bold`, 6 Kalimat):**
   * *Kalimat 1 (Masalah Lapangan, 38 kata):* Karena penjaga kost (*the caretaker*) di Asri Boarding House mencatat hunian untuk 32 kamar sewa di buku besar tulis tangan dan membalas pertanyaan melalui aplikasi pesan pribadi, permintaan pemesanan serentak kerap berbenturan, pengingat sewa selepas tanggal 10 sering terlewat, dan rekonsiliasi kas akhir bulan memerlukan waktu tiga sampai empat hari (`Because the caretaker at Asri Boarding House records occupancy for 32 rental rooms...`).
   * *Kalimat 2 (Pendekatan & Model Pengembangan, 14 kata):* Studi *Research and Development* (R&D) ini merekayasa sistem manajemen berbasis web di bawah model *Waterfall*.
   * *Kalimat 3 (Arsitektur Basis Data & Konkurensi, 26 kata):* Pada *backend* Laravel, transaksi ACID di dalam basis data MySQL InnoDB bentuk Normal Ketiga (3NF) menerapkan penguncian baris pesimis (*pessimistic row locking*) guna menolak pemesanan serentak pada unit yang sama.
   * *Kalimat 4 (Integrasi Pembayaran & Otomasi Penagihan, 32 kata):* *Controller webhook* khusus memverifikasi tanda tangan SHA-512 Midtrans Snap untuk pelunasan non-tunai otomatis, sedangkan *cron job* terjadwal menerbitkan tagihan setiap awal bulan dan membebankan satu denda keterlambatan lintas bulan sebesar 5% berdampingan dengan pemberitahuan WhatsApp dan surel SMTP.
   * *Kalimat 5 (Hasil Pengujian Fungsional, 12 kata):* Seluruh 60 skenario pengujian *black-box* di enam ranah operasional lulus tanpa galat.
   * *Kalimat 6 (Hasil Evaluasi Lapangan, 48 kata):* Pada evaluasi lapangan, penjaga kost memberikan skor `9.5/10` setelah penutupan buku akhir bulan turun menjadi hitungan detik tanpa selisih kas, sementara lima mahasiswa penghuni aktif mencatatkan rerata skor `8.0/10` untuk pembayaran *Virtual Account* dan unduhan kuitansi PDF A5 *landscape*.
3. **Kata Kunci (`12 pt Regular` dengan label `12 pt Bold Italic`, 5 Frasa Urut Abjad, 14 kata termasuk label):**  
   *Keywords:* `Asri Boarding House, boarding house management system, Laravel, Midtrans payment gateway, pessimistic locking`

---

## TAHAP 4: BAB I. INTRODUCTION (*PENDAHULUAN*)
Bab pembuka terdiri atas **5 paragraf (19 kalimat, 495 kata termasuk judul bab)** dengan **13 sitasi berurutan `[1]` sampai `[13]`** tanpa pengulangan mundur dan tanpa nama individu. Struktur kalimat disusun bervariasi agar alur baca tetap jernih: kalimat penghubung konteks lapangan ditempatkan tanpa sitasi, sementara Kalimat 17 merangkai sitasi `[12]` dan `[13]` pada penutup paragraf keempat.

* **Paragraf 1 (3 kalimat, 87 kata, Sitasi `[1]` sampai `[2]`):**
  * *Kalimat 1 (`[1]`):* Setiap tahun ajaran baru mendatangkan gelombang mahasiswa luar kota ke kawasan kampus Tembalang di Semarang, tetapi pemasaran dari mulut ke mulut masih memaksa peminat mengecek ketersediaan kamar secara langsung di lokasi.
  * *Kalimat 2 (`[2]`):* Pada hunian mahasiswa konvensional, pencatatan hunian manual kerap menimbulkan pemesanan ganda (*double booking*) setiap kali dua calon penghuni meminta unit yang sama secara bersamaan.
  * *Kalimat 3 (tanpa sitasi):* Asri Boarding House di Jalan Maera Sari No. 1 mengalami hambatan persis tersebut di seluruh 32 kamar tipe VIP, Deluxe, dan Standard miliknya karena penjaga kost mencatat kontrak sewa pada buku besar tulis tangan sembari menjawab pertanyaan lewat aplikasi pesan pribadi.
* **Paragraf 2 (4 kalimat, 95 kata, Sitasi `[3]` sampai `[4]`):**
  * *Kalimat 4 (tanpa sitasi):* Penagihan sewa setiap tanggal 10 memperberat beban administrasi di Asri Boarding House sebab penjaga kost harus memeriksa akun yang belum lunas secara manual dan mengirim pesan ke tiap penghuni satu per satu sebelum tunggakan lintas bulan dikenai denda 5%.
  * *Kalimat 5 (`[3]`):* Pengingat yang terlewat membuat saldo tertunggak menumpuk melintasi siklus penagihan berturut-turut.
  * *Kalimat 6 (tanpa sitasi):* Penutupan buku besar bulanan kemudian menyita waktu penjaga kost tiga sampai empat hari untuk mencocokkan kuitansi tunai fisik dan tangkapan layar transfer bank terhadap nota pengeluaran operasional yang kerap memunculkan selisih hitung.
  * *Kalimat 7 (`[4]`):* Pengintegrasian *payment gateway* otomatis menghapus hambatan verifikasi manual tersebut dengan mencatat pelunasan digital secara langsung begitu pembayaran terkonfirmasi.
* **Paragraf 3 (5 kalimat, 120 kata, Sitasi `[5]` sampai `[9]`):**
  * *Kalimat 8 (`[5]`):* Sistem Informasi Manajemen (SIM) terpusat meniadakan pembukuan manual yang terpecah dengan menyimpan inventaris kamar dan kontrak sewa berdampingan dengan catatan kas harian di dalam satu basis data.
  * *Kalimat 9 (`[6]`):* Ketika dibuka sebagai portal web *Business-to-Consumer* (B2C), basis data bersama tersebut memungkinkan pemilik properti memasarkan unit kosong langsung kepada mahasiswa luar kota tanpa membayar komisi ke perantara pihak ketiga.
  * *Kalimat 10 (`[7]`):* Kaidah *design system* yang konsisten menjaga keterbacaan formulir reservasi bertahap melalui garis batas dan lencana status *Neo-Brutalism* berkontras tinggi.
  * *Kalimat 11 (`[8]`):* Di sisi *server*, penataan logika aplikasi menggunakan pola *Model-View-Controller* (MVC) Laravel memisahkan aturan transaksional dari tampilan Blade.
  * *Kalimat 12 (`[9]`):* Pada lapisan basis data, tabel MySQL InnoDB bentuk Normal Ketiga (3NF) menyimpan tarif tiap kontrak secara terpisah agar perubahan harga di kemudian hari tidak menimpa sewa lama maupun menduplikasi data kamar.
* **Paragraf 4 (5 kalimat, 119 kata, Sitasi `[10]` sampai `[13]`):**
  * *Kalimat 13 (tanpa sitasi):* Kebanyakan situs web indekos lama hanya menaruh daftar kamar secara daring sehingga penghuni tetap mengunggah tangkapan layar transfer bank dan menunggu staf memeriksa setiap pembayaran secara manual.
  * *Kalimat 14 (tanpa sitasi):* Bentrokan pemesanan serta tagihan bulanan pun masih ditangani staf secara manual.
  * *Kalimat 15 (`[10]`):* Pemasangan *payment gateway* Midtrans bersama pemeriksaan *webhook* kriptografis SHA-512 menyelesaikan pembayaran *Virtual Account* dan QRIS tanpa intervensi operator.
  * *Kalimat 16 (`[11]`):* Untuk sewa yang sedang berjalan, *cron job* terjadwal di *server* menerbitkan tagihan sewa pada tanggal 1 setiap bulan dengan jatuh tempo tanggal 10, menandai tunggakan dalam bulan berjalan untuk pengingat bebas denda sebelum membebankan satu denda tetap 5% yang idempoten apabila saldo belum lunas menyeberang ke bulan berikutnya.
  * *Kalimat 17 (`[12]`, `[13]`):* Setiap tagihan yang terbit atau pembayaran yang lunas seketika memicu pemberitahuan WhatsApp Fonnte `[12]` dan kuitansi resmi surel SMTP `[13]`.
* **Paragraf 5 (2 kalimat, 72 kata, Tanpa Sitasi):**
  * *Kalimat 18 (tanpa sitasi):* Berdasarkan masalah operasional tersebut, studi ini menetapkan tiga tujuan penelitian.
  * *Kalimat 19 (tanpa sitasi):* Penelitian bertujuan untuk (1) merancang arsitektur sistem informasi manajemen indekos berbasis web untuk Asri Boarding House, (2) membangun platform di Laravel dan MySQL dengan penguncian baris pesimis, *webhook* pembayaran Midtrans, otomasi penagihan berbasis *cron*, serta pemberitahuan WhatsApp dan surel SMTP, dan (3) mengevaluasi keandalan fungsional serta adopsi pengguna melalui pengujian *black-box* dan wawancara lapangan bersama penjaga kost dan mahasiswa penghuni aktif.

---

## TAHAP 5: BAB II. METHOD (*METODE PENELITIAN*)
Bab kedua disusun dalam **3 paragraf naratif (15 kalimat, 354 kata termasuk judul bab dan keterangan `Figure 1`)** serta **1 bagan alir (`Figure 1`)** tanpa tabel. Urutan rujukan melanjutkan Bab I secara ketat dari **`[14]` sampai `[20]`** tanpa nama individu:

* **Paragraf 1 (5 kalimat, 108 kata, Sitasi `[14]` sampai `[15]`):**
  * *Kalimat 1 (`[14]`):* Pekerjaan rekayasa berpusat pada studi kasus tunggal 32 kamar di Asri Boarding House, Tembalang, Semarang, dengan menerapkan metode rekayasa perangkat lunak *Research and Development* (R&D) guna menggantikan pembukuan tulis tangan dengan aplikasi web terverifikasi.
  * *Kalimat 2 (`[15]`):* Pertemuan tatap muka dilakukan bersama penjaga kost dan lima mahasiswa penghuni aktif untuk menghimpun data primer sebelum perancangan sistem dimulai serta diulang kembali seusai penerapan langsung (*live deployment*).
  * *Kalimat 3 (tanpa sitasi):* Setiap wawancara direkam dalam format audio dan ditranskripsikan kata demi kata (*verbatim*).
  * *Kalimat 4 (tanpa sitasi):* Selama analisis kebutuhan, penjaga kost membagikan empat dokumen internal untuk dicocokkan terhadap transkrip tersebut, yakni buku kas tulis tangan, bukti transfer bank, nota pengeluaran operasional, dan daftar tarif unit.
  * *Kalimat 5 (tanpa sitasi):* Untuk spesifikasi teknis, tim peneliti juga merujuk pada dokumentasi resmi API serta studi terdahulu.
* **Paragraf 2 & `Figure 1` (4 kalimat, 80 kata teks paragraf + 6 kata keterangan gambar, Sitasi `[16]`):**
  * *Kalimat 6 (tanpa sitasi):* Karena penjaga kost sudah memberlakukan tarif kamar tetap, aturan reservasi, tenggat sewa tanggal 10, dan denda keterlambatan lintas bulan yang baku, platform dibangun di bawah model *Waterfall* (`Figure 1`).
  * *Kalimat 7 (tanpa sitasi):* Tidak ada aturan bisnis yang berubah selama penulisan kode berlangsung.
  * *Kalimat 8 (tanpa sitasi):* Seusai pengumpulan dan analisis kebutuhan, perancangan sistem serta implementasi kode dituntaskan sebelum beralih ke integrasi dan pengujian.
  * *Kalimat 9 (`[16]`):* Tahap verifikasi kemudian dijalankan sebelum pengoperasian langsung dan pemeliharaan diluncurkan; di bawah siklus hidup ini, setiap tahap wajib lolos tinjauan sebelum tahap berikutnya dimulai.
  * **`Figure 1` (`Figure 1. WATERFALL SYSTEM DEVELOPMENT MODEL`):**  
    Berkas `images/metode_sdlc_waterfall.png` dengan lebar `width="95%"` (`alt="Waterfall System Development Model"`), menampilkan diagram enam tahapan SDLC *Waterfall* berbahasa Inggris dengan keterangan berhuruf kapital penuh (`6 kata`).
* **Paragraf 3 (6 kalimat, 158 kata, Sitasi `[17]` sampai `[20]`):**
  * *Kalimat 10 (`[17]`):* Perancangan sistem memetakan hak akses bagi calon penyewa, penyewa aktif, dan penjaga kost (administrator) melalui diagram *Unified Modeling Language* (UML) sembari menormalisasi basis data MySQL InnoDB ke dalam *Entity Relationship Diagram* (ERD) bentuk Normal Ketiga (3NF).
  * *Kalimat 11 (`[18]`):* Di dalam lapisan layanan (*service layer*) Laravel 12, transaksi basis data ACID menerapkan penguncian baris pesimis `lockForUpdate()` agar pengajuan *checkout* serentak tidak dapat memesan kamar yang sama.
  * *Kalimat 12 (`[19]`):* *Checkout* non-tunai meminta token pembayaran berdurasi 24 jam dari Midtrans Snap, sedangkan *controller* API khusus di Laravel mengautentikasi *webhook* HTTP yang masuk lewat pemeriksaan tanda tangan SHA-512 `hash_equals()` berdampingan dengan *cron job* terjadwal untuk penagihan bulanan, pemeriksaan denda lintas bulan, peringatan WhatsApp Fonnte, dan antrean surel SMTP.
  * *Kalimat 13 (`[20]`):* Sebelum rilis langsung, sistem diuji menggunakan 60 skenario *black-box*.
  * *Kalimat 14 (tanpa sitasi):* Pada sisi *front-end* diperiksa autentikasi pengguna, katalog publik, pemesanan lima langkah, dan portal penghuni, sementara pada sisi *back-end* diuji operasional administrator serta penjadwal latar belakang.
  * *Kalimat 15 (tanpa sitasi):* Seusai penerapan produksi, penjaga kost dan lima mahasiswa penghuni aktif menilai platform secara langsung dalam wawancara semi-terstruktur berskala 10 poin.

---

## TAHAP 6: BAB III. RESULTS AND DISCUSSION (*HASIL DAN PEMBAHASAN*)
Bab ketiga memuat **8 paragraf naratif (43 kalimat, 1.011 kata termasuk judul bab, sub-bab, dan keterangan gambar)** beserta **4 kelompok gambar inti (`Figure 2` sampai `Figure 5`)**, tanpa tabel, bebas sitasi sepenuhnya, dan tanpa penyebutan nama pribadi.

### Sub-bab A. RESULT (5 Paragraf, 26 Kalimat, 571 Kata Teks Paragraf + 49 Kata Keterangan `Figure 2` sampai `Figure 5`)
1. **Paragraf 1 & `Figure 2` (7 kalimat, 133 kata + keterangan `Figure 2` 10 kata):**  
   Hak akses rute dipisahkan ke dalam tiga peran pengguna: calon mahasiswa mengobrol langsung (*live chat*) dengan penjaga kost dan mengajukan reservasi kamar, penghuni aktif membayar tagihan bulanan atau mengirim keluhan perawatan berlampir foto, sedangkan penjaga kost memperbarui inventaris kamar serta buku kas harian melalui akun administrator. Enam tabel MySQL InnoDB bentuk Normal Ketiga (3NF) menyimpan seluruh data inti sewa dan pembayaran (`Figure 2`). Tabel kontrak penghuni (`penyewa`) menghubungkan pengguna (`users`), kamar (`kamar`), reservasi (`reservasi`), tagihan (`tagihan`), dan pembayaran (`pembayaran`); setiap baris kontrak merekam tarif bulanan yang disepakati, tanggal masuk, tanggal berakhir sewa, serta nomor telepon wali darurat. Penjaga kost dapat menaikkan tarif kamar di kemudian hari tanpa mengubah kontrak yang sedang berjalan. Delapan tabel pendukung memisahkan data non-sewa: empat tabel menampung utas obrolan tamu, pesan obrolan, keluhan perawatan, dan ulasan penghuni, sedangkan empat tabel lainnya menyimpan pengeluaran operasional, log pengiriman notifikasi, tata tertib kost, serta FAQ.
   * **Spesifikasi `Figure 2`:** Berkas `images/gambar_4_2_a_erd_modul_inti_en.png` (`width="95%"`, `alt="Core Residency and Financial 3NF Entity Relationship Diagram"`), keterangan `Figure 2. CORE RESIDENCY AND FINANCIAL 3NF ENTITY RELATIONSHIP DIAGRAM` (`10 kata`).
2. **Paragraf 2 & `Figure 3` (5 kalimat, 152 kata + keterangan `Figure 3` 10 kata):**  
   Ketika peminat memilih kamar kosong dan mengunggah KTP 16 digit NIK (`Figure 3`), layanan reservasi membungkus pengajuan tersebut ke dalam transaksi basis data ACID. Pemanggilan `lockForUpdate()` pada baris kamar sasaran bersama kueri tumpang-tindih tanggal (*date-overlap queries*) memblokir permintaan serentak atas unit yang sama. Begitu transfer selesai, Midtrans mengirimkan notifikasi HTTP ke *controller webhook* Laravel yang memverifikasi tanda tangan SHA-512 melalui `hash_equals()` serta memvalidasi nilai *gross amount* sebelum menandai reservasi lunas guna mengunci unit dan mengirim kuitansi WhatsApp serta surel SMTP. Aktivasi akun menjadi penghuni resmi baru berlangsung setelah penjaga kost memeriksa fisik KTP saat kedatangan dan menyerahkan kunci kamar. Selama masa sewa aktif, *cron job* `withoutOverlapping()` menerbitkan tagihan setiap tanggal 1 pukul `00:05 UTC+7` dengan jatuh tempo tanggal 10, mengirimkan pengingat tunggakan bebas denda selepas tanggal tersebut sebelum membebankan satu denda lintas bulan 5% yang idempoten dengan penjagaan pemeriksaan tanpa denda ganda (*zero-fine check*) di bawah `lockForUpdate()`.
   * **Spesifikasi `Figure 3`:** Berkas `images/gambar_4_6_flowchart_sistem_en.png` (`width="95%"`, `alt="End-to-End Reservation, Payment Gateway Webhook, and Billing Flowchart"`), keterangan `Figure 3. END-TO-END RESERVATION, PAYMENT GATEWAY WEBHOOK, AND BILLING FLOWCHART` (`10 kata`).
3. **Paragraf 3 & `Figure 4` (5 kalimat, 104 kata + keterangan `Figure 4` 15 kata):**  
   Portal web memiliki 36 halaman responsif bergaya *Neo-Brutalism* tempat calon mahasiswa menelusuri seluruh 32 kamar VIP, Deluxe, dan Standard tanpa harus datang ke Tembalang secara langsung. Pengunjung menyaring unit kosong berdasarkan lantai, kelas kamar, fasilitas, dan tarif bulanan. Pada ruang kerja pemesanan lima langkah (`Figure 4a`), peminat mengisi rincian kamar dan identitas lalu memastikan kesiapan unit bersama penjaga kost lewat *live chat* sebelum memilih uang muka (*down payment*) 30% atau pelunasan penuh 100%. Penjaga kost baru mengaktifkan *check-in* pada hari kedatangan. Saat peminat menekan tombol bayar, jendela Midtrans Snap tersemat (`Figure 4b`) terbuka menampilkan nomor *Virtual Account* atau kode QRIS berdurasi 24 jam.
   * **Spesifikasi `Figure 4` (2 gambar bertumpuk vertikal):**  
     `(a)` `images/gambar_4_21_pembayaran_5_tahap_reservasi_en.png` (`width="95%"`, `alt="Five-Step Reservation Workspace"`) dan `(b)` `images/gambar_4_22_payment_gateway_midtrans.png` (`width="75%"`, `alt="Midtrans Snap Virtual Account Modal"`), keterangan `Figure 4. ONLINE BOOKING WORKFLOW: (a) FIVE-STEP RESERVATION WORKSPACE; (b) MIDTRANS SNAP VIRTUAL ACCOUNT MODAL` (`15 kata`).
4. **Paragraf 4 & `Figure 5` (5 kalimat, 104 kata + keterangan `Figure 5` 14 kata):**  
   Pada dasbor admin (`Figure 5a`), penjaga kost memantau tingkat hunian kamar dan pemesanan yang masuk. Empat kartu finansial di layar yang sama menampilkan pendapatan bulanan, biaya operasional, laba bersih, dan tagihan belum lunas, sementara grafik arus kas 12 bulan serta diagram donat status kamar berada tepat di bawahnya. Di modul laporan keuangan (`Figure 5b`), sistem mencocokkan transfer Midtrans yang telah lunas serta pembayaran tunai terhadap catatan biaya utilitas dan perawatan. Penjaga kost dapat mengekspor bulan terpilih ke format PDF atau Excel. Penghuni aktif masuk ke portal penghuni untuk memeriksa riwayat tagihan dan mengunduh kuitansi resmi PDF A5 *landscape* berstempel `PAID` lengkap dengan ID transaksi Midtrans terverifikasi.
   * **Spesifikasi `Figure 5` (2 gambar bertumpuk vertikal):**  
     `(a)` `images/gambar_4_26_dashboard_admin_en.png` (`width="95%"`, `alt="Live Executive Dashboard"`) dan `(b)` `images/gambar_4_33_manajemen_laporan_pemasukan_en.png` (`width="95%"`, `alt="Financial Reconciliation and Export Module"`), keterangan `Figure 5. ADMINISTRATOR PORTAL: (a) LIVE EXECUTIVE DASHBOARD; (b) FINANCIAL RECONCILIATION AND EXPORT MODULE` (`14 kata`).
5. **Paragraf 5 (4 kalimat, 78 kata):**  
   Tidak satu pun dari 60 pengujian *black-box* mengalami kegagalan. Di keenam modul fungsional, pengujian mencakup penyaring kelas kamar dan validasi NIK 16 digit saat pemesanan, termasuk verifikasi kunci karantina kamar pasca-*checkout* beserta pembuatan otomatis kuitansi PDF A5 *landscape* dan ekspor buku besar keuangan. Setelah platform beroperasi langsung, wawancara semi-terstruktur terekam berskala 10 poin digelar di lapangan di mana penjaga kost memberikan skor `9.5/10`. Lima mahasiswa penghuni aktif memberikan penilaian antara `7.0` sampai `9.0` dengan rerata `8.0/10`.

### Sub-bab B. DISCUSSION (3 Paragraf, 17 Kalimat, 383 Kata Teks Paragraf)
* **Paragraf 1 (Dampak Operasional Pengelola & Kebijakan Denda, 5 kalimat, 127 kata):**  
  Begitu *webhook* pembayaran SHA-512 dan penguncian basis data tingkat baris menggantikan buku besar tulis tangan, penjaga kost menuntaskan penutupan buku akhir bulan dalam hitungan detik lewat ekspor PDF atau Excel, turun dari tiga sampai empat hari pencocokan tangkapan layar obrolan dan slip kertas. Setiap buku besar yang diekspor mencatatkan selisih kas nol. Mahasiswa turut terbantu oleh jendela bebas denda selepas jatuh tempo tanggal 10 manakala kiriman uang saku bulanan dari orang tua terlambat beberapa hari. Penghuni membayar denda nol selama masih di bulan yang sama; apabila tagihan menyeberang ke bulan berikutnya dalam keadaan belum lunas, penjadwal menambahkan satu denda tetap 5% yang idempoten tanpa pelipatgandaan harian agar tunggakan sewa tidak menumpuk lintas bulan. Setiap kali masa sewa berakhir selama uji coba, kamar terkait tetap disembunyikan dalam status karantina hingga penjaga kost membersihkan dan memeriksa unit secara langsung.
* **Paragraf 2 (Pengalaman Mahasiswa Penghuni & Lima Usulan Pengembangan, 6 kalimat, 130 kata):**  
  Dalam wawancara lapangan, mahasiswa luar kota menyampaikan bahwa katalog *Neo-Brutalism* berkontras tinggi memudahkan mereka membandingkan fasilitas kamar dan memesan unit dari rumah tanpa bepergian ke Semarang. Penghuni aktif membayar tagihan bulanan lewat *Virtual Account* di peramban Android maupun iPhone. Tidak ada lagi penghuni yang harus mendatangi mesin ATM larut malam, dan begitu pembayaran tuntas, mahasiswa langsung mengirimkan kuitansi PDF A5 *landscape* berstempel kepada orang tua sebagai bukti sewa alih-alih menyimpan slip kertas. Para narasumber juga mengusulkan lima pengembangan untuk rilis mendatang. Mereka meminta pengingat WhatsApp berisi tautan pembayaran langsung tiga hari sebelum jatuh tempo tanggal 10 beserta panduan visual singkat bagi pengguna baru. Beberapa responden turut menginginkan aplikasi *mobile* khusus dan kontrak sewa digital, ditambah kapasitas *server* ekstra saat trafik penagihan awal bulan.
* **Paragraf 3 (Komparasi dengan Portal Indekos Terdahulu & Toko Daring Satu Keranjang vs. Siklus Sewa Multi-Bulan, 6 kalimat, 126 kata):**  
  Para penulis situs web indekos terdahulu membangun katalog kamar dan formulir pemesanan daring atau catatan sewa berbasis web, tetapi penghuni masih mengunggah tangkapan layar transfer bank dan basis datanya belum memiliki penguncian baris. Di bawah trafik serentak, kolom status kamar tanpa pelindung tetap rentan terhadap reservasi ganda. Toko daring pada umumnya dengan *checkout* Midtrans juga berhenti begitu pembeli membayar satu keranjang belanja. Sebaliknya, penjaga kost harus menahan kamar yang dipesan, mengirim tagihan sewa setiap bulan, menerapkan denda keterlambatan lintas bulan, serta menyiapkan unit kosong di antara masa sewa. Eksekusi `lockForUpdate()` di dalam transaksi ACID dan karantina pasca-*checkout* menutup celah konkurensi tersebut di seluruh 32 unit. Dari titik itu, pemeriksaan *webhook* SHA-512 `hash_equals()`, *cron job* `withoutOverlapping()`, peringatan WhatsApp Fonnte, dan antrean surel SMTP menjaga siklus penagihan multi-bulan berjalan secara mandiri tanpa sitasi mundur.

---

## TAHAP 7: BAB IV. CONCLUSION (*KESIMPULAN*)
Bab keempat terdiri atas **3 paragraf kesimpulan (8 kalimat, 212 kata termasuk judul bab)** yang menjawab langsung ketiga tujuan penelitian, tanpa daftar saran bernomor, tanpa sitasi, dan tanpa nama individu:

1. **Paragraf 1 (Jawaban Tujuan 1, Arsitektur & Basis Data, 2 kalimat, 60 kata):** Arsitektur web yang dibangun untuk Asri Boarding House menggantikan buku besar hunian tulis tangan di seluruh 32 kamar tipe VIP, Deluxe, dan Standard. Berpandukan batas hak akses *Unified Modeling Language* (UML) bagi calon penyewa, penyewa aktif, dan penjaga kost, skema MySQL InnoDB bentuk Normal Ketiga (3NF) memisahkan enam tabel inti sewa dan pembayaran dari delapan tabel operasional sembari menjaga riwayat tarif sewa historis.
2. **Paragraf 2 (Jawaban Tujuan 2, Implementasi & Pengujian Fungsional, 3 kalimat, 87 kata):** Pada *backend* Laravel 12, transaksi basis data ACID menggunakan penguncian baris pesimis `lockForUpdate()` berpadu dengan *webhook* Midtrans Snap berverifikasi SHA-512 di sisi *server* untuk meniadakan pemesanan ganda serta pemeriksaan mutasi bank manual. *Cron job* terjadwal yang dilindungi `withoutOverlapping()` menerbitkan tagihan bulanan setiap tanggal 1 dengan jatuh tempo tanggal 10 dan mengirimkan pemberitahuan WhatsApp Fonnte serta antrean surel SMTP; saldo belum lunas yang menyeberang ke bulan berikutnya dikenai satu denda tetap 5% yang idempoten di bawah `lockForUpdate()`. Pengujian *black-box* terhadap seluruh 60 skenario di keenam modul fungsional lulus tanpa galat.
3. **Paragraf 3 (Jawaban Tujuan 3, Evaluasi Lapangan, 3 kalimat, 63 kata):** Pada evaluasi lapangan, penjaga kost memberikan skor `9.5/10` setelah penutupan buku akhir bulan turun dari tiga sampai empat hari kerja menjadi hitungan detik tanpa selisih kas. Sementara itu, lima mahasiswa penghuni aktif mencatatkan rerata `8.0/10` untuk pemesanan mandiri jarak jauh dan *checkout* *Virtual Account* dengan kuitansi PDF A5 *landscape* yang dapat diunduh. Hasil tersebut mengonfirmasi bahwa sistem menuntaskan hambatan administrasi harian di Asri Boarding House.

---

## TAHAP 8: ACKNOWLEDGMENT (*UCAPAN TERIMA KASIH*)
Bagian ini diletakkan setelah kesimpulan dengan **judul tanpa nomor bab (*unnumbered heading*)** dalam **1 paragraf (3 kalimat aktif, 65 kata termasuk judul bagian; 64 kata isi paragraf)** tanpa penyebutan nama pribadi:
* Penulis menyampaikan terima kasih kepada Program Studi Sistem Informasi, Fakultas Ilmu Komputer, Universitas Katolik Soegijapranata, Semarang, atas bimbingan dan dukungan terhadap penelitian ini. Ucapan terima kasih juga ditujukan kepada pemilik properti dan penjaga kost (*the caretaker*) Asri Boarding House di Tembalang yang telah membagikan buku besar harian serta menguji platform web. Apresiasi khusus diberikan kepada para mahasiswa penghuni aktif atas masukan jujur mereka selama uji coba lapangan.

---

## TAHAP 9: REFERENCES (*DAFTAR PUSTAKA*)
Ditempatkan di bagian paling akhir dengan **judul tanpa nomor bab (*unnumbered heading*)**, diformat dalam ukuran `10 pt Regular` dan `10 pt Italic` berstandar IEEE (**645 kata termasuk judul bagian; 644 kata isi daftar pustaka**). Memuat **20 referensi terurut `[1]` sampai `[20]`** yang masing-masing muncul tepat satu kali secara berurutan di Bab I (`[1]` sampai `[13]`) dan Bab II (`[14]` sampai `[20]`):

1. **`[1]` A. Cornellya & H. Afriyadi (2025):** *PESHUM J. Pendidikan, Sos. dan Hum.*, perancangan sistem informasi pemesanan pada Kost Tya berbasis web menggunakan *framework* Laravel (dirujuk pada Bab I Paragraf 1 Kalimat 1).
2. **`[2]` C. Nizar (2021):** *J. Sist. Inf. dan Sains Teknol.*, rancang bangun sistem informasi sewa rumah kost (E-Kost) berbasis *website* (dirujuk pada Bab I Paragraf 1 Kalimat 2).
3. **`[3]` E. J. Malaikosa & P. Mokola (2024):** *JSiI (Jurnal Sist. Informasi)*, sistem informasi monitoring rumah kos dan pembayarannya berbasis web menggunakan metode *Rapid Application Development* (dirujuk pada Bab I Paragraf 2 Kalimat 5).
4. **`[4]` R. Sutisna & F. Aziz (2025):** *REMIK Ris. dan E-Jurnal Manaj. Inform. Komput.*, perancangan sistem penyewaan alat *event* berbasis *website* menggunakan Midtrans sebagai integrasi *payment gateway* pada PT. Bangbewe Production (dirujuk pada Bab I Paragraf 2 Kalimat 7).
5. **`[5]` A. Syahputra, R. Wiranti, & W. Astita (2022):** *J. Manaj. Sist. Inf.*, peran Sistem Informasi Manajemen organisasi dalam pengambilan keputusan (dirujuk pada Bab I Paragraf 3 Kalimat 8).
6. **`[6]` I. A. Nurhasanah, M. Brilliant, K. Reni, & A. Mulyanto (2022):** *J. Nas. Pendidik. Tek. Inform. JANAPATI*, analisis perancangan *E-Business* B2C (*Business to Consumer*) sebagai upaya digitalisasi pengembangan UMKM di Kabupaten Pesawaran (dirujuk pada Bab I Paragraf 3 Kalimat 9).
7. **`[7]` A. R. Setiawan, M. Asfi, A. Sevtiana, S. Pranata, & W. E. Septian (2023):** *J. Teknol. Terpadu*, penerapan *design system* pada perancangan antarmuka perangkat lunak sistem akses digital (dirujuk pada Bab I Paragraf 3 Kalimat 10).
8. **`[8]` L. Rahmawati & Sumarsono (2024):** *J. Teknol. dan Sist. Inf. Bisnis*, desain pengembangan *website* dengan arsitektur *Model View Controller* pada *framework* Laravel (dirujuk pada Bab I Paragraf 3 Kalimat 11).
9. **`[9]` D. F. M. Dina (2024):** *Comput. Insight J. Comput. Sci.*, normalisasi basis data pada rancangan sistem penyewaan buku berbayar (dirujuk pada Bab I Paragraf 3 Kalimat 12).
10. **`[10]` M. Nurhayati & R. Setiawan (2024):** *J. Algoritm.*, implementasi *payment gateway* Midtrans pada aplikasi toko emas berbasis web (dirujuk pada Bab I Paragraf 4 Kalimat 15).
11. **`[11]` A. Wibowo, A. Fathimah, D. Waskito, & R. A. Aprilianto (2025):** *Sainteknol J. Sains dan Teknol.*, implementasi *cron job* untuk pemrosesan dan transfer data otomatis di infrastruktur *cloud* (dirujuk pada Bab I Paragraf 4 Kalimat 16).
12. **`[12]` I. M. B. Waton, A. N. Weking, & B. Deta (2025):** *J. Tek. Mesin, Elektro dan Ilmu Komput.*, penerapan Api Whatsapp Fonnte untuk sistem pengingat jadwal bimbingan tugas akhir mahasiswa berbasis web (dirujuk pada Bab I Paragraf 4 Kalimat 17).
13. **`[13]` M. A. Syahputra & R. A. Putri (2025):** *Decod. J. Pendidik. Teknol. Inf.*, sistem informasi monitoring pembelajaran berbasis web dengan fitur notifikasi *email* (dirujuk pada Bab I Paragraf 4 Kalimat 17).
14. **`[14]` M. W. Mauludy & Fathahillah (2025):** *J. Informatics Manag. Inf. Technol.*, pengembangan sistem informasi pengarsipan *file* menggunakan metode *Research and Development* (R&D) (dirujuk pada Bab II Paragraf 1 Kalimat 1).
15. **`[15]` Sugiyono (2022):** Buku *Metode Penelitian Kuantitatif, Kualitatif, dan R&D* (Bandung: Alfabeta) (dirujuk pada Bab II Paragraf 1 Kalimat 2).
16. **`[16]` E. Rahmi, E. Yumami, & N. Hidayasari (2023):** *REMIK Ris. dan E-Jurnal Manaj. Inform. Komput.*, kajian *Systematic Literature Review* atas metode pengembangan sistem informasi berbasis *website* (dirujuk pada Bab II Paragraf 2 Kalimat 9).
17. **`[17]` Y. Adisa & M. I. P. Nasution (2023):** *MASIP J. Manaj. Adm. Bisnis dan Publik Terap.*, konsep dan peran sistem manajemen basis data relasional pada Sistem Informasi Manajemen (dirujuk pada Bab II Paragraf 3 Kalimat 10).
18. **`[18]` J. V Dachi & J. Suhada (2025):** *Router J. Tek. Inform. dan Ter.*, implementasi basis data sederhana menggunakan MySQL/PostgreSQL (dirujuk pada Bab II Paragraf 3 Kalimat 11).
19. **`[19]` R. C. Buwono, R. Kartadie, & M. K. Ramadhan (2024):** *INFOTECH J. Inform. dan Teknol.*, perancangan dan implementasi sistem *payment gateway* MIDTRANS untuk UMKM Batik Lurik (dirujuk pada Bab II Paragraf 3 Kalimat 12).
20. **`[20]` J. K. Aditya & A. T. Hidayat (2025):** *JUSIM (Jurnal Sist. Inf. Musirawas)*, sistem informasi manajemen kos berbasis web menggunakan metode *Blackbox* pada studi kasus Kos Putri Humba (dirujuk pada Bab II Paragraf 3 Kalimat 13).
