## 01. Pengertian OSI Model

OSI (Open Systems Interconnection) Model merupakan model referensi yang membagi fungsi komunikasi jaringan menjadi **7 layer (lapisan)**. Setiap layer memiliki fungsi dan tanggung jawab masing-masing, tetapi semuanya bekerja sama agar data dapat dikirim dari satu perangkat ke perangkat lainnya.

OSI Model membantu kita memahami bagaimana komunikasi jaringan berlangsung, mulai dari proses pengiriman sinyal melalui media jaringan hingga layanan jaringan yang digunakan oleh aplikasi.

Dalam praktiknya, protokol jaringan modern tida selalu menggunakan atau mengikuti OSI Model. Tetapi, OSI Model tetap berguna sebagai kerangka untuk mempelajari jaringan dan melakuakn troubleshooting.

## 02. Tujuh Layer OSI Model

| Nomor | Layer        | Fungsi utama                                                         | Contoh                                                                                                 |
| ----- | ------------ | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 7     | Application  | Menyediakan layanan jaringan yang digunakan aplikasi                 | HTTP, HTTPS, DNS, FTP, SMTP, SSH, DHCP                                                                 |
| 6     | Presentation | Mengatur representasi/format data, enkripsi, dan kompresi            | Encoding, encryption, compression                                                                      |
| 5     | Session      | Mengelola sesi komunikasi antara aplikasi                            | Session establishment (Memulai sesi), maintenance (Mempertahankan Sesi), termination (Mengakhiri Sesi) |
| 4     | Transport    | Komunikasi end-to-end, port, segmentasi, dan pengiriman data         | TCP, UDP                                                                                               |
| 3     | Network      | Pengalamatan logis dan routing paket antarjaringan                   | IPv4, IPv6, ICMP, router                                                                               |
| 2     | Data Link    | Pengiriman frame dalam satu jaringan/link dan penggunaan MAC Address | Ethernet, MAC Address, switch, VLAN                                                                    |
| 1     | Physical     | Mengirimkan bit melalui media fisik atau nirkabel                    | Kabel UTP, fiber optic, radio, konektor                                                                |

### Layer 7 - Application

Application layer menyediakan jaringan yang dapat digunakan oleh aplikasi. Layer ini digunakan menjadi tempat protocol jaringan yang mendukung aktivitas seperti membuka website, mengirim pesan atau email, melakukan transfer file, dan menerjemahkan nama domain atau DNS (Domain Name System).

Contoh Protocol:

- **HTTP/HTTPS** — komunikasi web.
- **DNS** — menerjemahkan nama domain menjadi IP Address.
- **FTP** — transfer file.
- **SMTP** — pengiriman email.
- **SSH** — akses remote yang aman.
- **DHCP** — membantu perangkat memperoleh konfigurasi IP secara otomatis.

  **Hal yang perlu dipahami:** Application Layer bukan berarti tampilan antarmuka aplikasi (GUI) itu sendiri. Fokusnya adalah layanan dan protokol jaringan yang digunakan aplikasi untuk berkomunikasi.

### Layer 6 - Presentation

Presentation Layer bertanggung jawab terhadap bagaimana data direpresentasikan agar sistem yang berkomunikasi dapat memahami format data tersebut.

Fungsi utama dari presentation:

- **Translation/formatting:** menyesuaikan representasi atau format data.
- **Encryption/decryption:** mengenkripsi dan mendekripsi data.
- **Compression/decompression:** mengompresi dan mengembalikan data ke bentuk semula.

Contohnya adalah proses encoding karakter, kompresi data, serta proses enkripsi yang secara konseptual dapat dikaitkan dengan layer ini.

**Catatan:** TLS sering dijelaskan sebagai contoh fungsi yang berkaitan dengan Presentation Layer karena menyediakan enkripsi. Namun, pada implementasi jaringan modern, TLS tidak selalu dipetakan secara literal hanya ke satu layer OSI.

### Layer 5 - Session

Session layer digunakan untuk mengelola sesi komunikasi antara aplikasi atau sistem. Sesi ini merupakan hubungan komunikasi yang berlangsung selama periode tertentu.

Fungsi utamanya:

- Membentuk atau memulai sesi komunikasi.
- Menjaga dan mengelola sesi selama komunikasi berlangsung.
- Mengakhiri sesi ketika komunikasi selesai.
- Mendukung sinkronisasi komunikasi pada konteks tertentu.

Contoh sederhananya adalah pengelolaan sesi komunikasi antara dua aplikasi selama pertukaran data.

**Catatan:** Pada jaringan modern, fungsi Session Layer sering ditangani oleh protokol atau aplikasi di layer lain. Karena itu, tidak selalu terlihat sebagai protokol tersendiri ketika melakukan analisis paket.

### Layer 4 - Transport

Tranport Layer bertanggung jawab terhadap aplikasi **end-to-end** antara aplikasi yang sedang berjalan pada perangkat sumber dan tujuan. Layer ini menggunakan nomor port untuk mengidentifikasi layanan atau aplikasi yang berkomunikasi.

Fungsi utamanya:

- Mengatur komunikasi antarproses menggunakan **Source Port** dan **Destination Port**.
- Melakukan segmentasi data pada TCP.
- Mengelola pengiriman data dari sumber ke tujuan.
- Menyediakan mekanisme reliabilitas dan flow control pada TCP.

Dua protokol utama pada layer ini adalah:

**TCP (Transmission Control Protocol)**

- Connection-oriented: koneksi dibentuk sebelum pertukaran data.
- Menggunakan three-way handshake: `SYN → SYN, ACK → ACK`.
- Memiliki Sequence Number dan Acknowledgment Number.
- Menyediakan acknowledgment, retransmission, pengurutan data, dan flow control.
- Umumnya digunakan ketika pengiriman data yang andal dibutuhkan.

**UDP (User Datagram Protocol)**

- Connectionless: tidak membentuk koneksi seperti TCP.
- Tidak menyediakan mekanisme bawaan seperti acknowledgment dan retransmission TCP untuk menjamin pengiriman.
- Memiliki overhead yang lebih kecil dibandingkan TCP.
- Umumnya digunakan ketika latensi rendah atau mekanisme reliabilitas ditangani oleh aplikasi.

Contoh port yang sering ditemukan:

- FTP: TCP 20/21
- SSH: TCP 22
- SMTP: TCP 25
- DNS: umumnya UDP 53, tetapi dapat menggunakan TCP 53
- DHCP: UDP 67/68
- HTTP: TCP 80
- POP3: TCP 110
- IMAP: TCP 143
- HTTPS: umumnya TCP 443
- SMB: TCP 445
- RDP: TCP/UDP 3389

**PDU (Protocol Data Unit):**

- TCP: Segment
- UDP: Datagram

### Layer 3 - Network

Network Layer digunakan untuk bertanggung jawab terhadap pengalamatan pengiriman paket antar jaringan. Layer ini memungkinkan perangkat jaringan yang berbeda untuk saling berkomunikasi.

Fungsi utamanya:

- Menggunakan IP Address sebagai alamat logis.
- Menentukan jalur atau rute paket menuju jaringan tujuan.
- Meneruskan paket antarjaringan melalui router.
- Mendukung proses routing dan forwarding.

Contoh:

- IPv4 dan IPv6 digunakan untuk pengalamatan IP.
- ICMP digunakan untuk pesan kontrol dan diagnostik jaringan.
- Router meneruskan paket berdasarkan informasi IP tujuan dan tabel routing.

**Hal yang perlu dipahami:** Ketika perangkat mengirim data ke jaringan lain, frame pada jaringan lokal akan dikirim menuju MAC Address gateway. Namun, Destination IP pada paket tetap mengarah ke IP perangkat tujuan akhir (kecuali ada mekanisme seperti NAT atau perubahan lain).

### Layer 2 - Data Link

Data Link Layer bertanggung jawab untuk pengiriman data dalam satu jaring local. Data pada layer ini dibungkus menjadi **frame**.

Fungsi utamanya:

- Menggunakan MAC Address untuk komunikasi pada link lokal.
- Membungkus paket Network Layer menjadi frame.
- Mengatur akses ke media jaringan.
- Melakukan deteksi kesalahan pada frame, misalnya melalui FCS/CRC pada Ethernet.

Perangkat dan konsep yang berkaitan:

- **Switch:** meneruskan frame berdasarkan MAC Address.
- **MAC Address:** alamat yang digunakan pada komunikasi Data Link.
- **VLAN:** membagi jaringan Layer 2 menjadi beberapa segmen logis.
- **Ethernet:** teknologi jaringan kabel yang umum digunakan pada Data Link Layer.

**Catatan penting:** Deteksi kesalahan pada Data Link Layer tidak berarti semua protokol Layer 2 menjamin pengiriman ulang data. Mekanisme reliabilitas bergantung pada teknologi/protokol yang digunakan.

### Layer 1 - Physical

Physical Layer bertanggung jawab terhadap pengiriman bit (`0` dan `1`) melalui media transmisi fisik atau nirkabel.

Fungsi utamanya:

- Mengirimkan bit melalui media transmisi.
- Menentukan karakteristik sinyal dan media.
- Berkaitan dengan konektor, kabel, frekuensi, dan karakteristik fisik transmisi.

Contoh:

- Kabel UTP.
- Fiber optic.
- Gelombang radio pada jaringan nirkabel.
- Konektor dan karakteristik sinyal fisik.

**Hal yang perlu dipahami:** Physical Layer tidak memproses IP Address atau MAC Address. Fokusnya adalah bagaimana bit dikirimkan melalui media.

## 3. Data Unit (PDU) pada OSI

Ketika data bergerak dari layer atas ke layer bawah pada perangkat pengirim, setiap layer dapat menambahkan informasi kontrol (header, dan pada kondisi tertentu trailer). Proses ini disebut **encapsulation**.

| Layer                              | Nama PDU                       |
| ---------------------------------- | ------------------------------ |
| Application, Presentation, Session | Data                           |
| Transport                          | Segment (TCP) / Datagram (UDP) |
| Network                            | Packet                         |
| Data Link                          | Frame                          |
| Physical                           | Bits                           |

Gambaran sederhana proses encapsulation:

```text
Application / Presentation / Session
                 |
                Data
                 v
             Transport
          TCP Segment / UDP Datagram
                 |
                 v
              Network
               Packet
                 |
                 v
             Data Link
               Frame
                 |
                 v
              Physical
                Bits
```

Pada perangkat penerima, prosesnya berjalan secara terbalik dan disebut **decapsulation**: informasi kontrol pada setiap layer diproses dan dilepas sesuai kebutuhan hingga data diteruskan ke aplikasi tujuan.

## 4. Contoh Proses Komunikasi: Membuka Website HTTPS

Misalnya komputer membuka `https://example.com`. Komunikasi ini dapat dipahami menggunakan OSI Model sebagai berikut:

1. **Application:** Browser menggunakan layanan web melalui HTTP, dan DNS dapat digunakan untuk mencari IP Address domain.
2. **Presentation:** Data memiliki format/representasi tertentu dan komunikasi HTTPS menggunakan enkripsi TLS. Ini adalah pemetaan konseptual fungsi Presentation Layer.
3. **Session:** Sesi komunikasi dikelola selama pertukaran data. Dalam implementasi modern, fungsi ini dapat tersebar pada protokol dan aplikasi.
4. **Transport:** TCP menggunakan port tujuan 443 pada HTTPS berbasis TCP. Koneksi TCP dibentuk melalui three-way handshake sebelum data dikirim.
5. **Network:** Paket IP dikirim menuju IP Address server. Router meneruskan paket berdasarkan Destination IP dan tabel routing.
6. **Data Link:** Pada setiap link lokal, paket dibungkus menjadi frame. Jika server berada di jaringan lain, frame pertama dikirim menuju MAC Address gateway.
7. **Physical:** Bit dikirim melalui kabel, fiber optic, atau media nirkabel.

**Catatan:** HTTPS tidak selalu menggunakan TCP. HTTP/3 menggunakan QUIC yang berjalan di atas UDP. Contoh di atas menjelaskan HTTPS berbasis TCP yang umum digunakan pada HTTP/1.1 dan HTTP/2.

## 5. Menggunakan OSI Model untuk Troubleshooting

OSI Model dapat membantu menentukan bagian jaringan yang perlu diperiksa ketika terjadi masalah. Salah satu pendekatan troubleshooting adalah memeriksa dari layer bawah ke atas (_bottom-up_).

| Gejala                                            | Layer yang perlu diperiksa | Contoh pemeriksaan                          |
| ------------------------------------------------- | -------------------------- | ------------------------------------------- |
| Tidak ada koneksi fisik                           | Physical (L1)              | Kabel, konektor, lampu link, Wi-Fi          |
| Terhubung ke switch tetapi komunikasi lokal gagal | Data Link (L2)             | VLAN, switch port, MAC learning             |
| IP tidak dapat menjangkau jaringan tujuan         | Network (L3)               | IP Address, subnet mask, gateway, routing   |
| Koneksi ke layanan/port gagal                     | Transport (L4)             | TCP handshake, port, firewall, UDP behavior |
| Domain tidak dapat diterjemahkan                  | Application (terutama DNS) | DNS server, resolver, query dan response    |

Contoh perintah pada Windows:

```powershell
ipconfig /all
ping 192.168.1.1
nslookup example.com
Test-NetConnection example.com -Port 443
```

Kegunaan singkat:

- `ipconfig /all`: memeriksa konfigurasi IP, gateway, dan DNS.
- `ping`: menguji keterjangkauan menggunakan ICMP. Perlu diingat, ping dapat diblokir meskipun layanan lain tetap berfungsi.
- `nslookup`: menguji proses query DNS.
- `Test-NetConnection`: menguji konektivitas ke host dan port tertentu, misalnya TCP 443.

## 6. Contoh Kasus untuk Memahami OSI

### Kasus 1 — Komputer Mendapatkan IP 169.254.x.x

Sebuah komputer mendapatkan IP Address `169.254.10.20` dan tidak dapat mengakses jaringan perusahaan.

Analisis:

- Alamat `169.254.0.0/16` merupakan alamat link-local IPv4 yang dapat digunakan Windows ketika perangkat gagal memperoleh konfigurasi IPv4 dari DHCP.
- Periksa koneksi jaringan pada L1 dan L2.
- Periksa apakah DHCP server dapat dijangkau dan apakah proses DHCP berjalan dengan benar.
- Jangan langsung menyimpulkan bahwa masalahnya berada pada TCP.

### Kasus 2 — Komputer Terhubung ke Switch tetapi Tidak Bisa Berkomunikasi dalam VLAN

Analisis:

- Periksa link fisik terlebih dahulu.
- Periksa status switch port, VLAN membership, dan konfigurasi port.
- Periksa apakah switch mempelajari MAC Address perangkat.
- Pemeriksaan utama berada pada Data Link Layer (L2).

## 7. Ringkasan yang Perlu Diingat

| Layer           | Kata kunci                 | Pertanyaan sederhana                              |
| --------------- | -------------------------- | ------------------------------------------------- |
| L7 Application  | Layanan jaringan           | Aplikasi/protokol apa yang digunakan?             |
| L6 Presentation | Format, enkripsi, kompresi | Bagaimana data direpresentasikan atau dilindungi? |
| L5 Session      | Sesi komunikasi            | Bagaimana sesi komunikasi dikelola?               |
| L4 Transport    | TCP, UDP, port             | Bagaimana aplikasi berkomunikasi end-to-end?      |
| L3 Network      | IP, routing                | Ke mana paket harus dikirim?                      |
| L2 Data Link    | MAC, frame, switch, VLAN   | Bagaimana frame dikirim pada link lokal?          |
| L1 Physical     | Bit, kabel, sinyal         | Bagaimana bit dikirim melalui media?              |

### Cara cepat membedakan layer

- **MAC Address** → Layer 2 (Data Link).
- **IP Address dan routing** → Layer 3 (Network).
- **TCP, UDP, port, SYN, ACK, FIN** → Layer 4 (Transport).
- **DNS, HTTP, HTTPS, SSH** → umumnya dibahas sebagai protokol Application Layer.
- **Kabel, konektor, sinyal, bit** → Layer 1 (Physical).

## 9. Kesimpulan

OSI Model merupakan model referensi yang membagi komunikasi jaringan menjadi tujuh layer agar fungsi setiap bagian lebih mudah dipahami dan dianalisis. Physical Layer menangani pengiriman bit melalui media, Data Link Layer menangani frame dan komunikasi lokal menggunakan MAC Address, Network Layer menangani IP Address serta routing, dan Transport Layer menangani komunikasi end-to-end menggunakan TCP atau UDP. Tiga layer teratas Session, Presentation, dan Application menjelaskan pengelolaan sesi, representasi data, serta layanan jaringan yang digunakan aplikasi.

Dalam praktik OSI Model berguna sebagai kerangka berpikir saat melakukan troubleshooting. Dengan memahami fungsi setiap layer, kita dapat menghubungkan gejala masalah dengan informasi yang terlihat di perangkat jaringan atau perangkat lainya, tanpa terburu-buru menyimpulkan penyebab insiden hanya dari satu indikator.
