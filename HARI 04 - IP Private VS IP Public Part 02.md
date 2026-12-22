# IP Private VS IP Public

## 01. Pengertian

Alamat IP dapat dibedakan berdasarkan ruang lingkup penggunaannya. Pada IPv4, dua kategori yang sering ditemui adalah **IP Private** dan **IP Public**.

- **IP Private** digunakan dalam jaringan internal dan tidak dirutekan secara langsung melalui internet publik.
- **IP Public** merupakan alamat yang dapat dirutekan secara global melalui internet publik.

Keduanya memungkinkan komunikasi jaringan, tetapi memiliki ruang lingkup dan cara penggunaan yang berbeda.

## 02. IP Private

IP Private adalah alamat IPv4 yang disediakan untuk penggunaan di jaringan lokal atau jaringan internal, seperti rumah, kantor, sekolah, dan laboratorium.

Contoh perangkat yang dapat menggunakan IP Private:

- Komputer dan laptop dalam LAN.
- Printer jaringan.
- Server internal perusahaan.
- Smartphone yang terhubung ke Wi-Fi.
- Antarmuka LAN pada router.

### Rentang IP Private

Terdapat tiga blok alamat IPv4 Private:
| Blok | Rentang alamat | Prefix | Subnet mask |
|---|---|---:|---|
| 10.0.0.0/8 | `10.0.0.0 – 10.255.255.255` | `/8` | `255.0.0.0` |
| 172.16.0.0/12 | `172.16.0.0 – 172.31.255.255` | `/12` | `255.240.0.0` |
| 192.168.0.0/16 | `192.168.0.0 – 192.168.255.255` | `/16` | `255.255.0.0` |

> Tidak semua alamat yang diawali `172` merupakan IP Private. Hanya rentang `172.16.0.0` sampai `172.31.255.255` yang termasuk blok Private.

### Contoh Penggunaan IP Private

Misalnya jaringan lokal rumah memiliki konfigurasi berikut:

```text
Router LAN : 192.168.1.1
Laptop     : 192.168.1.10
PC         : 192.168.1.11
Printer    : 192.168.1.12
```

Perangkat-perangkat tersebut dapat berkomunikasi melalui jaringan lokal jika konfigurasi IP, subnet, dan aturan jaringan memungkinkan.

IP Private dapat digunakan berulang pada jaringan yang berbeda. Contohnya, dua rumah yang tidak saling terhubung dapat sama-sama menggunakan `192.168.1.10` pada laptop masing-masing.

## 03. IP Public

IP Public adalah alamat IPv4 yang dapat dirutekan melalui internet publik. Alamat ini digunakan untuk mengidentifikasi endpoint jaringan yang perlu berkomunikasi melalui internet.

Contoh penggunaan:

- Server website yang tersedia untuk publik.
- Server email.
- Layanan cloud.
- Router pada sisi WAN yang memperoleh alamat dari ISP.
- Layanan aplikasi yang dapat diakses dari internet.

Alamat IP Public dialokasikan melalui mekanisme pengelolaan alamat IP global dan biasanya diberikan kepada pelanggan melalui ISP.

> Contoh alamat untuk dokumentasi: `203.0.113.10`. Alamat ini termasuk blok TEST-NET-3 yang dicadangkan untuk contoh dan dokumentasi, bukan alamat server publik yang digunakan secara nyata.

## 4. Perbedaan IP Private dan IP Public

| Perbandingan        | IP Private                                          | IP Public                                                  |
| ------------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| Ruang lingkup       | Jaringan internal                                   | Internet publik                                            |
| Routing di internet | Tidak dirutekan secara langsung di internet publik  | Dapat dirutekan secara global                              |
| Penggunaan umum     | Perangkat LAN dan server internal                   | Server atau endpoint yang perlu dijangkau melalui internet |
| Keunikan            | Dapat digunakan ulang pada jaringan yang berbeda    | Harus dikelola agar tidak terjadi konflik alamat global    |
| Alokasi             | Dikonfigurasi oleh administrator atau DHCP internal | Umumnya dialokasikan melalui ISP atau penyedia jaringan    |
| Contoh              | `192.168.1.10`                                      | Alamat publik yang dialokasikan ISP                        |

> IP Public tidak otomatis berarti perangkat aman atau dapat diakses dari mana saja. Firewall, routing, NAT, dan konfigurasi layanan tetap menentukan apakah koneksi dapat dilakukan.

## 5. IP Private dan IP Public pada IPv6

IPv6 tidak menggunakan blok alamat Private seperti IPv4. IPv6 memiliki beberapa jenis alamat dengan ruang lingkup berbeda.

| Jenis alamat               | Prefix      | Fungsi                                          |
| -------------------------- | ----------- | ----------------------------------------------- |
| Global Unicast             | `2000::/3`  | Alamat yang dapat dirutekan secara global       |
| Unique Local Address (ULA) | `fc00::/7`  | Pengalamatan lokal/private                      |
| Link-Local                 | `fe80::/10` | Komunikasi pada link atau segmen jaringan lokal |

Keterangan:

- **Global Unicast:** paling mendekati konsep IP Public pada IPv4.
- **Unique Local Address:** paling mendekati konsep IP Private pada IPv4.
- **Link-Local:** digunakan untuk komunikasi pada link lokal dan tidak diteruskan oleh router ke link lain.

## 6. Hal yang Perlu Diperhatikan

- IP Private tidak dapat dirutekan secara langsung melalui internet publik.
- IP Public dapat dirutekan secara global, tetapi akses ke perangkat tetap bergantung pada firewall dan konfigurasi jaringan.
- NAT/PAT umum digunakan pada jaringan IPv4 agar banyak perangkat Private dapat berbagi alamat Public.
- IP Private dapat digunakan berulang pada jaringan yang berbeda.
- IP Private bukan berarti otomatis aman; perangkat internal tetap perlu dilindungi dengan firewall dan kontrol akses.

## 7. Kesimpulan

IP Private digunakan untuk komunikasi di jaringan internal, sedangkan IP Public digunakan untuk komunikasi yang dapat dirutekan melalui internet publik.
