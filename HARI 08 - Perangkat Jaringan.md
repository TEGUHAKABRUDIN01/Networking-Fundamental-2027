# Perangkat Jaringan Komputer (Network Device)

## 01. Pengertian

Perangkat jaringan komputer (Network Devices) merupakan perangkat keras yang digunakan untuk membangun, menghubungkan, mengelola, dan mengatur komunikasi antarperangkat dalam sebuah jaringan komputer.

Setiap perangkat jaringan memiliki fungsi yang berbeda, tergantung pada bagaimana data dikirimkan, diteruskan, dan diterima dalam jaringan.

Macam - macam perangkat Jaringan yang biasa dipakai:

1. Router
2. Switch
3. Hub
4. Modem
5. Wireless Access Point (AP)

## 02. Router

Router adalah perangkat jaringan yang berfungsi meneruskan paket data antarjaringan yang berbeda menggunakan alamat IP.

Router ini bekerja pada Layer 3 Network Layer di OSI Layer.

Router menentukan jalur yang sesuai agar paket data dapat mencapai alamat tujuan dengan menggunakan Routing Table dan protokol routing.

**Fungsi Utama**

1. Menghubungkan dua atau lebih jaringan yang berbeda.
2. Meneruskan paket berdasarkan alamat IP tujuan.
3. Menentukan jalur terbaik untuk pengiriman paket data.
4. Menghubungkan jaringan lokal (LAN) dengan jaringan eksternal seperti Internet.
5. Mendukung Static Routing dan Dynamic Routing.

**Contoh Penggunaan Router:**

Router digunakan untuk menghubungkan jaringan rumah atau kantor dengan Internet sehingga perangkat dalam jaringan lokal dapat berkomunikasi dengan jaringan luar.

## 03. Switch

Switch adalah perangkat jaringan yang berfungsi menghubungkan beberapa perangkat dalam satu jaringan lokal (LAN).

Switch meneruskan frame Ethernet berdasarkan alamat MAC dan menggunakan MAC Address Table untuk menentukan port tujuan.

Switch ini bekerja pada Layer 2 Data Link Layer di OSI Layer.

Berbeda dengan hub, switch dapat meneruskan frame ke port tujuan tertentu apabila alamat MAC tujuan sudah diketahui.

**Fungsi Utama:**

1. Menghubungkan beberapa perangkat dalam satu jaringan LAN.
2. Meneruskan frame berdasarkan alamat MAC.
3. Mempelajari dan menyimpan MAC Address Table.
4. Mengurangi lalu lintas jaringan yang tidak diperlukan dibandingkan hub.
5. Mendukung konfigurasi VLAN pada managed switch.
6. Menyediakan fitur tambahan seperti Port Security dan pemantauan lalu lintas jaringan.

**Jenis-Jenis Switch:**

- Unmanaged Switch: Switch yang dapat digunakan tanpa memerlukan konfigurasi manual.

- Managed Switch: Switch yang menyediakan fitur konfigurasi dan pengelolaan jaringan lebih lanjut, seperti VLAN dan Port Security.

**Contoh Penggunaan Switch:**

Switch digunakan untuk menghubungkan komputer, printer, dan server dalam jaringan kantor.

## 04. Hub

Hub adalah perangkat jaringan dasar yang berfungsi menghubungkan beberapa perangkat dalam satu jaringan LAN.

Ketika menerima data melalui salah satu port, hub akan mengulang sinyal tersebut ke seluruh port lainnya tanpa memeriksa alamat MAC tujuan.

Akibatnya, seluruh perangkat yang terhubung akan menerima sinyal tersebut, meskipun data sebenarnya tidak ditujukan kepada perangkat mereka.

Switch ini bekerja pada Layer 1 Physical Layer di OSI Layer.

**Fungsi Utama:**

1. Menghubungkan beberapa perangkat dalam satu jaringan LAN.
2. Mengulang sinyal yang diterima ke seluruh port lainnya.
3. Tidak mengenali alamat MAC tujuan.
4. Tidak memiliki MAC Address Table.

**Kekurangan Hub:**

- Menghasilkan lalu lintas jaringan yang tidak diperlukan.
- Bandwidth digunakan bersama oleh perangkat yang terhubung.
- Menggunakan satu collision domain.
- Kurang efisien dibandingkan switch modern.

**Contoh Penggunaan Hub:**
Hub Ethernet digunakan pada jaringan komputer generasi lama untuk menghubungkan beberapa komputer dalam satu jaringan lokal.

> Catatan: Saat ini, penggunaan hub sudah banyak digantikan oleh switch karena switch memiliki kemampuan meneruskan data secara lebih efisien.

## 05. Modem

Modem (Modulator-Demodulator) adalah perangkat jaringan yang berfungsi mengubah data digital menjadi sinyal yang sesuai untuk dikirimkan melalui media komunikasi tertentu dan mengubah sinyal yang diterima kembali menjadi data digital.

Modem menjadi penghubung antara jaringan pelanggan dengan infrastruktur Internet Service Provider (ISP).

**Fungsi Utama:**

- Melakukan proses modulasi dan demodulasi.
- Memungkinkan komunikasi melalui media transmisi tertentu.
- Menghubungkan perangkat pelanggan dengan infrastruktur ISP.
- Mengubah sinyal sesuai teknologi komunikasi yang digunakan.

**Jenis - jenis Modem:**

- DSL Modem
- Cable Modem
- Fiber ONT (Optical Network Terminal)
- Cellular Modem

**Contoh Penggunaan:**

Cable modem digunakan untuk menghubungkan jaringan rumah dengan ISP melalui kabel koaksial.

Catatan: Modem dan router memiliki fungsi yang berbeda. Namun, pada perangkat modern, kedua fungsi tersebut sering digabungkan dalam satu perangkat.

## 06. Wireless Access Point (AP)

Wireless Access Point adalah perangkat jaringan yang berfungsi menyediakan konektivitas nirkabel kepada perangkat dalam jaringan lokal (LAN).

Access Point terhubung dengan jaringan kabel, biasanya melalui Ethernet Switch, kemudian memancarkan sinyal Wi-Fi agar perangkat seperti laptop dan smartphone dapat terhubung ke jaringan.

Beberapa Access Point dapat dipasang di area yang berbeda untuk memperluas jangkauan jaringan nirkabel dan mendukung perpindahan perangkat antar-AP (roaming).

**Fungsi Utama:**

- Menyediakan konektivitas Wi-Fi.
- Menghubungkan perangkat nirkabel dengan jaringan LAN kabel.
- Memperluas jangkauan jaringan nirkabel.
- Mendukung beberapa perangkat wireless secara bersamaan.
- Mendukung roaming apabila dikonfigurasi sebagai bagian dari jaringan wireless yang terintegrasi.

**Contoh Penggunaanya:**
Access Point digunakan di kantor untuk menyediakan koneksi Wi-Fi di beberapa ruangan atau lantai sehingga laptop dan smartphone dapat terhubung ke jaringan perusahaan.

> Catatan: Access Point berbeda dengan router. Access Point berfungsi menyediakan akses jaringan secara nirkabel, sedangkan router berfungsi meneruskan paket data antarjaringan yang berbeda.

## 7. Perbandingan Perangkat Jaringan

| Perangkat        | Fungsi Utama                      | Identifikasi          |
| :--------------- | :-------------------------------- | :-------------------- |
| **Router**       | Menghubungkan jaringan berbeda    | IP Address            |
| **Switch**       | Menghubungkan perangkat dalam LAN | MAC Address           |
| **Hub**          | Mengulang sinyal ke seluruh port  | Tidak mempelajari MAC |
| **Modem**        | Mengubah sinyal untuk komunikasi  | Modulasi/Demodulasi   |
| **Access Point** | Menyediakan koneksi nirkabel      | Wi-Fi                 |

## 08. Kesimpulan

Setiap perangkat jaringan memiliki fungsi yang berbeda dalam membangun infrastruktur jaringan komputer.

- Router: Menghubungkan jaringan berbeda dan meneruskan paket menggunakan alamat IP.

- Switch: Menghubungkan perangkat dalam satu LAN dan meneruskan frame menggunakan alamat MAC.

- Hub: Mengulang sinyal yang diterima ke seluruh port yang terhubung.

- Modem: Melakukan modulasi dan demodulasi agar data dapat dikirimkan melalui media komunikasi.

- Wireless Access Point: Menyediakan konektivitas nirkabel agar perangkat dapat terhubung dengan jaringan LAN.
