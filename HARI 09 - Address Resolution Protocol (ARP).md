# ARP (Address Resolution Protocol)

## 01. Pengertian

ARP (Address Resolution Protocol) merupakan protocol jaringan yang digunakan untuk menemukan alamat MAC Address (Media Access Control Address) bedasarkan alamat IPv4 pada jaringan lokal (LAN).

ARP memungkinkan perangkat mengetahui alamat MAC perangkat sebelum mengrimkan data melalui jaringan Ethernet.

Sebagai contoh, ketika sebuah komputer ingin berkomunikasi dengan komputer lain dalam satu jaringan LAN, komputer tersebut perlu mengetahui alamat MAC tujuanya agar dapat mengirimkan Ethernet Frame dengan benar.

## 02. Fungsi ARP

- Menemukan alamat MAC bedasarkan alamat IPv4.
- Membantu komunikasi antarperangkat dalam jaringan lokal (LAN).
- Menghubungkan informasi IP Address dengan MAC Address.
- Menyimpan informasi pemetaan IP Address dan MAC Address ke dalam ARP Cache untuk mengurangi permintaan ARP berulang.

## 03. Cara Kerja ARP

ARP bekerja melalui dua proses utama, ARP Request dan ARP Reply.

Contoh komunikasi antara dua komputer dalam satu jaringan LAN:

| Perangkat | IP Address   | MAC Address       |
| :-------- | :----------- | :---------------- |
| PC A      | 192.168.1.10 | AA:AA:AA:AA:AA:AA |
| PC B      | 192.168.1.20 | BB:BB:BB:BB:BB:BB |

Ketika PC A ingin mengirimkan data kepada PC B, tetapi belum mengetahui MAC Address PC B, proses ARP akan berlangsung sebagai berikut:

### 3.1 ARP Request

PC A mengirimkan ARP Request secara broadcast untuk mencari perangkat yang memiliki alamat IPv4 192.168.1.20.

MAC Address tujuan pada Ethernet Frame adalah:
` FF:FF:FF:FF:FF:FF`

### 3.2 ARP Broadcast

Semua perangkat dalam satu broadcast domain menerima ARP Request tersebut.

Namun, hanya perangkat yang memiliki alamat IPv4 sesuai dengan Target IP Address yang akan memberikan jawaban.

### 3.3 ARP Reply

PC B mengenali bahwa alamat IPv4 yang dicari adalah miliknya.

Selanjutnya, PC B mengirimkan ARP Reply secara unicast kepada PC A dengan memberikan informasi MAC Address miliknya.

### 3.4 ARP Cache

Setelah menerima ARP Reply, PC A menyimpan informasi pemetaan IPv4 dan MAC Address PC B ke dalam ARP Cache.

Informasi ini dapat digunakan kembali ketika PC A ingin berkomunikasi dengan PC B.

### 3.5 Data Transmission

Setelah mengetahui MAC Address PC B, PC A dapat mengirimkan Ethernet Frame menuju PC B tanpa perlu melakukan ARP Request kembali selama informasi pemetaan masih tersedia dan valid di ARP Cache.

## 04. Perbedaan ARP Request dan ARP Reply

| Aspek          | ARP Request                       | ARP Reply                           |
| :------------- | :-------------------------------- | :---------------------------------- |
| **Fungsi**     | Meminta informasi MAC Address     | Memberikan informasi MAC Address    |
| **Pengiriman** | Broadcast                         | Biasanya Unicast                    |
| **Tujuan**     | Mencari pemilik IP Address        | Menjawab permintaan ARP             |
| **Pengirim**   | Host yang membutuhkan MAC Address | Host pemilik IP Address yang dicari |

## 05. ARP Cache

ARP Cache merupakan tabel sementara yang menyimpan informasi pemetaan antara alamat IPv4 dan MAC Address perangkat yang telah diketahui.

Tujuannya adalah mengurangi kebutuhan melakukan ARP Request berulang kali ketika perangkat ingin berkomunikasi dengan perangkat yang sama.

## 06. Catatan Penting

- ARP digunakan untuk pemetaan alamat IPv4 ke MAC Address pada jaringan lokal.
- ARP Request dikirim menggunakan broadcast.
- ARP Reply biasanya dikirim menggunakan unicast.
- ARP Cache menyimpan informasi pemetaan IPv4 dan MAC Address.
- ARP bekerja pada jaringan IPv4. IPv6 menggunakan mekanisme Neighbor Discovery Protocol (NDP), bukan ARP.

## 07. Kesimpulan

ARP (Address Resolution Protocol) merupakan protokol penting dalam komunikasi jaringan lokal yang berfungsi menemukan MAC Address berdasarkan alamat IPv4. Proses ini dimulai dengan ARP Request yang dikirim secara broadcast, kemudian perangkat yang memiliki alamat IP tujuan akan memberikan ARP Reply secara unicast. Informasi yang diperoleh selanjutnya disimpan dalam ARP Cache agar perangkat dapat menggunakan kembali pemetaan IP Address dan MAC Address ketika melakukan komunikasi berikutnya.

Dengan memahami ARP, seorang Network Engineer dapat memahami bagaimana perangkat saling mengenali pada jaringan lokal serta melakukan analisis lalu lintas ARP.
