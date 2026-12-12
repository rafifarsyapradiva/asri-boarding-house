<div align="center">

## **BOARDING HOUSE MANAGEMENT INFORMATION SYSTEM INTEGRATED WITH PAYMENT GATEWAY AT ASRI BOARDING HOUSE**

<p>
  <sup>1</sup>Rafif Arsya Pradiva, <sup>2</sup>Andre Kurniawan Pamudji, <sup>3</sup>Erdhi Widyarto Nugroho
</p>

<p>
  Department of Information Systems, Faculty of Computer Science<br>
  Soegijapranata Catholic University, Semarang, Indonesia
</p>

<p>
  <sup>1</sup>rafif.arsya.pradiva@gmail.com, <sup>2</sup>andre.kurniawan@unika.ac.id, <sup>3</sup>erdhi@unika.ac.id
</p>

</div>

<p align="justify">
  <strong>Abstract</strong>
</p>

<p align="justify">
  This study developed a web-based boarding house management system for Asri Boarding House in Tembalang, Semarang. The objective is to replace handwritten room books and manual chat notes with one website for 32 rental rooms. The website uses Laravel, a structured MySQL database, the Midtrans Snap payment gateway, and the Waterfall development model, which covers requirements analysis, system design, implementation, testing, and maintenance. Prospective tenants can browse an online room catalog and reserve a room on a booking page where a database locking feature stops double bookings. The payment gateway handles automatic payment verification through Virtual Account and QRIS. Scheduled monthly billing tasks create rent bills on the first day of each month due on the 10th and send WhatsApp and email alerts. Only unpaid bills that carry into the next month get a single 5% late fee. System evaluation covered 60 black-box test scenarios across six modules and interviews with the caretaker and five active student tenants. Every main and supporting feature worked according to its specifications without error. Monthly cash closing took just seconds with no calculation mistakes instead of three or four days, so the caretaker gave the website a 9.5/10 score. Five student residents gave a mean score of 8.0/10 and found online booking, Virtual Account payment, and paid PDF receipts easy to use. The results indicate that the website helps both the caretaker and residents manage room bookings and monthly rent more easily.
</p>

<p align="justify">
  <strong>Keywords:</strong> Asri Boarding House, Boarding House Management System, Laravel, Midtrans Payment Gateway, Online Room Booking.
</p>

### **I. INTRODUCTION**

<p align="justify">
  Conventional boarding house management that relies on handwritten books and personal chat apps often slows down room booking and rent tracking. Every new academic year, students from other cities search for rooms in Tembalang, Semarang, yet manual promotion still forces them to visit in person to find empty units [1]. Handwritten room notes in student boarding houses also cause double bookings if two people ask for the same unit together [2]. Asri Boarding House on Maera Sari Street No. 1 faces this problem daily. The caretaker writes leases for 32 VIP, Deluxe, and Standard rooms in a paper book and answers chats by hand. Every 10th due date, the caretaker messages each unpaid resident one by one. If those manual reminders get missed, unpaid rent builds up across months even though rent left unpaid into the next month carries a 5% late fee [3]. At the end of each month, the caretaker spends three to four days matching cash notes, transfer screenshots, and paper expense slips by hand and often makes calculation errors.
</p>

<p align="justify">
  A web-based system can help solve these daily problems. Studies show that linking a rental website to a payment gateway removes manual receipt checks because digital payments record themselves right after transfer [4]. Owners use a Management Information System (MIS) to group rooms, leases, and cash logs [5], while a Business-to-Consumer (B2C) portal lets them offer empty units directly to students without outside brokers [6]. Bold Neo-Brutalism borders and status labels keep booking forms easy to read [7]. The Laravel framework separates display pages from business rules [8], and a structured MySQL database saves each contract rate on its own row so later price changes never alter active leases [9].
</p>

<p align="justify">
  Many existing boarding house websites still depend on manual transfer checks. Residents have to send bank receipt photos after filling out an online room form and wait for staff approval. The Midtrans payment gateway solves this delay through automatic payment verification that clears Virtual Account and QRIS transfers without manual checking [10]. For active residents, an automated monthly billing schedule issues rent bills on the first day of each month with a due date on the 10th [11]. Tenants receive reminders without a fine during that same month. If rent stays unpaid into the next month, the system adds a single 5% late fee, and every bill or payment sends Fonnte WhatsApp alerts [12] and SMTP email receipts [13].
</p>

<p align="justify">
  This study applies these concepts to Asri Boarding House. Prospective tenants can view all 32 rooms from home, chat live with the caretaker, and submit bookings protected by a room lock that stops double bookings. Active residents pay monthly bills online, download PDF payment receipts marked PAID, and submit room repair reports, while the caretaker tracks rooms, daily expenses, and monthly cash reports from one admin portal. Therefore, this study aims to build a web-based boarding house management system using Laravel, MySQL, and Midtrans for Asri Boarding House and evaluate its functionality and user response.
</p>

### **II. METHOD**

<p align="justify">
  This study used a Research and Development (R&amp;D) approach to build a web-based management system for Asri Boarding House in Tembalang, Semarang [14]. The website replaces handwritten room books and manual chat logs across all 32 VIP, Deluxe, and Standard rooms. It handles online room catalogs, safe room booking, automatic digital payment verification, scheduled monthly rent billing, and daily income and expense tracking in one place. The website serves prospective tenants, active tenants, and the caretaker.
</p>

<p align="justify">
  Field work began by identifying the daily operational needs of Asri Boarding House through a qualitative approach [15]. The caretaker already applied fixed room rates, clear booking rules, a due date on the 10th of each month, and a 5% late fee if rent stayed unpaid into the next month. None of those house rules changed during development. For this reason, this study used the Waterfall model to organize development step by step from planning through maintenance [16], and each stage passed review before moving forward (Figure 1).
</p>

<div align="center">
  <img src="images/metode_sdlc_waterfall.png" alt="Waterfall System Development Model" width="95%">
  <br>
  <sub><strong>Figure 1.</strong> Waterfall System Development Model</sub>
</div>

<p align="justify">
  The first stage, requirements gathering and analysis, found details on all 32 rooms, tenant registration steps, monthly billing rules, and financial report formats. Next, the design stage set up access permissions for prospective tenants, active tenants, and the caretaker with Unified Modeling Language (UML) diagrams and structured the MySQL database in an Entity Relationship Diagram (ERD) [17]. During implementation, the design became a working website in Laravel and MySQL. A database locking feature blocks double bookings on the same room [18], and Midtrans Snap handles 24-hour Virtual Account and QRIS checkout with automatic verification, monthly rent schedules, Fonnte WhatsApp alerts, and SMTP email receipts [19]. Integration and testing checked every page to confirm that all house rules worked properly before release. At the end, maintenance fixed minor bugs found during live use.
</p>

<p align="justify">
  We collected qualitative data through direct observation, face-to-face semi-structured interviews, and internal boarding house records. At Asri Boarding House, we observed how the caretaker answered room chats, handled arrival check-ins, and wrote monthly rent notes. We also interviewed the caretaker and five active student tenants before design began and again after live release, and we recorded and transcribed every session. That way, all user comments stayed clear and accurate. The caretaker also shared handwritten cash books, bank transfer receipts, operational expense slips, and room price lists to cross-check those transcripts, and we consulted API guides and prior studies.
</p>

<p align="justify">
  We verified the finished website through black-box testing and user interviews. Black-box testing checks software inputs and outputs directly without inspecting internal program code [20]. We ran 60 test scenarios across six modules before release: user login, the public room catalog, the five booking steps, the active tenant portal, administrator tools, and the monthly billing schedule. Once the website went into daily use, the caretaker and five active student tenants rated it during recorded 10-point interviews. They discussed online booking, Virtual Account checkout, PDF receipts, and monthly report exports.
</p>

### **III. RESULTS AND DISCUSSION**

#### **A. Result**

<p align="justify">
  The web-based boarding house management system built with Laravel and MySQL was completed with 36 responsive pages. The website serves three user roles: prospective tenants, active tenants, and the caretaker. Prospective tenants browse rooms, chat live with the caretaker, and submit online bookings, while active tenants pay monthly bills, save paid PDF receipts, and send repair reports with photos. The caretaker logs in as administrator to update rooms, record daily expenses, and export monthly cash reports. Separate menus keep daily tasks easy to understand for each role.
</p>

<p align="justify">
  <strong>1. Core Database Structure</strong>
</p>

<div align="center">
  <img src="images/gambar_4_2_a_erd_modul_inti_en.png" alt="Core Residency and Financial Entity Relationship Diagram" width="95%">
  <br>
  <sub><strong>Figure 2.</strong> Core Residency and Financial Entity Relationship Diagram</sub>
</div>

<p align="justify">
  Figure 2 shows the core MySQL database structure. Six normalized tables store all primary residency and payment records: users, rooms, tenant contracts, reservations, bills, and payments. The tenant contract table links users, rooms, bookings, bills, and payments while saving each resident's agreed monthly rent, check-in date, lease end date, and emergency guardian phone number. That way, raising room prices later never changes active tenant contracts.
</p>

<p align="justify">
  Eight supporting tables keep daily non-contract records separate from lease transactions. Four tables store guest chat threads, chat messages, room maintenance complaints with photos, and tenant reviews, while the other four tables hold operational expenses, notification logs, house rules, and FAQs. This table split prevents daily chat or complaint records from cluttering financial data. During functional testing, saving contracts, updating room rates, and linking bills to payments worked as planned without error.
</p>

<p align="justify">
  <strong>2. Room Reservation and Room Placement Flow</strong>
</p>

<div align="center">
  <img src="images/gambar_4_6_flowchart_sistem_en.png" alt="Room Reservation and Transaction Placement Flowchart" width="95%">
  <br>
  <sub><strong>Figure 3.</strong> Room Reservation and Transaction Placement Flowchart</sub>
</div>

<p align="justify">
  Figure 3 illustrates the two stages for room reservation and resident placement. In Stage 1, a prospective tenant checks room availability on the website, completes the booking form, uploads a 16-digit national ID card, and selects a rental duration. A database locking feature immediately holds that room row and checks lease dates so two applicants cannot book the same unit together. Stage 2 then moves to online payment. After Midtrans sends automatic payment verification, the system marks the booking paid, locks the room, and sends WhatsApp and email receipts. The caretaker activates the resident account only on arrival day after inspecting the physical ID card and giving the key.
</p>

<p align="justify">
  Ongoing leases run on scheduled monthly billing tasks. On the first day of each month, the system creates a rent bill due on the 10th and sends free reminders if a resident pays late that month. If rent remains unpaid into the next month, the billing task applies a single 5% late fee with a record lock so the charge never duplicates. After checkout, the system places the empty room on a cleaning hold until the caretaker cleans and inspects it in person. Black-box testing showed that the booking locks, payment verification, monthly bills, and cleaning holds worked according to the system design.
</p>

<p align="justify">
  <strong>3. Online Booking and Midtrans Payment Interface</strong>
</p>

<div align="center">
  <img src="images/gambar_4_21_pembayaran_5_tahap_reservasi_en.png" alt="Five-Step Reservation Workspace" width="95%">
  <br>
  <img src="images/gambar_4_22_payment_gateway_midtrans.png" alt="Midtrans Snap Virtual Account Modal" width="75%">
  <br>
  <sub><strong>Figure 4.</strong> Online Booking Workflow: (a) Five-Step Reservation Workspace; (b) Midtrans Snap Virtual Account Modal</sub>
</div>

<p align="justify">
  Figure 4 displays the online booking and payment workspace for prospective tenants. Across 36 pages built with a Neo-Brutalism design, bold borders and clear status badges help visitors browse all 32 VIP, Deluxe, and Standard rooms without traveling to Tembalang first. Search filters on the catalog page narrow down open rooms by floor level, price, room category, or included facilities. Inside the reservation workspace (Figure 4a), the applicant enters identity details, uploads a 16-digit national ID card, and uses live chat to confirm room readiness with the caretaker. Next, the applicant selects a 30% down payment or 100% full payment. The Midtrans Snap modal (Figure 4b) then opens on screen with a Virtual Account number or QRIS code valid for 24 hours.
</p>

<p align="justify">
  Students from outside Semarang can register for a room online and pay digitally instead of chatting manually and sending transfer photos. The payment gateway verifies each transfer right away. The website marks the booking paid and sends WhatsApp and email receipts, though the caretaker activates the resident account only on arrival day after inspecting the original ID card and giving the key. Functional testing showed that the room filters, 16-digit ID checks, live chat, and online payment window worked well as expected.
</p>

<p align="justify">
  <strong>4. Admin Dashboard and Financial Report Interface</strong>
</p>

<div align="center">
  <img src="images/gambar_4_26_dashboard_admin_en.png" alt="Live Executive Dashboard" width="95%">
  <br>
  <img src="images/gambar_4_33_manajemen_laporan_pemasukan_en.png" alt="Financial Reconciliation and Export Module" width="95%">
  <br>
  <sub><strong>Figure 5.</strong> Administrator Portal: (a) Live Executive Dashboard; (b) Financial Reconciliation and Export Module</sub>
</div>

<p align="justify">
  Figure 5 shows the administrator portal used by the caretaker to monitor rooms and monthly finances. The live dashboard (Figure 5a) groups occupied units, vacant rooms, and incoming bookings beside four financial cards for monthly revenue, operational expenses, net profit, and unpaid bills. Two visual charts sit below those cards to show 12-month revenue and expense trends beside current room status. In the financial report screen (Figure 5b), the caretaker selects a month to export a ready PDF or Excel ledger that subtracts logged utility and repair costs from collected digital and cash rent. Besides that, active residents can check their payment history in the tenant portal. Each paid bill gives a downloadable PDF receipt marked PAID with its verified transaction code.
</p>

<p align="justify">
  All 60 black-box test scenarios passed without error. The tests covered six system modules, namely user authentication, the public room catalog, the five booking steps, the active tenant portal, administrator tools, and scheduled monthly billing tasks. Tested items included room filters, 16-digit ID checks, booking locks, cleaning holds after checkout, paid PDF receipts, and PDF or Excel exports. User interviews with a 10-point score also took place after release. The caretaker gave the website a 9.5/10 score, while the five active student tenants gave scores between 7.0 and 9.0 with a mean of 8.0/10.
</p>

#### **B. Discussion**

<p align="justify">
  Field interviews showed that replacing handwritten room books with automatic payment verification and room locks cut the caretaker's monthly work sharply. Previously, the caretaker spent three to four days matching chat screenshots against paper slips. With the website, the caretaker finished monthly closing in seconds through a PDF or Excel export with no calculation mistakes, which led to the 9.5/10 score. Residents also benefited if parents sent monthly pocket money a few days past the 10th due date. Nobody paid a fine within that same month, and the billing task added one flat 5% late fee without daily compounding only if rent stayed unpaid into the next month. After checkout, empty rooms stayed on a cleaning hold until cleaned in person.
</p>

<p align="justify">
  The five active student tenants, who scored the website from 7.0 to 9.0 with a mean of 8.0/10, valued how easy rent payment became on their phones. Nobody had to visit ATM machines late at night anymore. Instead, residents paid monthly bills by Virtual Account on Android and iPhone browsers and sent the downloadable PDF payment receipts marked PAID straight to their parents instead of keeping paper slips. Students from outside Semarang also had a positive view of the clear Neo-Brutalism catalog. They could compare room facilities and book a unit from home without traveling to Semarang first.
</p>

<p align="justify">
  Prior web systems for student housing often stopped at showing room lists or basic forms, so residents still sent transfer photos and two applicants could accidentally reserve the same open unit. Standard online store checkouts also handle only a single purchase rather than recurring monthly leases. By contrast, a boarding house caretaker manages rooms every month. Across all 32 units, this website connects booking locks and room cleaning holds after checkout with automatic payment verification, monthly billing schedules, and WhatsApp or email alerts.
</p>

<p align="justify">
  This evaluation covered only one 32-room boarding house with one caretaker and five active student tenants, so the findings reflect early live use rather than several semesters of operation. Respondents still shared five clear ideas for future releases. New users wanted a short visual guide and digital lease contracts, while several residents also asked for a dedicated mobile application. Interviewees further suggested sending a WhatsApp reminder with a direct payment link three days before the 10th due date and adding server capacity for heavy first-day billing traffic.
</p>

### **IV. CONCLUSION**

<p align="justify">
  In this study, we created a web-based boarding house management system for Asri Boarding House using Laravel, MySQL, and Midtrans. It replaces paper room books across all 32 VIP, Deluxe, and Standard rooms. The database uses six main tables and eight supporting tables to keep records tidy. Across three user roles, the system handles room catalogs, room locks against double bookings, automatic Virtual Account and QRIS verification, and monthly bills due on the 10th with WhatsApp and email alerts. Rent left unpaid into the next month receives a single 5% late fee. Black-box testing across all 60 scenarios in the six system modules confirmed that every feature worked as intended.
</p>

<p align="justify">
  Interviews after the website went live showed that the caretaker gave a 9.5/10 score because PDF and Excel exports cut monthly cash checking from three or four days to seconds with no calculation mistakes. Student scores ranged from 7.0 to 9.0 with an 8.0/10 mean, as residents found online booking, Virtual Account payment, and paid PDF receipts easy to use. These results show that the website helps manage room bookings and monthly rent neatly. More study is needed with more residents over several semesters, including a mobile app, digital lease contracts, and early WhatsApp payment links.
</p>

### **ACKNOWLEDGMENT**

<p align="justify">
  We sincerely thank the Department of Information Systems, Faculty of Computer Science, Soegijapranata Catholic University, Semarang, for guiding and supporting this study. We are also grateful to the owner and the caretaker of Asri Boarding House in Tembalang for sharing daily operational records and testing the website. Special thanks go to the five active student tenants for their honest feedback.
</p>

### **REFERENCES**

<p align="justify">
  <sub>[1] A. Cornellya and H. Afriyadi, “Perancangan Sistem Informasi Pemesanan pada Kost Tya Berbasis Web Menggunakan Framework Laravel,” <em>PESHUM J. Pendidikan, Sos. dan Hum.</em>, vol. 4, no. 6, pp. 10360–10369, 2025, doi: 10.56799/peshum.v4i6.11777.</sub><br>
  <sub>[2] C. Nizar, “Rancang Bangun Sistem Informasi Sewa Rumah Kost (E-Kost) Berbasis Website,” <em>J. Sist. Inf. dan Sains Teknol.</em>, vol. 3, no. 1, pp. 1–10, 2021, doi: 10.31326/sistek.v3i1.852.</sub><br>
  <sub>[3] E. J. Malaikosa and P. Mokola, “Sistem Informasi Monitoring Rumah Kos dan Pembayarannya Berbasis Web Menggunakan Metode Rapid Application Development,” <em>JSiI (Jurnal Sist. Informasi)</em>, vol. 11, no. 1, pp. 21–26, 2024, doi: 10.30656/jsii.v11i1.8222.</sub><br>
  <sub>[4] R. Sutisna and F. Aziz, “Perancangan Sistem Penyewaan Alat Event Berbasis Website Menggunakan Midtrans sebagai Integrasi Payment Gateway pada PT. Bangbewe Production,” <em>REMIK Ris. dan E-Jurnal Manaj. Inform. Komput.</em>, vol. 9, no. 1, pp. 317–325, 2025, doi: 10.33395/remik.v9i1.14498.</sub><br>
  <sub>[5] A. Syahputra, R. Wiranti, and W. Astita, “Peran Sistem Informasi Manajemen Organisasi Dalam Pengambilan Keputusan,” <em>J. Manaj. Sist. Inf.</em>, vol. 1, no. 1, pp. 26–31, 2022, doi: 10.35870/jmasif.v1i1.67.</sub><br>
  <sub>[6] I. A. Nurhasanah, M. Brilliant, K. Reni, and A. Mulyanto, “Analisis Perancangan E-Business B2C (Business to Consumer) Upaya Digitalisasi Pengembangan UMKM (Studi Kasus: Kabupaten Pesawaran, Indonesia),” <em>J. Nas. Pendidik. Tek. Inform. JANAPATI</em>, vol. 11, no. 3, pp. 236–248, 2022, doi: 10.23887/janapati.v11i3.49787.</sub><br>
  <sub>[7] A. R. Setiawan, M. Asfi, A. Sevtiana, S. Pranata, and W. E. Septian, “Design System pada Perancangan Antarmuka Perangkat Lunak Sistem Akses Digital,” <em>J. Teknol. Terpadu</em>, vol. 9, no. 1, pp. 56–64, 2023, doi: 10.54914/jtt.v9i1.619.</sub><br>
  <sub>[8] L. Rahmawati and Sumarsono, “Desain Pengembangan Website dengan Arsitektur Model View Controller pada Framework Laravel,” <em>J. Teknol. dan Sist. Inf. Bisnis</em>, vol. 6, no. 4, pp. 785–790, 2024, doi: 10.47233/jteksis.v6i4.1497.</sub><br>
  <sub>[9] D. F. M. Dina, “Normalisasi Database Rancangan Sistem Penyewaan Buku Berbayar,” <em>Comput. Insight J. Comput. Sci.</em>, vol. 4, no. 1, pp. 56–61, 2024, doi: 10.30651/comp_insight.v4i1.15814.</sub><br>
  <sub>[10] M. Nurhayati and R. Setiawan, “Implementasi Payment Gateway Midtrans Pada Aplikasi Toko Mas Berbasis Web,” <em>J. Algoritm.</em>, vol. 21, no. 2, pp. 366–377, 2024, doi: 10.33364/algoritma/v.21-2.1686.</sub><br>
  <sub>[11] A. Wibowo, A. Fathimah, D. Waskito, and R. A. Aprilianto, “Cron Job Implementation for Automated Data Processing and Transfer in Cloud Infrastructure,” <em>Sainteknol J. Sains dan Teknol.</em>, vol. 23, no. 1, pp. 11–20, 2025, doi: 10.15294/sainteknol.v23i1.22649.</sub><br>
  <sub>[12] I. M. B. Waton, A. N. Weking, and B. Deta, “Penerapan Api Whatsapp Fonnte Untuk Sistem Pengingat Jadwal Bimbingan Tugas Akhir Mahasiswa Berbasis Web,” <em>J. Tek. Mesin, Elektro dan Ilmu Komput.</em>, vol. 5, no. 2, pp. 229–241, 2025, doi: 10.55606/teknik.v5i2.7614.</sub><br>
  <sub>[13] M. A. Syahputra and R. A. Putri, “Sistem Informasi Monitoring Pembelajaran dengan Fitur Notifikasi Email Berbasis Web,” <em>Decod. J. Pendidik. Teknol. Inf.</em>, vol. 5, no. 2, pp. 505–515, 2025, doi: 10.51454/decode.v5i2.1206.</sub><br>
  <sub>[14] M. W. Mauludy and Fathahillah, “Pengembangan Sistem Informasi Pengarsipan File Menggunakan Metode R&amp;D,” <em>J. Informatics Manag. Inf. Technol.</em>, vol. 5, no. 2, pp. 118–125, 2025, doi: 10.47065/jimat.v5i2.484.</sub><br>
  <sub>[15] Sugiyono, <em>Metode Penelitian Kuantitatif, Kualitatif, dan R&amp;D</em>. Bandung: Alfabeta, 2022.</sub><br>
  <sub>[16] E. Rahmi, E. Yumami, and N. Hidayasari, “Analisis Metode Pengembangan Sistem Informasi Berbasis Website: Systematic Literature Review,” <em>REMIK Ris. dan E-Jurnal Manaj. Inform. Komput.</em>, vol. 7, no. 1, pp. 821–834, 2023, doi: 10.33395/remik.v7i1.12177.</sub><br>
  <sub>[17] Y. Adisa and M. I. P. Nasution, “Konsep Dan Peran Sistem Manajemen Basis Data Relasional Pada Sistem Informasi Manajemen,” <em>MASIP J. Manaj. Adm. Bisnis dan Publik Terap.</em>, vol. 1, no. 3, pp. 76–83, 2023, doi: 10.59061/masip.v1i3.314.</sub><br>
  <sub>[18] J. V Dachi and J. Suhada, “Implementasi Basis Data Sederhana Menggunakan MySQL/PostgreSQL,” <em>Router J. Tek. Inform. dan Ter.</em>, vol. 3, no. 1, pp. 49–59, 2025, doi: 10.62951/router.v3i1.621.</sub><br>
  <sub>[19] R. C. Buwono, R. Kartadie, and M. K. Ramadhan, “Perancangan dan Implementasi Sistem Payment Gateway MIDTRANS untuk UMKM Batik Lurik,” <em>INFOTECH J. Inform. dan Teknol.</em>, vol. 5, no. 2, pp. 228–238, 2024, doi: 10.37373/infotech.v5i2.1334.</sub><br>
  <sub>[20] J. K. Aditya and A. T. Hidayat, “Sistem Informasi Manajemen Kos Berbasis Web Menggunakan Metode Blackbox: (Studi Kasus: Kos Putri Humba),” <em>JUSIM (Jurnal Sist. Inf. Musirawas)</em>, vol. 10, no. 2, pp. 229–241, 2025, doi: 10.32767/jusim.v10i2.2782.</sub>
</p>
