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
  Every new academic year brings a wave of out-of-town students to the Tembalang university district in Semarang, yet word-of-mouth marketing still forces applicants to check room vacancies in person [1]. Across conventional student housing, manual occupancy logs frequently cause double bookings whenever two prospective tenants request a unit simultaneously [2]. Asri Boarding House on Jalan Maera Sari No. 1 experiences this exact bottleneck across its 32 VIP, Deluxe, and Standard rooms because the caretaker records leases in a handwritten ledger while answering inquiries through personal messaging apps.
</p>

<p align="justify">
  Rent collection on the 10th of each month compounds the administrative workload at Asri Boarding House, since the caretaker must check unpaid accounts manually and message each tenant individually before cross-month arrears incur a 5% fine. Overlooked reminders let overdue balances accumulate across consecutive billing cycles [3]. Closing the monthly ledger then takes the caretaker three to four days of matching physical cash receipts and bank transfer screenshots against operational expense slips, often introducing arithmetic discrepancies. Integrating an automated payment gateway removes that manual verification bottleneck by recording digital settlements directly as they clear [4].
</p>

<p align="justify">
  A centralized Management Information System (MIS) eliminates fragmented manual bookkeeping by storing room inventory and tenancy contracts alongside daily cash records in a single database [5]. When exposed as a Business-to-Consumer (B2C) web portal, that shared database lets a property owner market vacant units directly to out-of-town students without paying commissions to third-party brokers [6]. Consistent design-system rules keep multi-step reservation forms legible through high-contrast Neo-Brutalism borders and status badges [7]. On the server, structuring application logic under Laravel's Model-View-Controller (MVC) pattern isolates transactional rules from Blade views [8], while normalizing MySQL InnoDB tables into Third Normal Form (3NF) prevents redundant entries and preserves historical lease tariffs [9].
</p>

<p align="justify">
  Earlier web-based boarding house portals largely digitized public room catalogs while still requiring tenants to upload bank transfer screenshots for manual verification, leaving booking concurrency and recurring rent collection unresolved. Pairing the Midtrans payment gateway with cryptographic SHA-512 webhook checks settles Virtual Account and QRIS payments without operator intervention [10]. For ongoing leases, scheduled server cron jobs issue rent invoices on the first day of each month with a 10th-of-the-month due date, flagging intra-month arrears for penalty-free reminders before charging one idempotent 5% flat fine if an unpaid balance crosses into the next month [11]. Each issued invoice or settled payment immediately triggers Fonnte WhatsApp notifications [12] and official SMTP email receipts [13].
</p>

<p align="justify">
  Based on these operational problems, this study sets three objectives. It aims to (1) design a web-based boarding house management information system architecture for Asri Boarding House, (2) build the platform in Laravel and MySQL with pessimistic row locking, Midtrans payment webhooks, cron-based billing automation, and WhatsApp and SMTP email notifications, and (3) evaluate functional reliability and user adoption through black-box testing and field interviews with the caretaker and active student tenants.
</p>

### **II. METHOD**

<p align="justify">
  Engineering work centered on a single 32-room case study at Asri Boarding House in Tembalang, Semarang, applying software engineering Research and Development (R&amp;D) to replace handwritten bookkeeping with a verified web application [14]. Face-to-face interviews with the caretaker and five active student tenants supplied primary data during both requirement elicitation and post-deployment evaluation [15]. Audio-recorded sessions produced verbatim transcripts that anchored requirement analysis. Supporting secondary data comprised internal handwritten cash ledgers, bank transfer receipts, operational expense slips, unit tariff schedules, official API documentation, and prior studies.
</p>

<p align="justify">
  Because room tariffs, reservation rules, 10th-of-the-month rent deadlines, and cross-month penalty rates at Asri Boarding House remained fixed throughout fieldwork, software construction followed the sequential Waterfall lifecycle depicted in Figure 1. Stable business specifications eliminated requirement churn during development. Engineering progressed sequentially across requirement gathering and analysis, system design, code implementation, integration and testing, verification, and production operation and maintenance, with each stage passing review before the next began [16].
</p>

<div align="center">
  <img src="images/metode_sdlc_waterfall.png" alt="Waterfall System Development Model" width="95%">
  <br>
  <sub><strong>Figure 1.</strong> Sequential stages of the Waterfall software development model.</sub>
</div>

<p align="justify">
  System design mapped role permissions for prospective tenants, active tenants, and the caretaker (administrator) through Unified Modeling Language (UML) diagrams while normalizing the MySQL InnoDB database into a Third Normal Form (3NF) Entity Relationship Diagram (ERD) [17]. Within the Laravel 11 service layer, ACID database transactions applied <em>lockForUpdate()</em> pessimistic row locking so simultaneous checkout requests could not reserve the same room [18]. Cashless checkout requested 24-hour payment tokens from Midtrans Snap, whereas dedicated Laravel API controllers authenticated incoming HTTP webhooks via <em>hash_equals()</em> SHA-512 signature checks alongside scheduled cron jobs for monthly invoicing, cross-month late-fee checks, Fonnte WhatsApp alerts, and queued SMTP emails [19]. Functional verification executed 60 black-box test scenarios covering authentication, the public catalog, five-step booking, the tenant portal, administrator operations, and background schedulers [20]. After production deployment, the caretaker and five active student tenants scored the live platform in semi-structured 10-point interviews.
</p>

### **III. RESULTS AND DISCUSSION**

#### **A. RESULT**

<p align="justify">
  Middleware guards segregate routing by user role: prospective tenants consult the caretaker via live chat and submit room reservations, active tenants pay monthly bills or file photo-attached maintenance complaints, and the caretaker controls room inventory alongside daily cash ledgers through the administrator account. Core lease and payment records reside in six Third Normal Form (3NF) MySQL InnoDB tables (Figure 2). Linking <em>users</em>, <em>kamar</em>, <em>reservasi</em>, <em>tagihan</em>, and <em>pembayaran</em> through <em>penyewa</em> preserves an immutable snapshot of the agreed monthly tariff, check-in date, lease expiry date, and emergency guardian phone number so subsequent room rate updates never alter running contracts. Eight supporting tables separately store maintenance complaints (<em>keluhan</em>), operational expenses (<em>pengeluaran</em>), dispatch logs (<em>log_notifikasi</em>), guest live chat (<em>guest_chat_threads</em> and <em>chat_messages</em>), tenant reviews (<em>customer_reviews</em>), house rules (<em>peraturan</em>), and FAQs (<em>faqs</em>).
</p>

<div align="center">
  <img src="images/gambar_4_2_a_erd_modul_inti_en.png" alt="Core Residency and Financial 3NF Entity Relationship Diagram" width="95%">
  <br>
  <sub><strong>Figure 2.</strong> Core residency and financial 3NF Entity Relationship Diagram.</sub>
</div>

<p align="justify">
  When an applicant selects a vacant room and uploads a 16-digit National Identity Number (NIK) card (Figure 3), the reservation service wraps the submission inside an ACID database transaction. Calling <em>lockForUpdate()</em> on the target room row alongside date-overlap queries blocks simultaneous requests for the same unit. Once transfer completes, Midtrans posts an HTTP notification to the Laravel webhook controller, which verifies the SHA-512 signature via <em>hash_equals()</em> and validates the gross amount before marking the reservation paid (<em>dp</em> or <em>lunas</em>) to lock the unit and dispatch WhatsApp and SMTP email receipts. Account activation into an official tenant occurs only after the caretaker inspects the physical ID card upon arrival and hands over the room key. During active leases, <em>withoutOverlapping()</em> cron jobs issue invoices on the first day of each month (00:05 WIB) due on the 10th, sending penalty-free overdue reminders past that date before charging one idempotent 5% cross-month fine guarded by <em>nominal_denda == 0</em> under <em>lockForUpdate()</em>.
</p>

<div align="center">
  <img src="images/gambar_4_6_flowchart_sistem_en.png" alt="Room Reservation Submission and Tenant Placement Flowchart" width="95%">
  <br>
  <sub><strong>Figure 3.</strong> Room reservation submission and tenant placement flowchart.</sub>
</div>

<p align="justify">
  Across 36 responsive Neo-Brutalism interfaces, prospective students inspect all 32 VIP, Deluxe, and Standard rooms without traveling to Tembalang in person. Catalog filters narrow available units by floor, room tier, facilities, and monthly tariff. Within the five-step reservation workspace (Figure 4a), applicants submit room and identity details before confirming unit readiness with the caretaker over live chat; once verified, they choose either a 30% down payment or 100% full settlement prior to physical check-in activation. Clicking the checkout trigger opens the embedded Midtrans Snap window (Figure 4b), which issues a 24-hour Virtual Account number or QRIS code.
</p>

<div align="center">
  <img src="images/gambar_4_21_pembayaran_5_tahap_reservasi_en.png" alt="Five-Step Reservation Workspace" width="95%">
  <br>
  <img src="images/gambar_4_22_payment_gateway_midtrans.png" alt="Midtrans Snap Virtual Account Payment Window" width="75%">
  <br>
  <sub><strong>Figure 4.</strong> Online booking interface: (a) five-step reservation workspace and (b) Midtrans Snap Virtual Account payment window.</sub>
</div>

<p align="justify">
  Operational tracking for the caretaker consolidates onto the administrator dashboard (Figure 5a), where real-time summary cards report room occupancy, monthly revenue, operational expenses, net profit, unpaid invoices, and incoming bookings alongside a 12-month cash-flow chart and a room-status donut graph. The financial report module (Figure 5b) automatically reconciles settled Midtrans and cash inflows against recorded utility and maintenance expenses. Filtered monthly ledgers export directly to printable PDF or Excel spreadsheets. On the resident portal, active tenants review their billing history and download an official A5 landscape PDF receipt stamped <em>PAID</em> with the verified Midtrans transaction ID.
</p>

<div align="center">
  <img src="images/gambar_4_26_dashboard_admin_en.png" alt="Operational Summary Dashboard" width="95%">
  <br>
  <img src="images/gambar_4_33_manajemen_laporan_pemasukan_en.png" alt="Monthly Billing and Financial Report Module" width="95%">
  <br>
  <sub><strong>Figure 5.</strong> Administrator portal: (a) operational summary dashboard and (b) monthly billing and financial report module.</sub>
</div>

<p align="justify">
  All 60 black-box test scenarios across the six functional modules passed without error. Room tier filters, 16-digit NIK validation, post-checkout room quarantine locks, automated A5 landscape PDF receipts, and financial ledger exports operated accurately throughout verification. In post-deployment field evaluations using recorded 10-point semi-structured interviews, the caretaker assigned a score of 9.5/10, whereas five active student tenants recorded a mean score of 8.0/10 with individual ratings spanning 7.0 to 9.0.
</p>

#### **B. DISCUSSION**

<p align="justify">
  Month-end closing at Asri Boarding House dropped from three to four days of matching chat screenshots and paper slips to seconds of PDF or Excel export once SHA-512 payment webhooks and row-level database locks replaced manual bookkeeping, bringing cash discrepancies to zero. Automated billing schedules also aligned rent collection with student allowance cycles. Granting a penalty-free overdue window past the 10th due date accommodated delayed remittances from parents, whereas charging a single idempotent 5% fine upon month rollover deterred multi-month arrears without compounding daily penalties. Whenever a lease ended during trials, the post-checkout quarantine state kept newly vacated rooms hidden from public booking until the caretaker finished physical cleaning and inspection.
</p>

<p align="justify">
  During field interviews, out-of-town students reported that the high-contrast Neo-Brutalism catalog allowed them to compare room facilities and reserve units from their hometowns without traveling to Semarang. Settling monthly invoices via Virtual Account on Android and iPhone browsers ended late-night trips to ATM machines. After a transaction cleared, tenants forwarded the stamped A5 landscape PDF receipt directly to their parents as verifiable proof of rent payment instead of keeping paper slips. Respondents also proposed five practical refinements for future releases: sending a WhatsApp reminder with a direct payment link three days before the 10th due date, adding a brief visual onboarding guide, building a dedicated mobile application, tuning server capacity for first-of-the-month billing traffic, and introducing digital lease contracts.
</p>

<p align="justify">
  Published web-based boarding house systems digitize room catalogs and basic booking forms [1], [2] or log monthly rent manually [3], [20], yet still require tenants to upload bank transfer screenshots without database concurrency locks. Under simultaneous traffic, unguarded room status columns remain vulnerable to duplicate reservations. Standard e-commerce Midtrans integrations similarly conclude once a single retail cart settles [10], [19], whereas boarding house administration covers room reservation, recurring monthly invoicing, cross-month late-fee enforcement, and post-checkout room turnover. Executing <em>lockForUpdate()</em> inside ACID transactions alongside post-checkout quarantine closes that concurrency gap across all 32 units, while connecting <em>hash_equals()</em> SHA-512 webhook verification and <em>withoutOverlapping()</em> cron schedulers to Fonnte WhatsApp alerts and queued SMTP emails automates the full multi-month tenancy lifecycle.
</p>

### **IV. CONCLUSION**

<p align="justify">
  The web architecture built for Asri Boarding House replaces handwritten occupancy ledgers across all 32 VIP, Deluxe, and Standard rooms. Guided by Unified Modeling Language (UML) access boundaries for prospective tenants, active tenants, and the caretaker, its Third Normal Form (3NF) MySQL InnoDB schema separates six core lease and payment tables from eight operational tables while preserving historical rental tariffs.
</p>

<p align="justify">
  On the Laravel 11 backend, ACID database transactions using <em>lockForUpdate()</em> pessimistic row locking paired with server-verified SHA-512 Midtrans Snap webhooks to eliminate double bookings and manual bank statement checks. Scheduled cron jobs guarded by <em>withoutOverlapping()</em> generated monthly invoices on the first day of each month due on the 10th and dispatched Fonnte WhatsApp and queued SMTP email notifications; unpaid balances crossing into the next month incurred one idempotent 5% flat fine under <em>lockForUpdate()</em>. Black-box testing across all 60 scenarios in the six functional modules passed without error.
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
