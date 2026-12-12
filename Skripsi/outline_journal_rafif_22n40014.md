# OUTLINE DAN BEDAH LENGKAP NASKAH JURNAL INGGRIS
**Judul Artikel Jurnal:** BOARDING HOUSE MANAGEMENT INFORMATION SYSTEM INTEGRATED WITH PAYMENT GATEWAY AT ASRI BOARDING HOUSE  
**Penulis 1:** Rafif Arsya Pradiva (`22.N4.0014` / `22n40014@student.unika.ac.id`)  
**Penulis 2:** Andre Kurniawan Pamudji (`andre.kurniawan@unika.ac.id`)  
**Penulis 3:** Erdhi Widyarto Nugroho (`erdhi@unika.ac.id`)  
**Afiliasi:** Department of Information Systems, Faculty of Computer Science, Soegijapranata Catholic University, Semarang, Indonesia  
**Berkas Acuan Utama:** `Skripsi/journal_inggris_Rafif_Arsya_Pradiva_22.N4.0014.md` (sinkron 100% dengan PDF final 6 halaman, 2 kolom)  

---

## TAHAP 1: PENGATURAN HALAMAN DAN TATA LETAK UMUM (*PAGE SETUP*)
Bagian pembuka naskah menetapkan aturan tata letak cetak standar jurnal ilmiah kampus:
1. **Ukuran Kertas:** A-4 (*portrait*, 21,0 cm × 29,7 cm).
2. **Batas Tepi (*Margin*):** 2,5 cm rata di sisi atas, bawah, kiri, dan kanan, dilengkapi *running header* judul artikel dan garis pembatas horizontal ganda atas-bawah serta nomor halaman `page 1` sampai `page 6`.
3. **Format Kolom Isi:** Dua kolom (*two columns*) dengan jarak antarkolom 0,5 cm.
4. **Tipografi dan Spasi Utama:** Huruf *Times New Roman* ukuran `12 pt Regular` berspasi tunggal (`1.0`).
5. **Spesifikasi Ukuran dan Gaya Huruf Khusus:**
   * `16 pt Bold`: Judul utama artikel rata tengah (*centered in ALL CAPS*).
   * `12 pt Bold`: Subjudul `Abstract` serta judul bab (`I. INTRODUCTION` s.d. `REFERENCES`) dan sub-bab (`A. RESULT`, `B. DISCUSSION`).
   * `12 pt Bold & Italic`: Label `Keywords:`.
   * `12 pt Regular`: Baris nama penulis, afiliasi, surel, paragraf isi abstrak, daftar kata kunci, dan seluruh paragraf isi artikel (istilah teknis seperti penguncian data dan *cron job* ditulis dalam prosa biasa tanpa pemanggilan nama fungsi kode miring).
   * `10 pt Bold`: Penomoran dan teks keterangan gambar berhuruf kapital penuh rata tengah (`Figure 1.` sampai `Figure 5.`, dengan penanda sub-gambar `(a)` dan `(b)` berhuruf kecil).
   * `10 pt Regular` & `10 pt Italic`: Isi daftar pustaka (*References*) berformat IEEE (`Regular` untuk penulis, judul artikel, volume, halaman, tahun, DOI; `Italic` untuk nama jurnal dan judul buku).
6. **Batas dan Realisasi Panjang Naskah:** Terealisasi tepat **6 halaman** cetak PDF A-4 dua kolom (`page 1` s.d. `page 6`, aman di bawah batas maksimal **8 halaman**). Naskah final memuat **5 kelompok *Figure* utama**, **0 tabel**, dan **2.927 kata total** dari seluruh teks tampil:
   * Kepala artikel (*Header*): **38 kata**
   * Bagian *Abstract* & *Keywords*: **177 kata** (`1` kata judul `Abstract` + `165` kata isi abstrak + `11` kata baris `Keywords:`)
   * Bab I (`I. INTRODUCTION`): **566 kata** (`2` kata judul bab + `564` kata isi 5 paragraf / 24 kalimat)
   * Bab II (`II. METHOD`): **357 kata** (`2` kata judul bab + `349` kata isi 4 paragraf / 15 kalimat + `6` kata keterangan `Figure 1`)
   * Bab III (`III. RESULTS AND DISCUSSION`): **831 kata** (`4` kata judul bab + `2` kata subjudul `A. RESULT` + `319` kata isi 3 paragraf `A. RESULT` / 13 kalimat + `43` kata keterangan `Figure 2` sampai `Figure 5` + `2` kata subjudul `B. DISCUSSION` + `461` kata isi 4 paragraf `B. DISCUSSION` / 20 kalimat)
   * Bab IV (`IV. CONCLUSION`): **238 kata** (`2` kata judul bab + `236` kata isi 3 paragraf / 11 kalimat)
   * `ACKNOWLEDGMENT`: **75 kata** (`1` kata judul bagian + `74` kata isi 1 paragraf / 3 kalimat)
   * `REFERENCES`: **645 kata** (`1` kata judul bagian + `644` kata isi 20 referensi `[1]` sampai `[20]`)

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
   `¹22n40014@student.unika.ac.id, ²andre.kurniawan@unika.ac.id, ³erdhi@unika.ac.id`

---

## TAHAP 3: ABSTRAK DAN KATA KUNCI (*ABSTRACT & KEYWORDS*)
Intisari naskah ditulis dalam satu paragraf rata kanan-kiri (*justify*) sepanjang **165 kata** (`8 kalimat`, aman di bawah batas 200 kata; total keseluruhan bagian abstrak dan kata kunci berjumlah **177 kata**), tanpa sitasi dan tanpa penyebutan nama individu:
1. **Judul Abstrak (`12 pt Bold`):** `Abstract`
2. **Alur Isi Abstrak (`12 pt Regular`, 8 Kalimat):**
   * *Kalimat 1 (Konteks Masalah, 21 kata):* Pengelolaan 32 kamar kost yang hanya mengandalkan buku catatan tulis tangan dan pesan teks sering menimbulkan kendala di Asri Boarding House, Tembalang (`Managing 32 boarding house rooms...`).
   * *Kalimat 2 (Dampak Operasional, 24 kata):* Karena belum ada sistem pencatatan terpusat, jadwal pemesanan kamar kerap tumpang tindih, tagihan bulanan kadang terlupa, dan verifikasi bukti transfer bisa memakan waktu berhari-hari.
   * *Kalimat 3 (Solusi Penelitian, 11 kata):* Dalam penelitian ini dibangun sebuah sistem informasi manajemen rumah kost berbasis web.
   * *Kalimat 4 (Metode & Teknologi, 9 kata):* Pengembangan menerapkan proses *Waterfall* dengan Laravel dan MySQL.
   * *Kalimat 5 (Fitur Reservasi & Penguncian, 19 kata):* Pengguna dapat membuat reservasi kamar yang langsung dikunci untuk mencegah pengguna lain melakukan pemesanan ganda.
   * *Kalimat 6 (Integrasi Pembayaran & Notifikasi, 17 kata):* Pembayaran diproses melalui Midtrans dan pengguna diberi notifikasi melalui WhatsApp serta surel untuk menyelesaikan pembayaran.
   * *Kalimat 7 (Hasil Pengujian & Efisiensi, 26 kata):* Setelah menguji 60 skenario uji fungsional, seluruh fitur berjalan lancar dan proses penutupan buku bulanan yang semula memakan waktu 3–4 hari kini hanya berlangsung beberapa detik.
   * *Kalimat 8 (Evaluasi Pengguna, 38 kata):* Pengelola rumah kost menilai sistem sebesar `9.5` dari `10`, sementara lima mahasiswa penghuni memberikan nilai rata-rata `8.0`, dengan catatan bahwa pemesanan kamar dari luar kota dan pembayaran melalui *Virtual Account* menjadi jauh lebih mudah.
3. **Kata Kunci (`12 pt Regular` dengan label `12 pt Bold Italic`, 5 Frasa, 11 kata termasuk label):**  
   *Keywords:* `Asri Boarding House, boarding house management system, Laravel, Midtrans, Waterfall.`

---

## TAHAP 4: BAB I. INTRODUCTION (*PENDAHULUAN*)
Bab pembuka terdiri atas **5 paragraf (24 kalimat, 566 kata termasuk judul bab)** dengan **13 sitasi berurutan `[1]` sampai `[13]`** tanpa pengulangan mundur dan tanpa penyebutan nama individu:

* **Paragraf 1 (7 kalimat, 172 kata, Sitasi `[1]` sampai `[3]`):**
  * *Kalimat 1 (tanpa sitasi):* Setiap tahun ajaran baru, kawasan Tembalang di Semarang selalu ramai oleh mahasiswa luar kota yang mencari rumah kost.
  * *Kalimat 2 (`[1]`):* Masalahnya, cara promosi kost lama masih mengharuskan calon penghuni datang langsung ke lokasi sekadar menanyakan ketersediaan kamar dan harga, padahal situs web pemesanan dapat menjembatani jarak tersebut sejak awal.
  * *Kalimat 3 (tanpa sitasi):* Persoalan serupa terjadi di Asri Boarding House yang memiliki 32 kamar kategori VIP, Deluxe, dan Standard tetapi masih menyimpan pencatatannya di buku besar tulis tangan.
  * *Kalimat 4 (`[2]`):* Apabila dua orang hendak memesan kamar yang sama pada waktu hampir bersamaan, catatan manual yang lambat diperbarui sering menimbulkan pemesanan ganda (*double booking*).
  * *Kalimat 5 (tanpa sitasi):* Penagihan sewa setiap tanggal 10 tiap bulan menimbulkan beban kerja besar bagi penjaga kost.
  * *Kalimat 6 (`[3]`):* Penjaga harus mengirim pesan kepada setiap penyewa satu per satu untuk mengingatkan jadwal bayar, dan terkadang ada penyewa yang terlewat.
  * *Kalimat 7 (tanpa sitasi):* Penjadwalan otomatis pembayaran sewa akan sangat meringankan beban penjaga dan memastikan penyewa membayar tepat waktu.
* **Paragraf 2 (5 kalimat, 116 kata, Sitasi `[4]` sampai `[6]`):**
  * *Kalimat 8 (tanpa sitasi):* Pada akhir bulan terdapat banyak uang sewa yang harus dihitung.
  * *Kalimat 9 (tanpa sitasi):* Selain itu, penjaga merasa kewalahan memeriksa seluruh foto bukti transfer yang harus dikumpulkan dan dimasukkan satu per satu selama 3 hingga 4 hari.
  * *Kalimat 10 (`[4]`):* Penggunaan *payment gateway* untuk menerima pembayaran non-tunai akan menghapus kebutuhan rekap manual yang menyita waktu tersebut sepenuhnya.
  * *Kalimat 11 (`[5]`):* Dengan menghimpun seluruh informasi rumah kost, penyewa, dan transaksi keuangan di satu tempat, manajemen dapat menganalisis dan mengambil keputusan dengan mudah.
  * *Kalimat 12 (`[6]`):* Penyewa juga dapat diberi akses untuk melihat dan memesan kamar tersedia melalui situs web kost layaknya situs *e-commerce* B2C.
* **Paragraf 3 (4 kalimat, 85 kata, Sitasi `[7]` sampai `[9]`):**
  * *Kalimat 13 (tanpa sitasi):* Banyaknya fitur tidak otomatis membuat sebuah situs web mudah digunakan.
  * *Kalimat 14 (`[7]`):* Oleh karena itu, tata letak halaman memakai teks besar-tebal serta warna berbeda untuk menarik perhatian pengguna ke tombol dan ketersediaan kamar.
  * *Kalimat 15 (`[8]`):* Dari sana pengguna dapat melakukan reservasi; *framework* Laravel dipakai agar urusan tampilan, alur sistem, dan data tidak tercampur sekaligus sudah membawa keamanan dasar.
  * *Kalimat 16 (`[9]`):* Melalui proses normalisasi hingga tahap ketiga (3NF), data dibersihkan untuk menghilangkan duplikasi catatan dan transaksi.
* **Paragraf 4 (4 kalimat, 99 kata, Sitasi `[10]` sampai `[13]`):**
  * *Kalimat 17 (`[10]`):* Menghubungkan aplikasi ke Midtrans memungkinkan pengguna membayar lewat *Virtual Account*, meniadakan keharusan anak kost memotret bukti transfer bank lalu mengirimkannya ke penjaga.
  * *Kalimat 18 (`[11]`):* Penjaga tidak perlu lagi melacak jatuh tempo tiap penghuni secara manual karena program di *backend* secara otomatis membuat dan mengirim pemberitahuan keterlambatan.
  * *Kalimat 19 (`[12]`):* Karena mahasiswa lebih cenderung melihat dan membaca pesan di WhatsApp, kanal tersebut dipakai untuk mengirim pengingat pembayaran.
  * *Kalimat 20 (`[13]`):* Salinan tiap tagihan turut dikirimkan via surel kepada penghuni sebagai bukti tambahan.
* **Paragraf 5 (4 kalimat, 92 kata, Tanpa Sitasi):**
  * *Kalimat 21 (tanpa sitasi):* Sudah banyak artikel membahas aplikasi rumah kost dan pembayaran daring.
  * *Kalimat 22 (tanpa sitasi):* Namun sangat sedikit, jika pun ada, yang memadukan penguncian kamar otomatis, aturan denda yang adil, serta komunikasi dua arah secara bersamaan dalam satu studi kasus.
  * *Kalimat 23 (tanpa sitasi):* Oleh sebab itu, tujuan penelitian ini adalah mengembangkan, membuat, dan mengimplementasikan sistem informasi manajemen rumah kost dengan *payment gateway* di Asri Boarding House untuk menggantikan sistem yang ada.
  * *Kalimat 24 (tanpa sitasi):* Dengan sistem baru ini, penjaga dan penghuni tidak perlu lagi mencatat 32 kamar serta menutup buku kas secara manual.

---

## TAHAP 5: BAB II. METHOD (*METODE PENELITIAN*)
Bab kedua disusun dalam **4 paragraf naratif (15 kalimat, 357 kata termasuk judul bab dan keterangan `Figure 1`)** serta **1 bagan alir (`Figure 1`)** tanpa tabel. Urutan rujukan melanjutkan Bab I secara ketat dari **`[14]` sampai `[20]`**:

* **Paragraf 1 (3 kalimat, 77 kata, Sitasi `[14]` sampai `[15]`):**
  * *Kalimat 1 (`[14]`):* Penelitian menerapkan metode *Research and Development* (R&D) di lokasi Asri Boarding House, Jalan Maera Sari Nomor 1, Tembalang, Semarang.
  * *Kalimat 2 (`[15]`):* Untuk mengenali persoalan aktual di lapangan, data utama digali melalui obrolan wawancara tatap muka yang direkam bersama penjaga senior (*senior keeper*) dan lima mahasiswa yang tinggal di sana.
  * *Kalimat 3 (tanpa sitasi):* Data tambahan diambil dari buku kas tulis tangan, daftar harga 32 kamar, nota belanja kost, serta panduan teknis dari Laravel, Midtrans, dan Fonnte.
* **Paragraf 2 & `Figure 1` (3 kalimat, 76 kata teks paragraf + 6 kata keterangan gambar, Sitasi `[16]`):**
  * *Kalimat 4 (`[16]`):* Proses pengembangan aplikasi mengikuti metodologi *Waterfall* dari awal sampai akhir, karena aturan sewa termasuk jatuh tempo tanggal 10 dan kebijakan denda sudah ditetapkan sejak awal.
  * *Kalimat 5 (tanpa sitasi):* Sebagaimana terlihat pada `Figure 1`, pekerjaan dimulai dari pengumpulan kebutuhan, berlanjut ke desain, penulisan kode program, uji integrasi, pemeriksaan kesesuaian (*verification*), hingga tahap penggunaan dan pemeliharaan.
  * *Kalimat 6 (tanpa sitasi):* Satu tahap diselesaikan tuntas sebelum berpindah ke tahap berikutnya agar tidak ada bagian yang terlewat.
  * **`Figure 1` (`Figure 1. WATERFALL SYSTEM DEVELOPMENT MODEL`):**  
    Berkas `images/metode_sdlc_waterfall.png` dengan lebar `width="95%"` (`alt="WATERFALL SYSTEM DEVELOPMENT MODEL"`), menampilkan diagram enam tahapan SDLC *Waterfall* berbahasa Inggris dengan keterangan berhuruf kapital penuh tebal (`6 kata`).
* **Paragraf 3 (6 kalimat, 103 kata, Sitasi `[17]` sampai `[19]`):**
  * *Kalimat 7 (`[17]`):* Basis data relasional digunakan untuk menyimpan seluruh data aplikasi secara aman.
  * *Kalimat 8 (`[18]`):* Dari berbagai pilihan yang tersedia, MySQL paling sesuai dengan kebutuhan sistem.
  * *Kalimat 9 (tanpa sitasi):* MySQL memungkinkan penguncian baris individual di dalam tabel saat sedang disunting.
  * *Kalimat 10 (tanpa sitasi):* Hal ini berarti dua pengguna tidak dapat menyunting baris data yang sama pada waktu bersamaan.
  * *Kalimat 11 (`[19]`):* Sebelum memakai MySQL di lingkungan produksi, *payment gateway* Midtrans diuji pada mode `'sandbox'` untuk memastikan pemrosesan pembayaran berjalan sukses.
  * *Kalimat 12 (tanpa sitasi):* Seluruh jadwal pembuatan tagihan bulanan, pengiriman pengingat WhatsApp Fonnte, dan pengiriman surel diatur agar berjalan otomatis melalui *task scheduler* server.
* **Paragraf 4 (3 kalimat, 93 kata, Sitasi `[20]`):**
  * *Kalimat 13 (`[20]`):* Sebelum penerapan langsung di rumah kost, seluruh menu diuji dari sudut pandang pengguna melalui 60 skenario pengujian *black-box* yang dibagi menjadi enam kelompok, mulai dari halaman *login* hingga fitur otomatis.
  * *Kalimat 14 (tanpa sitasi):* Setelah seluruh pengujian teknis rampung, aplikasi diuji langsung oleh pengelola rumah kost dan lima penghuni di bawah pengawasan, diikuti wawancara informal.
  * *Kalimat 15 (tanpa sitasi):* Dari sesi tersebut peneliti meminta pendapat mereka mengenai antarmuka, kemudahan pembayaran lewat *Virtual Account*, kegunaan kuitansi PDF, serta meminta penilaian kepuasan berskala 1 sampai 10.

---

## TAHAP 6: BAB III. RESULTS AND DISCUSSION (*HASIL DAN PEMBAHASAN*)
Bab ketiga memuat **7 paragraf naratif (33 kalimat, 831 kata termasuk judul bab, sub-bab `A. RESULT` dan `B. DISCUSSION`, serta keterangan gambar)** beserta **4 kelompok gambar inti (`Figure 2` sampai `Figure 5`)**, tanpa sub-judul bernomor, tanpa tabel, dan **bebas sitasi angka sepenuhnya (0 sitasi)**.

### Sub-bab A. RESULT (3 Paragraf, 13 Kalimat, 319 Kata Teks Paragraf + 43 Kata Keterangan `Figure 2` sampai `Figure 5`)
1. **Paragraf 1 & `Figure 2`–`Figure 3` (5 kalimat, 114 kata + keterangan `Figure 2` 9 kata + keterangan `Figure 3` 8 kata):**  
   Struktur basis data utama pada `Figure 2` memuat berbagai tabel yang berkaitan dengan akun, 32 kamar, kontrak penyewa, pesanan, tagihan, dan pembayaran. Tabel kontrak penghuni menyimpan tarif sewa awal tiap kamar sehingga apabila harga sewa kamar naik di kemudian hari, tarif penghuni lama tidak ikut berubah. Alur kerja disajikan pada `Figure 3`, dimulai dari calon penyewa memeriksa kamar kosong, mengisi NIK 16 digit dan nomor orang tua, membayar uang muka (*down payment*), hingga pengecekan berkas fisik saat datang ke kost. Jika dua orang mencoba memesan kamar yang sama bersamaan, penguncian data dan sistem jadwal *check-in* menolak orang kedua memesan kamar tersebut.
   * **Spesifikasi `Figure 2`:** Berkas `images/gambar_4_2_a_erd_modul_inti_en.png` (`width="95%"`, `alt="CORE RESIDENCY AND FINANCIAL ENTITY RELATIONSHIP DIAGRAM"`), keterangan `Figure 2. CORE RESIDENCY AND FINANCIAL ENTITY RELATIONSHIP DIAGRAM` (`9 kata`).
   * **Spesifikasi `Figure 3`:** Berkas `images/gambar_4_6_flowchart_sistem_en.png` (`width="95%"`, `alt="ROOM RESERVATION AND TRANSACTION PLACEMENT FLOWCHART"`), keterangan `Figure 3. ROOM RESERVATION AND TRANSACTION PLACEMENT FLOWCHART` (`8 kata`).
2. **Paragraf 2 & `Figure 4` (4 kalimat, 99 kata + keterangan `Figure 4` 12 kata):**  
   Halaman beranda memakai teks besar dan tebal untuk menampilkan biaya sewa masing-masing dari 32 kamar. Calon penyewa dapat menggunakan situs web untuk menghitung total biaya sewa serta berkomunikasi dengan pemilik lewat fitur *guest chat*. Mengacu pada `Figure 4`, calon penyewa menyelesaikan 5 langkah reservasi dan membayar uang muka 30% atau pelunasan penuh menggunakan Midtrans *Virtual Account*. Begitu pembayaran diterima, sistem otomatis mengunci kamar, mengirimkan informasi reservasi ke WhatsApp, dan mengirim kuitansi berukuran A5 melalui surel ke penyewa.
   * **Spesifikasi `Figure 4` (2 gambar bertumpuk vertikal):**  
     `(a)` `images/gambar_4_21_pembayaran_5_tahap_reservasi_en.png` (`width="95%"`, `alt="FIVE STEP RESERVATION"`) dan `(b)` `images/gambar_4_22_payment_gateway_midtrans.png` (`width="75%"`, `alt="MIDTRANS VIRTUAL ACCOUNT"`), keterangan `Figure 4. BOOKING WORKFLOW: (a) FIVE STEP RESERVATION (b) MIDTRANS VIRTUAL ACCOUNT` (`12 kata`).
3. **Paragraf 3 & `Figure 5` (4 kalimat, 106 kata + keterangan `Figure 5` 14 kata):**  
   Untuk pekerjaan harian penjaga kost, `Figure 5` menampilkan halaman admin bertema gelap (*dark theme*) yang langsung memperlihatkan jumlah kamar terisi, catatan belanja rutin, hingga laporan laba bersih yang dapat diunduh ke format PDF atau Excel. Di balik layar, *cron job* secara otomatis menerbitkan tagihan setiap tanggal 1 pukul `00:05 WIB`, memberi kelonggaran lewat tanggal 10, dan hanya mengenakan denda tetap 5% satu kali bila belum lunas saat pergantian bulan. Dari 60 skenario pengujian *black-box*, seluruhnya lulus 100% tanpa galat transaksi. Saat diuji langsung bersama pengguna, pengelola kost memberi skor kepuasan `9.5` dari `10`, sementara lima mahasiswa penghuni memberi rata-rata skor `8.0` dari `10`.
   * **Spesifikasi `Figure 5` (2 gambar bertumpuk vertikal):**  
     `(a)` `images/gambar_4_26_dashboard_admin_en.png` (`width="95%"`, `alt="LIVE EXECUTIVE DASHBOARD"`) dan `(b)` `images/gambar_4_33_manajemen_laporan_pemasukan_en.png` (`width="95%"`, `alt="FINANCIAL RECONCILIATION AND EXPORT MODULE"`), keterangan `Figure 5. ADMINISTRATOR PORTAL: (a) LIVE EXECUTIVE DASHBOARD; (b) FINANCIAL RECONCILIATION AND EXPORT MODULE` (`14 kata`).

### Sub-bab B. DISCUSSION (4 Paragraf, 20 Kalimat, 461 Kata Teks Paragraf)
* **Paragraf 1 (Kecepatan Rekap Bulanan & Aturan Karantina Kamar, 4 kalimat, 127 kata):**  
  Perubahan paling terasa di Asri Boarding House adalah kecepatan penyusunan laporan akhir bulan. Pengelola kost yang telah memakai buku catatan selama 20 tahun menuturkan bahwa biasanya dibutuhkan tiga sampai empat hari untuk mengumpulkan kuitansi dari laci dan menghitungnya dengan kalkulator, tetapi kini cukup sekali klik dan laporan tersusun instan dalam hitungan detik tanpa selisih kas. Sistem penguncian kamar dan aturan karantina setelah penghuni pindah juga sangat membantu di lapangan: kamar yang baru kosong tetap dikunci dengan status kunci merah (*red lock*) sampai benar-benar bersih agar calon penyewa tidak mendapati kamar masih kotor.
* **Paragraf 2 (Kenyamanan Dark Mode Penjaga & Penghapusan Foto Bukti Transfer, 5 kalimat, 130 kata):**  
  Dari sisi pengguna, ukuran huruf besar dan *dark mode* pada halaman admin membuat mata penjaga senior tidak cepat lelah saat menatap laptop dalam waktu lama sehingga ia langsung memberi skor `9.5`. Di antara lima mahasiswa penghuni, perubahan yang paling disukai adalah tidak perlu lagi memotret bukti transfer bank untuk menunjukkan pembayaran. Seorang penghuni berbagi pengalaman pernah dituduh belum membayar sewa di kost sebelumnya karena pemilik lupa mencatat di buku hingga merugikan reputasinya; kini semua transaksi masuk ke sistem dan kuitansi berukuran A5 langsung dikirim lewat surel untuk ditunjukkan kepada orang tua.
* **Paragraf 3 (Variasi Skor 7,0–9,0 & Keterbacaan Daftar Tarif, 6 kalimat, 95 kata):**  
  Skor penghuni tidak seragam, melainkan berada pada rentang `7.0` hingga `9.0` dengan rata-rata `8.0`. Skor tertinggi diberikan oleh penghuni yang sebelumnya harus pergi ke lokasi lain demi menggunakan ATM untuk urusan pengiriman uang dan bukti ke keluarga, sedangkan skor terendah berasal dari penghuni yang menginginkan lebih banyak opsi pembayaran. Para penghuni juga mengapresiasi tampilan daftar tarif kamar berhuruf tebal dan besar sehingga mereka tidak perlu menanyakan tarif satu per satu kepada penjaga.
* **Paragraf 4 (Usulan Pengembangan dari Penghuni, 5 kalimat, 109 kata):**  
  Meskipun aspek utama sistem berjalan baik, penghuni menyampaikan beberapa masukan untuk penyempurnaan. Dua penghuni secara khusus meminta metode pembayaran tambahan selain BCA Virtual Account — seperti QRIS atau dompet digital (*digital wallets*) lain — karena tidak semua mahasiswa memiliki rekening BCA. Saran lainnya mencakup penambahan pengingat WhatsApp H-3 sebelum tanggal 10 yang dilengkapi tautan langsung menuju situs pembayaran di dalam pesan WhatsApp, serta satu penghuni mengusulkan panduan singkat (*how-to guide*) yang sederhana guna membantu pengguna saat pertama kali masuk ke sistem.

---

## TAHAP 7: BAB IV. CONCLUSION (*KESIMPULAN*)
Bab keempat terdiri atas **3 paragraf kesimpulan (11 kalimat, 238 kata termasuk judul bab)** tanpa daftar bernomor dan tanpa sitasi:

1. **Paragraf 1 (Implementasi Sistem & Fitur Utama, 4 kalimat, 82 kata):** Sistem informasi manajemen rumah kost terintegrasi *payment gateway* telah rampung dan kini digunakan untuk mengelola 32 kamar di Asri Boarding House Tembalang menggantikan pencatatan manual di buku besar. Dengan Laravel dan basis data MySQL, sistem mendukung penguncian/pembukaan kamar, pembayaran melalui Midtrans, pembuatan dan pengiriman tagihan via *cron job*, serta notifikasi WhatsApp dan surel untuk setiap pembaruan.
2. **Paragraf 2 (Hasil Pengujian & Kepuasan Pengguna, 4 kalimat, 71 kata):** Pada 60 pengujian *black-box*, 100% fungsionalitas yang diharapkan tercapai dan berjalan sesuai rancangan. Dalam pemakaian nyata, penutupan buku akhir bulan hanya memakan waktu beberapa detik dibandingkan beberapa hari sebelumnya; penjaga kost memberi skor kepuasan `9.5` dari `10` dan rata-rata 5 penghuni memberi skor kepuasan `8` dari `10`.
3. **Paragraf 3 (Saran Perbaikan & Pengembangan Jangka Panjang, 3 kalimat, 83 kata):** Usulan pengembangan meliputi integrasi QRIS dan dompet digital lain, penambahan pengingat WhatsApp H-3 disertai tautan halaman pembayaran, penyediaan tutorial singkat cara memesan kamar saat pengguna pertama kali memakai aplikasi di ponsel, serta perluasan fitur jangka panjang untuk mengotomatisasi pengelolaan rumah kost lebih jauh.

---

## TAHAP 8: ACKNOWLEDGMENT (*UCAPAN TERIMA KASIH*)
Bagian ini diletakkan setelah kesimpulan dengan **judul tanpa nomor bab (*unnumbered heading*)** dalam **1 paragraf (3 kalimat aktif bersudut pandang orang pertama tunggal `I would like to thank...`, 75 kata termasuk judul bagian; 74 kata isi paragraf)**:
* Penulis mengucapkan terima kasih kepada Program Studi Sistem Informasi, Fakultas Ilmu Komputer, Universitas Katolik Soegijapranata atas sarana pelaksanaan penelitian. Ucapan terima kasih juga disampaikan kepada para dosen pembimbing atas bantuan mulai dari perancangan awal hingga pengujian akhir. Terakhir, terima kasih disampaikan kepada pihak manajemen, penjaga kost, dan mahasiswa penghuni Asri Boarding House Tembalang yang telah meluangkan waktu untuk diwawancarai serta menguji aplikasi.

---

## TAHAP 9: REFERENCES (*DAFTAR PUSTAKA*)
Ditempatkan di bagian paling akhir dengan **judul tanpa nomor bab (*unnumbered heading*)**, diformat dalam ukuran `10 pt Regular` dan `10 pt Italic` berstandar IEEE (**645 kata termasuk judul bagian; 644 kata isi daftar pustaka**). Memuat **20 referensi terurut `[1]` sampai `[20]`** yang masing-masing muncul tepat satu kali secara berurutan di Bab I (`[1]` sampai `[13]`) dan Bab II (`[14]` sampai `[20]`):

1. **`[1]` A. Cornellya & H. Afriyadi (2025):** *PESHUM J. Pendidikan, Sos. dan Hum.*, perancangan sistem informasi pemesanan pada Kost Tya berbasis web menggunakan *framework* Laravel (dirujuk pada Bab I Paragraf 1 Kalimat 2).
2. **`[2]` C. Nizar (2021):** *J. Sist. Inf. dan Sains Teknol.*, rancang bangun sistem informasi sewa rumah kost (E-Kost) berbasis *website* (dirujuk pada Bab I Paragraf 1 Kalimat 4).
3. **`[3]` E. J. Malaikosa & P. Mokola (2024):** *JSiI (Jurnal Sist. Informasi)*, sistem informasi monitoring rumah kos dan pembayarannya berbasis web menggunakan metode *Rapid Application Development* (dirujuk pada Bab I Paragraf 1 Kalimat 6).
4. **`[4]` R. Sutisna & F. Aziz (2025):** *REMIK Ris. dan E-Jurnal Manaj. Inform. Komput.*, perancangan sistem penyewaan alat *event* berbasis *website* menggunakan Midtrans sebagai integrasi *payment gateway* pada PT. Bangbewe Production (dirujuk pada Bab I Paragraf 2 Kalimat 10).
5. **`[5]` A. Syahputra, R. Wiranti, & W. Astita (2022):** *J. Manaj. Sist. Inf.*, peran Sistem Informasi Manajemen organisasi dalam pengambilan keputusan (dirujuk pada Bab I Paragraf 2 Kalimat 11).
6. **`[6]` I. A. Nurhasanah, M. Brilliant, K. Reni, & A. Mulyanto (2022):** *J. Nas. Pendidik. Tek. Inform. JANAPATI*, analisis perancangan *E-Business* B2C (*Business to Consumer*) sebagai upaya digitalisasi pengembangan UMKM di Kabupaten Pesawaran (dirujuk pada Bab I Paragraf 2 Kalimat 12).
7. **`[7]` A. R. Setiawan, M. Asfi, A. Sevtiana, S. Pranata, & W. E. Septian (2023):** *J. Teknol. Terpadu*, penerapan *design system* pada perancangan antarmuka perangkat lunak sistem akses digital (dirujuk pada Bab I Paragraf 3 Kalimat 14).
8. **`[8]` L. Rahmawati & Sumarsono (2024):** *J. Teknol. dan Sist. Inf. Bisnis*, desain pengembangan *website* dengan arsitektur *Model View Controller* pada *framework* Laravel (dirujuk pada Bab I Paragraf 3 Kalimat 15).
9. **`[9]` D. F. M. Dina (2024):** *Comput. Insight J. Comput. Sci.*, normalisasi basis data pada rancangan sistem penyewaan buku berbayar (dirujuk pada Bab I Paragraf 3 Kalimat 16).
10. **`[10]` M. Nurhayati & R. Setiawan (2024):** *J. Algoritm.*, implementasi *payment gateway* Midtrans pada aplikasi toko emas berbasis web (dirujuk pada Bab I Paragraf 4 Kalimat 17).
11. **`[11]` A. Wibowo, A. Fathimah, D. Waskito, & R. A. Aprilianto (2025):** *Sainteknol J. Sains dan Teknol.*, implementasi *cron job* untuk pemrosesan dan transfer data otomatis di infrastruktur *cloud* (dirujuk pada Bab I Paragraf 4 Kalimat 18).
12. **`[12]` I. M. B. Waton, A. N. Weking, & B. Deta (2025):** *J. Tek. Mesin, Elektro dan Ilmu Komput.*, penerapan Api Whatsapp Fonnte untuk sistem pengingat jadwal bimbingan tugas akhir mahasiswa berbasis web (dirujuk pada Bab I Paragraf 4 Kalimat 19).
13. **`[13]` M. A. Syahputra & R. A. Putri (2025):** *Decod. J. Pendidik. Teknol. Inf.*, sistem informasi monitoring pembelajaran berbasis web dengan fitur notifikasi *email* (dirujuk pada Bab I Paragraf 4 Kalimat 20).
14. **`[14]` M. W. Mauludy & Fathahillah (2025):** *J. Informatics Manag. Inf. Technol.*, pengembangan sistem informasi pengarsipan *file* menggunakan metode *Research and Development* (R&D) (dirujuk pada Bab II Paragraf 1 Kalimat 1).
15. **`[15]` Sugiyono (2022):** Buku *Metode Penelitian Kuantitatif, Kualitatif, dan R&D* (Bandung: Alfabeta) (dirujuk pada Bab II Paragraf 1 Kalimat 2).
16. **`[16]` E. Rahmi, E. Yumami, & N. Hidayasari (2023):** *REMIK Ris. dan E-Jurnal Manaj. Inform. Komput.*, kajian *Systematic Literature Review* atas metode pengembangan sistem informasi berbasis *website* (dirujuk pada Bab II Paragraf 2 Kalimat 4).
17. **`[17]` Y. Adisa & M. I. P. Nasution (2023):** *MASIP J. Manaj. Adm. Bisnis dan Publik Terap.*, konsep dan peran sistem manajemen basis data relasional pada Sistem Informasi Manajemen (dirujuk pada Bab II Paragraf 3 Kalimat 7).
18. **`[18]` J. V Dachi & J. Suhada (2025):** *Router J. Tek. Inform. dan Ter.*, implementasi basis data sederhana menggunakan MySQL/PostgreSQL (dirujuk pada Bab II Paragraf 3 Kalimat 8).
19. **`[19]` R. C. Buwono, R. Kartadie, & M. K. Ramadhan (2024):** *INFOTECH J. Inform. dan Teknol.*, perancangan dan implementasi sistem *payment gateway* MIDTRANS untuk UMKM Batik Lurik (dirujuk pada Bab II Paragraf 3 Kalimat 11).
20. **`[20]` J. K. Aditya & A. T. Hidayat (2025):** *JUSIM (Jurnal Sist. Inf. Musirawas)*, sistem informasi manajemen kos berbasis web menggunakan metode *Blackbox* pada studi kasus Kos Putri Humba (dirujuk pada Bab II Paragraf 4 Kalimat 13).
