# MAC Address (Media Access Control Address)

## 01. Pengertian MAC Address

Mac Address (Media Access Control Address) merupakan alamat fisik atau alamat hardware yang digunakan untuk sebuah Network Interface Card (NIC) dalam komunikasi jaringan.

MAC Address bekerja pada layer 2 (Data Link Layer) dalam model OSI dan digunakan untuk komunikasi antar perangkat jaringan lokal (LAN).

MAC Address biasanya ditetapkan oleh produsen NIC dan disimpan dalam memori perangkat. Tetapi, MAC Address juga dapat diubah melalui perangkat lunak (MAC Address Spoofing).

Contoh Perangkat yang memiliki MAC Address:

1. Komputer dan Laptop.
2. Router.
3. Smartphone.
4. Switch.
5. Access Point.
6. Perankat IoT.

## 02. Struktur MAC Address

MAC Address standar yang umum digunakan memilik panjang **48 bit (6 byte)** dan terdiri dari **12 karakter hexadesimal** yang terdiri dari **Angka (0-9)** dan **Huruf (A-F)**.

Setiap MAC Address terdiri dari enam kelompok byte yang dipisahkan titik dua ( : ) atau tanda strip ( - ). Contoh MAC Address:
**00:1A:2B:3C:4D:5E**
**00-1A-2B-3C-4D-5E**

### A. Pembagian MAC Address

MAC Address secara umum terbagi menjadi dua bagian:

1. OUI (Organizationally Unique Identifier) : Tiga byte pertama (24 bit) digunakan untuk mengidentifikasi organisasi atau produsen yang mendapatkan alokasi MAC Address.

2. Device Identifier: Tiga byte terakhir (24 bit) dialokasikan oleh produsen untuk membedakan interface jaringan.

Contoh: **00:1A:2B:3C:4D:5E**
**00:1A:2B** = OUI (identitas alokasi produsen).
**3C:4D:5E** = Bagian identifikasi interface.

## 03. Fungsi MAC Address

MAC Address memiliki beberapa fungsi utama dalam komunikasi jaringan:

1. MAC Address digunakan untuk mengidentifikasi interface jaringan dalam komunikasi pada jaringan lokal (LAN).
2. Membantu Proses ARP (Address Resolution Protocol), ARP merupakan protokol yang digunakan untuk menemukan MAC Address berdasarkan IP Address tujuan dalam jaringan IPv4 lokal.
3. MAC Address dapat membantu administrator jaringan dalam melakukan identifikasi dan troubleshooting, seperti:

- Mengidentifikasi perangkat yang terhubung ke jaringan.
- Memeriksa tabel MAC Address pada switch.
- Memeriksa perangkat melalui DHCP Lease.
- Menelusuri perangkat yang mengalami masalah konektivitas.

## 04. MAC Address vs IP Address

MAC Address dan IP Address memiliki fungsi yang berbeda, tetapi keduanya bekerja sama dalam proses komunikasi jaringan

| MAC Address                                          | IP Address                                             |
| :--------------------------------------------------- | :----------------------------------------------------- |
| Bekerja pada Layer 2 (Data Link)                     | Bekerja pada Layer 3 (Network)                         |
| Mengidentifikasi interface jaringan                  | Mengidentifikasi alamat logis interface dalam jaringan |
| Digunakan dalam pengiriman frame pada jaringan lokal | Digunakan untuk komunikasi dan routing antarjaringan   |
| Umumnya ditetapkan oleh produsen atau administrator  | Dapat diberikan secara statis atau melalui DHCP        |
| Contoh: `00:1A:2B:3C:4D:5E`                          | Contoh: `192.168.1.10`                                 |

## 05. Kesimpulan

MAC Address merupakan alamat fisik yang digunakan untuk mengidentifikasi interface jaringan dalam komunikasi pada Data Link Layer (Layer 2) model OSI. MAC Address standar memiliki panjang 48 bit atau 6 byte dan menggunakan format hexadecimal. Secara umum, MAC Address terbagi menjadi dua bagian, yaitu OUI yang mengidentifikasi organisasi atau produsen dan bagian identifikasi interface yang dialokasikan oleh produsen. MAC Address memiliki peran penting dalam komunikasi jaringan lokal, terutama dalam proses pengiriman frame Ethernet, identifikasi perangkat, serta membantu proses ARP dalam menemukan MAC Address berdasarkan IP Address. MAC Address dan IP Address saling bekerja sama dalam komunikasi jaringan, tetapi memiliki fungsi dan cara kerja yang berbeda.
