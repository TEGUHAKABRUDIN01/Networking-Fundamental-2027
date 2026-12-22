# IP Address (Internet Procotol Address)

## 01. Pengertian IP Address

IP Address (Internet Procol Address) merupakan alamat yang digunakan untuk mengidentifikasi sebuah antarmuka jaringan pada perangkat komputer, laptop, smartphone, server, router, dan perangkat jaringan lainya.

IP Address memiliki dua macam versi:

1. IPv4 (Internet Protocol Version 4).
2. IPv6 (Internet Protocol Version 6).

## 02. IPv4 (Internet Protocl Version 4)

IPv4 merupakan versi IP Address yang memiliki panjang **32bit**. Alamat IPv4 ditulis dalam 4 kelompok angka desima yang dipisahkan oleh tanda titik ( . ), setiap kelompok disebut **octet**.

Contoh IPv4: `text 192.168.1.10`

Setiap octet terdiri dari 8 biner. Dengan demikian:

- 1 octet = 8 bit
- 4 octet = 32 bit
- Nilai setiap octet berada pada rentang 0 - 255.
- Setiap octet memiliki 256 kemungkinan nilai karena `2^8 = 256`.

Contoh representasikan IPv4 dalam biner:

```text
Desimal: 192.168.1.10
Biner: 11000000.10101000.00000001.00001010
```

Rentang Keseluruhan IPv4 adalah:

```text
0.0.0.0 – 255.255.255.255
```

Tidak semua alamat dalam rentang tersebut dapat digunakan sebagai alamat host biasa. Beberapa rentang dicadangkan untuk fungsi khusus.

### Kegunaan IPv4

- Memberikan alamat logis kepada antarmuka perangkat jaringan.
- Memungkinkan perangkat berkomunikasi melalui jaringan IP.
- Menjadi informasi penting dalam proses routing paket.
- Mendukung pengelolaan dan segmentasi jaringan.

## IPv6 (Internet Protocol Version 6)

IPv6 merupakan versi IP yang dikembangkan antara lain untuk menyediakan ruang alamat yang jauh lebih besar dibandingkan IPv4. IPv6 memiliki panjang **128 bit**.

lamat IPv6 ditulis dalam delapan kelompok hexadecimal yang dipisahkan oleh tanda titik dua (`:`). Setiap kelompok disebut **hextet** dan terdiri dari 16 bit.

Contoh:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

Hal penting tentang IPv6:

- 1 hextet = 16 bit.
- 8 hextet = 128 bit.
- Setiap digit hexadecimal mewakili 4 bit.
- Simbol hexadecimal adalah `0–9` dan `A–F`.

### Penyederhanaan penulisan IPv6

IPv6 mendukung dua aturan penyederhanaan:

1. Angka nol di depan dalam setiap hextet boleh dihilangkan.
2. Satu rangkaian hextet bernilai nol yang berurutan dapat diganti dengan `::` satu kali dalam sebuah alamat.

Contoh:

```text
Alamat lengkap:
2001:0db8:0000:0000:0000:ff00:0042:8329

Alamat singkat:
2001:db8::ff00:42:8329
```

### Kegunaan IPv6

- Menyediakan ruang alamat IP yang sangat besar.
- Mendukung pertumbuhan jumlah perangkat yang terhubung ke jaringan.
- Mendukung konfigurasi alamat otomatis melalui SLAAC.
- Mendukung routing dan pengelolaan jaringan.
- Mengurangi kebutuhan NAT untuk menghemat alamat, karena ruang alamat IPv6 sangat besar. NAT tetap dapat digunakan untuk kebutuhan tertentu, tetapi bukan keharusan dasar IPv6.

## 4. Perbedaan IPv4 dan IPv6

| Perbandingan           | IPv4                      | IPv6                       |
| ---------------------- | ------------------------- | -------------------------- |
| Panjang alamat         | 32 bit                    | 128 bit                    |
| Format penulisan       | Desimal                   | Hexadecimal                |
| Pemisah                | Titik (`.`)               | Titik dua (`:`)            |
| Kelompok               | 4 octet                   | 8 hextet                   |
| Ukuran setiap kelompok | 8 bit                     | 16 bit                     |
| Contoh                 | `192.168.1.10`            | `2001:db8::1`              |
| Ruang alamat           | Sekitar 4,3 miliar alamat | Sekitar 3,4 × 10^38 alamat |

## 5. Kelas-Kelas IPv4 (Classful Addressing)

Dalam sistem _classful addressing_, alamat IPv4 dibagi menjadi lima kelas: A, B, C, D, dan E. Kelas A, B, dan C secara historis digunakan untuk pengalamatan unicast dengan pembagian Network ID dan Host ID yang berbeda.

> **Catatan:** Sistem classful sudah digantikan oleh CIDR (_Classless Inter-Domain Routing_) dalam penggunaan jaringan modern. CIDR memungkinkan pembagian jaringan yang lebih fleksibel menggunakan prefix, misalnya `/24` atau `/26`.

### Kelas A

- Rentang: `1.0.0.0 – 126.255.255.255`.
- Default subnet mask: `255.0.0.0` atau `/8`.
- Network ID: 8 bit.
- Host ID: 24 bit.
- Secara historis digunakan untuk jaringan berukuran besar.

Pembagian:

```text
| Network |  Host  |  Host  |  Host  |
|  8 bit  | 8 bit  | 8 bit  | 8 bit  |
```

Rentang `127.0.0.0/8` digunakan untuk loopback, sehingga tidak termasuk rentang host Class A biasa.

### Kelas B

- Rentang: `128.0.0.0 – 191.255.255.255`.
- Default subnet mask: `255.255.0.0` atau `/16`.
- Network ID: 16 bit.
- Host ID: 16 bit.
- Secara historis digunakan untuk jaringan berukuran menengah.

Pembagian:

```text
| Network | Network |  Host  |  Host  |
|  8 bit  |  8 bit  | 8 bit  | 8 bit  |
```

### Kelas C

- Rentang: `192.0.0.0 – 223.255.255.255`.
- Default subnet mask: `255.255.255.0` atau `/24`.
- Network ID: 24 bit.
- Host ID: 8 bit.
- Secara historis digunakan untuk jaringan berukuran lebih kecil.

Pembagian:

```text
| Network | Network | Network |  Host  |
|  8 bit  |  8 bit  |  8 bit  | 8 bit  |
```

### Kelas D

- Rentang: `224.0.0.0 – 239.255.255.255`.
- Digunakan untuk **multicast**, yaitu pengiriman paket dari satu sumber kepada kelompok penerima tertentu.
- Tidak dibagi menjadi Network ID dan Host ID seperti kelas A, B, dan C.

### Kelas E

- Rentang: `240.0.0.0 – 255.255.255.255`.
- Dicadangkan untuk keperluan khusus dan eksperimen.
- Bukan rentang untuk pengalamatan host unicast biasa.

### Ringkasan kelas IPv4

| Kelas | Rentang octet pertama | Pembagian Network/Host | Penggunaan                          |
| ----- | --------------------: | ---------------------: | ----------------------------------- |
| A     |                 1–126 |         8 bit / 24 bit | Unicast, historis jaringan besar    |
| B     |               128–191 |        16 bit / 16 bit | Unicast, historis jaringan menengah |
| C     |               192–223 |         24 bit / 8 bit | Unicast, historis jaringan kecil    |
| D     |               224–239 |          Tidak berlaku | Multicast                           |
| E     |               240–255 |          Tidak berlaku | Dicadangkan                         |

## 6. CIDR dan Prefix

CIDR (_Classless Inter-Domain Routing_) menggunakan prefix untuk menunjukkan jumlah bit yang menjadi bagian Network.

Contoh:

```text
192.168.1.10/24
```

`/24` berarti 24 bit pertama merupakan bagian Network, sedangkan 8 bit sisanya merupakan bagian Host.

Dalam praktik modern, subnet mask dan prefix lebih relevan daripada mengandalkan kelas A, B, atau C.

## 7. Poin Penting

- IP Address adalah alamat logis pada antarmuka jaringan.
- IPv4 memiliki panjang 32 bit dan terdiri dari empat octet.
- IPv6 memiliki panjang 128 bit dan terdiri dari delapan hextet.
- IPv4 ditulis dalam desimal, sedangkan IPv6 ditulis dalam hexadecimal.
- Classful Addressing merupakan sistem lama; jaringan modern menggunakan CIDR.
- Memahami IP Address menjadi dasar untuk mempelajari subnetting, routing, dan analisis lalu lintas jaringan.
