# Dasar Protokol Jaringan

## 01. Pengertian

Protokol jaringan merupakan sekumpulan aturan atau standar yang digunakan untuk berkomunikasi dan bertukar data melalui jaringan komputer.

Setiap protokol memiliki fungsi dan mekanisme kerja yang berbeda, seperti mengirim data, mengakses web, mentrasfer file, menerjemahkan domian, dan mengelola konfigurasi jaringan.

## 02. Jenis - jenis Protokol jaringan

### A. TCP (Trnasmission Control Protocol)

**Fungsi:**
Mengirimkan data secara andal (reliable), berurutan, dan memastikan data diterima sesuai mekanisme TCP.

**Cara Kerja:**

1. Client dan server melakukan Three-Way Handshake untuk membangun koneksi.
2. Data dikirim dalam bentuk segmen.
3. Penerima mengirimkan ACK (Acknowledgment) sebagai konfirmasi penerimaan data.
4. Jika data hilang atau tidak mendapatkan konfirmasi sesuai mekanisme TCP, data dapat dikirim ulang (Retransmission).
5. Koneksi diakhiri menggunakan mekanisme TCP Termination.

**Three-Way Handshake:**

```text
Client                  Server
  |                        |
  |------ SYN ------------>|
  |                        |
  |<---- SYN, ACK ---------|
  |                        |
  |------ ACK ------------>|
  |                        |
  |   Connection Established
```

**Karakteristik:**

- Connection-oriented.
- Reliable data transmission.
- Menggunakan acknowledgment.
- Mendukung retransmission.
- Menjaga urutan data.

**Contoh Penggunaan:** HTTP, HTTPS, FTP, SSH, SMTP.

### B. UDP (User Datagram Protocol)

**Fungsi:**
Mengirimkan data dengan overhead rendah tanpa menjamin pengiriman, urutan, atau penerimaan data.

**Cara Kerja:**

1. Pengirim mengirimkan datagram kepada penerima.
2. Tidak melakukan Three-Way Handshake.
3. Tidak membutuhkan ACK pada tingkat protokol UDP.
4. Tidak melakukan retransmission secara otomatis jika data hilang.

**Karakteristik:**

- Connectionless.
- Tidak menjamin pengiriman data.
- Tidak menjamin urutan data.
- Memiliki overhead lebih rendah dibandingkan TCP.

**Contoh penggunaan:**

- Online Gaming.
- Video Streaming.
- VoIP.
- DNS.

### C. HTTP (Hyper Transfer Protocol)

**Fungsi:**
Memungkinkan komunikasi antara client dan web server untuk meminta dan mengirimkan resource web.

**Cara Kerja:**

- Client mengirimkan HTTP Request kepada web server.
- Server memproses permintaan.
- Server mengirimkan HTTP Response kepada client.
- Response dapat berisi HTML, CSS, JavaScript, gambar, JSON, dan resource lainnya.

**Port:** 80/TCP

**Karakteristik:**

- Tidak mengenkripsi komunikasi secara bawaan.
- Menggunakan model Request dan Response.
- Digunakan untuk komunikasi web.

**HTTP Methods:**

| Method     | Fungsi                        |
| :--------- | :---------------------------- |
| **GET**    | Meminta data                  |
| **POST**   | Mengirimkan data              |
| **PUT**    | Mengganti resource            |
| **PATCH**  | Memperbarui sebagian resource |
| **DELETE** | Menghapus resource            |

**Catatan Keamanan:**
HTTP tidak mengenkripsi komunikasi secara bawaan sehingga data dapat dibaca jika lalu lintas jaringan berhasil disadap.

### D. HTTPS (Hypertext Transfer Protocol Secure)

**Fungsi:**
Menyediakan komunikasi HTTP yang aman menggunakan enkripsi TLS.

**Cara Kerja:**

1. Client menghubungi web server.
2. Client dan server melakukan TLS Handshake.
3. Keduanya membangun parameter keamanan dan kunci sesi.
4. Setelah koneksi aman terbentuk, komunikasi HTTP dilakukan melalui koneksi terenkripsi.

**Port:** 443/TCP

**Karakteristik:**

- Menggunakan TLS untuk melindungi komunikasi.
- Melindungi kerahasiaan data (Confidentiality).
- Menjaga integritas data (Integrity).
- Membantu autentikasi server (Authentication).

**Catatan:**
SSL merupakan teknologi pendahulu TLS yang sudah deprecated. Untuk komunikasi modern, gunakan TLS.

### E. FTP (File Transfer Protocol)

**Fungsi:**
Melakukan transfer file antara client dan server.

**Cara Kerja:**

1. Client membuat koneksi kontrol ke FTP Server.
2. Client melakukan autentikasi.
3. Client mengirimkan perintah untuk upload atau download.
4. Transfer file dilakukan melalui koneksi data.

**Port:**

- 21/TCP: Control Connection.
- 20/TCP: Data Connection pada Active FTP.
- Passive FTP menggunakan port data yang dinegosiasikan.

**Karakteristik:**

- Digunakan untuk upload dan download file.
- Menggunakan koneksi kontrol dan data.
- FTP standar tidak mengenkripsi username, password, maupun data.

### F. SFTP (SSH File Transfer Protocol)

**Fungsi:**
Melakukan transfer file secara aman melalui koneksi SSH.

**Cara Kerja:**

1. Client membangun koneksi SSH ke server.
2. Client melakukan autentikasi.
3. Client menjalankan subsistem SFTP melalui koneksi SSH.
4. File dapat di-upload, di-download, diubah, atau dikelola.

**Port:** 22/TCP secara default.

**Karakteristik:**

- Menggunakan koneksi SSH.
- Komunikasi terenkripsi.
- Mendukung pengelolaan file secara remote.

**Catatan:**

SFTP merupakan protokol tersendiri yang berjalan melalui SSH, bukan FTP yang sekadar ditambahkan enkripsi.

### G. SSH (Secure Shell)

**Fungsi:**
Memberikan akses remote yang aman untuk mengelola perangkat atau server melalui jaringan.

**Cara Kerja:**

1. Client menghubungi SSH Server.
2. Client dan server melakukan negosiasi keamanan.
3. Server diidentifikasi menggunakan host key.
4. Client melakukan autentikasi menggunakan password atau SSH key.
5. Setelah berhasil, client dapat menjalankan perintah pada perangkat remote.

**Port:** 22/TCP

**Contoh perintah:**

`ssh username@192.168.1.10`

**Karakteristik:**

- Remote access.
- Komunikasi terenkripsi.
- Mendukung autentikasi password dan SSH key.

### H. DNS (Domain Name System)

**Fungsi:**
Menerjemahkan nama domain menjadi alamat IP melalui proses DNS Resolution.

**Cara Kerja:**

1. User memasukkan domain pada browser.
2. Client memeriksa DNS Cache.
3. Jika belum ditemukan, client mengirimkan DNS Query ke DNS Resolver.
4. Resolver mencari jawaban melalui infrastruktur DNS jika diperlukan.
5. Resolver mengembalikan alamat IP kepada client.
6. Browser menggunakan alamat IP untuk menghubungi server tujuan.

**Port:** 53

- UDP 53: Umumnya digunakan untuk DNS Query.
- TCP 53: Digunakan untuk kebutuhan tertentu, seperti DNS Zone Transfer.

**Jenis DNS Record:**

| Record    | Fungsi                   |
| :-------- | :----------------------- |
| **A**     | Domain ke IPv4           |
| **AAAA**  | Domain ke IPv6           |
| **CNAME** | Alias domain             |
| **MX**    | Mail Server              |
| **NS**    | Authoritative DNS Server |
| **TXT**   | Menyimpan informasi teks |

### I. DHCP (Dynamic Host Configuration Protocol)

**Fungsi:**
Memberikan konfigurasi jaringan secara otomatis kepada perangkat client.

**Cara Kerja:**

DHCP menggunakan proses yang dikenal sebagai DORA.

1. Discover: Client mencari DHCP Server.
2. Offer: Server menawarkan konfigurasi IP.
3. Request: Client meminta IP yang ditawarkan.
4. Acknowledge: Server mengonfirmasi pemberian IP.

**Port:**

- UDP 67: DHCP Server.
- UDP 68: DHCP Client.

**Informasi yang diberikan:**

1. IP Address.
2. Subnet Mask.
3. Default Gateway.
4. DNS Server.
5. Lease Time.

### J. SMTP (Simple Mail Transfer Protocol)

**Fungsi:**
Mengirimkan email dari email client ke mail server atau antar-mail server.

**Cara Kerja:**

1. Email client mengirimkan pesan ke SMTP Server.
2. SMTP Server memproses pesan.
3. Jika penerima berada di server lain, SMTP Server meneruskan email ke server tujuan.
4. Penerima dapat mengakses email menggunakan POP3 atau IMAP.

**Port:**

| Port        | Fungsi                              |
| :---------- | :---------------------------------- |
| **25/TCP**  | SMTP Relay                          |
| **587/TCP** | Email Submission                    |
| **465/TCP** | SMTP Submission dengan Implicit TLS |

### K. POP3 (Post Office Protocol Version 3)

**Fungsi:**
Mengambil email dari mail server ke perangkat client.

**Cara Kerja:**

1. Client terhubung ke mail server.
2. Client mengambil pesan email.
3. Email disimpan secara lokal.
4. Penghapusan email dari server dapat dilakukan setelah download, tergantung konfigurasi client.

**Port:**

- 110/TCP: POP3.
- 995/TCP: POP3 over TLS.

**Karakteristik**

- Berorientasi pada pengambilan email.
- Email dapat disimpan secara lokal.
- Tidak dirancang untuk sinkronisasi multi-device.

### L. IMAP (Internet Message Access Protocol)

**Fungsi:**
Mengakses dan menyinkronkan email antara client dan mail server.

**Cara Kerja:**

1. Client terhubung ke mail server.

2. Email tetap dikelola di server.

3. Perubahan seperti membaca, menghapus, atau memindahkan email dapat disinkronkan ke perangkat lain.

**Port:**

- 143/TCP: IMAP.
- 993/TCP: IMAP over TLS.

**Karakteristik:**

- Email umumnya tetap tersimpan di server.
- Mendukung sinkronisasi multi-device.
- Memungkinkan pengelolaan email dari beberapa perangkat.

**Perbedaan POP3 dan IMAP:**

| POP3                                            | IMAP                                 |
| :---------------------------------------------- | :----------------------------------- |
| Berorientasi pada pengambilan email             | Berorientasi pada sinkronisasi email |
| Email dapat disimpan lokal                      | Email umumnya dikelola di server     |
| Tidak dirancang untuk sinkronisasi multi-device | Mendukung sinkronisasi multi-device  |

### M. ICMP (Internet Control Message Protocol)

**Fungsi:**
Membantu perangkat jaringan mengirimkan pesan diagnostik dan informasi kesalahan dalam komunikasi IP.

**Cara Kerja:**

1. Perangkat mengirimkan ICMP Echo Request melalui perintah ping.

2. Perangkat tujuan membalas dengan ICMP Echo Reply jika dapat dijangkau dan mengizinkan respons.

3. Traceroute menggunakan mekanisme TTL IPv4 atau Hop Limit IPv6 untuk mengetahui jalur yang dilalui paket.

4. Router dapat mengirimkan pesan ICMP Time Exceeded ketika nilai TTL habis.

**Port:** Tidak menggunakan port TCP atau UDP.

**Contoh penggunaan:**

- Ping.

- Tracert (Windows).

- Traceroute (Linux).

## 3. Kesimpulan

Network Protocol merupakan bagian penting dalam komunikasi jaringan komputer.

Setiap protokol memiliki fungsi dan karakteristik berbeda. Beberapa protokol berfokus pada pengiriman data, keamanan komunikasi, resolusi alamat, konfigurasi jaringan, dan pengelolaan perangkat.
