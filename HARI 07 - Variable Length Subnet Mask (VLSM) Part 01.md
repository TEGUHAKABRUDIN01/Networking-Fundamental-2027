# Variable Length Subnet Mask (VLSM)

## 01. Pengertian

**VLSM (Variable Length Subnet Mask)** adalah teknik subnetting yang memungkinkan sebuah network dibagi menjadi beberapa subnet dengan panjang subnet mask (prefix) yang berbeda-beda, sesuai dengan kebutuhan jumlah host pada setiap subnet.

Tujuan utama VLSM adalah mengoptimalkan penggunaan alamat IP agar alokasi alamat lebih efisien dan tidak banyak alamat yang terbuang.

Contohnya, sebuah perusahaan memiliki tiga departemen dengan kebutuhan host yang berbeda:

| Departemen | Kebutuhan host |
| ---------- | -------------: |
| IT         |            100 |
| HR         |             50 |
| Finance    |             10 |

Dengan VLSM, setiap departemen dapat memperoleh subnet dengan ukuran yang sesuai:

| Departemen | Prefix | Subnet mask     | Usable host |
| ---------- | -----: | --------------- | ----------: |
| IT         |    /25 | 255.255.255.128 |         126 |
| HR         |    /26 | 255.255.255.192 |          62 |
| Finance    |    /28 | 255.255.255.240 |          14 |

Setiap subnet memiliki prefix yang berbeda karena kebutuhan host masing-masing departemen juga berbeda

## 02. Perbedaan FLSM dan VLSM

### FLSM (Fixed Length Subnet Mask)

FLSM membagi network menjadi beberapa subnet dengan ukuran dan prefix yang sama.

Contoh:

- Subnet 1: `/26`
- Subnet 2: `/26`
- Subnet 3: `/26`

Semua subnet mempunyai jumlah alamat IP yang sama, meskipun kebutuhan host setiap bagian jaringan mungkin berbeda.

### VLSM (Variable Length Subnet Mask)

VLSM memungkinkan setiap subnet menggunakan prefix yang berbeda.

Contoh:

- Subnet IT: `/25`
- Subnet HR: `/26`
- Subnet Finance: `/28`

Ukuran subnet disesuaikan dengan kebutuhan host. Karena itu, VLSM dapat menggunakan ruang alamat IP dengan lebih efisien.

| Aspek            | FLSM                           | VLSM                |
| ---------------- | ------------------------------ | ------------------- |
| Panjang prefix   | Sama untuk semua subnet        | Dapat berbeda       |
| Ukuran subnet    | Sama                           | Dapat berbeda       |
| Alokasi alamat   | Kurang fleksibel               | Lebih fleksibel     |
| Efisiensi alamat | Dapat menyisakan banyak alamat | Dapat lebih efisien |

## 03. Konsep dasar yang perlu dipahami

Sebelum menghitung VLSM, pahami istilah berikut:

- **Network Address:** alamat pertama yang mengidentifikasi sebuah subnet. Alamat ini tidak diberikan kepada host biasa.
- **First Usable IP:** alamat host pertama yang dapat digunakan.
- **Last Usable IP:** alamat host terakhir yang dapat digunakan.
- **Broadcast Address:** alamat terakhir pada subnet IPv4 yang digunakan untuk mengirim paket ke seluruh host dalam subnet tersebut.
- **Prefix:** angka setelah tanda `/`, misalnya `/26`.
- **Subnet Mask:** mask 32-bit yang menentukan bagian network dan host.
- **Block Size:** jarak antar-Network Address yang berurutan pada oktet tempat subnetting berlangsung.

## 04. Rumus dasar VLSM

### Menentukan Jumlah bit host

Gunakan rumus:

`2^h - 2 >= jumlah host yang dibutuhkan`

> Keterangan:
>
> - **h** adalah jumlah bit host.
> - Pengurangan 2 digunakan untuk Network Address dan Broadcast Address pada subnet IPv4 biasa.

Pilih nilai `h` terkecil yang masih dapat memenuhi kebutuhan host.

Contoh: sebuah departemen membutuhkan 50 host.

- `2^5 - 2 = 30` host, tidak cukup.
- `2^6 - 2 = 62` host, cukup.

Maka jumlah bit host adalah 6.

### Menentukan Prefix

IPv4 memiliki panjang 32 bit.
`Prefix = 32 - jumlah bit host`

Untuk contoh 50 host:
`32 - 6 = 26`

Jadi prefix yang digunakan adalah `/26`.

### Menghitung total alamat dan usable host

- Total alamat IP: `2^h`
- Usable host pada subnet IPv4 biasa: `2^h - 2`

Contoh `/26` memiliki 6 bit host:

- Total alamat: `2^6 = 64`
- Usable host: `64 - 2 = 62`

> **Catatan:** aturan pengurangan dua alamat berlaku untuk subnet IPv4 biasa. Prefix khusus seperti `/31` pada point-to-point dan `/32` untuk satu alamat memiliki penggunaan khusus.

## 05. Tabel prefix, subnet mask, dan kapasitas host

| Prefix | Subnet mask     | Bit host | Total IP | Usable host |
| ------ | --------------- | -------: | -------: | ----------: |
| /24    | 255.255.255.0   |        8 |      256 |         254 |
| /25    | 255.255.255.128 |        7 |      128 |         126 |
| /26    | 255.255.255.192 |        6 |       64 |          62 |
| /27    | 255.255.255.224 |        5 |       32 |          30 |
| /28    | 255.255.255.240 |        4 |       16 |          14 |
| /29    | 255.255.255.248 |        3 |        8 |           6 |
| /30    | 255.255.255.252 |        2 |        4 |           2 |

> Semakin besar angka prefix, semakin sedikit bit host dan semakin kecil ukuran subnet.

## 06. Block Size

Block Size menunjukkan jarak antar-Network Address dalam satu oktet subnetting.

Untuk subnetting pada oktet terakhir, rumus sederhananya:

`Block Size = 256 - nilai oktet subnet mask`

Contoh `/26`:

- Subnet mask: `255.255.255.192`
- Oktet subnet mask: `192`
- Block Size: `256 - 192 = 64`

Kelipatan block size:
`0, 64, 128, 192`

Angka tersebut adalah kandidat Network Address pada oktet terakhir, bukan daftar seluruh alamat host.

Contoh rentang subnet `/26`:
| Network Address | Broadcast Address |
|---|---|
| 192.168.10.0 | 192.168.10.63 |
| 192.168.10.64 | 192.168.10.127 |
| 192.168.10.128 | 192.168.10.191 |
| 192.168.10.192 | 192.168.10.255 |

Untuk subnetting yang terjadi pada oktet selain oktet terakhir, hitung block size pada oktet subnet mask yang berubah dari 255.

## 07. Langkah - langkah mengerjakan VLSM

Gunakan urutan berikut ketika membagi sebuah network:

1. Catat network utama dan kebutuhan host setiap subnet.
2. Urutkan kebutuhan host dari terbesar ke terkecil.
3. Tentukan jumlah bit host dan prefix untuk setiap kebutuhan.
4. Tentukan subnet mask dan block size setiap subnet.
5. Alokasikan subnet terbesar terlebih dahulu, dimulai dari network address yang tersedia.
6. Tentukan Network Address, First Usable IP, Last Usable IP, dan Broadcast Address setiap subnet.
7. Alokasikan subnet berikutnya dari alamat setelah subnet sebelumnya, dengan memastikan alamat tersebut sesuai batas subnet berikutnya.
8. Periksa agar seluruh subnet tidak saling overlap dan masih berada di dalam network utama.

> **Penting:** Network Address subnet berikutnya harus mengikuti kelipatan block size subnet tersebut. Jangan sekadar mengambil alamat setelah broadcast tanpa memeriksa batas subnet yang valid.

## 08. Contoh perhitungan VLSM

Diketahui network utama:
`192.168.20.0/24`

Kebutuhan host:

| Departemen | Kebutuhan host |
| ---------- | -------------: |
| Marketing  |             60 |
| Accounting |             25 |
| IT Support |             12 |

### Menentukan prefix

**Marketing membutuhkan 60 host**

- `2^5 - 2 = 30`, tidak cukup.
- `2^6 - 2 = 62`, cukup.
- Prefix: `32 - 6 = /26`.

**Accounting membutuhkan 25 host**

- `2^4 - 2 = 14`, tidak cukup.
- `2^5 - 2 = 30`, cukup.
- Prefix: `32 - 5 = /27`.

**IT Support membutuhkan 12 host**

- `2^3 - 2 = 6`, tidak cukup.
- `2^4 - 2 = 14`, cukup.
- Prefix: `32 - 4 = /28`.

### Mengalokasikan subnet

Alokasikan berdasarkan kebutuhan terbesar terlebih dahulu.

| Departemen | Prefix | Subnet mask     | Block size |
| ---------- | -----: | --------------- | ---------: |
| Marketing  |    /26 | 255.255.255.192 |         64 |
| Accounting |    /27 | 255.255.255.224 |         32 |
| IT Support |    /28 | 255.255.255.240 |         16 |

**Subnet 1 — Marketing**

Network Address dimulai dari `192.168.20.0`.

| Keterangan        | Alamat        |
| ----------------- | ------------- |
| Network Address   | 192.168.20.0  |
| First Usable IP   | 192.168.20.1  |
| Last Usable IP    | 192.168.20.62 |
| Broadcast Address | 192.168.20.63 |

**Subnet 2 — Accounting**
Marketing berakhir pada `192.168.20.63`. Subnet `/27` memiliki block size 32. Network Address valid berikutnya adalah `192.168.20.64`.

| Keterangan        | Alamat        |
| ----------------- | ------------- |
| Network Address   | 192.168.20.64 |
| First Usable IP   | 192.168.20.65 |
| Last Usable IP    | 192.168.20.94 |
| Broadcast Address | 192.168.20.95 |

**Subnet 3 — IT Support**

Accounting berakhir pada `192.168.20.95`. Subnet `/28` memiliki block size 16. Network Address valid berikutnya adalah `192.168.20.96`.

| Keterangan        | Alamat         |
| ----------------- | -------------- |
| Network Address   | 192.168.20.96  |
| First Usable IP   | 192.168.20.97  |
| Last Usable IP    | 192.168.20.110 |
| Broadcast Address | 192.168.20.111 |

### Rekapitulasi

| Departemen     | Network Address | First Usable  | Last Usable    | Broadcast      |
| -------------- | --------------- | ------------- | -------------- | -------------- |
| Marketing /26  | 192.168.20.0    | 192.168.20.1  | 192.168.20.62  | 192.168.20.63  |
| Accounting /27 | 192.168.20.64   | 192.168.20.65 | 192.168.20.94  | 192.168.20.95  |
| IT Support /28 | 192.168.20.96   | 192.168.20.97 | 192.168.20.110 | 192.168.20.111 |

Sisa ruang alamat yang belum dialokasikan:

`192.168.20.112 – 192.168.20.255`

## 9. Perbedaan istilah yang sering tertukar

| Istilah           | Makna                                  |
| ----------------- | -------------------------------------- |
| Block Size        | Jarak antar-Network Address            |
| Total IP          | Seluruh alamat dalam subnet            |
| Usable Host       | Alamat yang dapat digunakan host biasa |
| Network Address   | Identitas subnet                       |
| Broadcast Address | Alamat broadcast subnet                |

Contoh `/26`:

- Block Size: 64.
- Total IP: 64.
- Usable Host: 62.
- Network Address: `192.168.30.128`.
- First Usable IP: `192.168.30.129`.
- Last Usable IP: `192.168.30.190`.
- Broadcast Address: `192.168.30.191`.

Jumlah alamat dari First Usable IP sampai Last Usable IP dihitung secara inklusif:

`190 - 129 + 1 = 62 usable IP`

## 10. Kesalahan yang perlu dihindari

1. Mengalokasikan subnet dari kebutuhan host terkecil terlebih dahulu.
2. Menganggap Block Size sama dengan jumlah usable host.
3. Menganggap semua kelipatan block size adalah alamat host; kelipatan tersebut merupakan kandidat Network Address.
4. Menggunakan Broadcast Address sebagai alamat host.
5. Menentukan Network Address berikutnya tanpa memperhatikan batas block size subnet baru.
6. Membuat subnet yang saling overlap atau keluar dari rentang network utama.
