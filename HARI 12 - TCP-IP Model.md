# TCP/IP MODEL (Transmission Control Protocol/ Internet Protocol)

## 01. Pengertian

TCP/IP (Transmission Control Protocol / Internet Protocol) merupakan kumpulan protokol komunikasi yang digunakan untuk menghubungkan perangkat dan memungkinkan pertukaran data melalui jaringan, baik jaringan lokal (LAN) maupun internet.

TCP/IP Model adalah model arsitektur jaringan yang menjelaskan bagaimana protokol-protokol tersebut bekerja dan berkomunikasi melalui beberapa lapisan (layer).

TCP/IP Model menggunakan 4 layer utama yang masing-masing memiliki fungsi berbeda dalam proses komunikasi jaringan.

## 02. Fungsi TCP/IP Model

Beberapa fungsi utama TCP/IP Model:

1. **Data Transmission**: Memungkinkan pengiriman data dari perangkat sumber ke perangkat tujuan.

2. **Connection Management**: Mengatur komunikasi antarperangkat, misalnya menggunakan TCP.

3. **Addressing**: Menggunakan IP Address untuk mengidentifikasi sumber dan tujuan komunikasi.

4. **Protocol Layering**: Membagi proses komunikasi jaringan menjadi beberapa layer dengan fungsi berbeda.

5. **Interoperability**: Memungkinkan perangkat dan sistem operasi berbeda berkomunikasi menggunakan standar protokol yang sama.

## 03. Layer pada TCP/IP Model

TCP/IP Model terdiri dari empat layer:

| Layer | Nama Layer        | Fungsi Utama                                            |
| :---: | :---------------- | :------------------------------------------------------ |
|   4   | Application Layer | Menyediakan layanan komunikasi jaringan untuk aplikasi. |
|   3   | Transport Layer   | Mengatur komunikasi _end-to-end_ antar aplikasi.        |
|   2   | Internet Layer    | Mengatur pengalamatan IP dan _routing_ paket.           |
|   1   | Link Layer        | Menangani komunikasi melalui media jaringan lokal.      |

## 04. Pemetaan TCP/IP Model dengan OSI Model

| TCP/IP Model      | OSI Model                          |
| :---------------- | :--------------------------------- |
| Application Layer | Application, Presentation, Session |
| Transport Layer   | Transport                          |
| Internet Layer    | Network                            |
| Link Layer        | Data Link, Physical                |

## 05. Penjelasan Setiap Layer

### A. Link Layer

Link Layer merupakan layer paling bawah pada TCP/IP Model yang bertanggung jawab atas komunikasi melalui jaringan lokal dan media transmisi.

**Fungsi:**

- Mengirim dan menerima frame.

- Menggunakan MAC Address untuk pengalamatan pada jaringan lokal.

- Mengatur akses ke media transmisi.

- Menangani komunikasi melalui Ethernet dan Wi-Fi.

**Contoh protocol dan teknologi:**

- Ethernet (IEEE 802.3).

- Wi-Fi (IEEE 802.11).

- ARP (berkaitan dengan pemetaan IP ke MAC pada IPv4).

**Contoh Perangkat:**

- Network Interface Card (NIC).

- Switch.

### B. Internet Layer

Internet Layer bertanggung jawab atas pengiriman paket dari satu perangkat ke perangkat lain melalui jaringan yang berbeda.

Layer ini menggunakan IP Address untuk pengalamatan dan routing untuk menentukan jalur pengiriman paket.

**Fungsi:**

- Menggunakan IP Address untuk mengidentifikasi sumber dan tujuan paket.

- Menentukan jalur pengiriman paket melalui routing.

- Mengirim paket antarjaringan.

- Mendukung pelaporan kesalahan komunikasi jaringan.

**Contoh Protocol:**

- IPv4.
- IPv6.
- ICMP.

**Contoh Perangkat:**

- Router.

- Layer 3 Switch.

### C. Transport Layer

Transport Layer bertanggung jawab atas komunikasi end-to-end antar aplikasi yang berjalan pada perangkat berbeda.

Layer ini menggunakan port number untuk mengidentifikasi aplikasi yang berkomunikasi.

**Fungsi:**

- Mengatur komunikasi end-to-end.

- Menggunakan port number untuk mengidentifikasi aplikasi.

- Melakukan segmentasi dan reassembly data.

- Menyediakan mekanisme pengiriman yang andal apabila menggunakan TCP.

**Protocol Utama:**

- TCP (Transmission Control Protocol)
- UDP (User Datagram Protocol)

### D. Application Layer

Application Layer merupakan layer paling atas pada TCP/IP Model yang menyediakan protokol komunikasi untuk aplikasi dan layanan jaringan.

Layer ini memungkinkan aplikasi bertukar data melalui jaringan.

**Fungsi:**
Menyediakan layanan komunikasi jaringan.

Mengatur pertukaran data antar aplikasi.

Mendukung layanan web, email, transfer file, dan resolusi nama domain.

**Contoh protokol:**

| Protokol | Fungsi                      | Port Default |
| :------- | :-------------------------- | :----------- |
| HTTP     | Komunikasi web              | TCP 80       |
| HTTPS    | Komunikasi web terenkripsi  | TCP 443      |
| FTP      | Transfer file               | TCP 20, 21   |
| SMTP     | Mengirim email              | TCP 25       |
| DNS      | Resolusi nama domain        | UDP/TCP 53   |
| SSH      | _Remote access_ secara aman | TCP 22       |
| DHCP     | Konfigurasi IP otomatis     | UDP 67, 68   |

> Catatan: Port tersebut merupakan port default yang umum digunakan. Beberapa protokol dapat menggunakan port lain sesuai konfigurasi.

## 06. Perbedaan TCP dan TCP/IP Model

TCP dan TCP/IP Model merupakan dua konsep yang berbeda.

| TCP                               | TCP/IP Model                                               |
| :-------------------------------- | :--------------------------------------------------------- |
| Sebuah protokol komunikasi.       | Model arsitektur jaringan.                                 |
| Bekerja pada _Transport Layer_.   | Terdiri dari empat _layer_.                                |
| Mengatur komunikasi yang andal.   | Menjelaskan proses komunikasi jaringan secara keseluruhan. |
| Salah satu protokol dalam TCP/IP. | Mencakup berbagai protokol seperti TCP, UDP, IP, dan HTTP. |

> TCP merupakan salah satu protokol yang bekerja di dalam TCP/IP Model, tepatnya pada Transport Layer.

## 07. Perbedaan OSI Model dan TCP/IP Model

OSI Model dan TCP/IP Model merupakan model referensi yang digunakan untuk memahami komunikasi jaringan.

Perbedaan utamanya terletak pada jumlah layer dan tujuan penggunaannya.

| OSI Model                                                  | TCP/IP Model                                                      |
| :--------------------------------------------------------- | :---------------------------------------------------------------- |
| Memiliki 7 _layer_.                                        | Memiliki 4 _layer_.                                               |
| Model referensi konseptual.                                | Model arsitektur berbasis protokol.                               |
| Dikembangkan oleh ISO.                                     | Dikembangkan dari arsitektur DARPA/DoD.                           |
| Membagi fungsi jaringan lebih terperinci.                  | Mengelompokkan fungsi jaringan secara praktis.                    |
| Banyak digunakan untuk pembelajaran dan _troubleshooting_. | Banyak digunakan untuk memahami implementasi komunikasi jaringan. |

## 08. Manfaat dan Kegunaan TCP/IP Model

- Membantu memahami bagaimana data dikirim dari perangkat sumber menuju perangkat tujuan melalui jaringan.
- Membantu mengidentifikasi kemungkinan lokasi masalah berdasarkan layer.
- Membantu mengelompokkan protokol berdasarkan fungsi dan layer tempat protokol tersebut bekerja.
- Membantu memahami bagaimana router meneruskan paket dari satu jaringan ke jaringan lainnya.

## 09. Kesimpulan

TCP/IP Model merupakan model arsitektur jaringan yang menjelaskan bagaimana perangkat berkomunikasi dan bertukar data melalui jaringan.

Beberapa hal penting yang perlu dipahami:

- TCP/IP Model terdiri dari empat layer: Application, Transport, Internet, dan Link.

- TCP merupakan protokol yang bekerja pada Transport Layer.

- Internet Layer menggunakan IP Address untuk pengalamatan dan routing antarjaringan.

- Link Layer menangani komunikasi melalui media jaringan dan MAC Address.

- Transport Layer menyediakan komunikasi end-to-end menggunakan TCP atau UDP.

- Application Layer menyediakan protokol untuk layanan jaringan.

- OSI Model memiliki tujuh layer, sedangkan TCP/IP Model memiliki empat layer.

- Kedua model dapat digunakan bersama untuk troubleshooting dan analisis jaringan.
