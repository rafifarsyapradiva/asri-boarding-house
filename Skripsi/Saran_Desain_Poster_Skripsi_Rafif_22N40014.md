# Panduan desain dan naskah siap pakai poster skripsi (A1)
## Tata letak dua kolom kartu modern dengan flowchart alur kerja dan tiga layar antarmuka

Judul Karya Ilmiah: Sistem Informasi Manajemen Kost Terintegrasi Payment Gateway pada Asri Boarding House  
Peneliti: Rafif Arsya Pradiva (`22.N4.0014`)  
Dosen Pembimbing: Ir. Andre Kurniawan Pamudji, S.Kom., M.Ling. & Erdhi Widyarto Nugroho, S.T., M.T.  
Program Studi: Sistem Informasi, Fakultas Ilmu Komputer, Universitas Katolik Soegijapranata Semarang  
Lokasi dan Fungsi Pajang: Lingkungan Fakultas Ilmu Komputer dan Program Studi Sistem Informasi (*E-Commerce*), dirancang untuk waktu baca 1 sampai 2 menit dari jarak berdiri 1,5 sampai 2 meter  
Pembaca Sasaran: Mahasiswa dalam maupun luar kampus (baik mahasiswa lintas fakultas yang awam istilah teknis IT maupun mahasiswa Fakultas Ilmu Komputer dan Sistem Informasi *E-Commerce*), dosen umum lintas bidang, dosen pembimbing, serta dosen penguji  
Ukuran Cetak Resmi: Kertas A1 potret (`594 x 841 mm`), 300 DPI (`7016 x 9933 px`), CMYK  
Tautan Demo Aplikasi: [https://asriboardinghouse.weatso.id/](https://asriboardinghouse.weatso.id/) *(referensi portofolio)*  
Sumber Acuan: `Skripsi/skripsi_v2_Rafif_Arsya_Pradiva_22.N4.0014.md` dan `Skripsi/journal_inggris_Rafif_Arsya_Pradiva_22.N4.0014.md`

## 1. Evaluasi poster saat ini dan perbaikan yang dibutuhkan

Draf poster Anda saat ini (`723 x 1024 px`) sudah memuat naskah ringkas 15 kalimat (267 kata, 42 baris) pada lima kartu. Namun, arahan terbaru dosen pembimbing meminta dua perombakan substansi: paragraf `LATAR BELAKANG` (3 kalimat, 53 kata, 10 baris) perlu dipadatkan lagi agar cepat terbaca dari jarak 1,5 sampai 2 meter, sedangkan kartu `METODE PENELITIAN` beserta diagram *Waterfall* dihapus dan diganti dengan pembahasan alur kerja sistem berbasis flowchart Subbab 4.1.4. Dari sisi tata letak kanvas, lebar kedua kolom pada draf masih timpang (`242 mm` kiri berbanding `316 mm` kanan), teks bodi masih tebal rata kiri-kanan (*Justify*), tiga tangkapan layar antarmuka di kanan masih memuat bilah hitam Chrome di bagian atas, serta tepi bawah kartu kanan (`Y = 830 mm`) menggantung lebih rendah daripada kartu kiri (`Y = 811 mm`).

| Unsur Poster | Kondisi pada Draf Saat Ini | Target Perbaikan (A1 `594 x 841 mm`) |
| :--- | :--- | :--- |
| Kepadatan `LATAR BELAKANG` dan total naskah | `LATAR BELAKANG` masih berisi 3 kalimat (53 kata) yang memakan 10 baris pada kolom sempit; total keseluruhan poster mencapai 15 kalimat (267 kata, 42 baris). | `LATAR BELAKANG` dipangkas menjadi 2 kalimat padat (32 kata, 4 sampai 5 baris) yang mempertahankan keempat masalah inti; total seluruh poster turun menjadi 14 kalimat (245 kata). |
| Fokus kartu kiri bawah | Masih memakai tajuk `METODE PENELITIAN` (3 kalimat, 47 kata) yang mengulas wawancara, observasi, telaah buku kas, serta `Gambar 1 Metode Waterfall`. | Diganti menjadi `ALUR KERJA SISTEM` (3 kalimat, 50 kata) mengacu Subbab 4.1.4 dan `Gambar 1 Flowchart alur kerja sistem` tanpa mengulang isi `HASIL DAN PEMBAHASAN`. |
| Lebar kolom dan keseimbangan bawah | Kolom kiri hanya `242 mm` (`41%`) dan kolom kanan `316 mm` (`53%`) dengan celah tengah `7,4 mm`; kartu kiri berhenti di `Y = 811 mm`, sedangkan `KESIMPULAN` turun ke `Y = 830 mm` (`11 mm` dari pinggir kertas). | Dua kolom disamakan `265 mm` kiri dan `265 mm` kanan (*gutter* `20 mm`) dengan total tinggi seragam `699 mm` sehingga tepi bawah keduanya sejajar pada `Y = 819 mm`. |
| Tipografi dan perataan | Judul utama memakai font membulat bergaya spidol kasual, tajuk subjudul berukuran sempit, dan paragraf isi dicetak tebal (*Bold/SemiBold*) rata kiri-kanan (*Justify*) yang menyisakan celah antarkata renggang. | Satu keluarga *Sans-Serif* geometris (*Plus Jakarta Sans*, *Poppins*, *Montserrat*, atau *Canva Sans*); teks isi berbobot Regular (`400`), ukuran `22 pt`, *line-height* `1,48`, rata kiri (*Left Align*). |
| Margin, celah, dan *padding* | Margin kiri-kanan kanvas tipis (`14` sampai `15 mm`), celah vertikal antarkartu belum seragam (`8` sampai `16 mm`), dan sisi kiri-kanan `Gambar 1` nyaris menempel ke garis tepi kartu. | Margin aman `22 mm` di keempat sisi, *gutter* tengah `20 mm`, jarak antarkartu seragam `24 mm`, *padding* kartu `14 mm`, dan celah antarlayar UI kanan `18 mm`. |
| Header dan keempat gambar | Sudut kiri atas masih memakai ikon huruf "S", nama ditulis kapital bertanda hubung (`RAFIF ARSYA PRADIVA - 22.N4.0014`) tanpa baris afiliasi, garis pembatas menembus tepi kertas, dan `Gambar 2` sampai `Gambar 4` masih menyertakan bilah hitam Chrome tanpa bingkai. | Pasang `ikon_asri_poster.svg` di kiri, baris `Rafif Arsya Pradiva | 22.N4.0014` dan afiliasi kampus di tengah, garis pembatas selebar `550 mm`, serta empat gambar bersih berbingkai `1 pt` (`#CBD5E1`) dari folder `Skripsi/images/poster/`. |

## 2. Ukuran, grid presisi A1 (`594 x 841 mm`), warna, dan tipografi

### 2.1 Parameter fisik dan alokasi tinggi milimeter
- Ukuran kanvas cetak: kertas A1 potret (`594 x 841 mm`), rasio `1 : 1,414` (dapat diskalakan proporsional ke A2 `420 x 594 mm` atau A3 `297 x 420 mm` bila diperlukan).
- Resolusi dan warna cetak: 300 DPI (`7016 x 9933 px`), profil warna CMYK.
- Batas aman cetak (*safe margin*): `22 mm` di keempat sisi kanvas, membentuk area aktif `550 x 797 mm` yang dimulai dari `Y = 22 mm` dan berakhir tepat pada `Y = 819 mm`.
- Area header (`86 mm` ditambah celah bawah `12 mm`, total `98 mm` hingga `Y = 120 mm`):
  - Sisi kiri (`54 x 54 mm`): `ikon_asri_poster.svg`.
  - Tengah (`420 mm`): judul tiga baris kapital, baris nama beserta NIM, dan satu baris afiliasi program studi serta universitas.
  - Sisi kanan (`54 x 54 mm`): `logo_unika.png`.
  - Garis pembatas bawah header: garis horizontal `1,5 pt` (`#38BDF8`) tepat selebar area aktif `550 mm`.
- Area bodi dua kolom simetris (tinggi `699 mm`, dari `Y = 120 mm` sampai `Y = 819 mm`):
  - Lebar Kolom Kiri `265 mm`, celah tengah (*gutter*) `20 mm`, dan lebar Kolom Kanan `265 mm` (total lebar `550 mm`).
  - *Padding* kiri dan kanan di dalam kartu sebesar `14 mm`, menyisakan ruang bersih teks dan bagan penuh selebar `237 mm`.
  - Karena `LATAR BELAKANG` kini jauh lebih ringkas (32 kata), tinggi kartunya turun dari `150 mm` ke `112 mm` sehingga kartu `ALUR KERJA SISTEM` di bawahnya mendapat ruang vertikal `393 mm` untuk menampung flowchart dua tahap berukuran `237 x 199 mm` secara proporsional.

| Kolom Kiri (`265 mm`) | Alokasi Tinggi | Kolom Kanan (`265 mm`) | Alokasi Tinggi |
| :--- | :---: | :--- | :---: |
| Kartu `ABSTRAK` (3 kalimat, 50 kata) | `146 mm` | Kartu `HASIL DAN PEMBAHASAN` (3 kalimat, 62 kata + 3 layar UI) | `541 mm` |
| Celah antarkartu | `24 mm` | &emsp;Judul, *padding* atas, dan teks paragraf | *(`133 mm`)* |
| Kartu `LATAR BELAKANG` (2 kalimat, 32 kata) | `112 mm` | &emsp;Celah teks ke `Gambar 2` | *(`18 mm`)* |
| Celah antarkartu | `24 mm` | &emsp;`Gambar 2` (`216 x 94 mm`, rata tengah) + keterangan (`11 mm`) | *(`105 mm`)* |
| Kartu `ALUR KERJA SISTEM` (3 kalimat, 50 kata + 1 flowchart) | `393 mm` | &emsp;Celah ke `Gambar 3` | *(`18 mm`)* |
| &emsp;Judul, *padding* atas, dan teks paragraf | *(`122 mm`)* | &emsp;`Gambar 3` (`216 x 100 mm`, rata tengah) + keterangan (`11 mm`) | *(`111 mm`)* |
| &emsp;Celah teks ke `Gambar 1` | *(`26 mm`)* | &emsp;Celah ke `Gambar 4` | *(`18 mm`)* |
| &emsp;`Gambar 1` (`237 x 199 mm`, lebar penuh) + keterangan (`14 mm`) | *(`213 mm`)* | &emsp;`Gambar 4` (`216 x 97 mm`, rata tengah) + keterangan (`11 mm`) | *(`108 mm`)* |
| &emsp;*Padding* bawah kartu | *(`32 mm`)* | &emsp;*Padding* bawah kartu | *(`30 mm`)* |
| | | Celah antarkartu | `24 mm` |
| | | Kartu `KESIMPULAN` (3 kalimat, 51 kata) | `134 mm` |
| **Total Tinggi Kolom Kiri** | **`699 mm`** | **Total Tinggi Kolom Kanan** | **`699 mm`** |

### 2.2 Palet warna kartu modern
| Peran Elemen | Kode HEX | Karakter Visual | Penempatan pada Poster |
| :--- | :---: | :--- | :--- |
| Canvas Base | `#F4FAFE` | Putih kebiruan muda | Latar dasar kanvas di belakang kelima kartu supaya batas tiap kotak tampak tegas. |
| Card Surface | `#FFFFFF` | Putih bersih | Permukaan kelima kartu subjudul demi kontras baca huruf dan bagan saat dicetak. |
| Card Border | `#93C5FD` | Biru langit muda | Garis tepi `1,5 pt` bersudut tumpul (`border-radius 8 mm`) di sekeliling tiap kartu. |
| Heading Accent | `#0369A1` | Biru akademik tegas | Tajuk lima subjudul (`ABSTRAK` sampai `KESIMPULAN`). |
| Header Divider | `#38BDF8` | Biru cerah tipis | Garis pemisah horizontal `1,5 pt` selebar `550 mm` di antara header dan area kolom. |
| Primary Text | `#1E293B` | Hitam arang | Judul utama poster, nama penulis, dan seluruh paragraf isi kartu. |
| Secondary Text | `#475569` | Abu-abu gelap | Baris afiliasi di header serta teks keterangan `Gambar 1` sampai `Gambar 4`. |
| Image Frame | `#CBD5E1` | Abu-abu tipis | Garis tepi `1 pt` pada keempat gambar agar latar putih diagram dan antarmuka terpisah dari permukaan kartu. |

### 2.3 Hierarki tipografi (skala cetak A1)
Gunakan satu keluarga huruf *Sans-Serif* geometris (*Plus Jakarta Sans*, *Poppins*, *Montserrat*, atau *Canva Sans*) di seluruh kanvas untuk menggantikan huruf membulat pada draf sebelumnya:
- Judul utama poster: `44` sampai `46 pt`, *Bold* (`700`), kapital seluruhnya, rata tengah, *line-height* `1,15`, warna `#0F172A`.
- Nama penulis dan NIM: `24` sampai `26 pt`, *SemiBold* (`600`), *Title Case*, rata tengah (`Rafif Arsya Pradiva | 22.N4.0014`).
- Baris afiliasi prodi dan kampus: `15 pt`, Regular (`400`), rata tengah, warna `#475569`.
- Tajuk lima subjudul (`ABSTRAK`, `LATAR BELAKANG`, `ALUR KERJA SISTEM`, `HASIL DAN PEMBAHASAN`, `KESIMPULAN`): `25` sampai `26 pt`, *Bold* (`700`), kapital seluruhnya, rata tengah, warna `#0369A1`, jarak bawah `7 mm`.
- Paragraf isi: `22 pt`, Regular (`400`), warna `#1E293B`, *line-height* `1,48`, rata kiri (*Left Align*) supaya jarak antarkata selalu rapat merata saat dipindai dari jarak 1,5 sampai 2 meter.
- Keterangan gambar (`Gambar 1` sampai `Gambar 4`): `15 pt`, *Medium* (`500`), rata tengah berjarak `3 mm` di bawah bingkai tiap gambar, warna `#334155`.

## 3. Cetak biru wireframe (kanvas A1 `594 x 841 mm`)

```text
+----------------------------------------------------------------------------------+
| [IKON ASRI]        SISTEM INFORMASI MANAJEMEN KOST               [LOGO UNIKA]    |
| (54 x 54 mm)        TERINTEGRASI PAYMENT GATEWAY                 (54 x 54 mm)    |
|                      PADA ASRI BOARDING HOUSE                                    |
|                    Rafif Arsya Pradiva | 22.N4.0014                              |
|    Sistem Informasi, Fakultas Ilmu Komputer, Universitas Katolik Soegijapranata  |
|----------------------------------------------------------------------------------|
|  +------------------------------------+  +------------------------------------+  |
|  |              ABSTRAK               |  |       HASIL DAN PEMBAHASAN         |  |
|  |  1 paragraf (3 kalimat, 50 kata):  |  |  1 paragraf (3 kalimat, 62 kata):  |  |
|  |  pesanan ganda 32 kamar; aplikasi  |  |  dasbor kas detik (Gambar 2);      |  |
|  |  Laravel, MySQL, Midtrans, PDF;    |  |  UI 5 tahap, DP 30%, PDF (Gbr 3);  |  |
|  |  60 uji 100%, skor 9,5 dan 8,0.    |  |  tagihan tgl 1 & denda 5% (Gbr 4). |  |
|  +------------------------------------+  |                                    |  |
|                                          |  +------------------------------+  |  |
|  +------------------------------------+  |  |  Gambar 2 (Dasbor & Kas)     |  |  |
|  |          LATAR BELAKANG            |  |  |  Bingkai 1 pt (216 x 94 mm)  |  |  |
|  |  1 paragraf (2 kalimat, 32 kata):  |  |  +------------------------------+  |  |
|  |  buku tulis & WA 32 kamar bentrok, |  |  Gambar 2 Tampilan dasbor pengelola|  |
|  |  sulit cek luar kota; tgl 10 denda |  |           dan laporan kas          |  |
|  |  5% luput, rekap kas 3-4 hari.     |  |                                    |  |
|  +------------------------------------+  |  +------------------------------+  |  |
|                                          |  |  Gambar 3 (Alur 5 Tahap)     |  |  |
|  +------------------------------------+  |  |  Bingkai 1 pt (216 x 100 mm) |  |  |
|  |         ALUR KERJA SISTEM          |  |  +------------------------------+  |  |
|  |  1 paragraf (3 kalimat, 50 kata):  |  |  Gambar 3 Tampilan alur pemesanan  |  |
|  |  alur 2 tahap (Gambar 1) dari cek  |  |         kamar lima tahap           |  |
|  |  unit & unggah ID, validasi Snap   |  |                                    |  |
|  |  Midtrans + WA, hingga kunci fisik.|  |  +------------------------------+  |  |
|  |                                    |  |  |  Gambar 4 (Halaman Tagihan)  |  |  |
|  |  +------------------------------+  |  |  |  Bingkai 1 pt (216 x 97 mm)  |  |  |
|  |  |                              |  |  |  +------------------------------+  |  |
|  |  |  Gambar 1 (Flowchart Sistem) |  |  |  Gambar 4 Tampilan halaman tagihan |  |
|  |  |  Bingkai 1 pt (237 x 199 mm) |  |  |         bulanan penghuni           |  |
|  |  |                              |  |  +------------------------------------+  |
|  |  |                              |  |                                          |
|  |  +------------------------------+  |  +------------------------------------+  |
|  |     Gambar 1 Flowchart alur        |  |            KESIMPULAN              |  |
|  |            kerja sistem            |  |  1 paragraf (3 kalimat, 51 kata):  |  |
|  |                                    |  |  32 kamar bebas bentrok, kas detik;|  |
|  |                                    |  |  skor 9,5 dan 8,0, 60 uji 100%;    |  |
|  +------------------------------------+  |  empat arah pengembangan lanjut.   |  |
|                                          +------------------------------------+  |
+----------------------------------------------------------------------------------+
```

## 4. Naskah siap pakai poster (salin langsung ke Canva atau Figma)

Seluruh naskah di bawah berjumlah 14 kalimat (245 kata) dan merujuk berurutan ke `Gambar 1` sampai `Gambar 4`. Agar tidak terjadi tumpang tindih isi, kartu `ALUR KERJA SISTEM` di kolom kiri khusus menguraikan logika keputusan dua tahap dari pengecekan kamar daring hingga serah terima kunci fisik di lokasi (Subbab 4.1.4), sedangkan kartu `HASIL DAN PEMBAHASAN` di kolom kanan membedah wujud tiga portal antarmuka untuk rekap kas pengelola, simulasi tarif beserta penerbitan kuitansi PDF, dan penjadwalan tagihan bulanan penghuni (Subbab 4.2).

### Bagian header (atas, rata tengah)

Judul utama (tiga baris kapital):
```text
SISTEM INFORMASI MANAJEMEN KOST
TERINTEGRASI PAYMENT GATEWAY
PADA ASRI BOARDING HOUSE
```

Nama dan NIM penulis:
```text
Rafif Arsya Pradiva | 22.N4.0014
```

Baris afiliasi (kecil di bawah nama):
```text
Sistem Informasi, Fakultas Ilmu Komputer, Universitas Katolik Soegijapranata
```

### Kolom kiri

#### `ABSTRAK`
> Pencatatan manual 32 kamar di Asri Boarding House kerap memicu pesanan ganda, sehingga penelitian ini membangun aplikasi web Laravel dan MySQL terintegrasi *payment gateway* Midtrans yang mengotomasi sewa kamar hingga penerbitan kuitansi PDF. Seluruh 60 skenario *Black Box* lulus 100%. Pengelola memberi skor 9,5/10 dan 5 penghuni memberi rata-rata 8,0/10.

#### `LATAR BELAKANG`
> Catatan manual 32 kamar di buku tulis dan WhatsApp memicu bentrok pesanan serta menyulitkan cek unit kosong luar kota. Jatuh tempo tanggal 10 berdenda 5% kerap luput; rekap kas menyita 3-4 hari.

#### `ALUR KERJA SISTEM`
> Alur dua tahap pada Gambar 1 memandu pemohon mengecek kamar kosong lalu mengunggah identitas diri. Seusai memilih durasi sewa, transaksi Midtrans Snap yang gagal kembali ke pilihan kanal bayar, sedangkan pembayaran valid langsung mengunci unit dan mengirim bukti reservasi via WhatsApp. Pengelola lalu memvalidasi berkas fisik dan menyerahkan kunci kamar.

Penempatan visual Kolom Kiri (lebar penuh ruang dalam kartu di bawah paragraf `ALUR KERJA SISTEM`):
1. Bagan alir sistem (`237 x 199 mm`, rata tengah, bingkai `1 pt #CBD5E1`): pasang `Skripsi/images/poster/gambar_1_flowchart_sistem.png` dengan keterangan rata tengah di bawahnya: `Gambar 1 Flowchart alur kerja sistem`

### Kolom kanan

#### `HASIL DAN PEMBAHASAN`
> Dasbor pengelola pada Gambar 2 memantau keterisian 32 kamar sekaligus merekap laporan kas dalam hitungan detik. Antarmuka lima tahap pada Gambar 3 menampilkan simulasi tarif dan menerbitkan kuitansi PDF setelah pembayaran DP 30% atau lunas via Midtrans. Tiap tanggal 1, portal penghuni pada Gambar 4 menerbitkan tagihan berjatuh tempo tanggal 10 dengan aturan denda 5% lintas bulan serta pengingat WhatsApp dan *email*.

Penempatan visual Kolom Kanan (bertumpuk vertikal rata tengah selebar `216 mm` dengan celah seragam `18 mm` dan bingkai `1 pt #CBD5E1` di bawah paragraf `HASIL DAN PEMBAHASAN`):
1. Layar pertama (`216 x 94 mm`): pasang `Skripsi/images/poster/gambar_2_dasbor_pengelola_kas.png` dengan keterangan rata tengah di bawahnya: `Gambar 2 Tampilan dasbor pengelola dan laporan kas`
2. Layar kedua (`216 x 100 mm`): pasang `Skripsi/images/poster/gambar_3_alur_pemesanan_5_tahap.png` dengan keterangan rata tengah di bawahnya: `Gambar 3 Tampilan alur pemesanan kamar lima tahap`
3. Layar ketiga (`216 x 97 mm`): pasang `Skripsi/images/poster/gambar_4_tagihan_bulanan_penghuni.png` dengan keterangan rata tengah di bawahnya: `Gambar 4 Tampilan halaman tagihan bulanan penghuni`

#### `KESIMPULAN`
> Aplikasi ini meniadakan pesanan ganda di 32 kamar serta memangkas rekap kas dari 3 sampai 4 hari ke hitungan detik. Pengelola memberi skor 9,5/10 dan 5 penghuni memberi rata-rata 8,0/10 setelah 60 skenario *Black Box* lulus 100%. Pengembangan berikutnya mencakup tautan bayar WhatsApp H-3, panduan penghuni, tampilan ponsel, dan kontrak digital.

## 5. Matriks aset gambar siap cetak A1 dan vektor ikon aplikasi

### 5.1 Paket gambar siap tempel (`Skripsi/images/poster/`)
Keempat gambar utama disiapkan di dalam folder `Skripsi/images/poster/` sehingga berkas gambar asli skripsi di `Skripsi/images/` tetap utuh. Margin luar pada flowchart `Gambar 1` telah dirapikan seragam dan diperbesar `3x` *Lanczos*, sedangkan bilah peramban Chrome pada `Gambar 2` sampai `Gambar 4` sudah dipotong bersih dengan kerapatan cetak antara `223` dan `241 DPI` pada kanvas A1.

| Posisi Poster | Keterangan Resmi | Berkas Siap Tempel (`Skripsi/images/...`) | Dimensi Siap Cetak | Estimasi DPI di A1 | Sumber Asli dan Catatan |
| :--- | :--- | :--- | :---: | :---: | :--- |
| Header Kiri | Ikon Aplikasi Asri | `ikon_asri_poster.svg` | Vektor | Tak terbatas | Ukuran pasang `54 x 54 mm`; menggantikan ikon templat huruf "S". |
| Header Kanan | Logo Unika | `logo_unika.png` | `254 x 255 px` | Sekitar `120 DPI` | Ukuran pasang `54 x 54 mm` sejajar vertikal dengan ikon kiri. |
| `Gambar 1` | `Gambar 1 Flowchart alur kerja sistem` | `poster/gambar_1_flowchart_sistem.png` | `2178 x 1827 px` | Sekitar `233 DPI` | Dari `gambar_4_6_flowchart_sistem.png` (`840 x 670 px`, Subbab 4.1.4); margin dirapikan (`726 x 609 px`) lalu diperbesar `3x` *Lanczos* untuk ukuran pasang `237 x 199 mm`. |
| `Gambar 2` | `Gambar 2 Tampilan dasbor pengelola dan laporan kas` | `poster/gambar_2_dasbor_pengelola_kas.png` | `1897 x 823 px` | Sekitar `223 DPI` | Dari `gambar_4_26_dashboard_admin.png`; bilah Chrome (`113 px`) sudah terpotong untuk ukuran pasang `216 x 94 mm`. |
| `Gambar 3` | `Gambar 3 Tampilan alur pemesanan kamar lima tahap` | `poster/gambar_3_alur_pemesanan_5_tahap.png` | `2048 x 944 px` | Sekitar `241 DPI` | Dari `antarmuka_stepper_reservasi_penyewa.png`; bebas bilah Chrome dan perbesaran `2x` untuk ukuran pasang `216 x 100 mm`. |
| `Gambar 4` | `Gambar 4 Tampilan halaman tagihan bulanan penghuni` | `poster/gambar_4_tagihan_bulanan_penghuni.png` | `1918 x 864 px` | Sekitar `226 DPI` | Dari `gambar_4_38_tagihan_penyewa.png`; bilah Chrome (`73 px`) sudah terpotong untuk ukuran pasang `216 x 97 mm`. |

Catatan opsi perapihan gambar di disk:
- Penyeragaman akun `Tyas` pada `Gambar 4`: berkas `Skripsi/images/poster/gambar_4_alternatif_akun_tyas.png` (`2048 x 940 px`, sekitar `241 DPI`, ukuran pasang `216 x 99 mm`) menampilkan riwayat tagihan atas nama `Tyas` sehingga seragam dengan nama pemesan pada `Gambar 3`.
- Pembersihan *tooltip* pada `Gambar 2`: tangkapan layar `gambar_4_26_dashboard_admin.png` masih memuat kotak *tooltip hover* putih kecil di atas kartu keempat (*Total Pengeluaran*). Bila menginginkan tampilan dasbor tanpa *tooltip*, ambil ulang tangkapan layar halaman `admin/dashboard` dengan kursor di luar area kartu metrik lalu potong bilah atas perambannya.

### 5.2 Detail vektor ikon kiri atas (`ikon_asri_poster.svg`)
Berkas vektor `Skripsi/images/ikon_asri_poster.svg` memadukan simbol rumah putih dan daun hijau `#10B981` dari `resources/views/components/application-logo.blade.php` di atas bidang biru langit bersudut tumpul agar seimbang dengan logo kuning Unika di sisi kanan. Berkas ini dapat langsung diunggah ke Canva maupun Figma:

```svg
<svg width="256" height="256" viewBox="0 0 256 256" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bgSky" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#93D5F5" />
      <stop offset="100%" stop-color="#38A3DC" />
    </linearGradient>
  </defs>
  <rect x="8" y="8" width="240" height="240" rx="44" fill="url(#bgSky)" />
  <g transform="translate(36, 38) scale(4.5)">
    <path d="M20 3 L37 18 L33 18 L33 38 L7 38 L7 18 L3 18 Z"
          fill="none" stroke="#FFFFFF" stroke-width="3" stroke-linejoin="round" />
    <rect x="17" y="26" width="6" height="12" rx="1" fill="#FACC15" />
    <rect x="11.5" y="16" width="4.5" height="4.5" rx="0.8"
          fill="none" stroke="#FFFFFF" stroke-width="1.5" />
    <rect x="24" y="16" width="4.5" height="4.5" rx="0.8"
          fill="none" stroke="#FFFFFF" stroke-width="1.5" />
    <path d="M37 8 C29 8 27 16 27 16 C27 16 33 17 38 13 C42 10 41 8 37 8 Z" fill="#10B981" />
    <path d="M27 16 Q33 11 37 8" fill="none" stroke="#FFFFFF" stroke-width="1" stroke-linecap="round" />
  </g>
</svg>
```

## 6. Langkah revisi praktis pada draf poster di Canva atau Figma

Urutan pengerjaan berikut langsung menerapkan revisi dosen pembimbing sekaligus merapikan ketimpangan kolom pada draf poster Anda saat ini:

1. Samakan lebar kedua kolom dan kunci margin A1: pastikan ukuran kanvas tepat `594 x 841 mm`, pasang garis bantu margin aman `22 mm` di keempat tepi, lalu ubah lebar kolom kiri (`242 mm`) dan kolom kanan (`316 mm`) menjadi simetris masing-masing `265 mm` dengan *gutter* tengah `20 mm` serta *padding* dalam kartu `14 mm`.
2. Lengkapi identitas header dan ganti huruf judul:
   - Ganti ikon huruf "S" di pojok kiri atas dengan `Skripsi/images/ikon_asri_poster.svg` (`54 x 54 mm`) sejajar horizontal terhadap `logo_unika.png` (`54 x 54 mm`).
   - Ubah font judul utama ke *Sans-Serif* tegas (*Plus Jakarta Sans* atau *Montserrat* *Bold* `44` sampai `46 pt`), perbarui baris nama menjadi `Rafif Arsya Pradiva | 22.N4.0014` (`24 pt`, *SemiBold*), dan tambahkan baris afiliasi `Sistem Informasi, Fakultas Ilmu Komputer, Universitas Katolik Soegijapranata` (`15 pt`, Regular, `#475569`).
   - Pendekkan garis biru horizontal di bawah header agar tepat selebar area aktif `550 mm` dan tidak menembus tepi kertas.
3. Pangkas `LATAR BELAKANG` dan segarkan tipografi isi:
   - Salin kelima paragraf terbaru (total 245 kata) dari Bagian 4, lalu ubah seluruh paragraf isi dari huruf tebal rata kiri-kanan menjadi Regular (`400`) ukuran `22 pt`, *line-height* `1,48`, warna `#1E293B`, rata kiri (*Left Align*).
   - Atur tinggi kartu `ABSTRAK` menjadi `146 mm`, beri celah `24 mm`, lalu naikkan batas bawah kartu `LATAR BELAKANG` hingga tingginya menjadi `112 mm` mengikuti naskah 2 kalimat (32 kata).
4. Ganti `METODE PENELITIAN` menjadi `ALUR KERJA SISTEM` bervisual flowchart:
   - Ubah tajuk kartu kiri bawah menjadi `ALUR KERJA SISTEM`, beri jarak atas `24 mm` dari kartu `LATAR BELAKANG`, dan tarik tinggi kartunya menjadi `393 mm` hingga menyentuh `Y = 819 mm`.
   - Hapus diagram *Waterfall* lama, lalu unggah dan pasang `Skripsi/images/poster/gambar_1_flowchart_sistem.png` berukuran `237 x 199 mm` (rata tengah dengan *padding* kiri-kanan `14 mm` dan jarak `26 mm` di bawah paragraf), tambahkan garis tepi `1 pt` (`#CBD5E1`), serta ubah keterangannya menjadi `Gambar 1 Flowchart alur kerja sistem`.
5. Tukar tiga tangkapan layar kanan dengan versi bersih berbingkai:
   - Ganti ketiga gambar berbilah hitam Chrome pada kartu `HASIL DAN PEMBAHASAN` (`541 mm`) memakai `gambar_2_dasbor_pengelola_kas.png` (`216 x 94 mm`), `gambar_3_alur_pemesanan_5_tahap.png` (`216 x 100 mm`), dan `gambar_4_tagihan_bulanan_penghuni.png` (`216 x 97 mm`, atau `gambar_4_alternatif_akun_tyas.png` bila ingin menyeragamkan nama akun `Tyas`).
   - Beri bingkai tipis `1 pt` (`#CBD5E1`) pada ketiga layar tersebut dengan celah vertikal seragam `18 mm` agar *sidebar* putih aplikasi terpisah jelas dari permukaan kartu.
6. Sejajarkan tepi bawah kedua kolom dan ekspor siap cetak:
   - Beri celah `24 mm` di bawah kartu `HASIL DAN PEMBAHASAN`, lalu atur tinggi kartu `KESIMPULAN` menjadi `134 mm` sehingga tepi bawahnya naik dari `Y = 830 mm` ke `Y = 819 mm`, sejajar persis dengan kartu `ALUR KERJA SISTEM`.
   - Periksa ketajaman teks kotak flowchart dan angka antarmuka pada perbesaran `100%` sebelum mengekspor dokumen ke format PDF Print berprofil warna CMYK tanpa kompresi gambar.
