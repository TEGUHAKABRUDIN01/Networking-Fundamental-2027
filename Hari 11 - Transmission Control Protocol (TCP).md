# Transmission Control Protocol (TCP)

## 01. Pengertian

**Transmission Control Protocol (TCP)** merupakan protokol komunikasi yang bekerja pada **Transport Layer (Layer 4)** dalam model OSI. TCP menyediakan komunikasi yang bersifat **connection-oriented** dan **reliable**.

TCP memastikan data dapat diterima secara lengkap dan berurutan dengan menggunakan mekanisme seperti:

- **Sequence Number** untuk mengidentifikasi urutan byte dalam aliran data.
- **Acknowledgment (ACK)** untuk mengonfirmasi data yang diterima.
- **Retransmission** untuk mengirim ulang data yang dianggap hilang.
- **Checksum** untuk mendeteksi kesalahan pada segmen TCP.
- **Flow Control** untuk menyesuaikan pengiriman data dengan kemampuan penerima.

TCP banyak digunakan oleh protokol aplikasi seperti HTTP/1.1, HTTPS, SSH, FTP, dan SMTP.

## 02. Karakteristik TCP

| Karakteristik       | Penjelasan                                                                                          |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| Connection-Oriented | Koneksi dibangun terlebih dahulu sebelum pertukaran data dimulai.                                   |
| Reliable            | Menggunakan acknowledgment dan mekanisme retransmission untuk mendukung pengiriman data yang andal. |
| Ordered Delivery    | Data disusun kembali berdasarkan sequence number agar dapat diserahkan ke aplikasi sesuai urutan.   |
| Error Detection     | Menggunakan checksum untuk mendeteksi kerusakan pada segmen TCP.                                    |
| Retransmission      | Mengirim ulang data ketika segmen dianggap hilang atau tidak diterima sesuai mekanisme TCP.         |
| Flow Control        | Mengatur jumlah data yang dikirim berdasarkan kemampuan penerima melalui mekanisme receive window.  |

### Konsep Tambahan

#### Sequence Number

Sequence Number menunjukkan posisi byte dalam aliran data TCP. Nomor ini membantu penerima menyusun data sesuai urutannya.

Contoh:

- Client mengirim data dengan `SEQ = 1000`.
- Jumlah data yang dikirim adalah 500 byte.
- Byte berikutnya memiliki sequence number 1500.

#### Acknowledgment Number

Acknowledgment Number menunjukkan nomor byte berikutnya yang diharapkan diterima.

Contoh:

```text
Client -> Server
SEQ = 1000
Data = 500 byte

Server -> Client
ACK = 1500
```

Artinya, server telah menerima byte hingga nomor 1499 dan mengharapkan byte berikutnya, yaitu 1500.

> **Catatan:** Sequence Number dan Acknowledgment Number menghitung byte, bukan jumlah paket. SYN dan FIN masing-masing menggunakan satu nomor sequence meskipun tidak membawa data aplikasi.

## 03. Pembentukan Koneksi TCP (Three-Way Handshake)

Sebelum pertukaran data dimulai, TCP membangun koneksi melalui proses **Three-Way Handshake**.

### Langkah 1 — SYN (Synchronize)

Client mengirimkan segmen dengan flag SYN kepada server untuk meminta pembentukan koneksi.

Tujuan:

- Memulai koneksi TCP.
- Mengirimkan Initial Sequence Number (ISN) milik client.

```text
Client                         Server
   |                              |
   | -------- SYN --------------> |
   |                              |
```

### Langkah 2 — SYN-ACK (Synchronize-Acknowledgment)

Server membalas dengan segmen SYN-ACK.

Tujuan:

- Mengakui SYN dari client.
- Mengirimkan Initial Sequence Number milik server.
- Menyatakan kesediaan membangun koneksi.

```text
Client                         Server
   |                              |
   | <------- SYN + ACK --------- |
   |                              |
```

### Langkah 3 — ACK (Acknowledgment)

Client mengirimkan ACK untuk mengakui SYN dari server.

```text
Client                         Server
   |                              |
   | -------- ACK --------------> |
   |                              |
```

Setelah ketiga langkah selesai, koneksi TCP berhasil dibangun dan dapat digunakan untuk pertukaran data.

**Hasil Three-Way Handshake**

```text
Client                         Server
   |                              |
   | -------- SYN --------------> |
   |                              |
   | <------- SYN-ACK ----------- |
   |                              |
   | -------- ACK --------------> |
   |                              |
   |       Koneksi terbentuk      |
```

## 04. Pengakhiran Koneksi TCP (Four-Way Handshake)

TCP umumnya mengakhiri koneksi melalui pertukaran FIN dan ACK. Karena TCP bersifat **full-duplex**, kedua arah komunikasi dapat ditutup secara terpisah.

### Langkah 1 — FIN (Finish)

Client mengirimkan FIN untuk menyatakan bahwa client tidak akan mengirimkan data tambahan.

```text
Client                         Server
   |                              |
   | -------- FIN --------------> |
   |                              |
```

### Langkah 2 — ACK (Acknowledgment)

Server mengirimkan ACK untuk mengakui FIN dari client.

```text
Client                         Server
   |                              |
   | <-------- ACK ------------- |
   |                              |
```

Server masih dapat mengirimkan data yang tersisa ke client karena arah komunikasi server ke client belum ditutup.

### Langkah 3 — FIN (Finish)

Setelah selesai mengirimkan datanya, server mengirimkan FIN kepada client.

```text
Client                         Server
   |                              |
   | <-------- FIN -------------- |
   |                              |
```

### Langkah 4 — ACK (Acknowledgment)

Client mengirimkan ACK untuk mengakui FIN dari server.

```text
Client                         Server
   |                              |
   | -------- ACK --------------> |
   |                              |
```

Setelah proses tersebut, koneksi memasuki tahap penutupan. Pihak yang melakukan active close biasanya memasuki status `TIME_WAIT` setelah mengirimkan ACK terakhir.

**Hasil Four-Way Handshake**

```text
Client                         Server
   |                              |
   | -------- FIN --------------> |
   |                              |
   | <-------- ACK -------------- |
   |                              |
   | <-------- FIN -------------- |
   |                              |
   | -------- ACK --------------> |
   |                              |
   |      Koneksi ditutup         |
```

> **Catatan:** Four-Way Handshake merupakan gambaran umum. Dalam praktiknya, ACK dan FIN dapat digabungkan dalam satu segmen, sehingga jumlah paket yang terlihat tidak selalu empat.

## 05. TCP Header

TCP header berisi informasi yang diperlukan untuk mengatur komunikasi antara pengirim dan penerima.

| Field                 | Fungsi                                                                          |
| --------------------- | ------------------------------------------------------------------------------- |
| Source Port           | Mengidentifikasi port aplikasi pengirim.                                        |
| Destination Port      | Mengidentifikasi port aplikasi tujuan.                                          |
| Sequence Number       | Menunjukkan nomor urutan byte dalam aliran data.                                |
| Acknowledgment Number | Menunjukkan nomor byte berikutnya yang diharapkan diterima.                     |
| Flags                 | Menunjukkan kontrol atau kondisi koneksi TCP.                                   |
| Window Size           | Menunjukkan jumlah data yang dapat diterima berdasarkan mekanisme flow control. |
| Checksum              | Digunakan untuk mendeteksi kesalahan pada segmen TCP.                           |
| Urgent Pointer        | Menunjukkan posisi data urgent ketika flag URG digunakan.                       |

## 06. TCP Flags

TCP Flags merupakan bit kontrol pada header TCP yang digunakan untuk mengatur komunikasi dan kondisi koneksi.

| Flag | Fungsi                                                              |
| ---- | ------------------------------------------------------------------- |
| SYN  | Memulai koneksi dan menyinkronkan sequence number.                  |
| ACK  | Menandakan bahwa field acknowledgment number valid.                 |
| FIN  | Menandakan bahwa pengirim selesai mengirimkan data.                 |
| RST  | Mereset atau menghentikan koneksi TCP.                              |
| PSH  | Meminta data diteruskan ke aplikasi tanpa menunggu buffer tambahan. |
| URG  | Menandakan bahwa urgent pointer digunakan.                          |

### Contoh TCP Flags dalam Komunikasi

| Proses              | Flag yang Umum Terlihat         |
| ------------------- | ------------------------------- |
| Three-Way Handshake | SYN → SYN, ACK → ACK            |
| Pertukaran data     | ACK (dapat disertai flag lain)  |
| Pengakhiran koneksi | FIN, ACK → ACK → FIN, ACK → ACK |
| Reset koneksi       | RST atau RST, ACK               |

## 07. Protokol Umum yang Menggunakan TCP

Berikut beberapa protokol aplikasi yang umum menggunakan TCP beserta port default-nya.

| Protokol | Port TCP | Fungsi                                     |
| -------- | -------: | ------------------------------------------ |
| HTTP     |       80 | Komunikasi web.                            |
| HTTPS    |      443 | Komunikasi web terenkripsi.                |
| FTP      |    20/21 | Transfer file.                             |
| SSH      |       22 | Remote access secara aman.                 |
| SMTP     |       25 | Pengiriman email.                          |
| POP3     |      110 | Mengambil email dari server.               |
| IMAP     |      143 | Mengakses dan mengelola email di server.   |
| SMB      |      445 | Berbagi file dan sumber daya jaringan.     |
| RDP      |     3389 | Mengakses komputer melalui Remote Desktop. |

> **Catatan:**

- FTP umumnya menggunakan port 21 untuk control connection. Port 20 digunakan untuk data pada active mode, sedangkan passive mode menggunakan port data yang dinegosiasikan.
- HTTPS umumnya menggunakan TCP port 443. Namun, HTTP/3 menggunakan QUIC di atas UDP port 443.

## 08. Ringkasan TCP

| Fitur               | TCP                           |
| ------------------- | ----------------------------- |
| Layer               | Transport Layer (Layer 4 OSI) |
| Jenis koneksi       | Connection-oriented           |
| Reliable Delivery   | Ya                            |
| Ordered Delivery    | Ya                            |
| Error Detection     | Checksum                      |
| Retransmission      | Ya                            |
| Flow Control        | Ya                            |
| Pembentukan koneksi | Three-Way Handshake           |
| Pengakhiran koneksi | Umumnya Four-Way Handshake    |

## 09. Kesimpulan

TCP adalah protokol komunikasi pada Transport Layer yang menyediakan pengiriman data secara andal dan berurutan. TCP menggunakan Sequence Number, Acknowledgment Number, checksum, retransmission, dan flow control untuk mendukung komunikasi yang andal.

TCP membangun koneksi menggunakan Three-Way Handshake dan umumnya mengakhiri koneksi melalui pertukaran FIN dan ACK. Pemahaman tentang TCP Flags dan mekanisme komunikasi TCP merupakan dasar penting untuk melakukan analisis traffic jaringan menggunakan Wireshark.
