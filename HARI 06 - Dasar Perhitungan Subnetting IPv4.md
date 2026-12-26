# Dasar Perhitungan Subnetting IPv4

## 01. Pengertian

Perhitungan Subnetting merupakan proses menghitung untuk menentukan pembagian jaringan IP Address menjadi beberapa subnet yang lebih kecil. Dalam perhitungan subnetting, terdapat beberapa informasi penting yang diketahui:

1. Jumlah Subnet.
2. Jumlah Host setiap Subnet.
3. Network Address.
4. First Host.
5. Last Host.
6. Broadcast Address.
7. Block Size.

Perhitungan ini akan membantu administrator jaringan menentukan rentang IP Address yang dapat digunakan oleh perangkat dalam setiap subnet.

## 02. Rumus Dasar Subnetting

### A. Menghitung Jumlah Subnet

Rumus:

```text
Jumlah Subnet = 2^x
```

> x = merupakan jumlah bit yang dipinjam dari bagian Host ID untuk dijadikan Network ID.

Contoh:

```text
11000000
```

Jumlah 1 bit yang dipinjam adalah 2 bit.

Maka:

```text
2^2 = 4 subnet
```

Jadi jumlah subnet yang terbentuk adalah 4 subnet.

> Catatan: Perhitungan ini menggunakan jaringan induk /24 yang dibagi menjadi /26. Dua bit dipinjam dari bagian Host ID.

### B. Menghitung Jumlah Host setiap Subnet

Rumus:

```text
Total IP Address = 2^y
Usable Host = 2^y - 2
```

Keterangan:

- y = jumlah bit 0 atau host ID yang tersisa.
- Dikurang 2, karena satu alamat digunakan untuk network address dan satu alamat untuk Broadcast Address pada subnet IPv4 biasa.

contoh:

```text
11000000
```

jumlah bit 0 adalah 6 bit.

Maka:

```text
Total IP Address = 2^6 = 64
Usable Host = 64 - 2 = 62
```

Jadi, setiap subnet memiliki 64 alamat IP dengan 62 alamat yang dapat digunakan oleh host.

### C. Menghitung Block Size

Block Size merupakan jarak atau interval antara network address dalam setiap subnet.

Rumus:

```text
Block Size = 256 - Nilai octet Subnet Mask
```

Contoh:

```text
Subnet Mask = 255.255.255.192

```

Perhitungan dilakukan pada octet yang mengalami perubahan, yaitu octet terakhir.

```text
256 - 192 = 64
```

Jadi Block Size adalah 64.

Untuk menentukan Network Address, gunakan interval 64:

```text
0,64, 128,192
```

### D. Menghitung Network Address

Network Address merupakan alamat pertama yang digunakan untuk mengidentifikasi sebuah jaringan atau subnet.

Untuk menentukan Network Address, gunakan nilai Block Size sebagai interval.
Contoh:

```text
IP Address: 192.168.1.0/26
Block Size: 64
```

Maka Network Address yang terbentuk:

```
192.168.1.0
192.168.1.64
192.168.1.128
192.168.1.192
```

### E. Menghitung Broadcast Address

Broadcast Address merupakan alamat khusus yang digunakan untuk mengirimkan paket kepada seluruh host dalam satu subnet.

Rumus:

```text
Broadcast Address = Network Address Berikutnya - 1
```

Contoh:

```text
Network Address = 192.168.1.0
Block Size      = 64
```

Maka:

```text
64 - 1 = 63
```

Broadcast Address:

```text
192.168.1.63

```

### F.Menghitung First Host

First Host merupakan alamat IP pertama yang dapat digunakan oleh perangkat dalam suatu subnet.

Rumus:

```text
First Host = Network Address + 1
```

Contoh:

```text
Network Address = 192.168.1.64
```

Maka:

```text
64 + 1 = 65
```

First Host:

```text
192.168.1.65
```

### G. Menghitung Last Host

Last Host merupakan alamat IP terakhir yang dapat digunakan oleh perangkat dalam suatu subnet.

Rumus:

```text
Last Host = Broadcast Address - 1
```

Contoh:

```text
Broadcast Address = 192.168.1.127
```

Maka:

```text
127 - 1 = 126
```

Last Host:

```text
192.168.1.126
```

## 3. Contoh Perhitungan Subnneting

Diketahui:

```text
IP Address  : 192.168.1.0/26
Subnet Mask : 255.255.255.192
```

Subnet Mask dalam bentuk biner:

```text
11111111.11111111.11111111.11000000
```

Dari representasi biner tersebut diketahui:

- Network ID = 26 bit.
- Host ID = 6 bit.
- Bit yang dipinjam dari jaringan /24 = 2 bit.

### Langkah 1: Menghitung Jumlah Subnet

```text
2^2 = 4 Subnet
```

### Langkah 2: Menghitung Jumlah Host

```text
2^6 = 64 Total IP Address

64 - 2 = 62 Usable Host
```

### Langkah 3: Menghitung Block Size

```text
256 - 192 = 64
```

### Langkah 4: Menentukan Network Address

Menggunakan interval 64:

```text
0, 64, 128, 192
```

### Langkah 5: Menentukan Broadcast Address

Broadcast Address diperoleh dari Network Address berikutnya dikurangi 1.

### Langkah 6: Menentukan First Host dan Last Host

- First Host = Network Address + 1.
- Last Host = Broadcast Address - 1.

## 04. Hasil Perhitungan

Berdasarkan perhitungan di atas, diperoleh hasil sebagai berikut:

| Subnet | Network Address | First Host    | Last Host     | Broadcast     |
| :----- | :-------------- | :------------ | :------------ | :------------ |
| 1      | 192.168.1.0     | 192.168.1.1   | 192.168.1.62  | 192.168.1.63  |
| 2      | 192.168.1.64    | 192.168.1.65  | 192.168.1.126 | 192.168.1.127 |
| 3      | 192.168.1.128   | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| 4      | 192.168.1.192   | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |

## 05. Kesimpulan
Perhitungan subnetting digunakan untuk menentukan pembagian jaringan berdasarkan kebutuhan IP Address. Dengan memahami rumus jumlah subnet, jumlah host, Block Size, Network Address, First Host, Last Host, dan Broadcast Address, administrator jaringan dapat menentukan rentang IP Address yang tersedia dalam setiap subnet.