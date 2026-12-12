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
  <sup>1</sup>22n40014@student.unika.ac.id, <sup>2</sup>andre.kurniawan@unika.ac.id, <sup>3</sup>erdhi@unika.ac.id
</p>

</div>

<p align="justify">
  <strong>Abstract</strong>
</p>

<p align="justify">
  Managing 32 boarding house rooms using only handwritten notebooks and text messages often proved troublesome at Asri Boarding House in Tembalang. Because there was no centralized record-keeping system, room booking schedules frequently overlapped, monthly invoices were sometimes forgotten, and verifying transfer receipts could take days. In this research, we made a web-based boarding house management system. We implemented the Waterfall process using Laravel and MySQL. Users are able to make room reservations which are then locked to prevent other users from making duplicate reservations. Payments are processed using Midtrans and users are notified via WhatsApp and email to make the payment. After testing 60 functional test scenarios, all features operated smoothly, and the monthly closing process which previously took 3–4 days now takes only a few seconds. The boarding house manager rated the system 9.5 out of 10, while five student residents gave an average rating of 8.0, noting that booking rooms from out of town and paying via Virtual Account had become much easier.
</p>

<p align="justify">
  <strong><em>Keywords:</em></strong> Asri Boarding House, boarding house management system, Laravel, Midtrans, Waterfall.
</p>

### **I. INTRODUCTION**

<p align="justify">
  Every new academic year, the Tembalang area in Semarang is always bustling with out-of-town students looking for boarding houses. The problem is that the old way of promoting boarding houses still requires prospective residents to come directly to the location just to ask about available rooms and prices, even though a booking website could help bridge that distance from the very beginning [1]. The same issue occurs at Asri Boarding House, which has 32 rooms in VIP, Deluxe, and Standard categories but still maintains its records in a handwritten ledger. If two people want to book same room at almost same time, slow manual record that is late to be updated often makes booking become double [2]. Collecting rent on the 10th of each month creates a lot of work for the keeper. They have to send messages to each tenant individually to let them know when to pay, and sometimes tenants get missed [3]. Automatic scheduling of rent payments would greatly reduce the keeper’s workload and ensure tenants pay on time.
</p>

<p align="justify">
  At the end of the month there is a lot of money to count. On top of that it makes the keeper dizzy to look at all the photos of transfer receipts they have to collect and enter one by one for 3 to 4 days! Using a payment gateway to accept non-cash payments would eliminate the need to do this time consuming recap completely [4]. With all the information about the boarding house, tenants and money transactions in one place management would be able to easily analyze and make decisions [5]. Tenants could also be given the opportunity to view and book available rooms on the boarding house website, similar to B2C e-commerce sites [6].
</p>

<p align="justify">
  Having many features doesn’t automatically mean a website is easy to use. That’s why the layout of this page uses big, bold text and different colors to draw users’ attention to the buttons and room availability [7]. From there users can make a reservation, we used Laravel framework so that display matters, system flow, and data do not get mixed up while already having basic security [8]. In normalization process, up to the third stage, data is cleaned to remove duplicate records and transactions [9].
</p>

<p align="justify">
  Connecting the app to Midtrans allows users to pay via Virtual Account, eliminating the need for boarding house kids to take pictures of bank transfer receipts and send to the keeper [10]. The keeper no longer has to keep track of when each boarder’s payment is due, because a program on the backend of the app automatically creates and sends overdue notices [11]. Since students are more likely to see and read messages on WhatsApp, that’s the method used to send payment reminders [12]. A copy of each bill is emailed to the boarder to provide additional proof [13].
</p>

<p align="justify">
  Many articles have been written on boarding house apps and online payments. Few, if any, have incorporated features like automatic room locking, fair fine rules and two way communication all together in a single case study. Therefore the objective of this study is to develop, create and implement a boarding house management system with payment gateway at Asri Boarding House to replace the existing system. With this new system the keeper and residents of the boarding house will no longer have to keep records of 32 rooms and close the cash book.
</p>

### **II. METHOD**

<p align="justify">
  This study employs a Research and Development of R&amp;D products on location at Asri Boarding House, Jalan Maera Sari Number 1, Tembalang, Semarang [14]. To identify the actual problems on-site, main data was searched through face-to-face interview chats that were recorded together with senior keeper and five students who live there [15]. Additional data was taken from handwritten cash books, price list of 32 rooms, boarding house shopping receipts, and technical guides from Laravel, Midtrans, and Fonnte.
</p>

<p align="justify">
  The application development process followed the Waterfall methodology from start to finish, since the rental rules including the 10th as the due date and the penalty policy had been fixed from the beginning [16]. As can be seen in Figure 1, work started from collecting needs, continued to design, making program code, integration test, suitability check, until usage and maintenance stage. One step is completed before moving on to the next to ensure nothing is omitted.
</p>

<div align="center">
  <img src="images/metode_sdlc_waterfall.png" alt="WATERFALL SYSTEM DEVELOPMENT MODEL" width="95%">
  <br>
  <sub><strong>Figure 1. WATERFALL SYSTEM DEVELOPMENT MODEL</strong></sub>
</div>

<p align="justify">
  We use a relational database to safely and securely store all of the data associated with our application [17]. Of the available options MySQL best met our needs [18]. Using MySQL allows us to lock individual records in a table while they are being edited. This means that two users can’t edit the same record at the same time. Prior to using MySQL in production we tested the Midtrans payment gateway in ‘sandbox’ mode to ensure successful payment processing [19]. All schedules for generating monthly invoices, sending Fonnte WhatsApp reminders, and sending emails are set to run automatically via the server’s task scheduler.
</p>

<p align="justify">
  Before actual deployment at the boarding house, all menus were tested from the user’s perspective through 60 black-box testing scenarios divided into six groups, ranging from the login page to automated features [20]. After all technical tests were completed, the app was tested directly by the boarding house manager and five residents under supervision, followed by informal interviews. From there, the researchers asked for their opinions on the interface, the ease of payment via Virtual Account, the usefulness of PDF receipts, and requested a satisfaction rating on a scale of 1 to 10.
</p>

### **III. RESULTS AND DISCUSSION**

#### **A. RESULT**

<p align="justify">
  The main database structure shown in Figure 2 contains various tables relating to accounts, 32 rooms, tenant contracts, orders, invoices and payments. The resident contract table saves the initial rent price of each room. Should the rent price for a room increase, the old resident’s rent price would not be increased to reflect the change. Work flow is in Figure 3, starting from prospective tenants checking empty rooms, filling in 16-digit NIK and parent’s number, paying down payment, until checking physical files when coming to boarding house. If two people attempt to book the same room together the data lock and schedule check-in system will not allow the second person to book that room.
</p>

<div align="center">
  <img src="images/gambar_4_2_a_erd_modul_inti_en.png" alt="CORE RESIDENCY AND FINANCIAL ENTITY RELATIONSHIP DIAGRAM" width="95%">
  <br>
  <sub><strong>Figure 2. CORE RESIDENCY AND FINANCIAL ENTITY RELATIONSHIP DIAGRAM</strong></sub>
</div>

<div align="center">
  <img src="images/gambar_4_6_flowchart_sistem_en.png" alt="ROOM RESERVATION AND TRANSACTION PLACEMENT FLOWCHART" width="95%">
  <br>
  <sub><strong>Figure 3. ROOM RESERVATION AND TRANSACTION PLACEMENT FLOWCHART</strong></sub>
</div>

<p align="justify">
  The home page uses large, bold text to display the cost to rent each of the 32 rooms on the property. Potential tenants can use the website to calculate the total cost of renting and to communicate with the owner via the guest chat function. Using Figure 4 as an example, potential tenants complete 5 steps to make a reservation and pay a 30% down payment or the full amount using Midtrans Virtual Account. Upon receipt of the payment the system automatically locks the room, posts the reservation to WhatsApp and emails an A5 sized receipt to the tenant.
</p>

<div align="center">
  <img src="images/gambar_4_21_pembayaran_5_tahap_reservasi_en.png" alt="FIVE STEP RESERVATION" width="95%">
  <br>
  <img src="images/gambar_4_22_payment_gateway_midtrans.png" alt="MIDTRANS VIRTUAL ACCOUNT" width="75%">
  <br>
  <sub><strong>Figure 4. BOOKING WORKFLOW: (a) FIVE STEP RESERVATION (b) MIDTRANS VIRTUAL ACCOUNT</strong></sub>
</div>

<p align="justify">
  For keeper’s daily work, Figure 5 shows admin page with dark theme that immediately displays number of filled rooms, routine shopping records, until net profit report that can be downloaded to PDF or Excel. Behind screen, cron job automatically makes bills every 1st at 00:05 WIB, gives leeway past 10th, and only gives fixed 5% fine once if not paid until month changes. Out of 60 black-box testing scenarios, all passed 100% with no transaction errors. When tested directly with users, the dorm manager gave a satisfaction rating of 9.5 out of 10, and five student residents gave an average rating of 8.0 out of 10.
</p>

<div align="center">
  <img src="images/gambar_4_26_dashboard_admin_en.png" alt="LIVE EXECUTIVE DASHBOARD" width="95%">
  <br>
  <img src="images/gambar_4_33_manajemen_laporan_pemasukan_en.png" alt="FINANCIAL RECONCILIATION AND EXPORT MODULE" width="95%">
  <br>
  <sub><strong>Figure 5. ADMINISTRATOR PORTAL: (a) LIVE EXECUTIVE DASHBOARD; (b) FINANCIAL RECONCILIATION AND EXPORT MODULE</strong></sub>
</div>

#### **B. DISCUSSION**

<p align="justify">
  The most noticeable change at Asri Boarding House is clearly in the speed of preparing end-of-month reports. The boarding house manager, who had been using a notebook for 20 years, said it usually took three to four days to collect receipts from the drawer and calculate them with a calculator, but now it’s just a matter of clicking, and the report is generated instantly in a matter of seconds with no cash discrepancies. The room locking system and the quarantine rules for rooms after a resident moves out have also been very helpful in practice. Rooms that have just become vacant are kept locked with a red lock until they’re fully cleaned, so potential tenants won’t show up and be surprised to find the room still dirty.
</p>

<p align="justify">
  From user side, big letters and dark mode on admin page make senior keeper’s eyes not get tired quickly when looking at laptop for long time, that is why he immediately got score of 9.5. Of the five student residents, the best liked change was no longer having to take a picture of their money transfer receipt to show proof of payment. One resident shared a story of being accused of not paying rent at his previous boarding house. According to him, the boarding house owner just forgot to write it down in the book, so the resident got a bad reputation. Now everything gets entered into the system and an A5 sized receipt gets emailed to the resident to give to their parents to show them the money transfer.
</p>

<p align="justify">
  Not all scores were the same. They ranged from 7.0 to 9.0 with an average of 8.0. The highest scores were given by residents who previously had to travel to other locations to use an ATM to send photos of themselves to send money to family members. The lowest score was given by a resident who wanted more payment options. Tenants were also found to appreciate a room rate book that used bold, large font to post room rates. With this tenants did not have to ask the keeper to explain rates one by one.
</p>

<p align="justify">
  Although the main aspects of the system work well, there are some suggestions from boarding house residents to make it even better. Two residents in particular requested additional methods of payment other than BCA Virtual Accounts. Since not all students have BCA accounts they hope QRIS or other digital wallets will be added. Other suggestions include adding a WhatsApp reminder H-3 prior to the 10th to notify residents to make their payment, as well as including a link to the payment site within the WhatsApp message. Finally, one resident suggested including a very simple how to guide to assist users the first time they log on to the system.
</p>

### **IV. CONCLUSION**

<p align="justify">
  A management information system for boarding houses with payment gateway has been completed and is currently in use to manage 32 rooms at Asri Boarding House Tembalang. Prior to this system residents’ details were manually entered into a large ledger. With this new system using Laravel and MySQL database, users can lock and unlock rooms, make payments via Midtrans and have bills generated and emailed to residents using a cron job. Users are also notified via WhatsApp and email of new events.
</p>

<p align="justify">
  In the 60 black box tests 100% of the expected functionality was achieved and implemented. In the real world users took just a few seconds to complete the end of month process as compared to the several days it took previously. The keeper of the boarding house gave a 9.5 out of 10 satisfaction rating for the system. On average the 5 residents gave a 8 out of 10 satisfaction rating.
</p>

<p align="justify">
  Some suggested improvements to the system include integrating QRIS and other digital wallets to enable users to make payments, and adding a WhatsApp H-3 reminder to make a payment with a link to the payment site. Initially when the user first installs the app on their phone there should be a short tutorial to explain how to use the app to book a room. Long term the app should be expanded to include other features to automate the boarding house process even further.
</p>

### **ACKNOWLEDGMENT**

<p align="justify">
  I would like to thank the Information Systems Study Program, Faculty of Computer Science, Soegijapranata Catholic University for providing the means to conduct this research. Thank you also to my supervisors for all their assistance from creating the initial design to conducting the final tests. Last but not least, thank you to the management, keepers and students of Asri Boarding House Tembalang for giving your time to be interviewed and for testing the app.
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
