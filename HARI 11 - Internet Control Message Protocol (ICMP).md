# Internet Control Message Protocol

## 01. Pengertian

**Internet Control Message Protocol (ICMP)** adalah protokol jaringan yang digunakan untuk mengirimkan pesan kontrol dan laporan kesalahan dalam komunikasi berbasis IP.

ICMP bekerja bersama Internet Protocol (IP). Dalam model TCP/IP, ICMP berada pada **Internet Layer**. Dalam model OSI, ICMP umumnya dikaitkan dengan **Network Layer (Layer 3)**.

ICMP bukan protokol untuk mengirimkan data aplikasi seperti HTTP atau FTP. Fungsinya adalah membantu perangkat jaringan mengetahui kondisi komunikasi dan melaporkan masalah yang terjadi saat paket IP dikirimkan.

ICMP dapat digunakan oleh berbagai perangkat, seperti:

- Komputer atau host.
- Server.
- Router.
- Perangkat jaringan lainnya.

## 02. Fungsi Utama ICMP

ICMP memiliki dua fungsi utama:

### A. Error Reporting

ICMP mengirimkan pesan ketika terjadi kondisi tertentu yang menghambat pengiriman paket IP.

Contohnya:

- Destination Unreachable: tujuan tidak dapat dijangkau.
- Time Exceeded: nilai TTL paket telah habis.
- Fragmentation Needed: paket IPv4 perlu dipecah, tetapi fragmentasi tidak diperbolehkan.
- Parameter Problem: terdapat masalah pada header IP.

### B. Network Diagnostic

ICMP membantu administrator atau pengguna memeriksa konektivitas dan jalur komunikasi jaringan.

Contoh penggunaan:

- `ping` untuk menguji apakah suatu host merespons.
- `traceroute` atau `tracert` untuk melihat hop yang dilewati paket menuju tujuan.

> **Catatan:** ICMP tidak menjamin pengiriman paket dan tidak membuat IP menjadi protokol yang reliable. ICMP hanya menyediakan pesan kontrol dan informasi diagnostik.

## 03. ICMP untuk Ping

Perintah `ping` menggunakan pesan ICMP Echo Request dan Echo Reply.

| ICMP Type | Nama         | Fungsi                              |
| --------- | ------------ | ----------------------------------- |
| 8         | Echo Request | Permintaan yang dikirim oleh sumber |
| 0         | Echo Reply   | Balasan dari host tujuan            |

Contoh pada Windows PowerShell atau Command Prompt:

```
powershell
ping 8.8.8.8
```

Alur komunikasi:

```text
Komputer A                         Host Tujuan
    |                                  |
    |---- ICMP Echo Request (Type 8) ->|
    |                                  |
    |<--- ICMP Echo Reply (Type 0) ----|
    |                                  |
```

Jika komputer menerima Echo Reply, berarti host tujuan merespons permintaan ICMP melalui jalur jaringan tersebut.

> **Penting:** Jika `ping` tidak mendapatkan balasan, bukan berarti host tujuan pasti mati atau tidak terhubung. Kemungkinan ICMP diblokir oleh firewall, respons ICMP dinonaktifkan, atau terjadi masalah pada jalur jaringan

## 04. ICMP untuk Traceroute

`traceroute` digunakan untuk mengetahui jalur atau perangkat perantara (_hop_) yang dilewati paket menuju alamat tujuan.

Traceroute memanfaatkan nilai **TTL (Time To Live)** pada IPv4.

Contoh pada Windows:

```
powershell
tracert 8.8.8.8
```

**Gambaran proses:**

1. Komputer mengirim probe dengan TTL = 1.
2. Router pertama mengurangi TTL hingga 0.
3. Router membuang paket dan biasanya mengirim ICMP **Time Exceeded (Type 11)**.
4. Komputer mengirim probe berikutnya dengan TTL = 2.
5. Proses berulang untuk menemukan hop berikutnya hingga tujuan tercapai atau batas percobaan berakhir.

```text
Source          Router 1        Router 2        Destination
  |                |               |                 |
  |-- TTL = 1 ---->|               |                 |
  |<-- Time Exceeded (Type 11) ----|                 |
  |                |               |                 |
  |-- TTL = 2 -------------------->|                 |
  |<---------------- Time Exceeded (Type 11) --------|
  |                |               |                 |
  |-- Probe dengan TTL berikutnya ----------------->|
```

> **Catatan:** Tidak semua implementasi traceroute menggunakan ICMP sebagai probe.

- Windows `tracert` menggunakan ICMP Echo Request.
- Linux `traceroute` secara default umumnya menggunakan probe UDP.
- Linux `traceroute -I` menggunakan probe ICMP Echo Request.

Pesan ICMP Time Exceeded dari router digunakan untuk mengidentifikasi hop perantara.

## 05. Jenis ICMP yang Perlu Diketahui

Berikut beberapa ICMP Type yang umum dijumpai pada ICMPv4:

| Type | Nama                    | Keterangan                                             |
| ---: | ----------------------- | ------------------------------------------------------ |
|    0 | Echo Reply              | Balasan terhadap Echo Request                          |
|    3 | Destination Unreachable | Tujuan atau layanan tidak dapat dijangkau              |
|    8 | Echo Request            | Permintaan untuk menguji respons host                  |
|   11 | Time Exceeded           | TTL habis atau waktu pemrosesan fragmentasi terlampaui |
|   12 | Parameter Problem       | Masalah pada header IP                                 |

> ICMP memiliki pasangan **Type** dan **Code**. Type menunjukkan kategori pesan, sedangkan Code memberikan rincian kondisi yang lebih spesifik.

## 06. Kesimpulan

ICMP merupakan protokol kontrol yang bekerja bersama IP untuk melaporkan kondisi dan masalah komunikasi jaringan.

Hal penting yang perlu diingat:

1. ICMP digunakan untuk **error reporting** dan **network diagnostics**.
2. ICMP dapat digunakan oleh host, server, dan router.
3. `ping` menggunakan ICMP Echo Request dan Echo Reply.
4. `traceroute` memanfaatkan TTL dan pesan ICMP Time Exceeded untuk mengidentifikasi hop.
5. ICMP tidak menjamin pengiriman paket IP.
6. Dalam SOC, pola ICMP dapat membantu mendeteksi aktivitas seperti Ping Sweep, ICMP Flood, dan ICMP Tunneling.
