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
  <strong><em>Abstract</em></strong>
</p>

<p align="justify">
  <strong>Because the caretaker at Asri Boarding House records occupancy for 32 rental rooms in handwritten ledgers and answers inquiries through personal messaging apps, simultaneous booking requests frequently collide, post-10th rent reminders are overlooked, and month-end cash reconciliation requires three to four days. This Research and Development (R&amp;D) study engineered a web-based management system under the Waterfall model. On the Laravel backend, ACID transactions within a Third Normal Form (3NF) MySQL InnoDB database apply pessimistic row locking to reject concurrent bookings on the same unit. Dedicated webhook controllers verify SHA-512 Midtrans Snap signatures for automated cashless settlement, whereas scheduled cron jobs issue first-of-the-month invoices and charge a single 5% cross-month late fee alongside WhatsApp and SMTP email notifications. All 60 black-box test scenarios across six operational domains passed without error. In field evaluations, the caretaker assigned a 9.5/10 score once month-end book closing dropped to seconds with zero cash variance, while five active student tenants recorded a mean score of 8.0/10 for Virtual Account payments and downloadable A5 landscape PDF receipts.</strong>
</p>

<p align="justify">
  <strong><em>Keywords:</em></strong> Asri Boarding House, boarding house management system, Laravel, Midtrans payment gateway, pessimistic locking
</p>

### **I. INTRODUCTION**

<p align="justify">
  Every new academic year brings a wave of out-of-town students to the Tembalang university district in Semarang, yet word-of-mouth marketing still forces applicants to check room vacancies in person [1]. Across conventional student housing, manual occupancy logs frequently cause double bookings whenever two prospective tenants request a unit simultaneously [2]. Asri Boarding House on Maera Sari Street No. 1 experiences this exact bottleneck across its 32 VIP, Deluxe, and Standard rooms because the caretaker records leases in a handwritten ledger while answering inquiries through personal messaging apps.
</p>

<p align="justify">
  Rent collection on the 10th of each month compounds the administrative workload at Asri Boarding House, since the caretaker must check unpaid accounts manually and message each tenant individually before cross-month arrears incur a 5% fine. Overlooked reminders let overdue balances accumulate across consecutive billing cycles [3]. Closing the monthly ledger then takes the caretaker three to four days of matching physical cash receipts and bank transfer screenshots against operational expense slips, often introducing arithmetic discrepancies. Integrating an automated payment gateway removes that manual verification bottleneck by recording digital settlements directly as they clear [4].
</p>

<p align="justify">
  A centralized Management Information System (MIS) eliminates fragmented manual bookkeeping by storing room inventory and tenancy contracts alongside daily cash records in a single database [5]. When exposed as a Business-to-Consumer (B2C) web portal, that shared database lets a property owner market vacant units directly to out-of-town students without paying commissions to third-party brokers [6]. Consistent design-system rules keep multi-step reservation forms legible through high-contrast Neo-Brutalism borders and status badges [7]. On the server, structuring application logic under Laravel's Model-View-Controller (MVC) pattern isolates transactional rules from Blade views [8]. At the database layer, MySQL InnoDB tables in Third Normal Form (3NF) store each contract tariff separately so later price changes do not overwrite older leases or duplicate room records [9].
</p>

<p align="justify">
  Most older boarding house websites only put room listings online, so tenants still upload bank transfer screenshots and wait for staff to check every payment by hand. Staff still handle booking clashes and monthly bills manually. Pairing the Midtrans payment gateway with cryptographic SHA-512 webhook checks settles Virtual Account and QRIS payments without operator intervention [10]. For ongoing leases, scheduled server cron jobs issue rent invoices on the first day of each month with a 10th-of-the-month due date, flagging intra-month arrears for penalty-free reminders before charging one idempotent 5% flat fine if an unpaid balance crosses into the next month [11]. Each issued invoice or settled payment immediately triggers Fonnte WhatsApp notifications [12] and official SMTP email receipts [13].
</p>

<p align="justify">
  Based on these operational problems, this study sets three objectives. It aims to (1) design a web-based boarding house management information system architecture for Asri Boarding House, (2) build the platform in Laravel and MySQL with pessimistic row locking, Midtrans payment webhooks, cron-based billing automation, and WhatsApp and SMTP email notifications, and (3) evaluate functional reliability and user adoption through black-box testing and field interviews with the caretaker and active student tenants.
</p>

### **II. METHOD**

<p align="justify">
  Engineering work centered on a single 32-room case study at Asri Boarding House in Tembalang, Semarang, applying software engineering Research and Development (R&amp;D) to replace handwritten bookkeeping with a verified web application [14]. We met face to face with the caretaker and five active student tenants to collect primary data before system design began and again after live deployment [15]. Each interview was recorded on audio and transcribed verbatim. During requirement analysis, the caretaker shared four internal records to check against those transcripts: handwritten cash ledgers, bank transfer receipts, operational expense slips, and unit tariff schedules. For technical specifications, we also consulted official API documentation and prior studies.
</p>

<p align="justify">
  Because the caretaker already enforced fixed room tariffs, reservation rules, 10th-of-the-month rent deadlines, and cross-month late fines, we built the platform under the Waterfall model (Figure 1). No business rules changed while we wrote the code. After requirement gathering and analysis, we completed system design and code implementation before moving into integration and testing. We then ran verification and launched live operation and maintenance; under this lifecycle, every stage had to pass review before we started the next one [16].
</p>

<div align="center">
  <img src="images/metode_sdlc_waterfall.png" alt="Waterfall System Development Model" width="95%">
  <br>
  <sub><strong>Figure 1.</strong> Sequential stages of the Waterfall software development model.</sub>
</div>

<p align="justify">
  System design mapped role permissions for prospective tenants, active tenants, and the caretaker (administrator) through Unified Modeling Language (UML) diagrams while normalizing the MySQL InnoDB database into a Third Normal Form (3NF) Entity Relationship Diagram (ERD) [17]. Within the Laravel 12 service layer, ACID database transactions applied <em>lockForUpdate()</em> pessimistic row locking so simultaneous checkout requests could not reserve the same room [18]. Cashless checkout requested 24-hour payment tokens from Midtrans Snap, whereas dedicated Laravel API controllers authenticated incoming HTTP webhooks via <em>hash_equals()</em> SHA-512 signature checks alongside scheduled cron jobs for monthly invoicing, cross-month late-fee checks, Fonnte WhatsApp alerts, and queued SMTP emails [19]. Before live release, we tested 60 black-box scenarios [20]. On the front end, we checked user authentication, the public catalog, five-step booking, and the tenant portal; on the back end, we tested administrator operations and background schedulers. After production deployment, the caretaker and five active student tenants scored the live platform in semi-structured 10-point interviews.
</p>

### **III. RESULTS AND DISCUSSION**

#### **A. RESULT**

<p align="justify">
  We separated route permissions across three user roles. Prospective students chat live with the caretaker and submit room reservations, active tenants pay monthly bills or file photo-attached maintenance complaints, and the caretaker updates room inventory and daily cash ledgers through the administrator account. Six Third Normal Form (3NF) MySQL InnoDB tables hold all core lease and payment records (Figure 2). The tenant contract table connects users, rooms, reservations, invoices, and payments; each contract row stores the agreed monthly tariff, check-in date, lease expiry date, and emergency guardian phone number. The caretaker can raise room rates later without altering running contracts. Eight supporting tables keep non-lease records separate: four tables store guest chat threads, chat messages, maintenance complaints, and tenant reviews. The other four hold operational expenses, notification dispatch logs, house rules, and FAQs.
</p>

<div align="center">
  <img src="images/gambar_4_2_a_erd_modul_inti_en.png" alt="Core Residency and Financial 3NF Entity Relationship Diagram" width="95%">
  <br>
  <sub><strong>Figure 2.</strong> Core residency and financial 3NF Entity Relationship Diagram.</sub>
</div>

<p align="justify">
  When an applicant selects a vacant room and uploads a 16-digit national identity card (Figure 3), the reservation service wraps the submission inside an ACID database transaction. Calling <em>lockForUpdate()</em> on the target room row alongside date-overlap queries blocks simultaneous requests for the same unit. Once transfer completes, Midtrans posts an HTTP notification to the Laravel webhook controller, which verifies the SHA-512 signature via <em>hash_equals()</em> and validates the gross amount before marking the reservation paid to lock the unit and dispatch WhatsApp and SMTP email receipts. The applicant becomes an official tenant only at check-in. When the student arrives, the caretaker checks the physical ID card first and hands over the room key. Throughout each active lease, <em>withoutOverlapping()</em> cron jobs create rent invoices on the first day of the month (00:05 UTC+7) due on the 10th and send penalty-free reminders after that deadline. If a bill stays unpaid into the next month, that scheduler runs a zero-fine check under <em>lockForUpdate()</em> and adds one idempotent 5% cross-month fine.
</p>

<div align="center">
  <img src="images/gambar_4_6_flowchart_sistem_en.png" alt="Room Reservation Submission and Tenant Placement Flowchart" width="95%">
  <br>
  <sub><strong>Figure 3.</strong> Room reservation submission and tenant placement flowchart.</sub>
</div>

<p align="justify">
  The web portal has 36 responsive Neo-Brutalism pages where prospective students browse all 32 VIP, Deluxe, and Standard rooms without visiting Tembalang in person. Visitors filter vacant units by floor, room tier, facilities, and monthly tariff. In the five-step booking workspace (Figure 4a), an applicant fills in room and identity details and checks with the caretaker over live chat that the unit is ready before picking a 30% down payment or 100% full payment. The caretaker activates check-in only on arrival day. When the applicant clicks pay, the embedded Midtrans Snap window (Figure 4b) opens with a 24-hour Virtual Account number or QRIS code.
</p>

<div align="center">
  <img src="images/gambar_4_21_pembayaran_5_tahap_reservasi_en.png" alt="Five-Step Reservation Workspace" width="95%">
  <br>
  <img src="images/gambar_4_22_payment_gateway_midtrans.png" alt="Midtrans Snap Virtual Account Payment Window" width="75%">
  <br>
  <sub><strong>Figure 4.</strong> Online booking interface: (a) five-step reservation workspace and (b) Midtrans Snap Virtual Account payment window.</sub>
</div>

<p align="justify">
  On the admin dashboard (Figure 5a), the caretaker checks room occupancy and incoming bookings. Four financial cards on that same screen display monthly revenue, operational expenses, net profit, and unpaid invoices, while a 12-month cash-flow chart and a room-status donut graph sit right underneath. In the financial report module (Figure 5b), the system matches paid Midtrans transfers and cash payments against logged utility and maintenance expenses. The caretaker exports any filtered month to PDF or Excel. Active tenants log into the resident portal to check their billing history and download an official A5 landscape PDF receipt stamped <em>PAID</em> with the verified Midtrans transaction ID.
</p>

<div align="center">
  <img src="images/gambar_4_26_dashboard_admin_en.png" alt="Operational Summary Dashboard" width="95%">
  <br>
  <img src="images/gambar_4_33_manajemen_laporan_pemasukan_en.png" alt="Monthly Billing and Financial Report Module" width="95%">
  <br>
  <sub><strong>Figure 5.</strong> Administrator portal: (a) operational summary dashboard and (b) monthly billing and financial report module.</sub>
</div>

<p align="justify">
  None of the 60 black-box tests failed. Across all six functional modules, we tested room tier filters and 16-digit national ID validation during booking; we also verified post-checkout room quarantine locks as well as automated A5 landscape PDF receipts and financial ledger exports. Once the platform went live, we held recorded 10-point semi-structured interviews in the field, where the caretaker gave a 9.5/10 score. Five active student tenants scored it between 7.0 and 9.0, with an 8.0/10 mean.
</p>

#### **B. DISCUSSION**

<p align="justify">
  Once SHA-512 payment webhooks and row-level database locks replaced handwritten ledgers, the caretaker finished month-end book closing in seconds with a PDF or Excel export, down from three to four days of matching chat screenshots and paper slips. Every exported ledger had zero cash variance. Students also benefit from the penalty-free window after the 10th due date whenever their parents send monthly allowances a few days late. Tenants pay zero fine during that same month; if a bill crosses into the next month unpaid, the scheduler adds one flat 5% idempotent fine without daily compounding so overdue rent does not pile up across months. Whenever a lease ended during trials, that room stayed hidden in quarantine until the caretaker cleaned the unit and checked it in person.
</p>

<p align="justify">
  In our field interviews, out-of-town students said the high-contrast Neo-Brutalism catalog let them compare room facilities and book a unit from home without traveling to Semarang. Active tenants paid monthly bills by Virtual Account on Android and iPhone browsers. Nobody had to visit ATM machines late at night anymore, and once a payment cleared, students sent the stamped A5 landscape PDF receipt straight to their parents as proof of rent instead of saving paper slips. Interviewees also suggested five improvements for future releases. They asked for a WhatsApp reminder with a direct payment link three days before the 10th due date, along with a short visual guide for new users. Several respondents also wanted a dedicated mobile application and digital lease contracts, plus extra server capacity during first-of-the-month billing traffic.
</p>

<p align="justify">
  Authors of earlier boarding house websites built online room catalogs and booking forms [1], [2] or web rent logs [3], [20], but tenants still uploaded bank transfer screenshots and the database had no row locks. Under simultaneous traffic, unguarded room status columns remain vulnerable to duplicate reservations. Typical online shops with Midtrans checkout also stop once a buyer pays for a single cart [10], [19]. A boarding house caretaker, by contrast, has to hold booked rooms, send rent bills every month, apply cross-month late fines, and prepare empty units between leases. Executing <em>lockForUpdate()</em> inside ACID transactions alongside post-checkout quarantine closes that concurrency gap across all 32 units, while connecting <em>hash_equals()</em> SHA-512 webhook verification and <em>withoutOverlapping()</em> cron schedulers to Fonnte WhatsApp alerts and queued SMTP emails automates the full multi-month tenancy lifecycle.
</p>

### **IV. CONCLUSION**

<p align="justify">
  The web architecture built for Asri Boarding House replaces handwritten occupancy ledgers across all 32 VIP, Deluxe, and Standard rooms. Guided by Unified Modeling Language (UML) access boundaries for prospective tenants, active tenants, and the caretaker, its Third Normal Form (3NF) MySQL InnoDB schema separates six core lease and payment tables from eight operational tables while preserving historical rental tariffs.
</p>

<p align="justify">
  On the Laravel 12 backend, ACID database transactions using <em>lockForUpdate()</em> pessimistic row locking paired with server-verified SHA-512 Midtrans Snap webhooks to eliminate double bookings and manual bank statement checks. Scheduled cron jobs guarded by <em>withoutOverlapping()</em> generated monthly invoices on the first day of each month due on the 10th and dispatched Fonnte WhatsApp and queued SMTP email notifications; unpaid balances crossing into the next month incurred one idempotent 5% flat fine under <em>lockForUpdate()</em>. Black-box testing across all 60 scenarios in the six functional modules passed without error.
</p>

<p align="justify">
  In field evaluations, the caretaker assigned the platform a 9.5/10 score once month-end book closing dropped from three to four working days to seconds with zero cash variance. Meanwhile, five active student tenants averaged 8.0/10 for remote self-service booking and Virtual Account checkout with downloadable A5 landscape PDF receipts. These results confirm that the system resolves daily administrative bottlenecks at Asri Boarding House.
</p>

### **ACKNOWLEDGMENT**

<p align="justify">
  The authors thank the Department of Information Systems, Faculty of Computer Science, Soegijapranata Catholic University, Semarang, for guiding and supporting this study. We are also grateful to the property owner and the caretaker of Asri Boarding House in Tembalang for sharing their daily ledgers and testing the web platform. Special thanks go to the active student tenants for their candid feedback during field trials.
</p>

### **REFERENCES**

<p align="justify">
  <sub>[1] A. Cornellya and H. Afriyadi, “Perancangan Sistem Informasi Pemesanan pada Kost Tya Berbasis Web Menggunakan Framework Laravel,” <em>PESHUM J. Pendidik., Sos. dan Hum.</em>, vol. 4, no. 6, pp. 10360–10369, 2025, doi: 10.56799/peshum.v4i6.11777.</sub><br>
  <sub>[2] C. Nizar, “Rancang Bangun Sistem Informasi Sewa Rumah Kost (E-Kost) Berbasis Website,” <em>J. Sist. Inf. dan Sains Teknol.</em>, vol. 3, no. 1, pp. 1–10, 2021, doi: 10.31326/sistek.v3i1.852.</sub><br>
  <sub>[3] E. J. Malaikosa and P. Mokola, “Sistem Informasi Monitoring Rumah Kos dan Pembayarannya Berbasis Web Menggunakan Metode Rapid Application Development,” <em>JSiI (Jurnal Sist. Informasi)</em>, vol. 11, no. 1, pp. 21–26, 2024, doi: 10.30656/jsii.v11i1.8222.</sub><br>
  <sub>[4] R. Sutisna and F. Aziz, “Perancangan Sistem Penyewaan Alat Event Berbasis Website Menggunakan Midtrans sebagai Integrasi Payment Gateway pada PT. Bangbewe Production,” <em>REMIK Ris. dan E-Jurnal Manaj. Inform. Komput.</em>, vol. 9, no. 1, pp. 317–325, 2025, doi: 10.33395/remik.v9i1.14498.</sub><br>
  <sub>[5] A. Syahputra, R. Wiranti, and W. Astita, “Peran Sistem Informasi Manajemen Organisasi Dalam Pengambilan Keputusan,” <em>J. Manaj. Sist. Inf.</em>, vol. 1, no. 1, pp. 26–31, 2022, doi: 10.35870/jmasif.v1i1.67.</sub><br>
  <sub>[6] I. A. Nurhasanah, M. Brilliant, K. Reni, and A. Mulyanto, “Analisis Perancangan E-Business B2C (Business to Consumer) Upaya Digitalisasi Pengembangan UMKM (Studi Kasus: Kabupaten Pesawaran, Indonesia),” <em>J. Nas. Pendidik. Tek. Inform. JANAPATI</em>, vol. 11, no. 3, pp. 236–248, 2022, doi: 10.23887/janapati.v11i3.49787.</sub><br>
  <sub>[7] A. R. Setiawan, M. Asfi, A. Sevtiana, S. Pranata, and W. E. Septian, “Design System pada Perancangan Antarmuka Perangkat Lunak Sistem Akses Digital,” <em>J. Teknol. Terpadu</em>, vol. 9, no. 1, pp. 56–64, 2023, doi: 10.54914/jtt.v9i1.619.</sub><br>
  <sub>[8] L. Rahmawati and Sumarsono, “Desain Pengembangan Website dengan Arsitektur Model View Controller pada Framework Laravel,” <em>J. Teknol. dan Sist. Inf. Bisnis</em>, vol. 6, no. 4, pp. 785–790, 2024, doi: 10.47233/jteksis.v6i4.1497.</sub><br>
  <sub>[9] D. F. M. Dina, “Normalisasi Database Rancangan Sistem Penyewaan Buku Berbayar,” <em>Comput. Insight J. Comput. Sci.</em>, vol. 4, no. 1, pp. 56–61, 2024, doi: 10.30651/comp_insight.v4i1.15814.</sub><br>
  <sub>[10] M. Nurhayati and R. Setiawan, “Implementasi Payment Gateway Midtrans Pada Aplikasi Toko Mas Berbasis Web,” <em>J. Algoritma</em>, vol. 21, no. 2, pp. 366–377, 2024, doi: 10.33364/algoritma/v.21-2.1686.</sub><br>
  <sub>[11] A. Wibowo, A. Fathimah, D. Waskito, and R. A. Aprilianto, “Cron Job Implementation for Automated Data Processing and Transfer in Cloud Infrastructure,” <em>Sainteknol J. Sains dan Teknol.</em>, vol. 23, no. 1, pp. 11–20, 2025, doi: 10.15294/sainteknol.v23i1.22649.</sub><br>
  <sub>[12] I. M. B. Waton, A. N. Weking, and B. Deta, “Penerapan API WhatsApp Fonnte Untuk Sistem Pengingat Jadwal Bimbingan Tugas Akhir Mahasiswa Berbasis Web,” <em>J. Tek. Mesin, Elektro dan Ilmu Komput.</em>, vol. 5, no. 2, pp. 229–241, 2025, doi: 10.55606/teknik.v5i2.7614.</sub><br>
  <sub>[13] M. A. Syahputra and R. A. Putri, “Sistem Informasi Monitoring Pembelajaran dengan Fitur Notifikasi Email Berbasis Web,” <em>Decode: J. Pendidik. Teknol. Inf.</em>, vol. 5, no. 2, pp. 505–515, 2025, doi: 10.51454/decode.v5i2.1206.</sub><br>
  <sub>[14] M. W. Mauludy and Fathahillah, “Pengembangan Sistem Informasi Pengarsipan File Menggunakan Metode R&amp;D,” <em>J. Informatics Manag. Inf. Technol.</em>, vol. 5, no. 2, pp. 118–125, 2025, doi: 10.47065/jimat.v5i2.484.</sub><br>
  <sub>[15] Sugiyono, <em>Metode Penelitian Kuantitatif, Kualitatif, dan R&amp;D</em>. Bandung, Indonesia: Alfabeta, 2022.</sub><br>
  <sub>[16] E. Rahmi, E. Yumami, and N. Hidayasari, “Analisis Metode Pengembangan Sistem Informasi Berbasis Website: Systematic Literature Review,” <em>REMIK Ris. dan E-Jurnal Manaj. Inform. Komput.</em>, vol. 7, no. 1, pp. 821–834, 2023, doi: 10.33395/remik.v7i1.12177.</sub><br>
  <sub>[17] Y. Adisa and M. I. P. Nasution, “Konsep Dan Peran Sistem Manajemen Basis Data Relasional Pada Sistem Informasi Manajemen,” <em>MASIP J. Manaj. Adm. Bisnis dan Publik Terap.</em>, vol. 1, no. 3, pp. 76–83, 2023, doi: 10.59061/masip.v1i3.314.</sub><br>
  <sub>[18] J. V. Dachi and J. Suhada, “Implementasi Basis Data Sederhana Menggunakan MySQL/PostgreSQL,” <em>Router J. Tek. Inform. dan Terap.</em>, vol. 3, no. 1, pp. 49–59, 2025, doi: 10.62951/router.v3i1.621.</sub><br>
  <sub>[19] R. C. Buwono, R. Kartadie, and M. K. Ramadhan, “Perancangan dan Implementasi Sistem Payment Gateway MIDTRANS untuk UMKM Batik Lurik,” <em>INFOTECH J. Inform. dan Teknol.</em>, vol. 5, no. 2, pp. 228–238, 2024, doi: 10.37373/infotech.v5i2.1334.</sub><br>
  <sub>[20] J. K. Aditya and A. T. Hidayat, “Sistem Informasi Manajemen Kos Berbasis Web Menggunakan Metode Blackbox: (Studi Kasus: Kos Putri Humba),” <em>JUSIM (Jurnal Sist. Inf. Musirawas)</em>, vol. 10, no. 2, pp. 229–241, 2025, doi: 10.32767/jusim.v10i2.2782.</sub>
</p>
