[Kembali ke indeks master resources/](../kode-resources.md)

# Bedah kode `resources/` klaster 07: views email, nota cetak, dan PDF Dompdf

Klaster ini membedah 12 file Blade di `asri-boarding-house` yang menangani komunikasi keluar dan dokumen siap cetak. Keenam template pertama berada di `resources/views/emails/` dan semuanya menumpang di atas kerangka `layouts.email` dengan gaya neobrutalisme berbasis tabel HTML agar tahan banting di berbagai klien email. Satu file di tengah, `resources/views/nota/cetak.blade.php`, melayani pratinjau nota pembayaran di browser yang mengonversi DOM ke PDF langsung di sisi klien memakai `html2pdf.js`. Lima file terakhir di `resources/views/pdf/` terdiri dari satu master layout plus empat dokumen yang dirender di server menggunakan `dompdf/dompdf` (`^3.1`).

---

## `resources/views/emails/broadcast-kustom.blade.php` (38 baris)

**Konteks File**
Template ini menjadi wadah email fleksibel untuk pesan teks bebas yang dikirim oleh `App\Services\NotifikasiService` melalui mailable antrean `App\Mail\NotificationMail`. Tercatat ada empat jalur pemanggilan di `NotifikasiService`: pengiriman langsung lewat `kirimNotifikasiKustomDirect()` (baris 763), broadcast admin lewat `kirimNotifikasiKustom()` (baris 797), kirim ulang log lewat `kirimUlangNotifikasi()` (baris 872), serta pengingat otomatis kontrak hampir habis lewat `prosesReminderHabisKontrak()` (baris 954). File ini mewarisi kerangka `resources/views/layouts/email.blade.php` dan mengisi slot `title` serta `content`.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Pewarisan layout dan pembuka section
```blade
@extends('layouts.email')

@section('title', $subject ?? 'Pengumuman - Asri Boarding House')

@section('content')
```
- Arti: Baris pertama menyambungkan file ini ke layout induk email, baris ketiga menetapkan judul dokumen HTML dari variabel `$subject` dengan teks cadangan, dan baris kelima membuka area isi utama.
- Fungsi: Mesin Blade menyuntikkan nilai `@section('title')` ke `@yield('title')` di `layouts/email.blade.php`, lalu membungkus seluruh markup di antara `@section('content')` dan `@endsection` untuk dimasukkan ke `@yield('content')`.
- Kegunaan: Memberi judul tab atau pratinjau HTML yang konsisten dengan subjek pengumuman yang diketik admin di panel, atau judul pengingat kontrak otomatis.
- Manfaat & Dampak: Operator `??` mencegah error `Undefined variable` kalau template dirender ulang dalam pengujian tanpa membawa `$subject`. Kalau `@extends('layouts.email')` dihapus, email terkirim tanpa header kuning, tanpa pembungkus responsif `580px`, dan tanpa tag `<html>`/`<head>`.

#### Baris 6-15: Sapaan penerima dan kotak isi pesan pengumuman
```blade
    <h2 style="margin-top: 0; margin-bottom: 16px; color: #000000; font-size: 20px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">Halo, {{ $namaPenyewa ?? 'Penyewa' }} 👋</h2>
    
    <!-- Neo-Brutalist Announcement Box (Table with thick border and sharp shadow) -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #ffffff; border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000; margin-bottom: 28px;">
        <tr>
            <td style="padding: 24px; font-size: 15px; line-height: 26px; color: #000000; font-weight: 500; white-space: pre-line;">
                {!! nl2br(e($pesan ?? 'Tidak ada pesan pengumuman.')) !!}
            </td>
        </tr>
    </table>
```
- Arti: Menampilkan heading sapaan berisi nama penyewa, lalu menyusun kotak putih bergaris tepi hitam `3px` dan bayangan tegas `4px` memakai struktur `<table>` untuk menampung isi pesan.
- Fungsi: `{{ $namaPenyewa ?? 'Penyewa' }}` mencetak nama dengan escaping HTML otomatis. Di baris 12, fungsi `e()` meng-escape karakter HTML berbahaya pada `$pesan` terlebih dahulu, baru `nl2br()` menyisipkan `<br />` pada setiap pergantian baris, lalu `{!! !!}` mencetak hasilnya tanpa meng-escape tag `<br />` tadi.
- Kegunaan: Menyajikan isi broadcast dari admin atau teks pengingat masa kontrak agar baris baru yang diketik pengirim tetap terbaca sebagai paragraf terpisah di kotak masuk penyewa.
- Manfaat & Dampak: Memakai `<table>` dan inline CSS menjaga tampilan tetap utuh di klien email lama seperti Outlook yang sering membuang flexbox atau `<style>` eksternal. Namun kombinasi `white-space: pre-line` pada `<td>` dengan `nl2br()` di baris 12 bisa menghasilkan jarak baris ganda di klien email modern karena `nl2br()` mempertahankan karakter `\n` asli tepat setelah `<br />`.

#### Baris 17-32: Tombol CTA menuju dashboard
```blade
    <!-- Neo-Brutalist CTA Button -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%">
        <tr>
            <td align="left" style="padding-bottom: 16px;">
                <table border="0" cellpadding="0" cellspacing="0">
                    <tr>
                        <td align="center" bgcolor="#facc15" style="border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000;">
                            <a href="{{ $urlDashboard ?? route('penyewa.login') }}" target="_blank" style="display: inline-block; padding: 14px 28px; font-size: 14px; font-weight: 900; color: #000000; text-decoration: none; text-transform: uppercase; letter-spacing: 0.5px;">
                                MASUK KE DASHBOARD &rarr;
                            </a>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
```
- Arti: Membuat tombol kuning `#facc15` bergaya neobrutalisme dengan pola tabel bersarang, dilengkapi atribut `bgcolor` sebagai cadangan warna latar, dan tautan yang terbuka di tab baru.
- Fungsi: Laravel mengevaluasi `$urlDashboard`; bila null atau tidak dikirim, ia memanggil helper `route('penyewa.login')` untuk menghasilkan URL `/penyewa/login`. Atribut `padding` diletakkan di tag `<a>` berstatus `inline-block` agar area klik mencakup seluruh badan tombol.
- Kegunaan: Memberi jalan pintas bagi penyewa untuk langsung membuka portal setelah membaca pengumuman atau peringatan kontrak.
- Manfaat & Dampak: Pola tabel bersarang (`table > tr > td > table`) mencegah tombol melebar penuh `100%` di klien email. Jika route `penyewa.login` dihapus dari `routes/web.php` dan pemanggil lupa menyuplai `$urlDashboard`, proses rendering email akan melempar `RouteNotFoundException`.

#### Baris 34-38: Catatan penutup otomatis dan penutup section
```blade
    <p style="margin: 24px 0 0 0; color: #7f7f7f; font-size: 12px; font-style: italic; font-weight: 700; text-transform: uppercase;">
        // EMAIL INI DIKIRIMKAN SECARA OTOMATIS DARI SISTEM ASRI BOARDING HOUSE.
    </p>
@endsection
```
- Arti: Paragraf abu-abu miring di bagian bawah sebagai penanda bahwa pesan berasal dari sistem otomatis, lalu menutup `@section('content')`.
- Fungsi: Merender teks statis tanpa variabel dinamis dan mengembalikan kendali rendering ke layout induk `layouts.email` agar footer email tetap tercetak.
- Kegunaan: Memberi tahu penerima supaya tidak mengharapkan balasan langsung lewat tombol reply pada email broadcast.
- Manfaat & Dampak: Penutup `@endsection` wajib ada; jika terhapus atau salah ketik, compiler Blade memunculkan error sintaks dan antrean `NotificationMail` akan gagal berulang kali sampai batas `$tries = 3`.

**Catatan Baris Kritis**
- Baris 11-12: Raw echo `{!! !!}` hanya aman selama `e()` tetap membungkus `$pesan` sebelum `nl2br()`. Kalau urutan `nl2br(e(...))` dibalik atau `e()` dilepas, pesan admin yang mengandung tag HTML atau script bisa memicu injeksi HTML/XSS. Selain itu, `white-space: pre-line` bersama `nl2br()` berpotensi menggandakan spasi antar baris di sebagian klien email.
- Baris 24: Seluruh pemanggil di `NotifikasiService` (baris 754, 793, 868, dan 944) mengirim `urlDashboard` berupa `rtrim(config('app.url'), '/') . '/login'`, sedangkan `routes/web.php:75` mengarahkan `/login` ke `/reservasi/login`, berbeda dengan fallback template ini (`route('penyewa.login')` -> `/penyewa/login`). Tag `<a>` juga memakai `target="_blank"` tanpa `rel="noopener noreferrer"`.

---

## `resources/views/emails/pembayaran-sukses.blade.php` (72 baris)

**Konteks File**
Template ini menampilkan bukti ringkas email ketika pembayaran sewa kamar penyewa sudah diterima dan diverifikasi. File dipanggil oleh `App\Services\NotifikasiService::kirimNotifikasiPembayaran()` (baris 550) menggunakan `App\Mail\NotificationMail` dan mewarisi `resources/views/layouts/email.blade.php`. Setelah transaksi dicatat lunas, pemanggil mengirimkan nama penyewa, periode sewa, metode pembayaran, nominal terformat, serta tautan unduh nota.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Deklarasi layout dan judul email
```blade
@extends('layouts.email')

@section('title', 'Konfirmasi Pembayaran Berhasil - Asri Boarding House')

@section('content')
```
- Arti: Menghubungkan template ke `layouts.email`, memberi judul statis `Konfirmasi Pembayaran Berhasil - Asri Boarding House`, dan membuka blok konten.
- Fungsi: Blade memasukkan string judul ke tag `<title>` di layout induk dan menyiapkan buffer untuk isi utama.
- Kegunaan: Menyeragamkan bingkai visual email konfirmasi pembayaran dengan seluruh notifikasi resmi kost lainnya.
- Manfaat & Dampak: Karena judul bersifat statis, ia tidak bergantung pada variabel eksternal. Bila baris `@extends` dicabut, seluruh tata letak responsif dan footer `layouts.email` ikut hilang.

#### Baris 6-14: Banner notifikasi sukses berwarna hijau
```blade
    <!-- Neo-Brutalist Success Alert Header -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #86efac; border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000; margin-bottom: 28px;">
        <tr>
            <td style="padding: 24px; text-align: center;">
                <span style="font-size: 36px; line-height: 1; display: block; margin-bottom: 12px;">✅</span>
                <h2 style="margin: 0; color: #000000; font-size: 20px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">PEMBAYARAN DIKONFIRMASI</h2>
            </td>
        </tr>
    </table>
```
- Arti: Kotak lebar penuh berlatar hijau muda `#86efac` berisi ikon centang berukuran `36px` dan judul `PEMBAYARAN DIKONFIRMASI` rata tengah.
- Fungsi: Merender blok status visual memakai satu sel `<td>` dan emoji Unicode sehingga tidak perlu memuat file gambar eksternal dari server.
- Kegunaan: Langsung memberi sinyal ke penyewa bahwa uang sewa yang baru dibayarkan sudah tercatat sah oleh sistem.
- Manfaat & Dampak: Memakai emoji alih-alih tag `<img>` menghindari ikon gambar rusak ketika klien email memblokir pemuatan gambar remote secara default. Risikonya, bentuk visual emoji sedikit berbeda antara iOS, Android, dan Windows.

#### Baris 16-18: Paragraf pembuka berisi periode sewa
```blade
    <p style="margin: 0 0 20px 0; color: #000000; font-size: 15px; line-height: 24px; font-weight: 500;">
        Halo <strong>{{ $namaPenyewa ?? 'Penyewa' }}</strong>, pembayaran sewa kamar Anda untuk periode bulan <strong>{{ $periodeSewa ?? '-' }}</strong> telah berhasil kami terima dan verifikasi.
    </p>
```
- Arti: Kalimat sapaan yang menegaskan nama penerima dan periode bulan tagihan yang baru dilunasi.
- Fungsi: Kedua ekspresi `{{ }}` melakukan escaping HTML sebelum menulis nilai `$namaPenyewa` dan `$periodeSewa`, dengan fallback `'Penyewa'` dan `'-'` jika kosong.
- Kegunaan: Memastikan penyewa tahu persis pembayaran bulan mana yang terverifikasi, terutama jika mereka melunasi lebih dari satu periode.
- Manfaat & Dampak: Menebalkan nama dan periode memakai `<strong>` mempercepat pembacaan sekilas. Di `NotifikasiService` baris 536, `$periodeSewa` dikirim dalam format `bulan/tahun` (misalnya `4/2026`), jadi jika pemanggil mengirim objek `Carbon` tanpa diubah ke string, hasilnya akan kurang rapi.

#### Baris 20-45: Tabel rincian metode, jumlah, dan status lunas
```blade
    <!-- Payment Details Table -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #ffffff; border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000; margin-bottom: 28px;">
        <tr>
            <td style="padding: 20px;">
                <table border="0" cellpadding="0" cellspacing="0" width="100%">
                    <!-- Payment Method -->
                    <tr>
                        <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700; text-transform: uppercase;">Metode Pembayaran</td>
                        <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 900; text-transform: uppercase;">{{ $metodePembayaran ?? 'Transfer Bank' }}</td>
                    </tr>
                    <!-- Amount -->
                    <tr>
                        <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700; text-transform: uppercase;">Jumlah Pembayaran</td>
                        <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 900;">{{ $nominalBayarFormatted ?? 'Rp 0' }}</td>
                    </tr>
                    <!-- Status -->
                    <tr>
                        <td style="font-size: 14px; color: #000000; font-weight: 700; text-transform: uppercase;">Status</td>
                        <td align="right" style="font-size: 14px;">
                            <span style="background-color: #86efac; border: 1.5px solid #000000; padding: 2px 8px; font-weight: 900; color: #000000;">LUNAS</span>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
```
- Arti: Kartu putih berbingkai hitam berisi tabel dua kolom: label rata kiri dan nilai rata kanan untuk metode pembayaran, jumlah bayar, serta badge `LUNAS`.
- Fungsi: Mencetak `$metodePembayaran` (fallback `'Transfer Bank'`), `$nominalBayarFormatted` (fallback `'Rp 0'`), dan teks statis `LUNAS` yang dibungkus `<span>` hijau berborder `1.5px`. Template tidak memformat angka dengan `number_format()`; seluruh pemformatan diserahkan ke pemanggil.
- Kegunaan: Menampilkan ringkasan transaksi di dalam badan email sehingga penyewa bisa mengecek nominal dan kanal bayar tanpa harus membuka lampiran dulu.
- Manfaat & Dampak: Atribut `align="right"` pada `<td>` lebih andal di klien email dibanding `text-align` saja atau `justify-content: space-between`. Namun kalau pemanggil lupa mengisi `$nominalBayarFormatted`, email tetap terkirim menampilkan `Rp 0` alih-alih melempar error, yang bisa membingungkan penyewa.

#### Baris 47-66: Pengantar dan tombol unduh nota PDF
```blade
    <p style="margin: 0 0 24px 0; color: #000000; font-size: 14px; line-height: 22px; font-weight: 500;">
        Nota pembayaran resmi telah diterbitkan dalam format PDF. Silakan klik tombol di bawah untuk mengunduh nota Anda:
    </p>

    <!-- Action Button (Brutalist Green) -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%">
        <tr>
            <td align="left" style="padding-bottom: 16px;">
                <table border="0" cellpadding="0" cellspacing="0">
                    <tr>
                        <td align="center" bgcolor="#86efac" style="border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000;">
                            <a href="{{ $urlNota ?? '#' }}" target="_blank" style="display: inline-block; padding: 14px 28px; font-size: 14px; font-weight: 900; color: #000000; text-decoration: none; text-transform: uppercase; letter-spacing: 0.5px;">
                                UNDUH NOTA PDF &rarr;
                            </a>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
```
- Arti: Paragraf singkat yang mengabarkan nota PDF sudah siap, diikuti tombol hijau `UNDUH NOTA PDF` dengan struktur tabel bersarang.
- Fungsi: Menyisipkan `$urlNota` ke atribut `href` (jatuh ke `'#'` jika tidak ada) dan membukanya di tab baru melalui `target="_blank"`.
- Kegunaan: Mengarahkan penyewa langsung ke halaman nota resmi setelah menerima email konfirmasi.
- Manfaat & Dampak: Warna hijau `#86efac` senada dengan banner sukses di atasnya sehingga hirarki visual terasa konsisten. Jika `$urlNota` jatuh ke `'#'`, tombol terlihat aktif tapi hanya menggeser halaman ke atas saat diklik.

#### Baris 68-72: Catatan bantuan administrasi dan penutup section
```blade
    <p style="margin: 24px 0 0 0; color: #7f7f7f; font-size: 12px; font-style: italic; font-weight: 700; text-transform: uppercase;">
        // JIKA ADA PERTANYAAN MENGENAI NOTA, SILAKAN HUBUNGI TIM ADMINISTRASI.
    </p>
@endsection
```
- Arti: Teks kecil miring yang meminta penyewa menghubungi tim administrasi bila menemukan kejanggalan pada nota, diikuti penutup `@endsection`.
- Fungsi: Menampilkan kalimat penutup statis dan menutup blok `content` agar Blade melanjutkan rendering footer milik `layouts.email`.
- Kegunaan: Memberi arahan tindak lanjut bagi penyewa apabila nominal atau metode yang tertera tidak cocok dengan bukti transfer.
- Manfaat & Dampak: Kalimatnya ringkas tanpa tautan tambahan yang rawan patah. Kalau `@endsection` hilang, template gagal dikompilasi saat job email diproses.

**Catatan Baris Kritis**
- Baris 39: Label `LUNAS` ditulis statis tanpa memeriksa variabel status transaksi. Template ini tidak boleh dipanggil untuk pembayaran yang masih `pending` atau `expired` karena bisa dianggap bukti pelunasan resmi.
- Baris 58: Di `NotifikasiService::kirimNotifikasiPembayaran()` baris 539, `$urlNota` dirakit sebagai `rtrim(config('app.url'), '/') . '/penyewa/nota/' . $pembayaran->id . '/download'`. Sementara itu di `routes/web.php:227`, rute yang tersedia hanya `/penyewa/nota/{pembayaran}/cetak` (`penyewa.nota.cetak`), bukan `/download`, sehingga klik tombol dari email berisiko mentok di 404. Atribut `target="_blank"` juga belum disertai `rel="noopener noreferrer"`.

---

## `resources/views/emails/reset-password.blade.php` (52 baris)

**Konteks File**
Template ini menangani email permintaan reset password untuk dua peran sekaligus: admin dan penyewa. File direferensikan lewat konstanta `VIEW_TEMPLATE = 'emails.reset-password'` di kelas abstrak `App\Notifications\BaseResetPasswordNotification` (baris 18), yang diturunkan oleh `AdminResetPasswordNotification` dan `PenyewaResetPasswordNotification`. Kedua notifikasi berjalan secara asinkron (`ShouldQueue`) dan menumpang di atas `resources/views/layouts/email.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Layout, judul, sapaan, dan keterangan peran akun
```blade
@extends('layouts.email')

@section('title', 'Reset Password - Asri Boarding House')

@section('content')
    <h2 style="margin-top: 0; margin-bottom: 12px; color: #000000; font-size: 20px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">Halo, {{ $namaPenyewa ?? 'Pengguna' }} 👋</h2>
    <p style="margin: 0 0 20px 0; color: #000000; font-size: 15px; line-height: 24px; font-weight: 500;">
        Anda menerima email ini karena kami menerima permintaan reset password untuk akun <strong>{{ $roleName ?? 'Penyewa' }}</strong> Anda di Asri Boarding House.
    </p>
```
- Arti: Mewarisi `layouts.email`, memasang judul `Reset Password - Asri Boarding House`, lalu menampilkan sapaan serta kalimat penjelasan mengapa email dikirim.
- Fungsi: Mencetak `$namaPenyewa` (fallback `'Pengguna'`) dan `$roleName` (fallback `'Penyewa'`) dengan escaping Blade standar.
- Kegunaan: Memberi konteks kepada penerima apakah permintaan reset password itu ditujukan untuk akun `Admin` atau `Penyewa`, karena satu template melayani keduanya.
- Manfaat & Dampak: Penamaan `$namaPenyewa` masih merupakan warisan desain awal; di `BaseResetPasswordNotification::toMail()` baris 77 ada komentar eksplisit bahwa key ini sengaja dipertahankan agar tidak mematahkan Blade view ini. Mengubahnya menjadi `$nama` tanpa mengubah notifikasi akan membuat semua sapaan jatuh ke `'Pengguna'`.

#### Baris 11-26: Tombol CTA reset password
```blade
    <!-- Neo-Brutalist CTA Button -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="margin-top: 24px; margin-bottom: 28px;">
        <tr>
            <td align="left">
                <table border="0" cellpadding="0" cellspacing="0">
                    <tr>
                        <td align="center" bgcolor="#facc15" style="border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000;">
                            <a href="{{ $urlReset ?? '#' }}" target="_blank" style="display: inline-block; padding: 14px 28px; font-size: 14px; font-weight: 900; color: #000000; text-decoration: none; text-transform: uppercase; letter-spacing: 0.5px;">
                                RESET PASSWORD AKUN &rarr;
                            </a>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
```
- Arti: Tombol utama kuning `#facc15` bergaya neobrutalisme dengan label `RESET PASSWORD AKUN`.
- Fungsi: Mengikat atribut `href` ke `$urlReset` yang berisi URL bertoken dari `BaseResetPasswordNotification::resetUrl()`, dengan cadangan `'#'` bila variabel tidak dikirim.
- Kegunaan: Menjadi pintu masuk utama pengguna untuk membuka formulir pengaturan ulang kata sandi di browser.
- Manfaat & Dampak: Warna kuning kontras terhadap teks hitam `font-weight: 900` membuat tombol langsung menonjol di layar kecil. Jika `$urlReset` gagal dibentuk (misalnya `APP_URL` di `.env` masih `http://localhost`), pengguna akan diarahkan ke alamat lokal yang tidak bisa diakses dari perangkat mereka.

#### Baris 28-39: Panel peringatan masa berlaku token dan imbauan keamanan
```blade
    <!-- Neo-Brutalist Info Panel (Box with flat border and sharp shadow) -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #f3f4f6; border: 3px solid #000000; box-shadow: 3px 3px 0px 0px #000000; -webkit-box-shadow: 3px 3px 0px 0px #000000; margin-bottom: 28px;">
        <tr>
            <td style="padding: 16px 20px; font-size: 13px; line-height: 20px; color: #000000; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px;">
                ⚠️ TAUTAN INI HANYA BERLAKU SELAMA {{ $expireMinutes ?? 60 }} MENIT.
            </td>
        </tr>
    </table>

    <p style="margin: 0 0 20px 0; color: #000000; font-size: 14px; line-height: 22px; font-weight: 500;">
        Jika Anda tidak merasa mengajukan permintaan ini, silakan abaikan email ini dan akun Anda akan tetap aman.
    </p>
```
- Arti: Kotak abu-abu muda `#f3f4f6` yang menginformasikan durasi kedaluwarsa tautan dalam satuan menit, diikuti paragraf penenang jika pengguna tidak merasa meminta reset.
- Fungsi: Menampilkan angka `$expireMinutes` yang diambil `BaseResetPasswordNotification` dari `config("auth.passwords.{$broker}.expire", 60)`, lalu fallback ke `60` bila tidak dikirim.
- Kegunaan: Mendorong pengguna segera menyelesaikan reset sebelum token hangus, sekaligus mencegah kepanikan apabila ada orang lain yang salah mengetik email mereka.
- Manfaat & Dampak: Membaca angka durasi dari konfigurasi menjaga teks email tetap sinkron saat kebijakan kedaluwarsa di `config/auth.php` diubah. Namun mengubah angka fallback `60` di sini tidak memperpanjang masa aktif token yang sebenarnya di server.

#### Baris 41-52: Subcopy tautan mentah sebagai cadangan dan penutup section
```blade
    <!-- Subcopy fallback for older clients / text links -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="border-top: 3px solid #000000; margin-top: 28px; padding-top: 20px;">
        <tr>
            <td style="font-size: 12px; line-height: 18px; color: #000000; font-weight: 500;">
                <span style="font-weight: 800; text-transform: uppercase; display: block; margin-bottom: 4px;">Kendala dengan tombol?</span>
                Salin dan tempel tautan berikut ke peramban web Anda:<br>
                <a href="{{ $urlReset ?? '#' }}" style="color: #4f46e5; text-decoration: underline; font-weight: 700; word-break: break-all;">{{ $urlReset ?? '#' }}</a>
            </td>
        </tr>
    </table>
@endsection
```
- Arti: Bagian kaki kecil dengan garis pemisah hitam `3px` di atasnya yang menampilkan URL reset password secara utuh untuk disalin manual.
- Fungsi: Mencetak `$urlReset` sekaligus di atribut `href` dan di dalam teks link. Properti `word-break: break-all` memaksa string URL panjang (yang memuat token 64 karakter tanpa spasi) memotong ke baris baru.
- Kegunaan: Menolong pengguna klien email ketat atau mode teks yang menonaktifkan klik pada tombol bergaya tabel.
- Manfaat & Dampak: Tanpa `word-break: break-all`, URL panjang akan mendorong lebar kolom tabel melampaui `580px` dan merusak tampilan responsif di layar ponsel.

**Catatan Baris Kritis**
- Baris 6: Key `$namaPenyewa` dipakai untuk akun penyewa maupun admin. Mengganti nama variabel ini tanpa memperbarui `BaseResetPasswordNotification::toMail()` (baris 77) akan merusak personalisasi email reset password kedua peran.
- Baris 18 dan 47: `$urlReset` memuat token reset password rahasia dan alamat email pengguna. Karena URL ditampilkan terang-terangan di baris 47, email yang diteruskan, disimpan di log mail, atau di-screenshot dapat dimanfaatkan pihak lain untuk mengambil alih akun selama token belum kedaluwarsa. Atribut `target="_blank"` di baris 18 juga tidak menyertakan `rel="noopener noreferrer"`.
- Baris 32: `$expireMinutes` murni teks informasi; validasi masa aktif token tetap diatur oleh password broker Laravel di `config/auth.php`.

---

## `resources/views/emails/tagihan-baru.blade.php` (101 baris)

**Konteks File**
Template ini menampilkan rincian invoice bulanan saat tagihan sewa baru diterbitkan. File dipanggil oleh mailable khusus `App\Mail\TagihanBulanMail::content()` (baris 61), yang dikirimkan dari `App\Services\NotifikasiService::kirimNotifikasiTagihan()` (baris 75) lewat antrean (`ShouldQueue`, `$tries = 3`, `$backoff = 30`). Seluruh angka Rupiah dan tanggal jatuh tempo sudah diformat di dalam `TagihanBulanMail`, lalu disuntikkan ke template ini yang mewarisi `resources/views/layouts/email.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Layout, judul, sapaan, dan pengantar tagihan
```blade
@extends('layouts.email')

@section('title', 'Tagihan Sewa Kost Baru - Asri Boarding House')

@section('content')
    <h2 style="margin-top: 0; margin-bottom: 12px; color: #000000; font-size: 20px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">Halo, {{ $namaPenyewa ?? 'Penyewa' }} 👋</h2>
    <p style="margin: 0 0 24px 0; color: #000000; font-size: 15px; line-height: 24px; font-weight: 500;">
        Tagihan sewa kamar Anda untuk periode bulan <strong>{{ $periodeSewa ?? '-' }}</strong> telah diterbitkan. Silakan periksa rincian tagihan di bawah ini dan lakukan pelunasan.
    </p>
```
- Arti: Mewarisi `layouts.email`, memberi judul `Tagihan Sewa Kost Baru - Asri Boarding House`, menyapa penyewa, dan menyebutkan periode bulan tagihan yang baru terbit.
- Fungsi: Blade meng-escape `$namaPenyewa` (fallback `'Penyewa'`) dan `$periodeSewa` (fallback `'-'`). Di `TagihanBulanMail` baris 64, `$periodeSewa` dirakit dengan `sprintf('%02d/%d', ...)` sehingga bulan selalu dua digit seperti `04/2026`.
- Kegunaan: Memberi tahu penyewa secara singkat bahwa tagihan baru sudah siap dicek dan dibayar.
- Manfaat & Dampak: Memberikan fallback `??` membuat pratinjau template tetap jalan tanpa crash meski salah satu field relasi kosong. Kalau `@extends('layouts.email')` dihapus, isi email kehilangan header brand dan pembungkus lebar tetap.

#### Baris 11-30: Pembuka kartu invoice, Order ID, nomor kamar, dan sewa pokok
```blade
    <!-- Neo-Brutalist Invoice Card (Table with thick border and sharp shadow) -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #ffffff; border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000; margin-bottom: 28px;">
        <tr>
            <td style="padding: 24px;">
                <table border="0" cellpadding="0" cellspacing="0" width="100%">
                    <!-- Order ID -->
                    <tr>
                        <td style="padding-bottom: 12px; font-size: 11px; color: #000000; font-weight: 900; text-transform: uppercase; letter-spacing: 1px;">ORDER ID</td>
                        <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 900; text-transform: uppercase;">#{{ $orderId ?? '-' }}</td>
                    </tr>
                    <!-- Room Info -->
                    <tr>
                        <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700;">Nomor Kamar</td>
                        <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 900;">No. {{ $nomorKamar ?? '-' }}</td>
                    </tr>
                    <!-- Base Price -->
                    <tr>
                        <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 500;">Harga Sewa Pokok</td>
                        <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700;">{{ $nominalPokokFormatted ?? 'Rp 0' }}</td>
                    </tr>
```
- Arti: Membuka kartu invoice putih berborder `3px` lalu menampilkan tiga baris wajib: Order ID (dengan awalan `#`), nomor kamar (dengan awalan `No.`), dan harga sewa pokok.
- Fungsi: Mencetak `$orderId`, `$nomorKamar`, dan `$nominalPokokFormatted` yang disiapkan `TagihanBulanMail::content()`. Struktur tabel luar bertindak sebagai bingkai kartu, sedangkan tabel dalam mengatur jarak antar baris rincian.
- Kegunaan: Menyajikan identitas tagihan yang cocok dengan ID transaksi di Midtrans/panel admin dan komponen biaya dasar kamar.
- Manfaat & Dampak: Memisahkan tabel bingkai dan tabel rincian menjaga padding `24px` tetap rapi di klien email desktop maupun webmail. Jika `$orderId` kosong, tercetak `#-` alih-alih melempar exception.

#### Baris 32-44: Baris kondisional uang deposit dan denda keterlambatan
```blade
                    @if(($nominalDeposit ?? 0) > 0)
                        <tr>
                            <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 500;">Uang Deposit Jaminan Kamar</td>
                            <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700;">{{ $nominalDepositFormatted ?? 'Rp 0' }}</td>
                        </tr>
                    @endif
                    <!-- Penalty (If exists) -->
                    @if(($nominalDenda ?? 0) > 0)
                        <tr>
                            <td style="padding-bottom: 12px; font-size: 14px; color: #ef4444; font-weight: 800; text-transform: uppercase;">Denda Keterlambatan</td>
                            <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #ef4444; font-weight: 900;">{{ $nominalDendaFormatted ?? 'Rp 0' }}</td>
                        </tr>
                    @endif
```
- Arti: Dua blok `@if` yang hanya menyisipkan baris deposit dan baris denda apabila nominal numeriknya lebih besar dari nol.
- Fungsi: Blade mengecek angka mentah `$nominalDeposit` dan `$nominalDenda` (bukan versi string `Rp ...`), lalu mencetak `$nominalDepositFormatted` atau `$nominalDendaFormatted`. Baris denda diberi warna merah `#ef4444` dan huruf kapital tebal.
- Kegunaan: Menjaga invoice bulanan rutin tetap bersih tanpa baris `Rp 0` untuk deposit (yang biasanya hanya muncul pada tagihan pertama) atau denda.
- Manfaat & Dampak: Di `TagihanBulanMail` baris 58, `$nominalDeposit` dihitung sebagai `max(0.0, $nominalTotal - $nominalPokok - $nominalDenda)` sehingga tidak pernah negatif. Kalau pemanggil hanya mengirimkan `$nominalDepositFormatted` tanpa `$nominalDeposit`, kondisi `> 0` gagal dan baris deposit tidak akan pernah tampil.

#### Baris 45-59: Garis pemisah, total tagihan, dan penutup kartu invoice
```blade
                    <!-- Divider (Solid heavy black line) -->
                    <tr>
                        <td colspan="2" style="border-top: 3px solid #000000; padding-top: 16px; padding-bottom: 4px;"></td>
                    </tr>
                    <!-- Total Bill -->
                    <tr>
                        <td style="font-size: 16px; color: #000000; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">Total Tagihan</td>
                        <td align="right" style="font-size: 20px; color: #000000; font-weight: 900; background-color: #facc15; border: 2px solid #000000; padding: 4px 10px; box-shadow: 2px 2px 0px 0px #000000;">
                            {{ $nominalTotalFormatted ?? 'Rp 0' }}
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
```
- Arti: Membuat garis horizontal hitam setebal `3px` yang merentang dua kolom, lalu menampilkan baris `Total Tagihan` dengan angka disorot kotak kuning `#facc15` dan menutup kartu invoice.
- Fungsi: `colspan="2"` menyatukan kolom label dan nominal pada baris pemisah. Di bawahnya, `$nominalTotalFormatted` dicetak langsung dengan `font-size: 20px` tanpa penjumlahan ulang di template.
- Kegunaan: Menonjolkan jumlah akhir yang harus dibayar penyewa agar tidak keliru dengan nominal pokok sebelum denda atau deposit.
- Manfaat & Dampak: Menggunakan `border-top` pada `<td>` lebih konsisten di klien email daripada tag `<hr>` yang gayanya sering berbeda-beda. Karena total diambil langsung dari `$nominalTotalFormatted`, sinkronisasi antara rincian dan total sepenuhnya menjadi tanggung jawab `TagihanBulanMail` dan data tabel `tagihan`.

#### Baris 61-74: Kotak peringatan tanggal jatuh tempo
```blade
    <!-- Due Date Alert Box (Neo-brutalist alert) -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #fffbeb; border: 3px solid #000000; box-shadow: 3px 3px 0px 0px #000000; -webkit-box-shadow: 3px 3px 0px 0px #000000; margin-bottom: 28px;">
        <tr>
            <td style="padding: 16px 20px;">
                <table border="0" cellpadding="0" cellspacing="0" width="100%">
                    <tr>
                        <td style="font-size: 14px; color: #000000; font-weight: 800; text-transform: uppercase; letter-spacing: 0.5px;">
                            ⚠️ JATUH TEMPO: <span style="background-color: #ffffff; border: 1px solid #000000; padding: 2px 6px;">{{ $tanggalJatuhTempoFormatted ?? '-' }}</span>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
```
- Arti: Kotak peringatan krem kekuningan `#fffbeb` yang menyorot tanggal batas pembayaran di dalam `<span>` putih berbingkai tipis `1px`.
- Fungsi: Mencetak `$tanggalJatuhTempoFormatted` yang diformat `TagihanBulanMail::formatTanggal()` (format `d M Y`, fallback `'-'`).
- Kegunaan: Mengingatkan penyewa kapan tenggat pelunasan agar tidak melewati masa bayar normal dan terkena denda.
- Manfaat & Dampak: Warna `#fffbeb` lebih lembut dibanding tombol kuning `#facc15` sehingga perhatian pembaca tetap tertarik ke CTA di bawahnya.

#### Baris 76-101: Pengantar, tombol bayar, catatan abaikan, dan penutup section
```blade
    <p style="margin: 0 0 28px 0; color: #000000; font-size: 14px; line-height: 22px; font-weight: 500;">
        Silakan lakukan pembayaran secara langsung dengan masuk ke dasbor akun Anda melalui tombol di bawah ini:
    </p>

    <!-- Neo-Brutalist CTA Button -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%">
        <tr>
            <td align="left" style="padding-bottom: 16px;">
                <table border="0" cellpadding="0" cellspacing="0">
                    <tr>
                        <td align="center" bgcolor="#facc15" style="border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000;">
                            <a href="{{ $urlLoginPenyewa ?? route('penyewa.login') }}" target="_blank" style="display: inline-block; padding: 14px 28px; font-size: 14px; font-weight: 900; color: #000000; text-decoration: none; text-transform: uppercase; letter-spacing: 0.5px;">
                                BAYAR TAGIHAN SEKARANG &rarr;
                            </a>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>

    <p style="margin: 24px 0 0 0; color: #7f7f7f; font-size: 12px; font-style: italic; font-weight: 700; text-transform: uppercase;">
        // ABAIKAN EMAIL INI JIKA ANDA SUDAH MELAKUKAN PEMBAYARAN.
    </p>
@endsection
```
- Arti: Paragraf ajakan membayar, tombol kuning `BAYAR TAGIHAN SEKARANG`, pesan singkat agar mengabaikan email bila sudah lunas, lalu menutup `@section('content')`.
- Fungsi: Mengarahkan `href` ke `$urlLoginPenyewa` dengan cadangan `route('penyewa.login')` (`/penyewa/login`), dan membukanya di tab baru.
- Kegunaan: Mengantarkan penyewa ke halaman login portal untuk memilih metode pembayaran (seperti Snap Midtrans).
- Manfaat & Dampak: Catatan penutup penting karena email dikirim lewat queue; ada jeda waktu singkat di mana penyewa mungkin sudah melunasi tagihan sebelum job email selesai terkirim.

**Catatan Baris Kritis**
- Baris 32 dan 39: Percabangan memeriksa variabel numerik `$nominalDeposit` dan `$nominalDenda`, sedangkan nilainya dicetak dari `$nominalDepositFormatted` dan `$nominalDendaFormatted`. Kedua pasangan harus selalu dikirim bersamaan oleh `TagihanBulanMail` agar rincian tidak tersembunyi diam-diam.
- Baris 53: Total tagihan tidak dihitung ulang di view. Jika terjadi selisih data antara `nominal_pokok`, `nominal_denda`, deposit, dan `nominal_total` di database, email akan menampilkannya apa adanya.
- Baris 87: Fallback `route('penyewa.login')` bergantung pada route di `routes/web.php:109`. Tag `<a>` memakai `target="_blank"` tanpa `rel="noopener noreferrer"`.

---

## `resources/views/emails/tagihan-reminder.blade.php` (126 baris)

**Konteks File**
Template dual-mode ini dipakai untuk dua tahap penagihan keterlambatan sekaligus: pengingat masa keringanan (bebas denda) dan pemberitahuan penegakan denda. File dipanggil oleh `App\Services\NotifikasiService::kirimReminderJatuhTempo()` (baris 664) lewat `App\Mail\NotificationMail`, dengan variabel `$type` bernilai `'denda'` ketika `$event === 'denda_dikenakan'` atau `'reminder'` untuk pengingat biasa. Seperti lima email lainnya, template ini menumpang pada `resources/views/layouts/email.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Layout, inisialisasi mode `@php`, dan judul kondisional
```blade
@extends('layouts.email')

@php
    $isDenda = ($type ?? '') === 'denda';
    $btnBg = $isDenda ? '#facc15' : '#000000';
    $btnColor = $isDenda ? '#000000' : '#ffffff';
    $btnShadow = $isDenda ? '#000000' : '#facc15';
    $btnText = $isDenda ? 'LUNASI SEKARANG' : 'BAYAR SEKARANG';
@endphp

@section('title', $isDenda ? 'Denda Keterlambatan Diberlakukan' : 'Pengingat Batas Jatuh Tempo')
```
- Arti: Menentukan apakah email sedang dalam mode denda (`$isDenda`), lalu menyiapkan empat variabel tampilan tombol (latar, warna teks, warna bayangan, label) serta judul dokumen yang sesuai.
- Fungsi: Blok `@php` membandingkan `$type ?? ''` secara ketat (`===`) dengan string `'denda'`. Hasil boolean tersebut langsung membalik palet tombol: kuning bertulisan hitam saat denda, atau hitam bertulisan putih dengan bayangan kuning saat masa keringanan.
- Kegunaan: Memungkinkan satu file Blade menangani dua tingkat urgensi penagihan tanpa duplikasi kerangka tombol dan footer.
- Manfaat & Dampak: Menaruh konfigurasi warna di atas membuat blok tombol di baris 106-120 tetap ringkas dan mudah dibaca. Kekurangannya, karena perbandingan ketat terhadap `'denda'`, typo kecil seperti `'Denda'` atau `'penalty'` akan membuat email terkirim dengan nada lunak bebas denda.

#### Baris 13-25: Banner kuning mode masa keringanan
```blade
@section('content')
    @if(! $isDenda)
        <!-- Email Masa Keringanan (Reminder) -->
        <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #facc15; border: 4px solid #000000; box-shadow: 6px 6px 0px 0px #000000; margin-bottom: 28px;">
            <tr>
                <td style="padding: 24px; text-align: center;">
                    <span style="font-size: 36px; line-height: 1; display: block; margin-bottom: 12px;">⚠️</span>
                    <h2 style="margin: 0; color: #000000; font-size: 18px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">
                        PENGINGAT MASA KERINGANAN (BEBAS DENDA)
                    </h2>
                </td>
            </tr>
        </table>
```
- Arti: Membuka cabang `@if(! $isDenda)` dan menampilkan banner peringatan kuning `#facc15` berborder `4px` dengan bayangan `6px`.
- Fungsi: Blok ini hanya dirender ketika `$type` bukan `'denda'`. Perhatikan border dan shadow di template ini lebih tebal (`4px` / `6px`) dibanding template email lain (`3px` / `4px`).
- Kegunaan: Memberi sinyal visual peringatan tanpa terkesan menghukum, karena penyewa masih dalam masa toleransi hingga akhir bulan.
- Manfaat & Dampak: Peningkatan ketebalan garis tepi membedakan secara halus email pengingat dari pengumuman biasa.

#### Baris 27-46: Isi pesan dan kotak peringatan denda 5% (mode keringanan)
```blade
        <p style="margin: 0 0 20px 0; color: #000000; font-size: 15px; line-height: 24px; font-weight: 500;">
            Halo <strong>{{ $namaPenyewa ?? 'Penyewa' }}</strong>,
        </p>

        <p style="margin: 0 0 24px 0; color: #000000; font-size: 14px; line-height: 22px; font-weight: 500;">
            Mengingatkan bahwa tagihan kost Anda untuk Kamar <strong>{{ $nomorKamar ?? '-' }}</strong> periode <strong>{{ $periodeSewa ?? '-' }}</strong> telah melewati batas jatuh tempo.
        </p>

        <p style="margin: 0 0 24px 0; color: #000000; font-size: 14px; line-height: 22px; font-weight: 500;">
            Saat ini Anda berada dalam <strong>Masa Keringanan (Toleransi)</strong>. Anda masih dapat melakukan pembayaran sebesar <strong>{{ $nominalPokokFormatted ?? 'Rp 0' }}</strong> tanpa dikenakan denda sama sekali hingga akhir bulan ini.
        </p>

        <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #fffbeb; border: 4px solid #000000; box-shadow: 6px 6px 0px 0px #000000; margin-bottom: 28px;">
            <tr>
                <td style="padding: 16px 20px; font-size: 14px; color: #000000; font-weight: 800; text-transform: uppercase; letter-spacing: 0.5px; line-height: 20px;">
                    ⚠️ PENTING: Jika pembayaran belum diselesaikan hingga berganti bulan, sistem akan otomatis memberlakukan denda keterlambatan 5% pada tagihan ini.
                </td>
            </tr>
        </table>
```
- Arti: Tiga paragraf yang menjelaskan status lewat jatuh tempo, periode keringanan, serta nominal pokok yang masih bebas denda, ditutup kotak krem berisi peringatan denda otomatis `5%` saat berganti bulan.
- Fungsi: Mencetak `$namaPenyewa`, `$nomorKamar`, `$periodeSewa`, dan `$nominalPokokFormatted` dengan escaping otomatis serta fallback masing-masing.
- Kegunaan: Memberi kesempatan penyewa melunasi tagihan sebelum sistem menaikkan nominal dengan denda di awal bulan berikutnya.
- Manfaat & Dampak: Di mode ini yang ditampilkan adalah `$nominalPokokFormatted`, bukan `$nominalTotalFormatted`. Jika suatu tagihan memiliki komponen deposit selain pokok, angka yang disebut di kalimat ini hanya bagian pokoknya.

#### Baris 47-66: Banner merah dan pengantar mode penegakan denda
```blade
    @else
        <!-- Email Penegakan Denda -->
        <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #ef4444; border: 4px solid #000000; box-shadow: 6px 6px 0px 0px #000000; margin-bottom: 28px;">
            <tr>
                <td style="padding: 24px; text-align: center;">
                    <span style="font-size: 36px; line-height: 1; display: block; margin-bottom: 12px;">🔴</span>
                    <h2 style="margin: 0; color: #ffffff; font-size: 18px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">
                        DENDA KETERLAMBATAN DIBERLAKUKAN
                    </h2>
                </td>
            </tr>
        </table>

        <p style="margin: 0 0 20px 0; color: #000000; font-size: 15px; line-height: 24px; font-weight: 500;">
            Halo <strong>{{ $namaPenyewa ?? 'Penyewa' }}</strong>,
        </p>

        <p style="margin: 0 0 24px 0; color: #000000; font-size: 14px; line-height: 22px; font-weight: 500;">
            Kami menginformasikan bahwa tagihan sewa kost Kamar <strong>{{ $nomorKamar ?? '-' }}</strong> untuk periode <strong>{{ $periodeSewa ?? '-' }}</strong> belum diselesaikan hingga melewati batas akhir bulan berjalan. Masa keringanan Anda telah berakhir dan sistem memberlakukan <strong>Denda Keterlambatan 5%</strong>.
        </p>
```
- Arti: Cabang `@else` ketika `$isDenda` bernilai `true`. Menampilkan banner merah `#ef4444` bertulisan putih dan dua paragraf pemberitahuan bahwa masa keringanan sudah habis serta denda `5%` resmi aktif.
- Fungsi: Merender HTML cabang denda sambil mencetak `$namaPenyewa`, `$nomorKamar`, dan `$periodeSewa`.
- Kegunaan: Menginformasikan secara tegas kepada penyewa yang belum membayar melewati pergantian bulan bahwa total tagihannya telah bertambah.
- Manfaat & Dampak: Perubahan warna banner dari kuning ke merah dan teks ke putih menjaga kontras baca sekaligus langsung membedakan tingkat keseriusan pesan dari pengingat sebelumnya.

#### Baris 68-103: Tabel rincian tagihan plus denda dan penutup `@endif`
```blade
        <!-- Breakdown Details Table -->
        <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #ffffff; border: 4px solid #000000; box-shadow: 6px 6px 0px 0px #000000; margin-bottom: 28px;">
            <tr>
                <td style="padding: 20px;">
                    <table border="0" cellpadding="0" cellspacing="0" width="100%">
                        <!-- Kamar -->
                        <tr>
                            <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700; text-transform: uppercase;">Nomor Kamar</td>
                            <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 900;">No. {{ $nomorKamar ?? '-' }}</td>
                        </tr>
                        <!-- Sewa Pokok -->
                        <tr>
                            <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 500;">Sewa Pokok</td>
                            <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700;">{{ $nominalPokokFormatted ?? 'Rp 0' }}</td>
                        </tr>
                        <!-- Denda -->
                        <tr>
                            <td style="padding-bottom: 12px; font-size: 14px; color: #ef4444; font-weight: 800; text-transform: uppercase;">Denda Keterlambatan (5%)</td>
                            <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #ef4444; font-weight: 900;">{{ $nominalDendaFormatted ?? 'Rp 0' }}</td>
                        </tr>
                        <!-- Divider -->
                        <tr>
                            <td colspan="2" style="border-top: 4px solid #000000; padding-top: 16px; padding-bottom: 4px;"></td>
                        </tr>
                        <!-- Total -->
                        <tr>
                            <td style="font-size: 15px; color: #000000; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">Total Wajib Bayar</td>
                            <td align="right" style="font-size: 18px; color: #000000; background-color: #facc15; border: 3px solid #000000; padding: 4px 10px; box-shadow: 3px 3px 0px 0px #000000; font-weight: 900;">
                                {{ $nominalTotalFormatted ?? 'Rp 0' }}
                            </td>
                        </tr>
                    </table>
                </td>
            </tr>
        </table>
    @endif
```
- Arti: Kartu rincian putih yang menampilkan nomor kamar, sewa pokok, denda keterlambatan (merah), garis pemisah `4px`, dan total wajib bayar dalam kotak kuning, lalu menutup `@endif`.
- Fungsi: Mencetak `$nomorKamar`, `$nominalPokokFormatted`, `$nominalDendaFormatted`, dan `$nominalTotalFormatted` yang disiapkan oleh `NotifikasiService::kirimReminderJatuhTempo()` (baris 643-648).
- Kegunaan: Memberi transparansi hitung-hitungan sehingga penyewa tahu berapa porsi sewa asli dan berapa tambahan dendanya.
- Manfaat & Dampak: Berbeda dari `tagihan-baru.blade.php`, tabel ini tidak punya baris deposit dan tidak mengecek `> 0` pada denda (karena di cabang ini denda memang diasumsikan berlaku). Jika tagihan tersebut kebetulan juga mengandung deposit, `Total Wajib Bayar` bisa tampak lebih tinggi daripada hasil jumlah dua baris di atasnya.

#### Baris 105-126: Tombol CTA dinamis, catatan kaki, dan penutup section
```blade
    <!-- Action Button -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="margin-bottom: 28px;">
        <tr>
            <td align="left">
                <table border="0" cellpadding="0" cellspacing="0">
                    <tr>
                        <td align="center" bgcolor="{{ $btnBg }}" style="border: 4px solid #000000; box-shadow: 6px 6px 0px 0px {{ $btnShadow }};">
                            <a href="{{ $urlTagihan ?? route('penyewa.login') }}" target="_blank" style="display: inline-block; padding: 14px 28px; font-size: 14px; font-weight: 900; color: {{ $btnColor }}; text-decoration: none; text-transform: uppercase; letter-spacing: 0.5px;">
                                {{ $btnText }} &rarr;
                            </a>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>

    <p style="margin: 24px 0 0 0; color: #7f7f7f; font-size: 12px; font-style: italic; font-weight: 700; text-transform: uppercase;">
        // ABAIKAN JIKA PEMBAYARAN TELAH DILAKUKAN. SILAKAN HUBUNGI ADMIN JIKA TERJADI KESALAHAN PENCATATAN.
    </p>
@endsection
```
- Arti: Tombol aksi bersama yang warna dan teksnya mengambil variabel dari blok `@php` di baris 3-9, diikuti catatan kaki dan penutup `@endsection`.
- Fungsi: Menyisipkan `$btnBg`, `$btnShadow`, `$btnColor`, dan `$btnText` ke atribut HTML/CSS, serta mengarahkan tautan ke `$urlTagihan` (di `NotifikasiService` baris 649 diarahkan ke `/penyewa/tagihan`) dengan fallback `route('penyewa.login')`.
- Kegunaan: Membawa penyewa langsung ke daftar tagihan mereka untuk menyelesaikan pembayaran.
- Manfaat & Dampak: Satu tombol bersama mengurangi duplikasi markup untuk kedua mode. Karena keempat variabel tombol dihitung dari literal warna hardcoded di `@php` (bukan input pengguna), penyisipannya ke atribut `style` dan `bgcolor` tetap aman dari injeksi CSS.

**Catatan Baris Kritis**
- Baris 4: Kondisi `($type ?? '') === 'denda'` sensitif terhadap huruf besar/kecil dan spasi. Jika pemanggil mengirim string lain, template diam-diam mengirim isi pengingat bebas denda padahal denda sebenarnya sudah tercatat.
- Baris 42, 65, dan 85: Angka tarif denda `5%` ditulis langsung di teks Blade, bukan diambil dari `Setting::get('denda_flat_persen')` seperti yang dilakukan `PenyewaController::exportPdf()` untuk `pdf/laporan-penyewa.blade.php`. Jika admin mengubah persentase denda di pengaturan, isi email akan menyimpang dari nominal rupiah yang dihitung sistem.
- Baris 36 dan 68-102: Tidak ada baris deposit di mode keringanan maupun mode denda. Untuk tagihan awal yang menanggung uang jaminan, angka pokok plus denda belum tentu sama dengan `$nominalTotalFormatted`.
- Baris 112: Tag `<a>` memakai `target="_blank"` tanpa `rel="noopener noreferrer"`.

---

## `resources/views/emails/welcome-penyewa.blade.php` (74 baris)

**Konteks File**
Template ini menyambut penyewa yang akun dan kamarnya baru resmi berstatus aktif. File dipanggil di dua tempat dalam `App\Services\NotifikasiService` melalui `App\Mail\NotificationMail`: saat admin mendaftarkan penyewa baru di `kirimNotifikasiWelcomePenyewa()` (baris 139, event `welcome_penyewa`) dan saat penyewa reservasi berpindah menjadi penghuni aktif di `kirimNotifikasiTransisiPenyewa()` (baris 274, event `transisi_aktif`). Layout induknya tetap `resources/views/layouts/email.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Layout, judul, dan banner penyambutan kuning
```blade
@extends('layouts.email')

@section('title', 'Selamat Datang di Asri Boarding House!')

@section('content')
    <!-- Welcome Header -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #fde047; border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000; margin-bottom: 28px;">
        <tr>
            <td style="padding: 24px; text-align: center;">
                <span style="font-size: 40px; line-height: 1; display: block; margin-bottom: 12px;">🏠</span>
                <h2 style="margin: 0; color: #000000; font-size: 20px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">SELAMAT DATANG PENYEWA BARU!</h2>
            </td>
        </tr>
    </table>
```
- Arti: Mewarisi `layouts.email`, mengatur judul sambutan, dan menampilkan kotak banner kuning cerah `#fde047` berisi ikon rumah berukuran `40px` serta heading `SELAMAT DATANG PENYEWA BARU!`.
- Fungsi: Merender banner berbasis tabel satu sel dengan inline CSS dan emoji Unicode.
- Kegunaan: Menandai momen onboarding ketika penyewa resmi diterima masuk kost.
- Manfaat & Dampak: Warna `#fde047` sedikit lebih terang daripada `#facc15` yang dipakai pada header `layouts.email`, memberi kontras halus antara header layout dan banner konten tanpa keluar dari palet kuning proyek.

#### Baris 16-19: Sapaan personal dan konfirmasi status kamar aktif
```blade
    <h2 style="margin-top: 0; margin-bottom: 12px; color: #000000; font-size: 18px; font-weight: 900;">Halo, {{ $namaPenyewa ?? 'Penyewa' }}! 👋</h2>
    <p style="margin: 0 0 24px 0; color: #000000; font-size: 15px; line-height: 24px; font-weight: 500;">
        Selamat bergabung sebagai penyewa resmi di <strong>Asri Boarding House</strong>! Kamar Anda kini telah resmi <strong>AKTIF</strong> dan siap dihuni.
    </p>
```
- Arti: Heading sapaan memakai nama penyewa (di sini tidak memakai `text-transform: uppercase` seperti `broadcast-kustom` atau `tagihan-baru`), diikuti paragraf pengumuman bahwa kamar sudah aktif.
- Fungsi: Mencetak `$namaPenyewa` dengan escaping HTML dan fallback `'Penyewa'`.
- Kegunaan: Memberi konfirmasi awal bagi calon penghuni (terutama setelah verifikasi reservasi) bahwa mereka sudah resmi bisa menempati kamar.
- Manfaat & Dampak: Nada kalimatnya ramah dan ringkas. Namun template mengasumsikan penyewa memang sudah aktif, sehingga tidak cocok dipakai sebelum admin menekan tombol konfirmasi.

#### Baris 21-48: Kartu detail kamar dan status hunian
```blade
    <!-- Detail Kamar -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="background-color: #ffffff; border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000; margin-bottom: 28px;">
        <tr>
            <td style="padding: 20px;">
                <table border="0" cellpadding="0" cellspacing="0" width="100%">
                    <!-- Nomor Kamar -->
                    <tr>
                        <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700; text-transform: uppercase;">Nomor Kamar</td>
                        <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 900;">No. {{ $nomorKamar ?? '-' }}</td>
                    </tr>
                    <!-- Harga Sewa -->
                    @if(!empty($hargaSewa))
                    <tr>
                        <td style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 700; text-transform: uppercase;">Harga Sewa</td>
                        <td align="right" style="padding-bottom: 12px; font-size: 14px; color: #000000; font-weight: 900;">{{ $hargaSewa }}</td>
                    </tr>
                    @endif
                    <!-- Status -->
                    <tr>
                        <td style="font-size: 14px; color: #000000; font-weight: 700; text-transform: uppercase;">Status Hunian</td>
                        <td align="right" style="font-size: 14px;">
                            <span style="background-color: #86efac; border: 1.5px solid #000000; padding: 2px 8px; font-weight: 900; color: #000000;">AKTIF</span>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
```
- Arti: Kartu putih menampilkan nomor kamar, baris opsional harga sewa, dan badge hijau `AKTIF`.
- Fungsi: Mencetak `$nomorKamar` (fallback `'-'`), lalu mengecek `!empty($hargaSewa)` sebelum merender baris harga sewa. Di `NotifikasiService` baris 128 dan 263, `$hargaSewa` dikirim sebagai string seperti `'Rp 1.500.000/bulan'` jika relasi kamar ada, atau `null` jika tidak ada.
- Kegunaan: Memberi ringkasan cepat alokasi kamar dan tarif bulanan agar penyewa bisa langsung memeriksa bila ada salah penempatan kamar.
- Manfaat & Dampak: Menggunakan `empty()` aman meskipun variabel `$hargaSewa` sama sekali tidak didefinisikan. Namun secara umum `empty('0')` di PHP bernilai `true`, sehingga bila suatu saat dikirim string `'0'`, baris harga ikut disembunyikan.

#### Baris 50-74: Pengenalan portal, tombol CTA, dan penutup section
```blade
    <p style="margin: 0 0 20px 0; color: #000000; font-size: 14px; line-height: 22px; font-weight: 500;">
        Gunakan portal penyewa kami untuk memantau tagihan, melaporkan keluhan, serta berkomunikasi langsung dengan tim manajemen.
    </p>

    <!-- CTA Button -->
    <table border="0" cellpadding="0" cellspacing="0" width="100%">
        <tr>
            <td align="left" style="padding-bottom: 24px;">
                <table border="0" cellpadding="0" cellspacing="0">
                    <tr>
                        <td align="center" bgcolor="#fde047" style="border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; -webkit-box-shadow: 4px 4px 0px 0px #000000;">
                            <a href="{{ $urlDashboard ?? '#' }}" target="_blank" style="display: inline-block; padding: 14px 28px; font-size: 14px; font-weight: 900; color: #000000; text-decoration: none; text-transform: uppercase; letter-spacing: 0.5px;">
                                BUKA PORTAL PENYEWA &rarr;
                            </a>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>

    <p style="margin: 0; color: #7f7f7f; font-size: 12px; font-style: italic; font-weight: 700; text-transform: uppercase;">
        // SELAMAT BERISTIRAHAT &mdash; MANAJEMEN ASRI BOARDING HOUSE
    </p>
@endsection
```
- Arti: Paragraf singkat tentang fungsi portal penyewa, tombol kuning `BUKA PORTAL PENYEWA`, kalimat penutup manajemen, dan `@endsection`.
- Fungsi: Menyisipkan `$urlDashboard` ke `href` (fallback `'#'`) dan membuka link di tab baru. `NotifikasiService` mengisi variabel ini dengan `rtrim(config('app.url'), '/') . '/penyewa/dashboard'`.
- Kegunaan: Mengarahkan penghuni baru masuk ke dashboard aktif untuk mengecek tagihan, keluhan, dan notifikasi.
- Manfaat & Dampak: Berbeda dengan `broadcast-kustom.blade.php` yang jatuh ke `route('penyewa.login')`, template ini memakai fallback `'#'` sehingga tidak akan memicu error route saat diuji terisolasi, tapi tombol menjadi tidak berfungsi bila pemanggil lupa mengirim URL.

**Catatan Baris Kritis**
- Baris 32: Pengecekan `!empty($hargaSewa)` akan menganggap `null`, `''`, `0`, dan `'0'` sebagai kosong. Untuk string terformat dari `NotifikasiService` (`'Rp .../bulan'`) ini aman, tapi perlu diingat bila format input berubah ke angka mentah.
- Baris 42: Badge `AKTIF` di-hardcode tanpa membaca status penyewa dari model.
- Baris 61: URL default yang dikirim `NotifikasiService` adalah `/penyewa/dashboard`, yang di `routes/web.php:202` dan `224` dilindungi middleware `auth`, `role:penyewa`, `ensure.profile.complete`, `ensure.password.changed`, dan `ensure.tenant.active`. Jika email dikirim sebelum status aktif tersimpan (atau penyewa baru dibuat admin dan belum mengganti password/melengkapi profil), mereka akan dialihkan ke halaman login atau form wajib tersebut terlebih dahulu. Tag `<a>` juga belum mencantumkan `rel="noopener noreferrer"`.

---

## `resources/views/nota/cetak.blade.php` (494 baris)

**Konteks File**
Halaman HTML mandiri (tidak memakai `@extends`) yang menyajikan pratinjau nota pembayaran di browser sekaligus tombol untuk mengunduh PDF langsung dari sisi klien memakai `html2pdf.js`. File ini dikembalikan oleh dua controller: `App\Http\Controllers\Admin\TagihanController::cetakNota()` (baris 86, route `admin.nota.cetak` di `GET /admin/nota/{pembayaran}/cetak`) dan `App\Http\Controllers\Penyewa\TagihanController::cetakNota()` (baris 88, route `penyewa.nota.cetak` di `GET /penyewa/nota/{pembayaran}/cetak`). Di sisi penyewa, akses dijaga oleh `PembayaranPolicy::downloadNota` serta middleware `ensure.tenant.active` agar penyewa hanya bisa mencetak notanya sendiri. Kedua controller menyuplai tujuh variabel: `$pembayaran`, `$tagihan`, `$penyewa`, `$nominalDeposit`, `$appName`, `$contactAddress`, dan `$contactWhatsapp`.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Deklarasi HTML5, judul tab, font Google, dan CDN `html2pdf.js`
```blade
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Nota Pembayaran &mdash; {{ $pembayaran->transaction_id }}</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```
- Arti: Pembuka dokumen HTML5 berbahasa Indonesia dengan viewport responsif, judul tab berisi ID transaksi, tautan font `Inter` (bobot 400, 700, 900), serta script library `html2pdf.js` versi `0.10.1` dari CDN Cloudflare.
- Fungsi: Browser mencetak `$pembayaran->transaction_id` ke judul tab (dengan escaping HTML), menyiapkan koneksi ke Google Fonts, lalu mengunduh bundle `html2pdf.js` (yang sudah membungkus `html2canvas` dan `jsPDF`) sebelum merender `<body>`. Atribut `crossorigin="anonymous"` dan `referrerpolicy="no-referrer"` membatasi pengiriman cookie dan header referrer ke CDN.
- Kegunaan: Menyediakan mesin pembuat PDF 100% di sisi browser agar server Laravel bebas dari beban CPU/RAM saat banyak penyewa atau admin mengunduh nota.
- Manfaat & Dampak: Karena halaman berdiri sendiri tanpa `@vite`, ukuran paketnya ringan dan tidak terpengaruh tema dark mode Tailwind. Namun pemuatan script dari CDN tanpa atribut `integrity` (SRI) berarti halaman bergantung pada koneksi internet ke `cdnjs.cloudflare.com`; kalau diblokir atau offline, tombol `Download PDF` akan gagal total.

#### Baris 10-24: Reset CSS dan tata letak dasar `body`
```css
    <style>
        /* ====================================================
         * BASE RESET & TYPOGRAPHY
         * ==================================================== */
        *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            font-family: 'Inter', 'Helvetica Neue', Arial, sans-serif;
            background-color: #f1f5f9;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 32px 16px;
        }
```
- Arti: Menyamakan perhitungan `box-sizing: border-box` dan menolkan margin/padding semua elemen, lalu memusatkan isi halaman secara vertikal di atas latar abu-abu muda `#f1f5f9`.
- Fungsi: `display: flex` dengan `flex-direction: column` dan `align-items: center` menumpuk `.action-bar` tepat di atas `#nota-container` di tengah layar, dengan `min-height: 100vh` agar latar abu-abu mengisi penuh tinggi jendela.
- Kegunaan: Memberi efek selembar kertas putih yang diletakkan di atas meja abu-abu saat pratinjau di layar desktop maupun ponsel.
- Manfaat & Dampak: Reset `box-sizing` mencegah border `3px` dan padding `8mm` membuat elemen nota meluber melebihi lebar yang ditentukan (`138mm`).

#### Baris 26-44: Styling bilah aksi atas (`.action-bar`)
```css
        /* ====================================================
         * TOP ACTION BAR (tidak masuk ke dalam PDF)
         * ==================================================== */
        .action-bar {
            width: 100%;
            max-width: 580px;
            margin-bottom: 24px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }
        .action-bar-title {
            font-size: 13px;
            font-weight: 900;
            color: #1e293b;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
```
- Arti: Mengatur baris kontrol di atas kartu nota selebar maksimal `580px`, dengan tombol kiri, label judul di tengah, dan tombol kanan sejajar horizontal.
- Fungsi: `justify-content: space-between` mendorong tombol Kembali ke ujung kiri dan Download PDF ke ujung kanan. Elemen ini berada di luar `#nota-container` sehingga tidak ikut dirender `html2pdf.js`.
- Kegunaan: Menampung navigasi balik dan tombol aksi cetak tanpa mencemari hasil file PDF nota.
- Manfaat & Dampak: Pada layar sangat sempit (misal di bawah `360px`), `flex-wrap` tidak dipasang, jadi teks `Pratinjau Nota Pembayaran` bisa terhimpit di antara dua tombol.

#### Baris 45-75: Styling tombol `Download PDF` dan seluruh state-nya
```css
        .btn-download {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 10px 20px;
            background-color: #facc15;
            color: #000000;
            font-family: 'Inter', sans-serif;
            font-size: 13px;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            border: 3px solid #000000;
            box-shadow: 4px 4px 0px 0px #000000;
            cursor: pointer;
            transition: transform 0.08s ease, box-shadow 0.08s ease;
            background-clip: padding-box;
        }
        .btn-download:hover {
            transform: translate(-2px, -2px);
            box-shadow: 6px 6px 0px 0px #000000;
        }
        .btn-download:active {
            transform: translate(2px, 2px);
            box-shadow: 2px 2px 0px 0px #000000;
        }
        .btn-download.loading {
            opacity: 0.65;
            cursor: not-allowed;
            pointer-events: none;
        }
```
- Arti: Mendefinisikan tombol kuning `#facc15` bergaya neobrutalisme lengkap dengan efek terangkat saat `:hover`, efek tertekan saat `:active`, dan keadaan nonaktif saat class `.loading` terpasang.
- Fungsi: Saat disentuh kursor, tombol bergeser `-2px` ke kiri-atas dan bayangannya memanjang jadi `6px`. Ketika `downloadPdf()` menambahkan class `.loading`, transparansi turun ke `0.65` dan `pointer-events: none` memblokir klik ganda.
- Kegunaan: Memberi umpan balik visual yang jelas saat pengguna mengklik unduh nota dan mencegah dua file PDF ter-generate bersamaan.
- Manfaat & Dampak: Karena `pointer-events: none` memblokir semua klik, class `.loading` wajib dicabut lagi setelah proses selesai atau gagal; kalau tidak, pengguna tidak bisa mengklik tombol lagi tanpa memuat ulang halaman.

#### Baris 76-95: Styling tombol `Kembali` (`.btn-back`)
```css
        .btn-back {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 8px 14px;
            background-color: #ffffff;
            color: #000000;
            font-family: 'Inter', sans-serif;
            font-size: 12px;
            font-weight: 700;
            border: 2px solid #000000;
            box-shadow: 2px 2px 0px 0px #000000;
            cursor: pointer;
            text-decoration: none;
            transition: transform 0.08s ease, box-shadow 0.08s ease;
        }
        .btn-back:hover {
            transform: translate(-1px, -1px);
            box-shadow: 3px 3px 0px 0px #000000;
        }
```
- Arti: Tombol sekunder putih berborder `2px` dan bayangan `2px` dengan ukuran sedikit lebih kecil dibanding tombol unduh.
- Fungsi: Menghilangkan garis bawah default tag `<a>` (`text-decoration: none`) dan memberi animasi geser `-1px` saat di-hover.
- Kegunaan: Memberi hierarki visual yang lebih rendah untuk tombol navigasi balik dibanding aksi utama `Download PDF`.
- Manfaat & Dampak: Kontras bobot visual (`2px` putih vs `3px` kuning) membuat mata pengguna langsung fokus pada aksi mengunduh nota.

#### Baris 97-111: Kontainer kertas nota (`#nota-container`)
```css
        /* ====================================================
         * NOTA CONTAINER (yang akan dirender jadi PDF)
         * ==================================================== */
        #nota-container {
            width: 138mm;
            max-width: 100%;
            background-color: #ffffff;
            border: 3px solid #000000;
            box-shadow: 4px 4px 0px 0px #000000;
            padding: 8mm;
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            font-size: 8.5px;
            line-height: 1.35;
            color: #000000;
        }
```
- Arti: Membungkus seluruh isi nota dengan lebar `138mm` (mendekati lebar kertas A5 `148mm` dikurangi margin kiri-kanan `5mm`), padding dalam `8mm`, dan font sistem sans-serif berukuran `8.5px`.
- Fungsi: `max-width: 100%` memungkinkan kotak mengecil di layar ponsel. Di dalam nota, font sengaja diganti dari `Inter` ke `'Helvetica Neue', Helvetica, Arial, sans-serif` agar sesuai dengan template Dompdf dan tidak terkendala pemuatan font eksternal saat `html2canvas` memotret DOM.
- Kegunaan: Menjadi target elemen tunggal yang dilempar ke `html2pdf().from(element)` untuk dicetak menjadi PDF ukuran A5 portrait.
- Manfaat & Dampak: Ukuran `138mm` menjaga proporsi pratinjau di layar sedekat mungkin dengan hasil PDF A5 (148mm - 5mm - 5mm = 138mm).

#### Baris 113-143: Styling tabel header nota
```css
        /* ====================================================
         * HEADER
         * ==================================================== */
        .header-table {
            width: 100%;
            table-layout: fixed;
            border-collapse: collapse;
            margin-bottom: 16px;
            border: 3px solid #000000;
            background-color: #facc15;
            box-shadow: 4px 4px 0px 0px #000000;
        }
        .header-table td { vertical-align: middle; padding: 10px 14px; }
        .header-table td:first-child { width: 46%; }
        .brand-title {
            font-size: 17px;
            font-weight: 900;
            color: #000000;
            text-transform: uppercase;
            margin: 0;
            letter-spacing: 0.5px;
        }
        .brand-subtitle {
            font-size: 8px;
            font-weight: bold;
            color: #000000;
            margin: 2px 0 0 0;
            text-transform: uppercase;
        }
        .header-right { width: 54%; text-align: right; font-size: 8px; color: #000000; font-weight: bold; overflow-wrap: break-word; word-break: break-word; }
```
- Arti: Header nota kuning berborder `3px` yang membagi lebar menjadi 46% untuk nama dan subjudul kost di kiri, serta 54% untuk alamat dan WhatsApp di kanan.
- Fungsi: `table-layout: fixed` mengunci proporsi 46/54 agar alamat yang panjang tidak menggencet kolom nama kost, sementara `overflow-wrap: break-word` dan `word-break: break-word` memecah teks panjang ke baris baru.
- Kegunaan: Menampilkan identitas resmi pengelola kost di bagian paling atas nota.
- Manfaat & Dampak: Tanpa `table-layout: fixed`, alamat dengan string panjang tanpa spasi bisa mendorong border kanan header keluar dari `#nota-container`.

#### Baris 144-180: Styling tabel meta (kartu info penyewa dan pembayaran)
```css
        /* ====================================================
         * META TABLE (Info Penyewa + Info Pembayaran)
         * ==================================================== */
        .meta-table { width: 100%; table-layout: fixed; border-collapse: collapse; margin-bottom: 16px; }
        .meta-table td { width: 50%; vertical-align: top; }
        .section-title {
            font-size: 10px;
            font-weight: 900;
            color: #000000;
            background-color: #facc15;
            border: 3px solid #000000;
            box-shadow: 2px 2px 0px 0px #000000;
            display: inline-block;
            padding: 3px 8px;
            margin-bottom: 8px;
            text-transform: uppercase;
        }
        .info-card {
            background-color: #ffffff;
            border: 3px solid #000000;
            padding: 6px 8px;
            margin-right: 6px;
            min-height: 72px;
            box-shadow: 3px 3px 0px 0px #000000;
            overflow-wrap: break-word;
        }
        .info-card.right { margin-right: 0; margin-left: 6px; }
        .info-item { margin-bottom: 4px; }
        .info-label {
            color: #000000;
            font-weight: bold;
            text-transform: uppercase;
            display: inline-block;
            width: 65px;
            font-size: 7.5px;
        }
        .info-value { font-weight: 900; color: #000000; overflow-wrap: break-word; }
```
- Arti: Membagi area metadata menjadi dua kolom sama lebar (50/50), masing-masing memiliki judul label kuning `.section-title` dan kotak putih `.info-card` setinggi minimal `72px` dengan jarak tengah total `12px` (`margin-right: 6px` + `margin-left: 6px`).
- Fungsi: `.info-label` memakai `display: inline-block; width: 65px;` sehingga titik dua (`:`) pada setiap baris sejajar vertikal. `overflow-wrap: break-word` mencegah nomor invoice panjang meluber keluar kartu.
- Kegunaan: Menampung blok `Ditagihkan Kepada` di kiri dan `Detail Pembayaran` di kanan secara berdampingan.
- Manfaat & Dampak: `min-height: 72px` menjaga tinggi kedua kartu seimbang saat kartu kiri hanya 3 baris sementara kartu kanan memuat info bank/VA tambahan.

#### Baris 182-218: Styling tabel rincian tagihan (`.details-table`)
```css
        /* ====================================================
         * DETAILS TABLE (Rincian Tagihan)
         * ==================================================== */
        .details-table {
            width: 100%;
            table-layout: fixed;
            border-collapse: collapse;
            margin-bottom: 18px;
            border: 3px solid #000000;
            box-shadow: 3px 3px 0px 0px #000000;
        }
        .details-table th {
            background-color: #facc15;
            color: #000000;
            font-weight: 900;
            text-transform: uppercase;
            font-size: 8px;
            padding: 6px 8px;
            border-bottom: 3px solid #000000;
            text-align: left;
        }
        .details-table td {
            padding: 7px 8px;
            border-bottom: 2px solid #000000;
            font-size: 8.5px;
            background-color: #ffffff;
            color: #000000;
            overflow-wrap: break-word;
        }
        .details-table td.amount { text-align: right; font-weight: 900; white-space: nowrap; }
        .details-table tr.total-row td {
            font-weight: 900;
            background-color: #facc15;
            border-top: 3px solid #000000;
            border-bottom: none;
            font-size: 9px;
        }
```
- Arti: Gaya tabel rincian biaya dengan kepala kuning, baris putih dipisah garis hitam `2px`, kolom nominal rata kanan tanpa patah baris (`white-space: nowrap`), dan baris total berlatar kuning.
- Fungsi: `border-collapse: collapse` menyatukan garis antar sel, sedangkan `border-bottom: none` pada `tr.total-row td` menghindari penumpukan garis dengan border luar tabel `3px`.
- Kegunaan: Memformat daftar item sewa pokok, deposit (jika ada), denda (jika ada), dan total pembayaran lunas.
- Manfaat & Dampak: `white-space: nowrap` pada `.amount` menjaga angka seperti `Rp 1.500.000` tetap berada dalam satu baris rapi.

#### Baris 220-274: Styling footer (stempel, area tanda tangan, dan catatan sistem)
```css
        /* ====================================================
         * FOOTER TABLE (Stamp + Tanda Tangan)
         * ==================================================== */
        .footer-table {
            width: 100%;
            table-layout: fixed;
            border-collapse: collapse;
            margin-top: 22px;
            border-top: 2px solid #000000;
        }
        .footer-left { vertical-align: top; padding-top: 10px; }
        .footer-right { text-align: right; vertical-align: top; padding-top: 10px; }
        .stamp {
            border: 3px solid #000000;
            color: #000000;
            background-color: #22c55e;
            font-weight: 900;
            text-transform: uppercase;
            padding: 6px 14px;
            font-size: 14px;
            display: inline-block;
            transform: rotate(-6deg);
            letter-spacing: 1px;
            box-shadow: 2px 2px 0px 0px #000000;
        }
        .signature-area {
            display: block;
            margin-left: auto;
            text-align: center;
            width: 130px;
            background-color: #ffffff;
            border: 2px solid #000000;
            padding: 6px;
            box-shadow: 2px 2px 0px 0px #000000;
        }
        .signature-title {
            font-size: 7.5px;
            font-weight: 900;
            text-transform: uppercase;
            color: #000000;
            margin-bottom: 25px;
        }
        .signature-line { border-bottom: 2px solid #000000; margin-bottom: 2px; }
        .signature-name { font-weight: 900; font-size: 8px; color: #000000; text-transform: uppercase; }
        .system-note {
            margin-top: 18px;
            font-size: 7.5px;
            font-weight: bold;
            color: #000000;
            text-align: center;
            border-top: 2px dashed #000000;
            padding-top: 8px;
            line-height: 1.3;
            text-transform: uppercase;
        }
```
- Arti: Mengatur bagian bawah nota yang berisi stempel hijau `LUNAS` miring `-6deg` di kiri, kotak tanda tangan `130px` menempel kanan (`margin-left: auto`), dan catatan kaki bertulisan kapital dengan garis putus-putus di atasnya.
- Fungsi: `transform: rotate(-6deg)` memiringkan stempel layaknya cap tinta fisik, sementara `margin-bottom: 25px` pada `.signature-title` menyisakan ruang kosong untuk tanda tangan basah bila nota dicetak ke kertas.
- Kegunaan: Memberi penanda visual pengesahan pembayaran di bawah tabel rincian.
- Manfaat & Dampak: Berbeda dengan `pdf/nota-pembayaran.blade.php` yang memakai `display: inline-block` pada `.signature-area`, versi ini memakai `display: block; margin-left: auto;` agar posisi rata kanan konsisten saat ditangkap `html2canvas`.

#### Baris 276-285: Animasi spinner dan aturan `@media print`
```css
        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        .icon-spin { animation: spin 1s linear infinite; display: inline-block; }

        @media print {
            body { background: white; padding: 0; }
            .action-bar { display: none !important; }
            #nota-container { border: none; box-shadow: none; padding: 0; }
        }
    </style>
</head>
```
- Arti: Mendefinisikan animasi putar 360 derajat untuk ikon pemrosesan `.icon-spin`, lalu aturan cetak browser (`Ctrl+P`) yang memutihkan latar, menyembunyikan `.action-bar`, dan melepas border/bayangan luar `#nota-container`.
- Fungsi: `display: inline-block` pada `.icon-spin` dibutuhkan karena `transform: rotate()` tidak berefek pada elemen `inline` biasa. Saat pengguna menekan `Ctrl+P`, browser otomatis menerapkan blok `@media print`.
- Kegunaan: Memberi opsi cetak langsung lewat dialog print browser (selain tombol `html2pdf.js`) serta memutar simbol `&#8635;` saat PDF sedang dibuat.
- Manfaat & Dampak: `@media print` berfungsi sebagai jalur cadangan yang berguna bila CDN `html2pdf.js` sedang tidak bisa dijangkau.

#### Baris 286-303: Pembuka `body` dan bilah aksi atas
```blade
<body>

    {{-- ============================================================
         ACTION BAR — Tidak masuk ke dalam PDF
         ============================================================ --}}
    <div class="action-bar" id="action-bar">
        <a href="javascript:history.back()" class="btn-back">
            &#8592; Kembali
        </a>
        <span class="action-bar-title">Pratinjau Nota Pembayaran</span>
        <button class="btn-download" id="btn-download" onclick="downloadPdf()">
            <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" fill="currentColor" viewBox="0 0 16 16">
                <path d="M.5 9.9a.5.5 0 0 1 .5.5v2.5a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1v-2.5a.5.5 0 0 1 1 0v2.5a2 2 0 0 1-2 2H2a2 2 0 0 1-2-2v-2.5a.5.5 0 0 1 .5-.5z"/>
                <path d="M7.646 11.854a.5.5 0 0 0 .708 0l3-3a.5.5 0 0 0-.708-.708L8.5 10.293V1.5a.5.5 0 0 0-1 0v8.793L5.354 8.146a.5.5 0 1 0-.708.708l3 3z"/>
            </svg>
            Download PDF
        </button>
    </div>
```
- Arti: Bilah kontrol berisi tautan kembali via `javascript:history.back()`, teks label `Pratinjau Nota Pembayaran`, dan tombol `Download PDF` dengan ikon SVG inline.
- Fungsi: Komentar Blade `{{-- ... --}}` dibuang saat kompilasi sehingga tidak tampil di HTML sumber. Mengklik `#btn-download` memanggil fungsi global `downloadPdf()` yang didefinisikan di baris 434.
- Kegunaan: Memberi navigasi dan pemicu unduh untuk admin maupun penyewa tanpa harus menyertakan URL balik yang berbeda-beda antar peran.
- Manfaat & Dampak: Ikon SVG inline memuat seketika tanpa request file tambahan. Kekurangannya, jika nota dibuka di tab baru (riwayat browser kosong), `javascript:history.back()` tidak melakukan aksi apa pun.

#### Baris 305-322: Pembuka `#nota-container` dan tabel header brand
```blade
    {{-- ============================================================
         NOTA CONTAINER — Isi yang akan dirender menjadi PDF
         ============================================================ --}}
    <div id="nota-container">

        {{-- Header --}}
        <table class="header-table">
            <tr>
                <td>
                    <h1 class="brand-title">{{ $appName }}</h1>
                    <p class="brand-subtitle">Sistem Manajemen Kost Modern &amp; Terintegrasi</p>
                </td>
                <td class="header-right">
                    <strong>Alamat:</strong> {{ $contactAddress ?? '-' }}<br>
                    <strong>WhatsApp:</strong> {{ $contactWhatsapp ?? '-' }}
                </td>
            </tr>
        </table>
```
- Arti: Membuka kontainer nota dan mengisi header kuning dengan nama aplikasi `$appName`, subjudul statis, alamat, dan nomor WhatsApp pengelola.
- Fungsi: `$appName` diambil controller dari `Setting::get('logo_text', 'Asri Boarding House')`, sementara `$contactAddress` dan `$contactWhatsapp` diambil dari `Setting::get(...)` dan dilindungi fallback `?? '-'`.
- Kegunaan: Menampilkan identitas serta kontak kost yang bisa dihubungi penyewa langsung pada lembar bukti pembayaran.
- Manfaat & Dampak: Karena membaca dari tabel `settings` (bukan teks statis), perubahan nama atau nomor WhatsApp di panel pengaturan langsung tercermin pada nota baru maupun lama yang dicetak ulang.

#### Baris 324-343: Kartu kiri `Ditagihkan Kepada` (info penyewa)
```blade
        {{-- Info Penyewa & Detail Pembayaran --}}
        <table class="meta-table">
            <tr>
                <td>
                    <div class="section-title">Ditagihkan Kepada</div>
                    <div class="info-card">
                        <div class="info-item">
                            <span class="info-label">Nama</span>
                            <span class="info-value">: {{ $penyewa?->user?->nama ?? '-' }}</span>
                        </div>
                        <div class="info-item">
                            <span class="info-label">Kamar</span>
                            <span class="info-value">: Kamar {{ $penyewa?->kamar?->nomor_kamar ?? '-' }}</span>
                        </div>
                        <div class="info-item">
                            <span class="info-label">Tipe</span>
                            <span class="info-value">: {{ ucfirst($penyewa?->kamar?->tipe ?? '-') }}</span>
                        </div>
                    </div>
                </td>
```
- Arti: Kolom kiri tabel meta yang menampilkan nama penghuni, nomor kamar, dan tipe kamar (dengan huruf awal kapital via `ucfirst`).
- Fungsi: Operator nullsafe `?->` merantai akses `$penyewa?->user?->nama` dan `$penyewa?->kamar?->...` dengan aman. Controller sudah melakukan eager loading `['tagihan.penyewa.user', 'tagihan.penyewa.kamar']` sebelum merender view agar tidak memicu query N+1.
- Kegunaan: Mengidentifikasi siapa pemilik tagihan dan kamar mana yang dibayarkan.
- Manfaat & Dampak: Penggunaan `?->` mencegah fatal error jika data penyewa, user, atau kamar pernah terhapus (soft delete tanpa `withTrashed`) pada transaksi lama.

#### Baris 344-368: Kartu kanan `Detail Pembayaran` (termasuk bank dan VA opsional)
```blade
                <td>
                    <div class="section-title" style="margin-left:6px;">Detail Pembayaran</div>
                    <div class="info-card right">
                        <div class="info-item">
                            <span class="info-label">No. Invoice</span>
                            <span class="info-value">: {{ $pembayaran->transaction_id ?? '-' }}</span>
                        </div>
                        <div class="info-item">
                            <span class="info-label">Tanggal</span>
                            <span class="info-value">: {{ $pembayaran->tanggal_bayar?->translatedFormat('d M Y H:i') ?? '-' }}</span>
                        </div>
                        <div class="info-item">
                            <span class="info-label">Metode</span>
                            <span class="info-value">: {{ ucfirst($pembayaran->payment_type ?? 'Cash') }}</span>
                        </div>
                        @if(!empty($pembayaran->bank) || !empty($pembayaran->va_number))
                            <div style="font-size:7.5px;color:#000;font-weight:900;margin-top:1px;padding-left:3px;text-transform:uppercase;">
                                @if(!empty($pembayaran->bank))<strong>{{ strtoupper($pembayaran->bank) }}</strong>@endif
                                @if(!empty($pembayaran->va_number)) VA: {{ $pembayaran->va_number }}@endif
                            </div>
                        @endif
                    </div>
                </td>
            </tr>
        </table>
```
- Arti: Kolom kanan tabel meta yang menampilkan nomor invoice, tanggal bayar, metode pembayaran (fallback `'Cash'`), serta baris tambahan nama bank dan nomor Virtual Account bila tersedia.
- Fungsi: `$pembayaran->tanggal_bayar?->translatedFormat('d M Y H:i')` memformat instance Carbon sesuai locale aplikasi. Blok `@if` di baris 359 hanya muncul jika minimal salah satu dari `bank` atau `va_number` terisi, lalu mengubah nama bank ke huruf besar via `strtoupper()`.
- Kegunaan: Menyimpan jejak audit pembayaran, baik pelunasan tunai di admin (`konfirmasiCash`) maupun transfer Virtual Account dari Midtrans.
- Manfaat & Dampak: Untuk pembayaran tunai atau QRIS yang tidak memiliki nomor VA, kartu kanan tetap ringkas tanpa label `VA:` kosong.

#### Baris 370-405: Konversi nama bulan dan tabel rincian tagihan
```blade
        {{-- Tabel Rincian Tagihan --}}
        @php
            $namaBulanTagihan = !empty($tagihan->periode_bulan) && $tagihan->periode_bulan >= 1 && $tagihan->periode_bulan <= 12
                ? \Carbon\Carbon::createFromDate(null, (int)$tagihan->periode_bulan, 1)->translatedFormat('F')
                : '-';
        @endphp
        <table class="details-table">
            <thead>
                <tr>
                    <th>Rincian Deskripsi</th>
                    <th style="text-align:right;width:35%;">Subtotal</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Sewa Kost Periode <strong>{{ $namaBulanTagihan }} {{ $tagihan->periode_tahun ?? '' }}</strong></td>
                    <td class="amount">Rp {{ number_format($tagihan->nominal_pokok ?? 0, 0, ',', '.') }}</td>
                </tr>
                @if(($nominalDeposit ?? 0) > 0)
                    <tr>
                        <td>Uang Deposit Jaminan Kamar</td>
                        <td class="amount">Rp {{ number_format($nominalDeposit, 0, ',', '.') }}</td>
                    </tr>
                @endif
                @if(($tagihan->nominal_denda ?? 0) > 0)
                    <tr>
                        <td style="color:#ef4444;font-weight:bold;">Denda Keterlambatan</td>
                        <td class="amount" style="color:#ef4444;">Rp {{ number_format($tagihan->nominal_denda, 0, ',', '.') }}</td>
                    </tr>
                @endif
                <tr class="total-row">
                    <td>Total Pembayaran Lunas</td>
                    <td class="amount">Rp {{ number_format($tagihan->nominal_total ?? 0, 0, ',', '.') }}</td>
                </tr>
            </tbody>
        </table>
```
- Arti: Mengubah angka `periode_bulan` (1 sampai 12) menjadi nama bulan lengkap memakai Carbon, lalu mencetak tabel rincian berisi sewa pokok, deposit (jika `> 0`), denda (jika `> 0`), dan total pembayaran lunas.
- Fungsi: Validasi `>= 1 && <= 12` mencegah Carbon menggeser bulan ketika data korup (misalnya `periode_bulan = 13` atau `99`). Parameter hari `1` pada `createFromDate(null, (int)$tagihan->periode_bulan, 1)` mencegah overflow pada tanggal 29-31 saat bulan target adalah Februari. Semua angka diformat ke Rupiah memakai `number_format(..., 0, ',', '.')`.
- Kegunaan: Merinci komponen biaya yang dibayar oleh penyewa sesuai data `$tagihan` dan selisih `$nominalDeposit` yang dihitung controller (`$tagihan->nominal_total - $tagihan->nominal_pokok - $tagihan->nominal_denda`).
- Manfaat & Dampak: Di kedua `TagihanController`, `$nominalDeposit` tidak dibungkus `max(0, ...)` seperti di `TagihanBulanMail`, tapi pengecekan `($nominalDeposit ?? 0) > 0` di baris 388 tetap menyembunyikannya jika bernilai nol atau negatif.

#### Baris 407-428: Stempel `LUNAS`, area tanda tangan, dan catatan sistem
```blade
        {{-- Stamp LUNAS + Area Tanda Tangan --}}
        <table class="footer-table">
            <tr>
                <td class="footer-left">
                    <div class="stamp">LUNAS</div>
                </td>
                <td class="footer-right">
                    <div class="signature-area">
                        <div class="signature-title">Pengelola Kost</div>
                        <div class="signature-line"></div>
                        <div class="signature-name">{{ $appName }}</div>
                    </div>
                </td>
            </tr>
        </table>

        <div class="system-note">
            Terima kasih atas pembayaran tepat waktu Anda. Nota ini diterbitkan secara otomatis oleh sistem<br>
            dan merupakan bukti transaksi pembayaran yang sah.
        </div>

    </div>{{-- end #nota-container --}}
```
- Arti: Menampilkan cap `LUNAS` di kiri, kotak tanda tangan `Pengelola Kost` dengan nama `$appName` di kanan, dan catatan keabsahan nota otomatis di bagian bawah, lalu menutup `#nota-container`.
- Fungsi: Seluruh elemen di dalam `#nota-container` inilah yang akan difoto oleh `html2canvas` saat pengguna mengunduh PDF.
- Kegunaan: Melengkapi nota dengan elemen pengesahan formal sehingga layak dijadikan arsip bukti pembayaran penyewa.
- Manfaat & Dampak: Karena `LUNAS` tidak dicek secara dinamis, tanggung jawab memastikan hanya pembayaran sah yang boleh masuk ke halaman ini berada sepenuhnya di controller dan policy.

#### Baris 430-441: Awal fungsi `downloadPdf()`, state loading, dan nama file
```blade
    {{-- ============================================================
         SCRIPT: html2pdf.js — 100% berjalan di browser user
         ============================================================ --}}
    <script>
        function downloadPdf() {
            var btn = document.getElementById('btn-download');
            btn.classList.add('loading');
            btn.innerHTML = '<span class="icon-spin">&#8635;</span>&nbsp; Memproses...';

            var element = document.getElementById('nota-container');
            var filename = 'Nota-{{ addslashes($pembayaran->transaction_id) }}.pdf';
```
- Arti: Fungsi klik tombol yang langsung menonaktifkan `#btn-download` dengan class `.loading` dan teks spinner `Memproses...`, mengambil elemen `#nota-container`, lalu merakit nama file PDF berpola `Nota-<transaction_id>.pdf`.
- Fungsi: Blade menyuntikkan hasil `addslashes($pembayaran->transaction_id)` yang juga di-escape oleh `{{ }}` ke dalam literal string JavaScript.
- Kegunaan: Memberi nama file unduhan yang unik per transaksi agar file tidak saling menimpa di folder Downloads pengguna.
- Manfaat & Dampak: Memakai `addslashes()` di dalam `{{ }}` kurang ideal untuk konteks string JS karena karakter kutip atau ampersand diubah ke entitas HTML (seperti `&#039;`); helper Blade `@js(...)` jauh lebih aman dan bersih untuk menyisipkan data PHP ke JavaScript.

#### Baris 442-478: Konfigurasi `html2pdf`, `html2canvas`, callback `onclone`, dan `jsPDF`
```javascript
            var opt = {
                margin:      [5, 5, 5, 5],
                filename:    filename,
                image:       { type: 'jpeg', quality: 0.98 },
                html2canvas: {
                    scale: 2,
                    useCORS: true,
                    logging: false,
                    scrollX: 0,
                    scrollY: 0,
                    x: 0,
                    y: 0,
                    windowWidth: 800,
                    onclone: function(clonedDoc) {
                        var overlay = clonedDoc.querySelector('.html2pdf__overlay');
                        if (overlay) {
                            overlay.style.width = '800px';
                            overlay.style.overflow = 'visible';
                        }
                        var container = clonedDoc.querySelector('.html2pdf__container');
                        if (container) {
                            container.style.left = '0';
                            container.style.right = 'auto';
                            container.style.top = '0';
                            container.style.margin = '0';
                        }
                        var clonedNota = clonedDoc.getElementById('nota-container');
                        if (clonedNota) {
                            clonedNota.style.width = '100%';
                            clonedNota.style.maxWidth = '100%';
                            clonedNota.style.margin = '0';
                            clonedNota.style.boxShadow = 'none';
                        }
                    }
                },
                jsPDF:       { unit: 'mm', format: 'a5', orientation: 'portrait' }
            };
```
- Arti: Objek konfigurasi lengkap untuk `html2pdf`: margin kertas 5mm di keempat sisi, kompresi JPEG kualitas 0.98, ukuran kertas `a5` portrait, dan resolusi tangkapan `html2canvas` `scale: 2` dengan viewport virtual selebar `800px`.
- Fungsi: Callback `onclone` memodifikasi salinan DOM (tanpa mengganggu tampilan asli di layar pengguna). Ia melebarkan `.html2pdf__overlay` ke `800px`, merapatkan `.html2pdf__container` ke pojok kiri-atas `(0, 0)`, serta menyetel `#nota-container` tiruan ke `width: 100%` dan menghapus `boxShadow` luarnya.
- Kegunaan: Mencegah bug klasik `html2pdf.js` di layar ponsel atau saat halaman ter-scroll (seperti hasil PDF terpotong di sisi kanan, bergeser ke tengah, atau muncul halaman kosong kedua karena bayangan kotak keluar batas).
- Manfaat & Dampak: `scale: 2` membuat teks kecil `8.5px` tetap tajam saat dibuka atau dicetak, sementara `logging: false` menjaga console browser tetap bersih. Jika `onclone` dihapus, pengguna HP berlayar sempit bisa mendapatkan PDF yang terpotong sebelah kanan.

#### Baris 480-494: Eksekusi `.save()`, reset tombol, dan penutup dokumen
```javascript
            html2pdf()
                .set(opt)
                .from(element)
                .save()
                .then(function() {
                    btn.classList.remove('loading');
                    btn.innerHTML = '&#10003; Selesai! Download Lagi?';
                    setTimeout(function() {
                        btn.innerHTML = '<svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" fill="currentColor" viewBox="0 0 16 16"><path d="M.5 9.9a.5.5 0 0 1 .5.5v2.5a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1v-2.5a.5.5 0 0 1 1 0v2.5a2 2 0 0 1-2 2H2a2 2 0 0 1-2-2v-2.5a.5.5 0 0 1 .5-.5z"/><path d="M7.646 11.854a.5.5 0 0 0 .708 0l3-3a.5.5 0 0 0-.708-.708L8.5 10.293V1.5a.5.5 0 0 0-1 0v8.793L5.354 8.146a.5.5 0 1 0-.708.708l3 3z"/></svg> Download PDF';
                    }, 2500);
                });
        }
    </script>
</body>
</html>
```
- Arti: Menjalankan pipeline `html2pdf`, memicu unduhan browser via `.save()`, lalu di `.then()` mencopot class `.loading`, mengganti label tombol menjadi `Selesai! Download Lagi?`, dan mengembalikannya ke ikon plus teks `Download PDF` setelah 2,5 detik (`2500` ms).
- Fungsi: `html2pdf()` mengembalikan Promise. Setelah file PDF selesai diunduh ke browser, callback `.then()` berjalan dan menjadwalkan `setTimeout`.
- Kegunaan: Memberi kepastian ke pengguna bahwa unduhan telah selesai dan mengizinkan mereka mengunduh ulang bila perlu.
- Manfaat & Dampak: Tidak ada blok `.catch()` atau `.finally()` pada rantai Promise ini. Jika `html2canvas` melempar error di tengah jalan, tombol `#btn-download` akan macet di status `Memproses...` dengan `pointer-events: none` sampai pengguna menekan refresh.

**Catatan Baris Kritis**
- Baris 6, 314, dan 417: `$pembayaran->transaction_id` dan `$appName` diakses tanpa nullsafe atau fallback `??`. Kalau `$pembayaran` bukan objek atau `$appName` lupa dikirim, view langsung melempar exception.
- Baris 9: Script `html2pdf.bundle.min.js` dimuat dari CDN eksternal tanpa atribut `integrity` (Subresource Integrity). Jika CDN tidak dapat diakses, klik tombol `Download PDF` akan memunculkan `ReferenceError: html2pdf is not defined` (pengguna masih bisa memakai `Ctrl+P` berkat `@media print`).
- Baris 292: `javascript:history.back()` tidak berfungsi bila halaman nota dibuka di tab baru tanpa riwayat navigasi.
- Baris 411: Stempel `LUNAS` ditulis statis tanpa memeriksa status pembayaran. Keamanan dan keabsahan halaman ini bergantung penuh pada `Admin\TagihanController::cetakNota()`, `Penyewa\TagihanController::cetakNota()`, serta `PembayaranPolicy::downloadNota`.
- Baris 440: Merakit `filename` lewat `'Nota-{{ addslashes($pembayaran->transaction_id) }}.pdf'` menggabungkan escaping PHP `addslashes()` dengan HTML escaping `{{ }}` di dalam string JS. Sebaiknya diganti `@js(...)` bila `transaction_id` suatu saat bisa memuat karakter spesial.
- Baris 480-490: Rantai Promise `html2pdf()...save().then(...)` belum memiliki `.catch()`. Kegagalan render di browser akan mengunci tombol `#btn-download` pada state `.loading`.

---

## `resources/views/pdf/layouts/master.blade.php` (199 baris)

**Konteks File**
Master layout bersama untuk seluruh template PDF server-side yang dirender menggunakan `dompdf/dompdf` (`^3.1`, tercatat di `composer.json:10`). Keempat view anak di bawah `resources/views/pdf/` (`laporan-keuangan`, `laporan-pengeluaran`, `laporan-penyewa`, dan `nota-pembayaran`) semuanya memanggil `@extends('pdf.layouts.master')`. Layout ini juga diuji langsung oleh `tests/Feature/PdfMasterLayoutTest.php`. Ia menyediakan enam titik ekstensi Blade: `title`, `page-size`, `page-margin`, `additional-styles`, `content`, serta mekanisme footer ganda (`custom-footer`, `footer-note`, dan `printed-at`).

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Deklarasi dokumen dan design tokens CSS pada `:root`
```blade
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="utf-8">
    <title>@yield('title', 'Dokumen Laporan Kost')</title>
    <style>
        /* CSS Design Tokens - DomPDF 2.0+ Compatible */
        :root {
            --neo-black: #000000;
            --neo-white: #ffffff;
            --neo-yellow: #facc15;
            --neo-green: #22c55e;
            --neo-red: #ef4444;
            --neo-emerald: #34d399;
            --neo-blue: #38bdf8;
            --neo-zebra: #f1f5f9;
        }
```
- Arti: Pembuka HTML5 dengan judul dinamis `@yield('title')` (fallback `'Dokumen Laporan Kost'`), diikuti definisi delapan variabel warna neobrutalisme di dalam `:root`.
- Fungsi: Dompdf 3.1 mengurai seluruh CSS inline ini dan menyelesaikan referensi `var(--neo-*)` pada aturan di bawahnya (dukungan CSS custom properties hadir mulai Dompdf 2.0).
- Kegunaan: Memusatkan palet warna hitam, putih, kuning, hijau, merah, emerald, biru, dan abu-abu zebra agar seluruh dokumen PDF kost memakai warna yang seragam.
- Manfaat & Dampak: Mengubah satu warna aksen di `:root` langsung berimbas ke semua kelas di master layout. Namun bila proyek suatu saat di-downgrade ke Dompdf 1.x, seluruh warna berbasis `var()` tidak akan dikenali.

#### Baris 19-32: Konfigurasi `@page` dan gaya dasar `body`
```blade
        @page {
            size: @yield('page-size', 'a4 landscape');
            margin: @yield('page-margin', '12mm');
        }

        body {
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            font-size: 8.5px;
            line-height: 1.35;
            color: var(--neo-black);
            background-color: var(--neo-white);
            margin: 0;
            padding: 0;
        }
```
- Arti: Mengatur ukuran kertas default `a4 landscape` dan margin cetak `12mm` lewat `@page` yang bisa ditimpa view anak, lalu menata tipografi dasar `body` berukuran `8.5px`.
- Fungsi: Blade menyuntikkan nilai `page-size` dan `page-margin` langsung ke CSS `@page` sebelum HTML diserahkan ke Dompdf. Margin dan padding `body` dinolkan karena jarak tepi kertas sudah diatur lewat `@page`.
- Kegunaan: Memberi ruang horizontal lega (`a4 landscape`) untuk laporan bertabel banyak kolom, sekaligus mengizinkan `nota-pembayaran` menggantinya menjadi `a5 portrait` dengan margin `10mm`.
- Manfaat & Dampak: Font standar `Helvetica`/`Arial` sudah tertanam di Dompdf sehingga tidak perlu mengunduh font eksternal saat merender. Ukuran `8.5px` memungkinkan hingga 11 kolom data (seperti di `laporan-penyewa`) muat dalam satu halaman tanpa terpotong.

#### Baris 34-78: Styling header laporan (`.header-table` dan `.filter-badge`)
```css
        /* Header Styling - Brutalist */
        .header-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 18px;
            border: 3px solid var(--neo-black);
            background-color: var(--neo-yellow);
            box-shadow: 4px 4px 0px 0px var(--neo-black);
        }
        .header-table td {
            vertical-align: middle;
            padding: 10px 15px;
        }
        .brand-title {
            font-size: 18px;
            font-weight: 900;
            color: var(--neo-black);
            text-transform: uppercase;
            margin: 0;
            letter-spacing: 0.5px;
        }
        .brand-subtitle {
            font-size: 9px;
            font-weight: bold;
            color: var(--neo-black);
            margin: 2px 0 0 0;
            text-transform: uppercase;
        }
        .header-right {
            text-align: right;
            font-size: 8.5px;
            color: var(--neo-black);
            font-weight: bold;
        }
        .filter-badge {
            display: inline-block;
            background-color: var(--neo-white);
            border: 2px solid var(--neo-black);
            padding: 2px 6px;
            font-weight: 900;
            color: var(--neo-black);
            margin-top: 4px;
            text-transform: uppercase;
            box-shadow: 1px 1px 0px 0px var(--neo-black);
        }
```
- Arti: Kelas CSS bersama untuk kop laporan kuning bergaris tepi `3px`, judul besar `18px`, subjudul `9px`, kolom informasi kanan, dan pil putih `.filter-badge`.
- Fungsi: Semua tampilan kop memakai `<table>` karena mesin layout Dompdf menangani tabel jauh lebih stabil daripada CSS Flexbox atau Grid.
- Kegunaan: Dipakai ulang oleh keempat template PDF untuk menampilkan judul laporan di kiri dan informasi filter/kontak di kanan.
- Manfaat & Dampak: `.filter-badge` memberi penegasan jelas terhadap filter aktif (seperti periode bulan atau kategori pengeluaran) agar pembaca cetakan PDF langsung tahu cakupan data yang sedang dilihat.

#### Baris 80-93: Styling label judul bagian (`.section-title`)
```css
        /* Section Title - Brutalist */
        .section-title {
            font-size: 11px;
            font-weight: 900;
            color: var(--neo-black);
            background-color: var(--neo-yellow);
            border: 3px solid var(--neo-black);
            box-shadow: 2px 2px 0px 0px var(--neo-black);
            display: inline-block;
            padding: 4px 8px;
            margin: 15px 0 10px 0;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
```
- Arti: Kotak label kuning seukuran teks (`display: inline-block`) untuk menandai awal setiap blok atau tabel.
- Fungsi: Memberi jarak `15px` di atas dan `10px` di bawah agar label tidak menempel pada tabel sebelumnya maupun tabel di bawahnya.
- Kegunaan: Memisahkan bagian laporan seperti `Arus Kas Masuk` dan `Arus Kas Keluar`, atau label kartu pada `nota-pembayaran`.
- Manfaat & Dampak: Konsistensi gaya judul membuat dokumen panjang lebih gampang dipindai saat dicetak di kertas.

#### Baris 95-134: Styling tabel data laporan (`.report-table`)
```css
        /* Table Styling - Brutalist */
        .report-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 20px;
            border: 3px solid var(--neo-black);
            box-shadow: 3px 3px 0px 0px var(--neo-black);
        }
        .report-table th {
            background-color: var(--neo-black);
            color: var(--neo-white);
            font-weight: 900;
            text-transform: uppercase;
            font-size: 8px;
            letter-spacing: 0.3px;
            padding: 6px 8px;
            border: 2px solid var(--neo-black);
            text-align: left;
        }
        .report-table td {
            padding: 6px 8px;
            border: 2px solid var(--neo-black);
            font-size: 8px;
            color: var(--neo-black);
            background-color: var(--neo-white);
        }
        .report-table tbody tr:nth-child(even) td {
            background-color: var(--neo-zebra);
        }
        .report-table td.amount {
            text-align: right;
            font-weight: 900;
        }
        .report-table tr.total-row td {
            font-weight: 900;
            background-color: var(--neo-yellow);
            border-top: 3px solid var(--neo-black);
            color: var(--neo-black);
            text-transform: uppercase;
        }
```
- Arti: Gaya tabel utama dengan kepala hitam bertulisan putih, garis kisi `2px`, baris genap berlatar abu-abu zebra `#f1f5f9`, sel `.amount` rata kanan tebal, dan baris total `.total-row` kuning.
- Fungsi: Selektor `tbody tr:nth-child(even) td` mewarnai baris genap secara otomatis, sedangkan `tr.total-row td` diletakkan setelahnya dengan spesifisitas kelas agar warna kuning baris total tetap menimpa warna zebra.
- Kegunaan: Dipakai di `laporan-keuangan`, `laporan-pengeluaran`, dan `laporan-penyewa` untuk mencetak tabel transaksi dan daftar penghuni.
- Manfaat & Dampak: Pola zebra membantu mata menelusuri baris yang lebar pada kertas A4 landscape (misalnya mencocokkan nama penyewa di kiri dengan nominal deposit di ujung kanan).

#### Baris 136-149: Styling badge status (`.badge` dan variannya)
```css
        /* Status Badges */
        .badge {
            display: inline-block;
            padding: 2px 6px;
            font-weight: 900;
            font-size: 7.5px;
            text-transform: uppercase;
            text-align: center;
            border: 2px solid var(--neo-black);
            box-shadow: 1px 1px 0px 0px var(--neo-black);
        }
        .badge-lunas { background-color: var(--neo-green); color: var(--neo-black); }
        .badge-pending { background-color: var(--neo-yellow); color: var(--neo-black); }
        .badge-terlambat { background-color: var(--neo-red); color: var(--neo-white); }
```
- Arti: Kelas dasar `.badge` dan tiga varian warna untuk status tagihan: hijau (`lunas`), kuning (`pending`), dan merah bertulisan putih (`terlambat`).
- Fungsi: Digunakan pada `<span>` di dalam sel tabel laporan (khususnya `laporan-keuangan.blade.php` baris 101).
- Kegunaan: Memperjelas status pelunasan tiap baris tagihan secara visual.
- Manfaat & Dampak: Jika ada status baru di luar tiga nilai tersebut (misal `batal`), `badge` tetap tampil dengan bingkai hitam polos berlatar transparan tanpa error.

#### Baris 151-180: Styling footer, counter halaman CSS, dan slot `additional-styles`
```blade
        /* Footer & Page Counter */
        .footer-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 25px;
            border-top: 2px solid var(--neo-black);
            padding-top: 8px;
        }
        .footer-left {
            font-size: 7.5px;
            font-weight: bold;
            color: var(--neo-black);
            vertical-align: top;
            text-transform: uppercase;
        }
        .footer-right {
            text-align: right;
            font-size: 8px;
            font-weight: 900;
            color: var(--neo-black);
            vertical-align: top;
            text-transform: uppercase;
        }
        .page-number:before {
            content: " Hal " counter(page);
        }

        @yield('additional-styles')
    </style>
</head>
```
- Arti: Gaya tabel footer laporan dua kolom (catatan di kiri, waktu cetak + nomor halaman di kanan), pseudo-element `.page-number:before` yang membaca `counter(page)`, dan slot `@yield('additional-styles')` untuk CSS tambahan milik view anak.
- Fungsi: Dompdf mengisi `counter(page)` dengan nomor halaman saat ini ketika merender pseudo-element `:before`. Slot `@yield('additional-styles')` ditempatkan paling bawah di dalam `<style>` agar aturan view anak bisa menimpa gaya bawaan master.
- Kegunaan: Memungkinkan tiap laporan menambah gaya kartu ringkasannya sendiri (seperti `.summary-table` atau `.card-pengeluaran`) tanpa menumpuk semua CSS di master.
- Manfaat & Dampak: Karena `.footer-table` bukan `position: fixed`, ia mengalir di akhir konten. Pada laporan panjang lebih dari satu halaman, nomor halaman hanya muncul di bagian paling bawah dokumen, bukan di setiap lembar.

#### Baris 181-199: Slot `content` dan logika footer default vs `custom-footer`
```blade
<body>
    @yield('content')

    @sectionMissing('custom-footer')
        <table class="footer-table">
            <tr>
                <td class="footer-left">
                    @yield('footer-note', 'Laporan ini dibuat otomatis oleh sistem manajemen ' . ($appName ?? 'Kost') . '.')
                </td>
                <td class="footer-right">
                    Dicetak pada: @yield('printed-at', now()->translatedFormat('d M Y H:i:s')) oleh Admin <span class="page-number"></span>
                </td>
            </tr>
        </table>
    @else
        @yield('custom-footer')
    @endif
</body>
</html>
```
- Arti: Merender konten utama lewat `@yield('content')`, lalu mengecek `@sectionMissing('custom-footer')`. Jika view anak tidak mendefinisikan `custom-footer`, cetak tabel footer standar dengan catatan dan timestamp; jika ada, cetak `custom-footer`.
- Fungsi: Pada footer standar, `@yield('footer-note', ...)` memakai fallback kalimat berisi `$appName ?? 'Kost'`, sedangkan `@yield('printed-at', ...)` default ke `now()->translatedFormat('d M Y H:i:s')`. Di `nota-pembayaran.blade.php`, `custom-footer` diisi untuk mengganti footer admin dengan catatan keabsahan nota.
- Kegunaan: Memberi footer konsisten untuk semua laporan admin sambil memberi kebebasan penuh bagi dokumen non-laporan seperti nota pembayaran.
- Manfaat & Dampak: Mengizinkan `footer-note` dan `printed-at` dioverride terpisah mencegah view anak harus menyalin ulang seluruh tabel footer hanya untuk menambah satu baris catatan kaki (dan memudahkan pengujian waktu cetak deterministik di test).

**Catatan Baris Kritis**
- Baris 8-17: Seluruh stylesheet bergantung pada CSS custom properties (`var(--neo-*)`). Aman di `dompdf/dompdf` `^3.1`, tapi akan rusak jika di-render dengan Dompdf versi di bawah 2.0.
- Baris 19-22: Kedua pemanggil (`DompdfGenerator::generate()` baris 18 dan `PengeluaranController::exportPdf()` baris 94) juga memanggil `$dompdf->setPaper('A4', 'landscape')`. Jika suatu saat view anak memakai `@section('page-size', 'a5 portrait')`, pastikan pemanggil juga meneruskan ukuran `'A5', 'portrait'` ke `DompdfGenerator` agar tidak terjadi konflik ukuran kertas.
- Baris 174-176: `.page-number:before` berada di `.footer-table` non-fixed, sehingga hanya tampil di halaman terakhir dokumen multi-halaman.
- Baris 178: `@yield('additional-styles')` mencetak langsung ke dalam `<style>` tanpa escaping CSS; jangan pernah mengisi section ini dengan input yang berasal dari pengguna.
- Baris 191: Teks `oleh Admin` ditulis statis, jadi meskipun akun dengan nama atau peran lain suatu saat mencetak laporan, stempel footer tetap bertuliskan `oleh Admin`.

---

## `resources/views/pdf/laporan-keuangan.blade.php` (162 baris)

**Konteks File**
Template PDF laporan keuangan bulanan/tahunan yang menggabungkan ringkasan arus kas (masuk, keluar, saldo bersih), tabel pemasukan tagihan, dan tabel rekapitulasi pengeluaran. File dipanggil oleh `App\Http\Controllers\Admin\LaporanController::exportPdf()` (baris 212, route `admin.laporan.exportPdf` di `GET /admin/laporan/export-pdf`) melalui `App\Services\DompdfGenerator::generate()` dengan kertas `A4` `landscape`. Controller mengirim data dari `getFilteredTagihan()`, `getFilteredPengeluaran()`, total kolom tabel (`$totalPokokTabel`, `$totalDendaTabel`, `$totalTotalTabel`, `$totalPengeluaranTabel`), array `$summary` dari `calculateCashFlowSummary()` (`$totalMasuk`, `$totalKeluar`, `$saldoBersih`), teks filter (`$filterPeriode`, `$filterStatus`), dan `$appName`.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Layout, ukuran kertas, dan CSS kartu ringkasan arus kas
```blade
@extends('pdf.layouts.master')

@section('title', 'Laporan Keuangan Kost')
@section('page-size', 'a4 landscape')

@section('additional-styles')
    .summary-table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
    .summary-table td { width: 33.33%; padding: 0; vertical-align: top; }
    .card { margin: 0 6px; padding: 10px 12px; border: 3px solid #000000; box-shadow: 4px 4px 0px 0px #000000; min-height: 45px; }
    .card-left { margin-left: 0; margin-right: 8px; }
    .card-middle { margin-left: 4px; margin-right: 4px; }
    .card-right { margin-right: 0; margin-left: 8px; }
    .card-masuk { background-color: #34d399; color: #000000; }
    .card-keluar { background-color: #f87171; color: #000000; }
    .card-saldo { background-color: #facc15; color: #000000; }
    .card-saldo-minus { background-color: #ef4444; color: #ffffff; }
    .card-title { font-size: 8px; text-transform: uppercase; font-weight: 900; color: #000000; margin-bottom: 4px; }
    .card-value { font-size: 16px; font-weight: 900; text-transform: uppercase; }
@endsection
```
- Arti: Mewarisi `pdf.layouts.master` dengan kertas `a4 landscape`, lalu menyuntikkan CSS untuk tiga kartu ringkasan sejajar (`33.33%` per kolom): hijau untuk kas masuk, merah muda untuk kas keluar, kuning untuk saldo positif/nol, dan merah tua bertulisan putih untuk saldo minus.
- Fungsi: Kelas `.card-left`, `.card-middle`, dan `.card-right` menyeimbangkan margin horizontal agar kartu paling kiri menempel tepi kiri tabel dan kartu paling kanan menempel tepi kanan, dengan celah antar kartu yang rata (`8px`).
- Kegunaan: Memberi ringkasan angka eksekutif tepat di atas dua tabel rinci laporan.
- Manfaat & Dampak: Ada sedikit benturan spesifisitas di baris 16-17: `.card-saldo-minus` menyetel `color: #ffffff`, tetapi `.card-title` memaksa `color: #000000` langsung pada elemen judulnya, sehingga saat saldo negatif judul `Saldo Bersih Akhir` tetap berwarna hitam di atas latar merah `#ef4444` (hanya `.card-value` yang mewarisi warna putih).

#### Baris 21-33: Header laporan dan badge filter aktif
```blade
@section('content')
    <table class="header-table">
        <tr>
            <td>
                <h1 class="brand-title">Laporan Keuangan & Penagihan</h1>
                <p class="brand-subtitle">{{ $appName }} - Dashboard Terintegrasi Sistem</p>
            </td>
            <td class="header-right">
                <div><strong>Periode Laporan:</strong> <span class="filter-badge">{{ $filterPeriode }}</span></div>
                <div style="margin-top: 3px;"><strong>Status Tagihan:</strong> <span class="filter-badge">{{ $filterStatus }}</span></div>
            </td>
        </tr>
    </table>
```
- Arti: Menampilkan judul `Laporan Keuangan & Penagihan` dengan subjudul `$appName` di sisi kiri, serta dua badge filter (`Periode Laporan` dan `Status Tagihan`) di sisi kanan.
- Fungsi: Mencetak `$appName`, `$filterPeriode` (misalnya `'April 2026'` atau `'Semua Periode'`), dan `$filterStatus` (misalnya `'Lunas'` atau `'Semua Status'`) yang sudah dirangkai controller di sisi server.
- Kegunaan: Mendokumentasikan parameter filter yang dipakai saat admin mengekspor PDF agar laporan tersaring tidak dikira sebagai laporan total tahunan.
- Manfaat & Dampak: Ketiga variabel tidak punya operator fallback `??`, jadi controller wajib selalu menyediakannya. Karakter `&` pada judul ditulis langsung (bukan `&amp;`); parser HTML5 Dompdf masih menoleransinya, tapi `&amp;` lebih rapi secara spesifikasi HTML.

#### Baris 35-57: Tiga kartu ringkasan arus kas
```blade
    <!-- Summary Cards -->
    <table class="summary-table">
        <tr>
            <td>
                <div class="card card-masuk card-left">
                    <div class="card-title">Total Arus Kas Masuk (Penerimaan)</div>
                    <div class="card-value">Rp {{ number_format($totalMasuk ?? 0, 0, ',', '.') }}</div>
                </div>
            </td>
            <td>
                <div class="card card-keluar card-middle">
                    <div class="card-title">Total Arus Kas Keluar (Pengeluaran)</div>
                    <div class="card-value">Rp {{ number_format($totalKeluar ?? 0, 0, ',', '.') }}</div>
                </div>
            </td>
            <td>
                <div class="card {{ ($saldoBersih ?? 0) >= 0 ? 'card-saldo' : 'card-saldo-minus' }} card-right">
                    <div class="card-title">Saldo Bersih Akhir</div>
                    <div class="card-value">Rp {{ number_format($saldoBersih ?? 0, 0, ',', '.') }}</div>
                </div>
            </td>
        </tr>
    </table>
```
- Arti: Baris berisi tiga kartu: `Total Arus Kas Masuk (Penerimaan)`, `Total Arus Kas Keluar (Pengeluaran)`, dan `Saldo Bersih Akhir` yang warnanya berubah ke `.card-saldo-minus` jika negatif.
- Fungsi: Ekspresi ternary `($saldoBersih ?? 0) >= 0 ? 'card-saldo' : 'card-saldo-minus'` memilih kelas CSS secara dinamis. Semua nilai diformat ke Rupiah tanpa desimal.
- Kegunaan: Memberi pandangan cepat apakah arus kas pada periode terpilih sedang surplus atau defisit.
- Manfaat & Dampak: Angka `$totalMasuk` di kartu ini berasal dari `calculateCashFlowSummary()` (yang mencakup tagihan lunas plus transaksi DP/pelunasan reservasi aktif sesuai catatan kaki baris 160), sehingga nilainya bisa berbeda dari total baris tabel tagihan di bawahnya.

#### Baris 59-73: Judul bagian dan header tabel arus kas masuk
```blade
    <div class="section-title">Arus Kas Masuk (Pemasukan Tagihan)</div>
    <table class="report-table">
        <thead>
            <tr>
                <th style="width: 12%;">Order ID</th>
                <th style="width: 10%;">Periode</th>
                <th>Nama Penyewa</th>
                <th style="width: 12%;">Nomor Kamar</th>
                <th style="text-align: right; width: 12%;">Sewa Pokok</th>
                <th style="text-align: right; width: 10%;">Denda</th>
                <th style="text-align: right; width: 12%;">Total Tagihan</th>
                <th style="width: 10%;">Metode</th>
                <th style="width: 10%;">Status</th>
            </tr>
        </thead>
```
- Arti: Label seksi dan `<thead>` sembilan kolom untuk tabel pemasukan tagihan, dengan delapan kolom diberi lebar persentase tetap (total 88%) dan kolom `Nama Penyewa` mengambil sisa 12%.
- Fungsi: Menggunakan `<thead>` memungkinkan Dompdf mengulang baris kepala tabel secara otomatis apabila isi tabel melampaui satu halaman.
- Kegunaan: Menata kolom identitas tagihan, nominal biaya, metode pembayaran, dan status secara proporsional.
- Manfaat & Dampak: Tiga kolom angka (`Sewa Pokok`, `Denda`, `Total Tagihan`) diratakan kanan agar sejajar vertikal dengan sel `td.amount` di bawahnya.

#### Baris 74-103: Loop `@forelse` baris data tagihan
```blade
        <tbody>
            @forelse($tagihan as $item)
                @php
                    $namaBulan = !empty($item->periode_bulan) && $item->periode_bulan >= 1 && $item->periode_bulan <= 12
                        ? \Carbon\Carbon::createFromDate(null, (int)$item->periode_bulan, 1)->translatedFormat('F')
                        : '-';
                @endphp
                <tr>
                    <td><strong>{{ $item->order_id }}</strong></td>
                    <td>{{ $namaBulan }} {{ $item->periode_tahun }}</td>
                    <td>{{ $item->penyewa?->user?->nama ?? '-' }}</td>
                    <td>Kamar {{ $item->penyewa?->kamar?->nomor_kamar ?? '-' }}</td>
                    <td class="amount">Rp {{ number_format($item->nominal_pokok ?? 0, 0, ',', '.') }}</td>
                    <td class="amount" style="{{ ($item->nominal_denda ?? 0) > 0 ? 'color: #ef4444;' : '' }}">
                        Rp {{ number_format($item->nominal_denda ?? 0, 0, ',', '.') }}
                    </td>
                    <td class="amount">Rp {{ number_format($item->nominal_total ?? 0, 0, ',', '.') }}</td>
                    <td style="text-transform: capitalize;">{{ $item->metode_pembayaran ?: '-' }}</td>
                    <td>
                        @php
                            $badgeClass = match($item->status) {
                                'lunas' => 'badge-lunas',
                                'pending' => 'badge-pending',
                                'terlambat' => 'badge-terlambat',
                                default => ''
                            };
                        @endphp
                        <span class="badge {{ $badgeClass }}">{{ ucfirst($item->status ?? '-') }}</span>
                    </td>
                </tr>
```
- Arti: Melakukan iterasi pada setiap `$item` di `$tagihan`: menerjemahkan `periode_bulan` (1-12) ke nama bulan, mencetak detail tagihan, mewarnai nominal denda jadi merah bila lebih dari nol, dan memetakan status ke kelas badge via ekspresi `match` PHP 8.
- Fungsi: Operator nullsafe `?->` menjaga akses `$item->penyewa?->user?->nama` dan nomor kamar. Operator Elvis `?:` pada `$item->metode_pembayaran ?: '-'` menangkap baik `null` maupun string kosong `''` (berbeda dari `??` yang hanya menangkap `null`).
- Kegunaan: Menampilkan setiap catatan tagihan yang lolos filter pencarian admin beserta status visualnya.
- Manfaat & Dampak: Ekspresi `match` melakukan perbandingan ketat dan memiliki cabang `default => ''`, sehingga status tak terduga tidak melempar `UnhandledMatchError`.

#### Baris 104-119: Baris kosong `@empty` dan baris total tabel tagihan
```blade
            @empty
                <tr>
                    <td colspan="9" style="text-align: center; color: #64748b; padding: 15px;">Tidak ada data tagihan pada periode ini.</td>
                </tr>
            @endforelse
            @if($tagihan->isNotEmpty())
                <tr class="total-row">
                    <td colspan="4" style="text-align: right;">Total Pemasukan di Tabel:</td>
                    <td class="amount">Rp {{ number_format($totalPokokTabel ?? 0, 0, ',', '.') }}</td>
                    <td class="amount">Rp {{ number_format($totalDendaTabel ?? 0, 0, ',', '.') }}</td>
                    <td class="amount">Rp {{ number_format($totalTotalTabel ?? 0, 0, ',', '.') }}</td>
                    <td colspan="2"></td>
                </tr>
            @endif
        </tbody>
    </table>
```
- Arti: Jika `$tagihan` kosong, tampilkan satu baris pemberitahuan merentang 9 kolom; jika ada isi (`isNotEmpty()`), cetak baris kuning total pokok, total denda, dan total keseluruhan tabel.
- Fungsi: Memanggil method `isNotEmpty()` milik `Illuminate\Support\Collection` dan mencetak `$totalPokokTabel`, `$totalDendaTabel`, serta `$totalTotalTabel` yang sudah dihitung `LaporanController::exportPdf()` lewat `$tagihan->sum(...)`.
- Kegunaan: Menyediakan subtotal tepat di bawah tabel tagihan untuk memudahkan rekonsiliasi kolom per kolom.
- Manfaat & Dampak: Karena `$tagihan->isNotEmpty()` dipanggil, mengirim array PHP biasa alih-alih `Collection` ke view ini akan memicu error `Call to a member function isNotEmpty() on array`.

#### Baris 121-157: Tabel arus kas keluar (rekapitulasi pengeluaran)
```blade
    <div class="section-title">Arus Kas Keluar (Rekapitulasi Pengeluaran)</div>
    <table class="report-table">
        <thead>
            <tr>
                <th style="width: 5%;">No</th>
                <th style="width: 15%;">Tanggal</th>
                <th style="width: 30%;">Nama Pengeluaran</th>
                <th style="width: 15%;">Kategori</th>
                <th style="text-align: right; width: 15%;">Nominal</th>
                <th>Keterangan</th>
            </tr>
        </thead>
        <tbody>
            @forelse($pengeluaran as $index => $item)
                <tr>
                    <td>{{ $index + 1 }}</td>
                    <td>{{ $item->tanggal_pengeluaran?->translatedFormat('d M Y') ?? '-' }}</td>
                    <td><strong>{{ $item->nama_pengeluaran }}</strong></td>
                    <td style="text-transform: capitalize;">{{ $item->kategori }}</td>
                    <td class="amount" style="color: #ef4444;">Rp {{ number_format($item->nominal ?? 0, 0, ',', '.') }}</td>
                    <td>{{ $item->keterangan ?: '-' }}</td>
                </tr>
            @empty
                <tr>
                    <td colspan="6" style="text-align: center; color: #64748b; padding: 15px;">Tidak ada data pengeluaran pada periode ini.</td>
                </tr>
            @endforelse
            @if($pengeluaran->isNotEmpty())
                <tr class="total-row">
                    <td colspan="4" style="text-align: right;">Total Pengeluaran di Tabel:</td>
                    <td class="amount" style="color: #ef4444;">Rp {{ number_format($totalPengeluaranTabel ?? 0, 0, ',', '.') }}</td>
                    <td></td>
                </tr>
            @endif
        </tbody>
    </table>
@endsection
```
- Arti: Tabel enam kolom untuk daftar pengeluaran (nomor urut `$index + 1`, tanggal, nama, kategori, nominal merah, keterangan), lengkap dengan baris kosong `@empty` dan baris total kuning `$totalPengeluaranTabel`.
- Fungsi: `tanggal_pengeluaran?->translatedFormat('d M Y')` memformat tanggal Carbon sesuai locale, sedangkan `$item->keterangan ?: '-'` mengubah nilai kosong menjadi tanda hubung. Di baris 148, `$pengeluaran->isNotEmpty()` mengontrol kemunculan baris total.
- Kegunaan: Memberi rincian seluruh biaya operasional kost pada periode yang sama tepat di bawah tabel pemasukan.
- Manfaat & Dampak: Semua angka pengeluaran diberi warna merah `#ef4444` agar langsung kontras secara visual terhadap pemasukan di tabel pertama.

#### Baris 159-162: Override catatan kaki `footer-note`
```blade
@section('footer-note')
    * Penerimaan mencakup pembayaran tagihan lunas bulanan, serta transaksi DP/Pelunasan Reservasi aktif.<br>
    Laporan ini dibuat otomatis oleh sistem manajemen {{ $appName }}.
@endsection
```
- Arti: Menimpa teks kiri pada footer standar `pdf.layouts.master` tanpa menghilangkan timestamp cetak dan nomor halaman di sebelah kanan.
- Fungsi: Blade menyuntikkan dua baris teks ini ke `@yield('footer-note')` di `master.blade.php` baris 188, karena view ini tidak mendefinisikan `custom-footer`.
- Kegunaan: Menjelaskan kepada pembaca mengapa `Total Arus Kas Masuk` di kartu atas dapat lebih besar daripada `Total Pemasukan di Tabel` (karena transaksi DP dan pelunasan reservasi aktif ikut dihitung dalam ringkasan penerimaan).
- Manfaat & Dampak: Catatan kaki ini mencegah kesalahpahaman saat pemilik kost mengaudit angka kartu ringkasan melawan jumlah baris tabel tagihan bulanan.

**Catatan Baris Kritis**
- Baris 16-17: Saat `$saldoBersih < 0`, `.card-saldo-minus` mengubah warna teks menjadi putih, tetapi `.card-title` memaksa `color: #000000` sehingga judul kartu tetap hitam di atas merah `#ef4444` (kontras rendah).
- Baris 26, 29, dan 30: `$appName`, `$filterPeriode`, dan `$filterStatus` tidak memakai `??`, sehingga wajib selalu dipasok oleh controller.
- Baris 41 vs 114: `$totalMasuk` (dari `calculateCashFlowSummary()`) dan `$totalTotalTabel` (dari `$tagihan->sum('nominal_total')`) memakai cakupan yang berbeda. Selain itu, jika filter status adalah `'Semua Status'`, `$totalTotalTabel` ikut menjumlahkan tagihan `pending` dan `terlambat` yang tercantum di tabel meskipun belum lunas.
- Baris 109 dan 148: Pemanggilan `$tagihan->isNotEmpty()` dan `$pengeluaran->isNotEmpty()` mewajibkan kedua variabel berupa `Collection`, bukan array PHP biasa.

---

## `resources/views/pdf/laporan-pengeluaran.blade.php` (84 baris)

**Konteks File**
Template PDF khusus untuk mencetak rekapitulasi pengeluaran operasional kost sesuai filter kategori, pencarian, dan rentang tanggal. File ini dipanggil oleh `App\Http\Controllers\Admin\PengeluaranController::exportPdf()` (baris 88, route `admin.pengeluaran.exportPdf` di `GET /admin/pengeluaran/export-pdf`). Berbeda dari `LaporanController` dan `PenyewaController` yang melewati `App\Services\DompdfGenerator`, `PengeluaranController` merender view ini lalu menginstansiasi `new \Dompdf\Dompdf()` secara langsung (baris 92-95) dengan kertas `A4` `landscape`. View mewarisi `resources/views/pdf/layouts/master.blade.php` dan menerima `$pengeluaran`, `$search`, `$filterKategori`, `$filterTanggal`, `$totalPengeluaran`, serta `$appName` (variabel `$search` dikirim oleh controller, tetapi tidak dicetak di template).

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, ukuran kertas, dan CSS kartu total pengeluaran
```blade
@extends('pdf.layouts.master')

@section('title', 'Laporan Pengeluaran Kost')
@section('page-size', 'a4 landscape')

@section('additional-styles')
    .summary-container { margin-bottom: 20px; }
    .card-pengeluaran {
        display: inline-block;
        padding: 10px 15px;
        border: 3px solid #000000;
        box-shadow: 4px 4px 0px 0px #000000;
        min-height: 40px;
        background-color: #f87171;
        color: #000000;
        width: 280px;
    }
    .card-title { font-size: 8px; text-transform: uppercase; font-weight: 900; margin-bottom: 4px; }
    .card-value { font-size: 16px; font-weight: 900; text-transform: uppercase; }
@endsection
```
- Arti: Mewarisi `pdf.layouts.master` dengan format `a4 landscape`, lalu menambahkan gaya untuk satu kartu ringkasan selebar `280px` berwarna merah muda `#f87171` (`.card-pengeluaran`).
- Fungsi: CSS dimasukkan ke `@yield('additional-styles')` di layout induk. Karena hanya ada satu kartu, layout tidak membutuhkan tabel pembungkus seperti tiga kartu di `laporan-keuangan.blade.php`.
- Kegunaan: Menonjolkan total akumulasi pengeluaran sesuai filter sebelum pembaca masuk ke daftar item rinci.
- Manfaat & Dampak: Warna `#f87171` cocok dengan kartu kas keluar di `laporan-keuangan.blade.php` sehingga kode warna antar laporan keuangan tetap konsisten.

#### Baris 22-41: Header laporan, badge filter, dan kartu ringkasan total
```blade
@section('content')
    <table class="header-table">
        <tr>
            <td>
                <h1 class="brand-title">Laporan Pengeluaran Operasional</h1>
                <p class="brand-subtitle">{{ $appName }} - Rekapitulasi Arus Kas Keluar</p>
            </td>
            <td class="header-right">
                <div><strong>Kategori:</strong> <span class="filter-badge">{{ $filterKategori }}</span></div>
                <div style="margin-top: 3px;"><strong>Rentang Tanggal:</strong> <span class="filter-badge">{{ $filterTanggal }}</span></div>
            </td>
        </tr>
    </table>

    <div class="summary-container">
        <div class="card-pengeluaran">
            <div class="card-title">Total Pengeluaran Terpilih</div>
            <div class="card-value">Rp {{ number_format($totalPengeluaran ?? 0, 0, ',', '.') }}</div>
        </div>
    </div>
```
- Arti: Kop kuning berisi judul `Laporan Pengeluaran Operasional` dan nama kost di kiri, badge `Kategori` serta `Rentang Tanggal` di kanan, diikuti kartu tunggal menampilkan `$totalPengeluaran`.
- Fungsi: Mencetak `$appName`, `$filterKategori` (fallback controller `'Semua Kategori'`), `$filterTanggal` (misalnya `'01 Apr 2026 s.d. 30 Apr 2026'` atau `'Semua Periode'`), dan `$totalPengeluaran` yang sudah diformat Rupiah.
- Kegunaan: Memberi konteks cakupan filter dan angka total langsung di bagian atas dokumen.
- Manfaat & Dampak: `$appName`, `$filterKategori`, dan `$filterTanggal` tidak diberi fallback `??` di template; selain itu, jika admin memfilter memakai kata kunci pencarian (`$search`), kata kunci tersebut tidak tampil di badge header meskipun ikut menyaring isi tabel.

#### Baris 43-79: Tabel rincian pengeluaran operasional dan baris total
```blade
    <div class="section-title">Rincian Pengeluaran Operasional</div>
    <table class="report-table">
        <thead>
            <tr>
                <th style="width: 5%;">No</th>
                <th style="width: 15%;">Tanggal</th>
                <th style="width: 30%;">Nama Pengeluaran</th>
                <th style="width: 15%;">Kategori</th>
                <th style="text-align: right; width: 15%;">Nominal</th>
                <th>Keterangan</th>
            </tr>
        </thead>
        <tbody>
            @forelse($pengeluaran as $index => $item)
                <tr>
                    <td>{{ $index + 1 }}</td>
                    <td>{{ $item->tanggal_pengeluaran?->translatedFormat('d M Y') ?? '-' }}</td>
                    <td><strong>{{ $item->nama_pengeluaran }}</strong></td>
                    <td style="text-transform: capitalize;">{{ $item->kategori }}</td>
                    <td class="amount" style="color: #ef4444;">Rp {{ number_format($item->nominal ?? 0, 0, ',', '.') }}</td>
                    <td>{{ $item->keterangan ?: '-' }}</td>
                </tr>
            @empty
                <tr>
                    <td colspan="6" style="text-align: center; color: #64748b; padding: 15px;">Tidak ada data pengeluaran pada periode ini.</td>
                </tr>
            @endforelse
            @if($pengeluaran->isNotEmpty())
                <tr class="total-row">
                    <td colspan="4" style="text-align: right;">Total Pengeluaran:</td>
                    <td class="amount" style="color: #ef4444;">Rp {{ number_format($totalPengeluaran ?? 0, 0, ',', '.') }}</td>
                    <td></td>
                </tr>
            @endif
        </tbody>
    </table>
@endsection
```
- Arti: Tabel enam kolom (No, Tanggal, Nama Pengeluaran, Kategori, Nominal, Keterangan) dengan loop `@forelse`, pesan kosong `@empty`, dan baris total kuning `$totalPengeluaran` saat data tidak kosong.
- Fungsi: Kolom `Keterangan` menyerap sisa lebar 20% (100% dikurangi 5+15+30+15+15). Tanggal diformat melalui Carbon `translatedFormat('d M Y')` dengan nullsafe `?->`, nominal diwarnai merah `#ef4444`, dan keterangan kosong diganti `'-'` lewat `?:`.
- Kegunaan: Menyajikan daftar transaksi biaya operasional yang diurutkan terbaru lebih dulu oleh `PengeluaranController::exportPdf()` (`orderBy('tanggal_pengeluaran', 'desc')`).
- Manfaat & Dampak: Struktur tabel ini identik dengan tabel kedua di `laporan-keuangan.blade.php` sehingga bisa diekstrak menjadi partial jika kelak ingin mengurangi duplikasi. Baris total juga memakai `$totalPengeluaran` yang sama dengan kartu atas, jadi keduanya selalu cocok.

#### Baris 81-84: Override catatan kaki `footer-note`
```blade
@section('footer-note')
    Laporan ini dibuat otomatis oleh sistem manajemen {{ $appName }}.<br>
    Simpan cetakan ini sebagai laporan pertanggungjawaban operasional yang sah.
@endsection
```
- Arti: Mengisi slot `footer-note` milik `pdf.layouts.master` dengan dua baris kalimat pertanggungjawaban operasional.
- Fungsi: Menimpa sisi kiri footer standar tanpa mematikan sisi kanan (`Dicetak pada: ... oleh Admin Hal X`).
- Kegunaan: Memberi keterangan resmi bahwa cetakan berfungsi sebagai arsip pertanggungjawaban pengeluaran.
- Manfaat & Dampak: Menggunakan `$appName` menjaga nama kost tetap mengikuti tabel `settings`.

**Catatan Baris Kritis**
- Baris 27, 30, dan 31: `$appName`, `$filterKategori`, dan `$filterTanggal` tidak memakai fallback `??`.
- Baris 70: `$pengeluaran->isNotEmpty()` mengharuskan `$pengeluaran` berupa instance `Collection`, bukan array biasa.
- Pemanggilan: `PengeluaranController::exportPdf()` (baris 92) memanggil `new \Dompdf\Dompdf()` secara langsung, tidak lewat `DompdfGenerator`. Jika suatu saat proyek menambah opsi global Dompdf (seperti `isRemoteEnabled` atau cache font) di `DompdfGenerator`, perubahan itu tidak otomatis berlaku pada laporan pengeluaran ini.

---

## `resources/views/pdf/laporan-penyewa.blade.php` (102 baris)

**Konteks File**
Template PDF untuk mencetak daftar lengkap penyewa kost beserta data identitas, informasi kamar, durasi sewa, status keaktifan, dan uang jaminan (deposit). File dipanggil oleh `App\Http\Controllers\Admin\PenyewaController::exportPdf()` (baris 52, route `admin.penyewa.exportPdf` di `GET /admin/penyewa/export-pdf` dan alias `GET /admin/penyewa/exportPdf` di `routes/web.php:148-150`) lewat `App\Services\DompdfGenerator::generate()` dengan kertas `A4` `landscape`. Controller meneruskan `$penyewaList`, `$totalDeposit`, `$dendaPersen` (dari `Setting::get('denda_flat_persen', 5)`), dan `$appName`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, ukuran kertas, dan CSS kartu total deposit
```blade
@extends('pdf.layouts.master')

@section('title', 'Laporan Data Penyewa Kost')
@section('page-size', 'a4 landscape')

@section('additional-styles')
    .summary-container { margin-bottom: 20px; }
    .card-penyewa {
        display: inline-block;
        padding: 10px 15px;
        border: 3px solid #000000;
        box-shadow: 4px 4px 0px 0px #000000;
        min-height: 40px;
        background-color: #38bdf8;
        color: #000000;
        width: 280px;
    }
    .card-title { font-size: 8px; text-transform: uppercase; font-weight: 900; margin-bottom: 4px; }
    .card-value { font-size: 16px; font-weight: 900; text-transform: uppercase; }
@endsection
```
- Arti: Mewarisi `pdf.layouts.master` (`a4 landscape`) dan menambahkan gaya kartu ringkasan `.card-penyewa` selebar `280px` berwarna biru langit `#38bdf8`.
- Fungsi: Disisipkan ke `@yield('additional-styles')` di master layout.
- Kegunaan: Membedakan secara visual kartu akumulasi uang jaminan (biru) dari kartu kas masuk (hijau) dan kas keluar (merah muda).
- Manfaat & Dampak: Tetap memakai kelas `.card-title` dan `.card-value` yang polanya sama persis dengan dua laporan sebelumnya.

#### Baris 22-40: Header laporan, tanggal cetak, dan kartu total deposit
```blade
@section('content')
    <table class="header-table">
        <tr>
            <td>
                <h1 class="brand-title">Laporan Data Penyewa</h1>
                <p class="brand-subtitle">{{ $appName }} - Rekapitulasi Informasi Penyewa Kost</p>
            </td>
            <td class="header-right">
                <div><strong>Tanggal Cetak:</strong> <span class="filter-badge">{{ now()->translatedFormat('d M Y H:i:s') }}</span></div>
            </td>
        </tr>
    </table>

    <div class="summary-container">
        <div class="card-penyewa">
            <div class="card-title">Total Akumulasi Uang Jaminan</div>
            <div class="card-value">Rp {{ number_format($totalDeposit ?? 0, 0, ',', '.') }}</div>
        </div>
    </div>
```
- Arti: Kop laporan kuning dengan judul `Laporan Data Penyewa` di kiri dan badge `Tanggal Cetak` di kanan (diambil langsung dari `now()`), diikuti kartu biru berisi `$totalDeposit`.
- Fungsi: `now()->translatedFormat('d M Y H:i:s')` dievaluasi saat Blade merender HTML. `$totalDeposit` berasal dari `$penyewaList->sum('deposit')` di `PenyewaController::exportPdf()`.
- Kegunaan: Mencatat kapan snapshot data penghuni dicetak serta berapa total uang jaminan yang sedang dipegang pengelola.
- Manfaat & Dampak: Berbeda dari `laporan-keuangan` dan `laporan-pengeluaran`, header ini tidak menampilkan filter `search` atau `status` yang dipakai admin saat mengekspor, jadi cetakan hasil filter `Nonaktif` saja tidak langsung mencantumkan label filter di kop atas.

#### Baris 42-58: Judul bagian dan header tabel 11 kolom
```blade
    <div class="section-title">Daftar Rincian Penyewa Kost</div>
    <table class="report-table">
        <thead>
            <tr>
                <th style="width: 3%;">No</th>
                <th style="width: 15%;">Nama Penyewa</th>
                <th style="width: 8%;">No. Kamar</th>
                <th style="width: 10%;">Tipe Kamar</th>
                <th style="width: 12%;">NIK</th>
                <th style="width: 10%;">No. HP</th>
                <th style="width: 8%;">Tipe Sewa</th>
                <th style="width: 8%;">Durasi</th>
                <th style="width: 10%;">Tanggal Masuk</th>
                <th style="width: 6%;">Status</th>
                <th style="text-align: right; width: 10%;">Nominal Deposit</th>
            </tr>
        </thead>
```
- Arti: Kepala tabel padat berisi 11 kolom dengan total lebar persentase tepat 100% (3+15+8+10+12+10+8+8+10+6+10 = 100%).
- Fungsi: Memberi pembagian ruang eksplisit ke Dompdf untuk seluruh atribut penyewa di atas kertas A4 landscape.
- Kegunaan: Memuat identitas, kontak, detail kamar, ketentuan sewa, dan deposit dalam satu baris per penghuni.
- Manfaat & Dampak: Karena jumlah kolom cukup banyak, font kecil `8px` dari `.report-table td` di master layout membantu teks tetap muat. Namun kolom `NIK` (12%) atau `Nama Penyewa` (15%) dengan email sangat panjang dapat memaksa teks membungkus ke beberapa baris.

#### Baris 59-96: Loop `@forelse` daftar penyewa, baris kosong, dan total deposit
```blade
        <tbody>
            @forelse($penyewaList as $index => $item)
                <tr>
                    <td>{{ $index + 1 }}</td>
                    <td>
                        <strong>{{ $item->user?->nama ?? '-' }}</strong><br>
                        <span style="font-size: 7px; color: #64748b;">{{ $item->user?->email ?? '-' }}</span>
                    </td>
                    <td>{{ $item->kamar?->nomor_kamar ? 'Kamar ' . $item->kamar->nomor_kamar : '-' }}</td>
                    <td style="text-transform: capitalize;">{{ $item->kamar?->tipe ?? '-' }}</td>
                    <td>{{ $item->nik ?? '-' }}</td>
                    <td>{{ $item->user?->no_hp ?? '-' }}</td>
                    <td style="text-transform: capitalize;">{{ $item->tipe_sewa ?? '-' }}</td>
                    <td>{{ $item->durasi_formatted ?? '-' }}</td>
                    <td>{{ $item->tanggal_masuk?->translatedFormat('d M Y') ?? '-' }}</td>
                    <td>
                        @if(($item->status ?? '') === 'aktif')
                            <span style="font-weight: bold; color: #10b981;">Aktif</span>
                        @else
                            <span style="font-weight: bold; color: #ef4444;">Nonaktif</span>
                        @endif
                    </td>
                    <td class="amount">Rp {{ number_format($item->deposit ?? 0, 0, ',', '.') }}</td>
                </tr>
            @empty
                <tr>
                    <td colspan="11" style="text-align: center; color: #64748b; padding: 15px;">Tidak ada data penyewa yang sesuai filter.</td>
                </tr>
            @endforelse
            @if($penyewaList->isNotEmpty())
                <tr class="total-row">
                    <td colspan="10" style="text-align: right;">Total Akumulasi Uang Jaminan:</td>
                    <td class="amount">Rp {{ number_format($totalDeposit ?? 0, 0, ',', '.') }}</td>
                </tr>
            @endif
        </tbody>
    </table>
@endsection
```
- Arti: Merender setiap penyewa dalam `$penyewaList`: nama ditebalkan dengan email kecil `7px` di bawahnya, nomor kamar (jika ada diberi awalan `Kamar `), tipe kamar, NIK, nomor HP, tipe sewa, durasi terformat, tanggal masuk, status `Aktif` (hijau) atau `Nonaktif` (merah), dan deposit. Di bawahnya ada baris `@empty` (colspan 11) dan baris total deposit.
- Fungsi: Operator nullsafe `?->` mengamankan akses ke relasi `user` dan `kamar`. Properti `$item->durasi_formatted` memanggil accessor `getDurasiFormattedAttribute()` pada model `App\Models\Penyewa` (baris 144). Kolom status memakai perbandingan ketat `($item->status ?? '') === 'aktif'`.
- Kegunaan: Memberi arsip lengkap penghuni untuk keperluan administrasi kost, pelaporan RT/RW, atau audit uang jaminan.
- Manfaat & Dampak: Pengecekan status hanya memiliki dua cabang (`aktif` vs selainnya), sehingga jika ada penyewa berstatus `pending` atau `keluar` yang ikut lolos query, tampilannya akan sama-sama dilabeli `Nonaktif`.

#### Baris 98-102: Override catatan kaki `footer-note` dengan tarif denda dinamis
```blade
@section('footer-note')
    Laporan ini dibuat secara otomatis oleh sistem manajemen {{ $appName }}.<br>
    Simpan cetakan ini sebagai arsip data keaktifan penyewa kost yang valid.<br>
    <span style="font-weight: normal; text-transform: none; color: #475569;">* Catatan: Mulai periode berjalan, denda keterlambatan pembayaran tagihan diberlakukan flat {{ $dendaPersen ?? 0 }}% dari nominal sewa per pergantian bulan kalender.</span>
@endsection
```
- Arti: Mengisi `footer-note` dengan dua baris keterangan arsip ditambah satu baris catatan kebijakan denda keterlambatan flat yang membaca `$dendaPersen`.
- Fungsi: `text-transform: none` pada `<span>` membatalkan `text-transform: uppercase` yang diwarisi dari `.footer-left` di `master.blade.php` sehingga kalimat catatan kaki tetap menggunakan huruf besar-kecil normal.
- Kegunaan: Mengingatkan aturan denda flat yang berlaku saat laporan dicetak.
- Manfaat & Dampak: Karena `$dendaPersen` diambil dari `Setting::get('denda_flat_persen', 5)` di controller, angkanya selalu sinkron dengan pengaturan aplikasi (berbeda dengan `emails/tagihan-reminder.blade.php` yang masih menulis `5%` secara statis).

**Catatan Baris Kritis**
- Baris 27: `$appName` tidak memakai fallback `??`.
- Baris 50, 51, dan 65: Template mencetak data pribadi sensitif (PII) secara utuh tanpa masking: `nik`, `no_hp`, dan `email` penyewa. Rute `admin.penyewa.exportPdf` (dan alias `/admin/penyewa/exportPdf`) wajib tetap terlindungi middleware `auth` dan `role:admin`, dan file PDF hasil unduhan perlu diperlakukan sebagai dokumen rahasia.
- Baris 72: Bergantung pada accessor `getDurasiFormattedAttribute()` di `App\Models\Penyewa`.
- Baris 75-79: Semua nilai `$item->status` selain `'aktif'` (termasuk `'pending'` atau `null`) ditampilkan sebagai `Nonaktif`.
- Baris 88: `$penyewaList->isNotEmpty()` mewajibkan variabel berupa `Collection`.

---

## `resources/views/pdf/nota-pembayaran.blade.php` (146 baris)

**Konteks File**
Template PDF Dompdf untuk nota pembayaran berukuran `a5 portrait`. Hasil penelusuran di seluruh `app/` dan `routes/` menunjukkan view ini saat ini tidak lagi dipanggil oleh controller atau route aktif mana pun, karena cetak nota telah dialihkan ke `resources/views/nota/cetak.blade.php` yang merender PDF di browser memakai `html2pdf.js`. Saat ini `pdf.nota-pembayaran` masih diuji langsung oleh `tests/Feature/PdfViewTest.php` (baris 99, pengujian edge case bulan tidak valid `periode_bulan = 99`). Template mewarisi `resources/views/pdf/layouts/master.blade.php` dan menjadi satu-satunya view anak yang menimpa `page-margin` serta `custom-footer`.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Layout, ukuran kertas A5 portrait, dan CSS khusus nota
```blade
@extends('pdf.layouts.master')

@section('title', 'Nota Pembayaran Kost')
@section('page-size', 'a5 portrait')
@section('page-margin', '10mm')

@section('additional-styles')
    .meta-table { width: 100%; border-collapse: collapse; margin-bottom: 18px; }
    .meta-table td { width: 50%; vertical-align: top; }
    .info-card { background-color: #ffffff; border: 3px solid #000000; padding: 6px 8px; margin-right: 6px; min-height: 75px; box-shadow: 3px 3px 0px 0px #000000; }
    .info-card.right { margin-right: 0; margin-left: 6px; }
    .info-item { margin-bottom: 4px; }
    .info-label { color: #000000; font-weight: bold; text-transform: uppercase; display: inline-block; width: 65px; font-size: 7.5px; }
    .info-value { font-weight: 900; color: #000000; }

    .details-table { width: 100%; border-collapse: collapse; margin-bottom: 20px; border: 3px solid #000000; box-shadow: 3px 3px 0px 0px #000000; }
    .details-table th { background-color: #facc15; color: #000000; font-weight: 900; text-transform: uppercase; font-size: 8.5px; padding: 6px 8px; border-bottom: 3px solid #000000; text-align: left; }
    .details-table td { padding: 7px 8px; border-bottom: 2px solid #000000; font-size: 9px; background-color: #ffffff; color: #000000; }
    .details-table td.amount { text-align: right; font-weight: 900; }
    .details-table tr.total-row td { font-weight: 900; background-color: #facc15; border-top: 3px solid #000000; border-bottom: none; font-size: 9.5px; }

    .stamp { border: 3px solid #000000; color: #000000; background-color: #22c55e; font-weight: 900; text-transform: uppercase; padding: 6px 12px; font-size: 13px; display: inline-block; transform: rotate(-6deg); letter-spacing: 1px; box-shadow: 2px 2px 0px 0px #000000; }
    .signature-area { display: inline-block; text-align: center; width: 130px; background-color: #ffffff; border: 2px solid #000000; padding: 6px; box-shadow: 2px 2px 0px 0px #000000; }
    .signature-title { font-size: 7.5px; font-weight: 900; text-transform: uppercase; color: #000000; margin-bottom: 25px; }
    .signature-line { border-bottom: 2px solid #000000; margin-bottom: 2px; }
    .signature-name { font-weight: 900; font-size: 8px; color: #000000; text-transform: uppercase; }
    .system-note { margin-top: 20px; font-size: 7.5px; font-weight: bold; color: #000000; text-align: center; border-top: 2px dashed #000000; padding-top: 8px; line-height: 1.3; text-transform: uppercase; }
@endsection
```
- Arti: Mewarisi `pdf.layouts.master`, mengganti ukuran kertas menjadi `a5 portrait` dan margin `10mm`, lalu mendefinisikan gaya `.meta-table`, `.info-card`, `.details-table`, `.stamp`, `.signature-area`, dan `.system-note`.
- Fungsi: Kelas `.header-table`, `.brand-title`, `.section-title`, `.footer-table`, `.footer-left`, dan `.footer-right` tetap dipinjam dari `master.blade.php`.
- Kegunaan: Memberi tata letak nota versi server-side yang menjadi cikal bakal desain `nota/cetak.blade.php`.
- Manfaat & Dampak: Dibanding `nota/cetak.blade.php`, versi ini tidak memiliki `table-layout: fixed` dan `overflow-wrap: break-word` pada `.meta-table`/`.info-card`, serta memakai `display: inline-block` (bukan `block; margin-left: auto`) pada `.signature-area` yang mengandalkan `text-align: right` dari `.footer-right` milik master layout.

#### Baris 30-42: Header nota brand dan kontak
```blade
@section('content')
    <table class="header-table">
        <tr>
            <td>
                <h1 class="brand-title">{{ $appName }}</h1>
                <p class="brand-subtitle">Sistem Manajemen Kost Modern & Terintegrasi</p>
            </td>
            <td class="header-right">
                <strong>Alamat:</strong> {{ $contactAddress }}<br>
                <strong>WhatsApp:</strong> {{ $contactWhatsapp }}
            </td>
        </tr>
    </table>
```
- Arti: Kop kuning berisi `$appName`, subjudul, alamat, dan nomor WhatsApp pengelola.
- Fungsi: Memakai kelas `.header-table` dari `master.blade.php` dan mencetak ketiga variabel dengan escaping Blade standar.
- Kegunaan: Menampilkan identitas pengelola pada bagian atas nota A5.
- Manfaat & Dampak: Berbeda dari `nota/cetak.blade.php` (baris 318-319) yang sudah memberi fallback `?? '-'`, di sini `$contactAddress` dan `$contactWhatsapp` (serta `$appName`) dicetak tanpa fallback `??`. Jika salah satu tidak dikirim, template langsung melempar `Undefined variable`.

#### Baris 44-87: Tabel meta info penyewa dan detail pembayaran
```blade
    <table class="meta-table">
        <tr>
            <td>
                <div class="section-title">Ditagihkan Kepada</div>
                <div class="info-card">
                    <div class="info-item">
                        <span class="info-label">Nama</span>
                        <span class="info-value">: {{ $penyewa?->user?->nama ?? '-' }}</span>
                    </div>
                    <div class="info-item">
                        <span class="info-label">Kamar</span>
                        <span class="info-value">: Kamar {{ $penyewa?->kamar?->nomor_kamar ?? '-' }}</span>
                    </div>
                    <div class="info-item">
                        <span class="info-label">Tipe</span>
                        <span class="info-value">: {{ ucfirst($penyewa?->kamar?->tipe ?? '-') }}</span>
                    </div>
                </div>
            </td>
            <td>
                <div class="section-title" style="margin-left: 6px;">Detail Pembayaran</div>
                <div class="info-card right">
                    <div class="info-item">
                        <span class="info-label">No. Invoice</span>
                        <span class="info-value">: {{ $pembayaran->transaction_id ?? '-' }}</span>
                    </div>
                    <div class="info-item">
                        <span class="info-label">Tanggal</span>
                        <span class="info-value">: {{ $pembayaran->tanggal_bayar?->translatedFormat('d M Y H:i') ?? '-' }}</span>
                    </div>
                    <div class="info-item">
                        <span class="info-label">Metode</span>
                        <span class="info-value">: {{ ucfirst($pembayaran->payment_type ?? 'Cash') }}</span>
                    </div>
                    @if(!empty($pembayaran->bank) || !empty($pembayaran->va_number))
                        <div style="font-size: 7.5px; color: #000000; font-weight: 900; margin-top: 1px; padding-left: 3px; text-transform: uppercase;">
                            @if(!empty($pembayaran->bank))<strong>{{ strtoupper($pembayaran->bank) }}</strong>@endif
                            @if(!empty($pembayaran->va_number)) VA: {{ $pembayaran->va_number }}@endif
                        </div>
                    @endif
                </div>
            </td>
        </tr>
    </table>
```
- Arti: Dua kartu berdampingan untuk data penyewa (`Ditagihkan Kepada`) di kiri dan data transaksi (`Detail Pembayaran`) di kanan, termasuk baris opsional bank dan nomor VA.
- Fungsi: Akses `$penyewa` memakai nullsafe `?->` sehingga aman meski `$penyewa` bernilai `null` (seperti diuji di `PdfViewTest` baris 103). Akses `$pembayaran` tetap memakai `->` langsung, dengan nullsafe hanya pada `tanggal_bayar?->translatedFormat(...)`.
- Kegunaan: Menyajikan identitas penerima nota dan metadata pembayaran (ID invoice, tanggal bayar, kanal pembayaran, bank/VA).
- Manfaat & Dampak: Strukturnya sejalan dengan `nota/cetak.blade.php` baris 325-368, sehingga bila suatu saat proyek kembali memakai Dompdf untuk lampiran email, kontrak datanya sudah cocok.

#### Baris 89-123: Tabel rincian tagihan dengan guard bulan 1-12
```blade
    <table class="details-table">
        <thead>
            <tr>
                <th>Rincian Deskripsi</th>
                <th style="text-align: right; width: 35%;">Subtotal</th>
            </tr>
        </thead>
        <tbody>
            @php
                $namaBulanTagihan = !empty($tagihan->periode_bulan) && $tagihan->periode_bulan >= 1 && $tagihan->periode_bulan <= 12
                    ? \Carbon\Carbon::createFromDate(null, (int)$tagihan->periode_bulan, 1)->translatedFormat('F')
                    : '-';
            @endphp
            <tr>
                <td>Sewa Kost Periode <strong>{{ $namaBulanTagihan }} {{ $tagihan->periode_tahun ?? '' }}</strong></td>
                <td class="amount">Rp {{ number_format($tagihan->nominal_pokok ?? 0, 0, ',', '.') }}</td>
            </tr>
            @if(($nominalDeposit ?? 0) > 0)
                <tr>
                    <td>Uang Deposit Jaminan Kamar</td>
                    <td class="amount">Rp {{ number_format($nominalDeposit, 0, ',', '.') }}</td>
                </tr>
            @endif
            @if(($tagihan->nominal_denda ?? 0) > 0)
                <tr>
                    <td style="color: #ef4444; font-weight: bold;">Denda Keterlambatan</td>
                    <td class="amount" style="color: #ef4444;">Rp {{ number_format($tagihan->nominal_denda, 0, ',', '.') }}</td>
                </tr>
            @endif
            <tr class="total-row">
                <td>Total Pembayaran Lunas</td>
                <td class="amount">Rp {{ number_format($tagihan->nominal_total ?? 0, 0, ',', '.') }}</td>
            </tr>
        </tbody>
    </table>
```
- Arti: Tabel dua kolom berisi sewa pokok, baris deposit kondisional (`> 0`), baris denda kondisional (`> 0` berwarna merah), dan baris total kuning. Di dalam `<tbody>`, blok `@php` memvalidasi angka bulan `1..12` sebelum mengubahnya ke nama bulan lewat Carbon.
- Fungsi: Jika `$tagihan->periode_bulan` kosong atau di luar rentang 1-12 (misal `99`), `$namaBulanTagihan` jatuh ke `'-'`. Seluruh nominal diformat ke Rupiah tanpa desimal.
- Kegunaan: Memaparkan rincian tagihan secara transparan dalam satu tabel ringkas.
- Manfaat & Dampak: Penjagaan rentang bulan inilah yang diverifikasi langsung oleh `PdfViewTest::it_handles_invalid_month_period_gracefully_in_nota_pembayaran()`.

#### Baris 125-146: Stempel `LUNAS`, tanda tangan, dan `custom-footer`
```blade
    <table class="footer-table">
        <tr>
            <td class="footer-left">
                <div class="stamp">LUNAS</div>
            </td>
            <td class="footer-right">
                <div class="signature-area">
                    <div class="signature-title">Pengelola Kost</div>
                    <div class="signature-line"></div>
                    <div class="signature-name">{{ $appName }}</div>
                </div>
            </td>
        </tr>
    </table>
@endsection

@section('custom-footer')
    <div class="system-note">
        Terima kasih atas pembayaran tepat waktu Anda. Nota ini diterbitkan secara otomatis oleh sistem<br>
        dan merupakan bukti transaksi pembayaran yang sah.
    </div>
@endsection
```
- Arti: Baris stempel `LUNAS` di kiri dan kotak tanda tangan `Pengelola Kost` di kanan, penutup `@section('content')`, lalu `@section('custom-footer')` yang berisi catatan keabsahan nota otomatis.
- Fungsi: Karena `custom-footer` didefinisikan, cabang `@sectionMissing('custom-footer')` di `pdf/layouts/master.blade.php` baris 184 dilewati, sehingga footer laporan standar bertuliskan `Dicetak pada: ... oleh Admin Hal X` tidak ikut tampil pada nota.
- Kegunaan: Menjaga tampilan nota tetap bersih layaknya kwitansi resmi untuk penyewa, bukan laporan internal admin.
- Manfaat & Dampak: Jika section `custom-footer` dihapus, setiap nota yang dirender memakai template ini akan menampilkan teks `oleh Admin` dan `Hal 1` di bagian bawah.

**Catatan Baris Kritis**
- Status pemakaian: View ini tidak lagi dipanggil di `app/` maupun `routes/` (hanya dipakai di `tests/Feature/PdfViewTest.php:99`). Karena seluruh cetak nota aktif kini lewat `nota/cetak.blade.php`, setiap perubahan desain atau logika rincian biaya berisiko membuat kedua file ini tidak sinkron bila tidak ikut diperbarui.
- Baris 4-5: Meskipun `@section('page-size', 'a5 portrait')` sudah disetel, pemanggil Dompdf tetap harus mengirim `'A5', 'portrait'` bila memanggil `DompdfGenerator::generate()` (yang default-nya `'A4', 'portrait'`).
- Baris 34, 38, 39, dan 134: `$appName`, `$contactAddress`, dan `$contactWhatsapp` belum memakai fallback `?? '-'` (berbeda dengan `nota/cetak.blade.php`).
- Baris 128: Stempel `LUNAS` ditulis statis tanpa memeriksa status pembayaran atau tagihan.
