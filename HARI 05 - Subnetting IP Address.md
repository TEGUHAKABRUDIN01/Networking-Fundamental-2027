# Subnetting

## 01. Pengertian Subnneting

Subnneting adalah proses membagi sebuah jaringan IP Address menjadi beberapa jaringan yang lebih kecil (subnet).

Subnneting digunakan untuk untuk mengoptimalkan penggunaan IP Address, mengatur lalu lintas jaringan, serta mempermudah pengelolaan dan segmentasi jaringan.

Dalam proses subnetting, **Subnek Mask** digunakan untuk menentukan bagian Network ID dan Host ID dari sebuah IP Address.

## 02. Pengertian Subnet Mask

Subnet mask merupakan nilai 32-bit yang digunakan untuk membedakan bagian Network ID dan Host ID pada sebuah IPv4 Address (Internet Protocl Version 4 Address).

Subnek mask terdiri dari empat block atau yang biasa disebut dengan octet. Setiap octet memiliki panjang 8 bit sehingga total keseluruhan adalah 32 bit.

Contoh:

```text
Subnet Mask : 255.255.255.0
Biner       : 11111111.11111111.11111111.00000000
Network     : 24 bit
Host        : 8 bit
Total       : 32 bit
```

Dalam representasi biner Subnet Mask:

- Bit 1 menunjukan bagian Network ID.
- Bit 0 menunjukan bagin Host ID.

Dengan demikian, Subnet Mask membantu perangkat jaringan menentukan suatu IP Address berada dalam jaringan sama atau jaringan yang berbeda.

## 03. Mengapa Menggunakan Subnetting?

Subnneting memiliki beberapa manfaat dalam pengelolaan jaringan:

1. Mengalokasikan IP Address sesuai kebutuhan jumlah perangkat dalam setiap jaringan sehingga mengurangi pemborosan alamat IP.
2. Mempermudah administrator dalam mengelola dan membagi jaringan berdasarkan kebutuhan tertentu.
3. Membatasi area broadcast sehingga lalu lintas broadcast tidak menyebar ke seluruh jaringan.
4. Membantu melakukan segmentasi jaringan sehingga komunikasi antar-subnet dapat dikontrol menggunakan firewall atau Access Control List (ACL).
5. Mengurangi beban broadcast pada setiap subnet sehingga pengelolaan lalu lintas jaringan menjadi lebih efisien.

## 04. Tujuan Subnneting

Tujuan utama dari subnneting adalah membagi satu jaringan menjadi beberapa jaringan yang lebih kecil agar penggunaan IP Address dan pengelolaan jaringan menjadi efisien. Beberapa tujuan lainya dari subnetting:

1. Mendefinisikan batas jaringan dan pengalamatan IP.
2. Membagi satu jaringan menjadi beberapa subnet yang lebih kecil.
3. Menentukan apakah suatu host berada dalam jaringan yang sama atau berbeda.
4. Mengefisienkan alokasi IP Address berdasarkan kebutuhan perangkat.
5. Mempermudah pengelolaan dan segmentasi jaringan.
6. Membantu meningkatkan keamanan melalui pemisahan jaringan.

## 05. Fungsi Subnneting

1. Membatasi penyebaran broadcast dalam setiap subnet.
2. Mengurangi lalu lintas broadcast yang tidak diperlukan dalam suatu jaringan.
3. Mempermudah administrator dalam mengelola perangkat berdasarkan kelompok atau kebutuhan tertentu.
4. Membantu menentukan ukuran jaringan berdasarkan jumlah perangkat yang membutuhkan alamat IP.

## 06. Subnek Mask berdasakan Kelas IP Address

Dalam sistem pengalamatan IPv4 Classful, terdapat tiga kelas IP Address yang umum dipelajari dalam subnetting, yaitu kelas A, B, dan C.

| Kelas | Default Subnet Mask | CIDR  | Pembagian                      |
| :---- | :------------------ | :---- | :----------------------------- |
| **A** | `255.0.0.0`         | `/8`  | `Network.Node.Node.Node`       |
| **B** | `255.255.0.0`       | `/16` | `Network.Network.Node.Node`    |
| **C** | `255.255.255.0`     | `/24` | `Network.Network.Network.Node` |

Contoh IP Address berdasarkan kelas:

- Kelas A: 10.0.0.0
- Kelas B: 172.16.0.0
- Kelas C: 192.168.1.0

> Pembagian kelas IP Address merupakan konsep Classful Addressing. Dalam jaringan modern, pengalokasian IP Address lebih banyak menggunakan CIDR (Classless Inter-Domain Routing), yang memungkinkan penggunaan prefix secara lebih fleksibel tanpa harus mengikuti batas kelas A, B, atau C.

## 07. Kesimpulan

Subnetting merupakan proses membagi sebuah jaringan IP Address menjadi beberapa jaringan yang lebih kecil untuk mengoptimalkan penggunaan alamat IP, mengatur lalu lintas jaringan, dan mempermudah pengelolaan jaringan.

Pemahaman mengenai subnetting menjadi dasar penting sebelum mempelajari perhitungan Network Address, First Host, Last Host, dan Broadcast Address.
