# Jarkom-Modul-5-2026-K-19

## Anggota Kelompok

| Nama | NRP |
| --- | --- |
| Ni Putu Maqueenta Wijaya | 5027251004 |
| Malikha Syafira Dewi | 5027251032 |

## Pembahasan

## Soal 1. Pembagian alamat dengan VLSM
![img](assets/soal_1.png)<br>
Prefix kelompok `10.73.0.0/16` dibagi untuk 17 LAN dan 16 link antar-router, sehingga totalnya 33 subnet. Subnet diurutkan dari kebutuhan host terbesar ke terkecil, lalu setiap segmen mendapat prefix terkecil yang masih memuat kebutuhan tersebut.

Sebagai contoh perhitungan, segmen Lab menampung Entry-Plug, Dummy-Plug, dan gateway Ritsuko, jadi butuh 3 alamat host. Jumlah host yang bisa dipakai adalah `2^n - 2`, sehingga `2^2 - 2 = 2` alamat belum cukup dan `2^3 - 2 = 6` alamat cukup. Prefix yang dipakai adalah `32 - 3 = 29`, jadi segmennya `10.73.4.32/29` dengan gateway `10.73.4.33` dan broadcast `10.73.4.39`, menyisakan 3 alamat.

**17 LAN**

| Subnet | Prefix | Gateway | Broadcast | IP terpakai | Sisa |
| --- | --- | --- | --- | --- | --- |
| Quarters (Rei) | `10.73.0.0/23` | `10.73.0.1` | `10.73.1.255` | `.1`, `.2` | 508 |
| Comm-Net (Hikari) | `10.73.2.0/24` | `10.73.2.1` | `10.73.2.255` | `.1`, `.2` | 252 |
| Hangar-Crew (Yui) | `10.73.3.0/25` | `10.73.3.1` | `10.73.3.127` | `.1`, `.2` | 124 |
| Sachiel (Kensuke) | `10.73.3.128/26` | `10.73.3.129` | `10.73.3.191` | `.129`, `.130` | 60 |
| Medic-Bay (Maya) | `10.73.3.192/27` | `10.73.3.193` | `10.73.3.223` | `.193`, `.194`, `.195` | 27 |
| Relay-Node (Kaworu) | `10.73.3.224/27` | `10.73.3.225` | `10.73.3.255` | `.225`, `.226` | 28 |
| Garden-Staff (Shinji) | `10.73.4.0/28` | `10.73.4.1` | `10.73.4.15` | `.1`, `.2` | 12 |
| Dock-Crew (Mari) | `10.73.4.16/28` | `10.73.4.17` | `10.73.4.31` | `.17`, `.18` | 12 |
| Lab (Ritsuko) | `10.73.4.32/29` | `10.73.4.33` | `10.73.4.39` | `.33`, `.34`, `.37` | 3 |
| Terminal/MAGI (Fuyutsuki) | `10.73.4.40/29` | `10.73.4.41` | `10.73.4.47` | `.41` sampai `.44` | 2 |
| Cage (Misato) | `10.73.4.48/29` | `10.73.4.49` | `10.73.4.55` | `.49` sampai `.52` | 2 |
| Dogma (Toji) | `10.73.4.56/29` | `10.73.4.57` | `10.73.4.63` | `.57` sampai `.59` | 3 |
| Monolith (Shigeru) | `10.73.4.64/29` | `10.73.4.65` | `10.73.4.71` | `.65` sampai `.67` | 3 |
| Radar-Array (Makoto) | `10.73.4.72/29` | `10.73.4.73` | `10.73.4.79` | `.73`, `.74` | 4 |
| Archive-Vault (Asuka) | `10.73.4.80/30` | `10.73.4.81` | `10.73.4.83` | `.81`, `.82` | 0 |
| Intel (Kaji) | `10.73.4.84/30` | `10.73.4.85` | `10.73.4.87` | `.85`, `.86` | 0 |
| Tokyo3-Core (Gendou) | `10.73.4.88/30` | `10.73.4.89` | `10.73.4.91` | `.89`, `.90` | 0 |

**16 link antar-router**

| Link | Prefix | Ujung A | Ujung B |
| --- | --- | --- | --- |
| Gendou ke Shigeru | `10.73.4.92/30` | `10.73.4.93` | `10.73.4.94` |
| Gendou ke Asuka | `10.73.4.96/30` | `10.73.4.97` | `10.73.4.98` |
| Gendou ke Fuyutsuki | `10.73.4.100/30` | `10.73.4.101` | `10.73.4.102` |
| Gendou ke Kaji | `10.73.4.104/30` | `10.73.4.105` | `10.73.4.106` |
| Gendou ke Yui | `10.73.4.108/30` | `10.73.4.109` | `10.73.4.110` |
| Gendou ke Misato | `10.73.4.112/30` | `10.73.4.113` | `10.73.4.114` |
| Gendou ke Hikari | `10.73.4.116/30` | `10.73.4.117` | `10.73.4.118` |
| Asuka ke Kensuke | `10.73.4.120/30` | `10.73.4.121` | `10.73.4.122` |
| Asuka ke Ritsuko | `10.73.4.124/30` | `10.73.4.125` | `10.73.4.126` |
| Fuyutsuki ke Toji | `10.73.4.128/30` | `10.73.4.129` | `10.73.4.130` |
| Fuyutsuki ke Maya | `10.73.4.132/30` | `10.73.4.133` | `10.73.4.134` |
| Yui ke Shinji | `10.73.4.136/30` | `10.73.4.137` | `10.73.4.138` |
| Yui ke Rei | `10.73.4.140/30` | `10.73.4.141` | `10.73.4.142` |
| Yui ke Mari | `10.73.4.144/30` | `10.73.4.145` | `10.73.4.146` |
| Hikari ke Kaworu | `10.73.4.148/30` | `10.73.4.149` | `10.73.4.150` |
| Shigeru ke Makoto | `10.73.4.152/30` | `10.73.4.153` | `10.73.4.154` |

**Pohon IP**

```
10.73.0.0/16
|-- 10.73.0.0/23    Quarters                 510 host
|-- 10.73.2.0/24    Comm-Net                 254 host
|-- 10.73.3.0/25    Hangar-Crew              126 host
|-- 10.73.3.128/26  Sachiel                   62 host
|-- 10.73.3.192/27  Medic-Bay / Pen-Pen       30 host
|-- 10.73.3.224/27  Relay-Node                30 host
|-- 10.73.4.0/28    Garden-Staff              14 host
|-- 10.73.4.16/28   Dock-Crew                 14 host
|-- 10.73.4.32/29   Lab (Dummy-Plug)           6 host   <-- awal jalur
|-- 10.73.4.40/29   Terminal / MAGI            6 host
|-- 10.73.4.48/29   Cage (Unit-00/01/02)       6 host
|-- 10.73.4.56/29   Dogma (Lilith/Adam)        6 host
|-- 10.73.4.64/29   Monolith (Armisael)        6 host   <-- akhir jalur
|-- 10.73.4.72/29   Radar-Array                6 host
|-- 10.73.4.80/30   Archive-Vault              2 host
|-- 10.73.4.84/30   Intel / Spy                2 host
|-- 10.73.4.88/30   Tokyo3-Core                2 host
`-- 10.73.4.92/28   16 link /30 antar-router
```

Jalur Dummy-Plug ke Armisael melewati lima router:

```
Dummy-Plug 10.73.4.37
  -> Ritsuko 10.73.4.33 (Lab 10.73.4.32/29)
  -> link 10.73.4.124/30, Asuka 10.73.4.125
  -> link 10.73.4.96/30, Gendou 10.73.4.97
  -> link 10.73.4.92/30, Shigeru 10.73.4.94 dan 10.73.4.65
  -> Armisael 10.73.4.67 (Monolith 10.73.4.64/29)
```

Rencana ini sudah diperiksa ulang, 33 blok berada di dalam `10.73.0.0/16`, tidak ada yang bertumpuk, dan semua host masih tertampung. Total alamat terpakai 1.180 dari 65.536 alamat.

## Soal 2. Konfigurasi alamat dan IP forwarding

Gendou berada di puncak dengan delapan antarmuka. `eth0` mengarah ke NAT1 dan memakai DHCP, sedangkan `eth1` sampai `eth8` mengarah ke cabang Shigeru, Asuka, Fuyutsuki, Kaji, Yui, Misato, dan Hikari. Router lain dan semua host memakai alamat statis sesuai tabel soal 1. IP forwarding diaktifkan di seluruh router.

```bash
# Gendou (/etc/network/interfaces)
auto eth0
iface eth0 inet dhcp

auto eth1
iface eth1 inet static
    address 10.73.4.89
    netmask 255.255.255.252

auto eth2
iface eth2 inet static
    address 10.73.4.93
    netmask 255.255.255.252

auto eth3
iface eth3 inet static
    address 10.73.4.97
    netmask 255.255.255.252

auto eth4
iface eth4 inet static
    address 10.73.4.101
    netmask 255.255.255.252

auto eth5
iface eth5 inet static
    address 10.73.4.105
    netmask 255.255.255.252

auto eth6
iface eth6 inet static
    address 10.73.4.109
    netmask 255.255.255.252

auto eth7
iface eth7 inet static
    address 10.73.4.113
    netmask 255.255.255.252

auto eth8
iface eth8 inet static
    address 10.73.4.117
    netmask 255.255.255.252

up sysctl -w net.ipv4.ip_forward=1
```

Pola yang sama dipakai untuk router cabang dan router ujung, dengan alamat link sesuai tabel. Berkas lengkapnya ada di [`src/soal_2.sh`](./src/soal_2.sh). Berikut contoh konfigurasi host dan pengujian antarmuka.

```bash
# Quarters
auto eth0
iface eth0 inet static
    address 10.73.0.2
    netmask 255.255.254.0
    gateway 10.73.0.1

# Gendou
ip -br a
ping -c 2 10.73.4.94    # Shigeru
ping -c 2 10.73.4.98    # Asuka
ping -c 2 10.73.4.102   # Fuyutsuki
ping -c 2 10.73.4.106   # Kaji
ping -c 2 10.73.4.110   # Yui
ping -c 2 10.73.4.114   # Misato
ping -c 2 10.73.4.118   # Hikari

# Ujung bawah tiap link
Shigeru:~# ping -c 2 10.73.4.154
Hikari:~# ping -c 2 10.73.4.150
Yui:~# ping -c 2 10.73.4.138
```

`ip -br a` menunjukkan delapan antarmuka internal Gendou dengan prefix `/30`, sesuai tabel link. Ping ke `.102`, `.106`, `.110`, `.114`, `.118`, lalu ping Shigeru ke Makoto, Hikari ke Kaworu, dan Yui ke Shinji semuanya dijawab 2 dari 2 paket. Ping host ke gateway juga berhasil, misalnya Quarters ke `10.73.0.1` dan Comm-Net ke `10.73.2.1`.

Ping Gendou ke Tokyo3-Core `10.73.4.90` pada tangkapan layar dijawab `Destination Host Unreachable from 10.73.4.89`. Saat itu node Tokyo3-Core belum dijalankan sehingga ARP tidak terjawab. Setelah node aktif, layanannya bisa diakses seperti terbukti pada soal 8.

![Alamat delapan antarmuka internal Gendou](./assets/soal_2-1.png)
![Ping Gendou ke ujung link cabang dan ke Tokyo3-Core](./assets/soal_2-2.png)
![Ping Shigeru ke Makoto](./assets/soal_2-3.png)
![Ping Hikari ke Kaworu](./assets/soal_2-4.png)
![Ping Yui ke Shinji](./assets/soal_2-5.png)
![Ping Quarters ke gateway Rei](./assets/soal_2-6.png)
![Ping Comm-Net ke gateway Hikari](./assets/soal_2-7.png)

## Soal 3. Routing statis dengan jumlah rute minimum

Topologi disusun berlapis, jadi routing dibuat mengikuti lapisan tersebut. Router selain Gendou hanya punya satu default route ke atas ditambah rute ke subnet di bawahnya, sehingga router ujung tidak perlu tahu subnet di cabang lain. Gendou memakai default route ke NAT1 dan rute statis per cabang.

Beberapa subnet yang bersebelahan bisa digabung tepat menjadi satu CIDR. Garden `10.73.4.0/28` dan Dock `10.73.4.16/28` di cabang Yui membentuk `10.73.4.0/27`. Monolith `10.73.4.64/29` dan Radar `10.73.4.72/29` membentuk `10.73.4.64/28`. Subnet lain tidak bisa digabung tanpa ikut mencakup cabang tetangga, misalnya Terminal `10.73.4.40/29` dan Dogma `10.73.4.56/29` akan menelan Cage `10.73.4.48/29` bila digabung menjadi `10.73.4.40/28`.

**Default route router non-Gendou**

| Router | Default via | Router | Default via |
| --- | --- | --- | --- |
| Rei | `10.73.4.141` | Makoto | `10.73.4.153` |
| Shinji | `10.73.4.137` | Kaji | `10.73.4.105` |
| Mari | `10.73.4.145` | Misato | `10.73.4.113` |
| Kaworu | `10.73.4.149` | Yui | `10.73.4.109` |
| Kensuke | `10.73.4.121` | Hikari | `10.73.4.117` |
| Ritsuko | `10.73.4.125` | Asuka | `10.73.4.101` |
| Toji | `10.73.4.129` | Shigeru | `10.73.4.93` |
| Maya | `10.73.4.133` | | |

**Rute cabang pada Gendou**

```bash
# Cabang Shigeru (eth2)
ip route add 10.73.4.64/29 via 10.73.4.94   # Monolith
ip route add 10.73.4.72/29 via 10.73.4.94   # Radar
ip route add 10.73.4.152/30 via 10.73.4.94  # link ke Makoto

# Cabang Asuka (eth3)
ip route add 10.73.4.80/29 via 10.73.4.98   # Archive
ip route add 10.73.3.128/26 via 10.73.4.98  # Sachiel
ip route add 10.73.4.32/29 via 10.73.4.98   # Lab
ip route add 10.73.4.120/29 via 10.73.4.98  # link ke Kensuke dan Ritsuko

# Cabang Fuyutsuki (eth4)
ip route add 10.73.4.40/29 via 10.73.4.102  # Terminal
ip route add 10.73.4.56/29 via 10.73.4.102  # Dogma
ip route add 10.73.3.192/27 via 10.73.4.102 # Medic-Bay
ip route add 10.73.4.128/29 via 10.73.4.102 # link ke Toji dan Maya

# Cabang Kaji (eth5)
ip route add 10.73.4.84/30 via 10.73.4.106  # Intel

# Cabang Yui (eth6)
ip route add 10.73.0.0/23 via 10.73.4.110
ip route add 10.73.4.0/28 via 10.73.4.110
ip route add 10.73.4.16/28 via 10.73.4.110
ip route add 10.73.4.136/29 via 10.73.4.110

# Cabang Misato (eth7)
ip route add 10.73.4.48/29 via 10.73.4.114  # Cage

# Cabang Hikari (eth8)
ip route add 10.73.2.0/24 via 10.73.4.118   # Comm-Net
ip route add 10.73.3.224/27 via 10.73.4.118 # Relay-Node
ip route add 10.73.4.148/30 via 10.73.4.118 # link ke Kaworu
```

Pengujian dilakukan dari Armisael, node paling dalam, memakai IP dan gateway sementara.

```bash
Armisael:~# ping -c 4 10.73.4.58    # Lilith
Armisael:~# ping -c 4 10.73.3.130   # Sachiel
Armisael:~# ping -c 4 10.73.2.2     # Comm-Net
```

Ketiga tujuan dijawab 4 dari 4 paket. Nilai TTL memperlihatkan jalur yang dilewati. Lilith dijawab `ttl=60`, artinya paket melewati empat router yaitu Shigeru, Gendou, Fuyutsuki, dan Toji. Comm-Net dijawab `ttl=61` karena hanya melewati tiga router, yaitu Shigeru, Gendou, dan Hikari.

![Armisael ping Lilith, Sachiel, dan Comm-Net](./assets/soal_3.png)

## Soal 4. NAT keluar melalui Gendou

Gendou adalah satu-satunya pintu ke internet. Antarmuka `eth0` diberi alamat `192.168.122.100/24` dengan default route ke `192.168.122.1`, lalu dipasang satu aturan `MASQUERADE` yang hanya cocok untuk prefix internal `10.73.0.0/16` pada antarmuka keluar `eth0`. Karena ada batasan `-s` dan `-o`, hanya trafik internal yang menuju internet yang alamat sumbernya diterjemahkan. Trafik antar-LAN tidak melewati `eth0`, jadi alamat asli pengirim tetap dipakai. Aturan ini juga tidak bergantung pada nomor antarmuka internal, sehingga aman kalau alamat NAT1 berubah. DNS diarahkan ke `8.8.8.8` dan `1.1.1.1` agar node bisa me-resolve nama domain.

```bash
# Gendou
ip addr add 192.168.122.100/24 dev eth0
ip link set eth0 up
ip route add default via 192.168.122.1 dev eth0

echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 1.1.1.1" >> /etc/resolv.conf

iptables -t nat -A POSTROUTING -s 10.73.0.0/16 -o eth0 -j MASQUERADE

ping -c 3 8.8.8.8
ping -c 3 deb.debian.org
iptables -t nat -L POSTROUTING -v -n
```

Pengujian dilakukan dari Gendou, Lilith, dan Armisael dengan IP serta gateway sementara. Ketiganya berhasil menjangkau `8.8.8.8` dan me-resolve `deb.debian.org`. Gendou menjawab dengan `ttl=112`, Lilith `ttl=109`, dan Armisael `ttl=110`. Selisih TTL itu sesuai jumlah hop, Lilith tiga router di bawah Gendou dan Armisael dua router di bawah Gendou. Counter aturan `MASQUERADE` juga bertambah, yang berarti paket internal benar-benar melewati aturan tersebut.

![Gendou mengakses 8.8.8.8 dan deb.debian.org](./assets/soal_4-1.png)
![Lilith mengakses internet melalui NAT Gendou](./assets/soal_4-2.png)
![Armisael mengakses internet melalui NAT Gendou](./assets/soal_4-3.png)

## Soal 5. Firewall Gendou, keluar boleh masuk tidak

Kebijakan bawaan diubah menjadi `DROP` untuk `INPUT` dan `FORWARD`, sedangkan `OUTPUT` tetap `ACCEPT`. Setelah itu dibuka lima pengecualian. Urutannya penting karena iptables membaca aturan dari atas ke bawah.

| Kebutuhan | Aturan | Keterangan |
| --- | --- | --- |
| (a) koneksi yang sudah ada | `-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT` dan sama untuk `FORWARD` | Balasan dari internet harus boleh masuk, tanpa ini NAT tidak bekerja |
| (b) internal ke internet | `-A FORWARD -s 10.73.0.0/16 -o eth0 -j ACCEPT` | Hanya arah keluar, jadi koneksi baru dari NAT1 tetap ditolak |
| (c) antar-LAN | `-A FORWARD -s 10.73.0.0/16 -d 10.73.0.0/16 -j ACCEPT` | Satu aturan cukup untuk dua arah karena pengirim dan tujuan sama-sama internal |
| (d) internal ke Gendou | `-A INPUT -s 10.73.0.0/16 -j ACCEPT` | Node internal tetap bisa menjangkau Gendou |
| loopback dan DHCP | `-A INPUT -i lo -j ACCEPT` dan `-A INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT` | `lo` selalu dibutuhkan, balasan DHCP dari NAT1 masuk ke `INPUT` |

```bash
# Gendou, gendo.sh
sysctl -w net.ipv4.ip_forward=1

iptables -F
iptables -X
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -i eth0 -p udp --dport 68 --sport 67 -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -s 10.73.0.0/16 -o eth0 -j ACCEPT
iptables -A FORWARD -s 10.73.0.0/16 -d 10.73.0.0/16 -j ACCEPT
iptables -A INPUT -s 10.73.0.0/16 -j ACCEPT

iptables -t nat -F POSTROUTING
iptables -t nat -A POSTROUTING -s 10.73.0.0/16 -o eth0 -j MASQUERADE
```

`iptables -S` menampilkan kebijakan `DROP` pada `INPUT` dan `FORWARD`, `ACCEPT` pada `OUTPUT`, serta sembilan aturan seperti pada tabel. Armisael tetap mendapat balasan 4 dari 4 paket dari `8.8.8.8` dengan `ttl=110`, dan ping antar-LAN ke Lilith juga berhasil dengan `ttl=60`. Artinya soal 2 sampai 4 tidak rusak oleh firewall.

![`iptables -S` pada Gendou setelah kebijakan DROP dipasang](./assets/soal_5-1.png)
![Armisael tetap bisa mengakses internet dan menjangkau Lilith](./assets/soal_5-2.png)

## Soal 6. Alamat statis dan gateway untuk para pilot

Node non-router diberi alamat statis dan gateway sesuai glosarium. Gateway memakai alamat pertama yang bisa dipakai pada segmen, sedangkan host diisi berurutan mulai alamat kedua. Konfigurasi ditulis di `/etc/network/interfaces` supaya bertahan setelah restart.

| Node | Alamat | Gateway |
| --- | --- | --- |
| Quarters | `10.73.0.2/23` | `10.73.0.1` |
| Comm-Net | `10.73.2.2/24` | `10.73.2.1` |
| Hangar-Crew | `10.73.3.2/25` | `10.73.3.1` |
| Sachiel | `10.73.3.130/26` | `10.73.3.129` |
| Pen-Pen | `10.73.3.194/27` | `10.73.3.193` |
| Medic-Bay | `10.73.3.195/27` | `10.73.3.193` |
| Relay-Node | `10.73.3.226/27` | `10.73.3.225` |
| Garden-Staff | `10.73.4.2/28` | `10.73.4.1` |
| Dock-Crew | `10.73.4.18/28` | `10.73.4.17` |
| Entry-Plug | `10.73.4.34/29` | `10.73.4.33` |
| Dummy-Plug | `10.73.4.37/29` | `10.73.4.33` |
| Magi-Casper | `10.73.4.42/29` | `10.73.4.41` |
| Magi-Balthasar | `10.73.4.43/29` | `10.73.4.41` |
| Magi-Melchior | `10.73.4.44/29` | `10.73.4.41` |
| Unit-01 | `10.73.4.50/29` | `10.73.4.49` |
| Unit-02 | `10.73.4.51/29` | `10.73.4.49` |
| Unit-00 | `10.73.4.52/29` | `10.73.4.49` |
| Lilith | `10.73.4.58/29` | `10.73.4.57` |
| Adam | `10.73.4.59/29` | `10.73.4.57` |
| Zeruel | `10.73.4.66/29` | `10.73.4.65` |
| Armisael | `10.73.4.67/29` | `10.73.4.65` |
| Radar-Array | `10.73.4.74/29` | `10.73.4.73` |
| Archive-Vault | `10.73.4.82/30` | `10.73.4.81` |
| Spy | `10.73.4.86/30` | `10.73.4.85` |
| Tokyo3-Core | `10.73.4.90/30` | `10.73.4.89` |

Pada segmen Cage, alamat Misato sebelumnya masih tersalin dari Mari sehingga gateway `10.73.4.49` belum ada pemiliknya. Alamat Misato dibetulkan menjadi `10.73.4.49/29` pada `eth0` dan `10.73.4.114/30` pada `eth1`, lalu Unit-01 dipasangi alamat permanen.

```bash
# Misato
ip addr add 10.73.4.114/30 dev eth1
ip link set eth1 up
ip addr flush dev eth0
ip link set eth0 down
ip link set eth0 up
ip addr add 10.73.4.49/29 dev eth0

# Unit-01
ip neigh flush all
arping -c 3 -I eth0 10.73.4.49
ip addr flush dev eth0
ip link set eth0 down
ip link set eth0 up
ip addr add 10.73.4.50/29 dev eth0
ip route replace default via 10.73.4.49

ping -c 4 10.73.4.49
ip -br a
```

`arping` dipakai untuk memperbarui entri neighbor gateway setelah alamat berubah. Hasilnya Unit-01 memakai `10.73.4.50/29` dan ping ke gateway `10.73.4.49` dijawab 4 dari 4 paket.

![Unit-01 memakai 10.73.4.50/29 dan berhasil ping gateway](./assets/soal_6.png)

## Soal 7. Menghidupkan MAGI

Casper, Balthasar, dan Melchior berada di segmen `10.73.4.40/29` di bawah Fuyutsuki. Pada tiap node dipasang `iptables` dan `netcat-traditional` lewat `/root/<nama>.sh`, lalu listener dinyalakan sesuai port glosarium. Casper dan Melchior melayani port `5000`, Balthasar melayani `5000` dan `5001`. Opsi `-k` membuat `nc` tetap mendengarkan setelah satu koneksi selesai.

```bash
# Magi-Casper, /root/casper.sh
apt-get update
apt-get install -y iptables netcat-traditional
nc.traditional -l -p 5000 -k &

# Magi-Balthasar, /root/balthasar.sh
apt-get update
apt-get install -y iptables netcat-traditional
nc.traditional -l -p 5000 -k &
nc.traditional -l -p 5001 -k &

# Magi-Melchior, /root/melchior.sh
apt-get update
apt-get install -y iptables netcat-traditional
nc.traditional -l -p 5000 -k &

# Lilith
echo "Pesan dari Lilith untuk Casper" | nc 10.73.4.42 5000
echo "Pesan dari Lilith untuk Balthasar (5000)" | nc 10.73.4.43 5000
echo "Pesan dari Lilith untuk Balthasar (5001)" | nc 10.73.4.43 5001
echo "Pesan dari Lilith untuk Melchior" | nc 10.73.4.44 5000
```

Pesan dari Lilith tampil di sisi penerima. Casper menerima `Pesan untuk Casper` pada port 5000, Balthasar menerima `Pesan untuk Balthasar 5001` pada port 5001 dan `Pesan dari Lilith untuk Balthasar (5000)` pada port 5000, sedangkan Melchior menerima `Pesan dari Lilith untuk Melchior`. Dua port pada Balthasar berjalan bersamaan.

![Lilith ke Casper port 5000](./assets/soal_7-1.png)
![Lilith ke Balthasar port 5001](./assets/soal_7-2.png)
![Lilith ke Melchior port 5000](./assets/soal_7-3.png)
![Lilith ke Balthasar port 5000](./assets/soal_7-4.png)

## Soal 8. Kondisi normal Pen-Pen dan Tokyo3-Core

Pen-Pen `10.73.3.194` dan Tokyo3-Core `10.73.4.90` disiapkan sebagai calon sasaran SEELE, jadi keduanya harus melayani lebih dulu agar kondisi normalnya tercatat. Keduanya menjalankan loop `nc -l -p 80 -q 1`. Opsi `-q 1` menutup koneksi satu detik setelah input selesai, lalu `while true` langsung memasang listener lagi. Tokyo3-Core menambah port `8080` dengan balasan `syifa imutz`.

```bash
# Pen-Pen, /root/penpen.sh
echo "nameserver 8.8.8.8" > /etc/resolv.conf
apt-get update
apt-get install -y netcat-traditional iptables
pkill -9 nc 2>/dev/null

while true; do
    echo "Welcome to Pen-Pen" | nc -l -p 80 -q 1
done &

# Tokyo3-Core, /root/tokyo.sh
echo "nameserver 8.8.8.8" > /etc/resolv.conf
apt-get update
apt-get install -y netcat-traditional iptables
pkill -9 nc 2>/dev/null

while true; do
    echo "Welcome to Tokyo3-Core" | nc -l -p 80 -q 1
done &

while true; do
    echo "syifa imutz" | nc -l -p 8080 -q 1
done &
```

```bash
# Lilith
nc 10.73.3.194 80
nc 10.73.4.90 80
nc 10.73.4.90 8080
nc -zv 10.73.3.194 22
nc -zv 10.73.4.90 22
```

Port 80 Pen-Pen menjawab `Welcome to Pen-Pen`, port 80 Tokyo3-Core menjawab `Welcome to Tokyo3-Core`, dan port 8080 menjawab `syifa imutz`. Port 22 pada kedua node dijawab `Connection refused` karena tidak ada proses yang mendengarkan. Kernel langsung mengirim RST, jadi koneksi gagal seketika dan tidak menggantung.

![Lilith mendapatkan banner port 80 dan 8080, lalu penolakan pada port 22](./assets/soal_8.png)

## Soal 9. Sabotase routing di Shigeru

Lilith tidak mendapat balasan dari Armisael. Empat paket dikirim, tidak ada yang diterima, dan tidak muncul pesan error. Di sisi lain Armisael masih bisa ping gateway-nya sendiri `10.73.4.65`. Gejala ini menunjukkan masalahnya ada di tengah jalur, bukan pada host tujuan.

Setelah `break_routing.sh` dijalankan di Shigeru, ditemukan empat perubahan yang saling menutupi.

1. `net.ipv4.ip_forward` diubah menjadi `0`, sehingga Shigeru berhenti meneruskan paket padahal ia satu-satunya jalan ke segmen Monolith.
2. Default route diganti ke gateway yang salah, bukan Gendou `10.73.4.93`, sehingga paket tanpa rute spesifik keluar ke arah yang tidak bisa mengembalikan paket.
3. Dua rute `blackhole` ditambahkan untuk `10.73.4.56/29` (Dogma) dan `10.73.4.64/29` (Monolith). Tipe `blackhole` membuang paket tanpa mengirim ICMP, jadi pengirim hanya melihat timeout.
4. `ip rule` prioritas 90 dengan `iif eth0 lookup 100` memaksa paket yang masuk dari LAN Monolith mencari rute di tabel 100 yang kosong, sehingga jalur balik hilang.

Jalur balik Armisael ke Lilith harus melewati Shigeru, Gendou, Fuyutsuki, dan Toji. Karena Shigeru berhenti meneruskan paket, komunikasi putus di kedua arah.

Armisael tetap bisa ping gateway-nya karena `10.73.4.65` berada di segmen yang sama. Paket dikirim langsung lewat ARP dan diterima antarmuka Shigeru secara lokal, tanpa melewati forwarding atau tabel routing. Kemampuan ini justru membuktikan masalahnya ada pada fungsi routing Shigeru, bukan pada kabel atau antarmuka.

```bash
# Shigeru, shigeru.sh
sysctl -w net.ipv4.ip_forward=1

ip rule del iif eth0 lookup 100 priority 90 2>/dev/null
ip route flush table 100 2>/dev/null

ip route del blackhole 10.73.4.72/29 2>/dev/null
ip route del blackhole 10.73.4.64/29 2>/dev/null

ip route replace default via 10.73.4.93 dev eth2

ip route add 10.73.4.72/29 via 10.73.4.154 dev eth1 2>/dev/null
```

Setelah perbaikan, ping Lilith ke Armisael kembali normal dengan 4 dari 4 paket, `0% packet loss`, `ttl=60`, dan waktu di bawah 1 ms. Nilai `ttl=60` berarti balasan menempuh empat router, jadi jalurnya sudah utuh.

![Sebelum perbaikan, Lilith ke Armisael 100% packet loss](./assets/soal_9-1.png)
![Setelah shigeru.sh dijalankan, ping 4/4 berhasil](./assets/soal_9-2.png)

## Soal 10. Sabotase NAT di Misato dan Gendou

Unit-01 di Cage tidak bisa ping `8.8.8.8`. Sembilan paket dikirim dan tidak ada yang diterima. Sementara itu Spy di Intel tetap normal ke `8.8.8.8`, dan ping Unit-01 ke Lilith juga normal 4 dari 4. Artinya routing internal baik, masalahnya khusus pada jalur keluar Cage.

Penyebab pertama ada di Misato. `break_nat.sh` menambahkan aturan SNAT pada chain `POSTROUTING`.

```bash
iptables -t nat -A POSTROUTING -s 10.73.4.48/29 ! -d 10.73.0.0/16 -o eth1 -j SNAT --to-source 172.31.99.1
```

Semua paket dari Cage yang keluar lewat `eth1` menuju luar `10.73.0.0/16` diubah alamat sumbernya menjadi `172.31.99.1`, alamat yang tidak ada di topologi. Paket tetap sampai di Gendou dan diteruskan ke internet, tetapi saat balasan kembali, Gendou harus meneruskannya ke `172.31.99.1` dan alamat itu tidak punya rute. Balasan pun dibuang.

Saat pertama dijalankan, skrip menolak bekerja dengan pesan `Default route belum ada. Selesaikan soal 2 sampai 4 dulu.` karena Misato belum punya default route. Setelah `ip route add default via 10.73.4.113` dipasang, skrip berjalan dan mencetak `Script sudah dirusak`.

Penyebab kedua ada di Gendou. Skrip yang sama menyisipkan `RETURN` pada urutan pertama `POSTROUTING`.

```bash
iptables -t nat -I POSTROUTING 1 -s 10.73.4.64/29 -o eth0 -j RETURN
```

Aturan ini membuat paket dari `10.73.4.64/29` keluar dari chain sebelum mencapai `MASQUERADE`, sehingga alamatnya tidak diterjemahkan. Pada tabel nat yang terekam, aturan ini menunjuk subnet Monolith dan counternya masih `0` paket.

Cage terdampak karena aturan SNAT hanya mencocokkan `-s 10.73.4.48/29`. Spy berada di `10.73.4.84/30` di bawah Kaji, tidak cocok dengan aturan itu, dan tidak melewati Misato. Ping Cage ke Lilith juga tetap normal karena aturan SNAT punya syarat `! -d 10.73.0.0/16`, jadi trafik antar-LAN tidak diterjemahkan.

Alamat sumber diterjemahkan di dua titik. Misato mengubahnya menjadi `172.31.99.1` yang tidak valid, lalu Gendou mengubahnya menjadi alamat NAT1 `192.168.122.100` lewat `MASQUERADE`. Inti masalahnya ada pada terjemahan di Misato, karena setelah itu Gendou tidak mungkin mengembalikan paket ke alamat asal.

```bash
# Misato, fix_nat.sh
while iptables -t nat -D POSTROUTING -s 10.73.4.48/29 ! -d 10.73.0.0/16 -o eth1 -j SNAT --to-source 172.31.99.1 2>/dev/null; do :; done
iptables -t nat -L POSTROUTING -n -v --line-numbers

# Gendou, fix_nat.sh
while iptables -t nat -D POSTROUTING -s 10.73.4.48/29 -o eth0 -j RETURN 2>/dev/null; do :; done
iptables -t nat -C POSTROUTING -s 10.73.0.0/16 -o eth0 -j MASQUERADE 2>/dev/null || \
iptables -t nat -A POSTROUTING -s 10.73.0.0/16 -o eth0 -j MASQUERADE
iptables -t nat -L POSTROUTING -n -v --line-numbers
```

Setelah perbaikan, chain `POSTROUTING` di Misato kosong. Di Gendou hanya tersisa `MASQUERADE` untuk `10.73.0.0/16` dengan counter 38 paket dan 2.580 byte. Unit-01 kembali mendapat balasan 4 dari 4 paket dari `8.8.8.8` dengan `ttl=110`, sama seperti Spy, dan ping ke Lilith tetap normal.

![Sebelum perbaikan, Unit-01 100% loss ke 8.8.8.8 sedangkan Spy normal](./assets/soal_10-1.png)
![Setelah perbaikan, NAT Misato bersih dan Unit-01 kembali normal](./assets/soal_10-2.png)

## Soal 11. Casper harus jadi hantu

Magi-Casper (`10.73.4.42`) berada di segmen Terminal bersama Magi-Balthasar (`10.73.4.43`) dan Magi-Melchior (`10.73.4.44`). Tujuannya adalah membuat Casper tidak bisa di-ping oleh siapa pun, termasuk oleh Balthasar yang masih berada di satu switch, sambil menjaga Casper tetap bisa ping keluar dan tetap melayani koneksi TCP di port `5000`.

Kunci pengaturannya ada pada tipe ICMP yang ditolak. Jika semua paket ICMP dibuang, balasan ping milik Casper sendiri (`echo-reply`) ikut tertahan. Karena itu aturan di `INPUT` hanya membuang tipe `echo-request`, sementara listener port `5000` dijalankan dalam loop memakai `nc.traditional -l -p 5000`. Berkas lengkapnya beserta bagian pemulihan rute ada di [`src/soal_11.sh`](./src/soal_11.sh).

```bash
# Magi-Casper
while true; do nc.traditional -l -p 5000; done &

iptables -C INPUT -p icmp --icmp-type echo-request -j DROP 2>/dev/null || \
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP

# Pengujian
# Magi-Balthasar & Lilith
ping -c 3 10.73.4.42
echo "Casper masih hidup di port 5000" | nc -w 3 10.73.4.42 5000

# Magi-Casper
ping -c 3 10.73.4.43
ping -c 3 10.73.4.58
ss -tln
iptables -L INPUT -n -v
```

Hasil pengujian sesuai dengan harapan. Ping dari Magi-Balthasar maupun dari Lilith (`10.73.4.58`) mengalami `100% packet loss` (3 dikirim, 0 diterima). Meski begitu, pengiriman pesan dari Lilith ke port `5000` Casper selesai dengan `exit code: 0` dan isi pesannya langsung tampil di terminal Casper. Sebaliknya, Casper tetap lancar melakukan ping ke Balthasar (`3/3` paket diterima, `ttl=64`) dan ke Lilith (`3/3` paket diterima, `ttl=62`). Pemeriksaan di Casper juga menunjukkan `0.0.0.0:5000` berstatus `LISTEN`, dan counter aturan `DROP icmptype 8` naik menjadi `9` paket (`756` bytes).

![Ping dari Magi-Balthasar ke Casper gagal 100% loss](./assets/soal_11-1.png)
![Ping dari Lilith gagal, tetapi TCP port 5000 tetap berhasil](./assets/soal_11-2.png)
![Casper tetap bisa ping keluar, listener port 5000 aktif, dan counter DROP bertambah](./assets/soal_11-3.png)

## Soal 12. Teknisi yang kelewat semangat

Setelah `break_fw.sh` dijalankan di Magi-Casper, kebijakan default `INPUT` berubah menjadi `DROP` dengan tiga aturan tambahan: `-A INPUT -i lo -j ACCEPT`, `-A INPUT -p icmp -j DROP`, dan `-A OUTPUT -p udp --dport 53 -j DROP`. Konfigurasi ini memunculkan empat masalah sekaligus.

| Masalah | Dampak | Perbaikan |
| --- | --- | --- |
| Tidak ada izin `ESTABLISHED,RELATED` di `INPUT` | Balasan koneksi keluar (ping, DNS, TCP) dibuang kebijakan `DROP` | Sisipkan di urutan 2 di atas aturan `icmp` |
| Aturan `-p icmp -j DROP` menangkap semua tipe ICMP | Balasan `echo-reply` saat ping ke `8.8.8.8` ikut dibuang | Tetap dipertahankan, tetapi didahului aturan `ESTABLISHED,RELATED` |
| Aturan `-A OUTPUT -p udp --dport 53 -j DROP` | Query DNS diblokir sehingga `apt-get update` gagal resolve | Hapus aturan blokir UDP port 53 di `OUTPUT` |
| Tidak ada izin masuk untuk TCP port `5000` | Koneksi dari Unit-00 (`10.73.4.52`) dibuang walau listener hidup | Sisipkan aturan `ACCEPT` khusus `-p tcp --dport 5000` |

Urutan penyisipan menjadi hal terpenting karena iptables membaca aturan dari atas ke bawah. Dengan menyisipkan `ESTABLISHED,RELATED` pada posisi `INPUT 2`, tepat di atas `icmp -j DROP`, balasan `echo-reply` dari ping yang dimulai Casper langsung diterima sebelum mencapai baris pembuangan ICMP. Sementara itu, permintaan ping baru dari luar yang tidak berstatus `ESTABLISHED` tetap jatuh ke aturan `icmp -j DROP`. Kebijakan `-P INPUT DROP` tidak diubah, dan berkas lengkapnya ada di [`src/soal_12.sh`](./src/soal_12.sh).

```bash
# Magi-Casper
while iptables -D INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT 2>/dev/null; do :; done
while iptables -D INPUT -p tcp --dport 5000 -j ACCEPT 2>/dev/null; do :; done
while iptables -D OUTPUT -p udp --dport 53 -j DROP 2>/dev/null; do :; done

iptables -I INPUT 2 -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -I INPUT 3 -p tcp --dport 5000 -j ACCEPT
```

Setelah perbaikan diterapkan, `apt-get update` di Magi-Casper berhasil menghubungi repositori Debian tanpa galat DNS. `iptables -S` menampilkan `-P INPUT DROP` dengan urutan aturan `lo`, `RELATED,ESTABLISHED`, `tcp --dport 5000`, dan `icmp -j DROP`. Pengiriman pesan `"tes dari Unit-00"` ke `10.73.4.42:5000` berakhir dengan `exit code: 0` dan pesan tampil di terminal Casper, sementara ping dari Lilith ke Casper tetap tertahan dengan `100% packet loss`.

![Urutan aturan iptables -S setelah perbaikan dan pesan dari Unit-00 masuk](./assets/soal_12-1.png)
![apt-get update di Magi-Casper berhasil setelah blokir DNS dihapus](./assets/soal_12-2.png)
![Unit-00 berhasil terhubung ke port 5000 Casper](./assets/soal_12-3.png)
![Ping dari Lilith ke Casper tetap ditolak dengan 100% packet loss](./assets/soal_12-4.png)

## Soal 13. Brankas Balthasar

Magi-Balthasar (`10.73.4.43`) membuka layanan pada TCP port `5000` dan `5001`. Akses ke kedua port tersebut dibatasi hanya untuk Magi-Casper (`10.73.4.42`) dan seluruh Pilot pada subnet Cage (`10.73.4.48/29`, yaitu Unit-01, Unit-02, dan Unit-00). Node lain di luar kedua sumber itu harus ditolak seketika.

Agar koneksi ditolak tanpa menunggu timeout di sisi klien, aturan penolakan memakai target `REJECT --reject-with tcp-reset`. Saat paket SYN datang dari sumber yang tidak diizinkan, kernel Balthasar langsung mengirim balik segmen TCP RST sehingga klien seketika menerima pesan `Connection refused`. Berkas lengkapnya ada di [`src/soal_13.sh`](./src/soal_13.sh).

```bash
# Magi-Balthasar
nc -lk 5000 >/dev/null 2>&1 &
nc -lk 5001 >/dev/null 2>&1 &

iptables -A INPUT -p tcp -s 10.73.4.42 -m multiport --dports 5000,5001 -j ACCEPT
iptables -A INPUT -p tcp -s 10.73.4.48/29 -m multiport --dports 5000,5001 -j ACCEPT
iptables -A INPUT -p tcp -m multiport --dports 5000,5001 -j REJECT --reject-with tcp-reset
```

Pada Magi-Balthasar, `ss -tln | grep -E ':5000|:5001'` memperlihatkan kedua port sudah berstatus `LISTEN`. Pengujian dari Unit-01 (`10.73.4.50`) ke port `5000` dan `5001` sama-sama menghasilkan `succeeded!`. Sebaliknya, pengujian dari Lilith (`10.73.4.58`) menggunakan `time nc -zv -w 3` ditolak `Connection refused` dalam waktu `0m0.007s` untuk port `5000` dan `0m0.008s` untuk port `5001`.

![Status LISTEN port 5000 dan 5001 di Magi-Balthasar](./assets/soal_13-2.png)
![Unit-01 berhasil mengakses port 5000 dan 5001 di Magi-Balthasar](./assets/soal_13-3.png)
![Lilith ditolak seketika oleh aturan REJECT tcp-reset](./assets/soal_13-4.png)

## Soal 14. Jam kunjungan sang pinguin

Pen-Pen (`10.73.3.194`) melayani ping (`echo-request`) dan HTTP (`tcp` port `80`) dengan aturan jam kunjungan yang berbeda tiap kelompok. Karena modul `time` pada iptables bekerja menggunakan zona waktu UTC (`WIB = UTC+7`), rentang jam WIB harus dikonversi terlebih dahulu.

| Kelompok | Sumber IP | Jadwal WIB | Jadwal UTC di iptables |
| --- | --- | --- | --- |
| Pilot (Unit-01, Unit-02, Unit-00) | `10.73.4.48/29` | 08.00 sampai 16.00, Senin sampai Jumat | `01:00:00` sampai `09:00:00`, `Mon,Tue,Wed,Thu,Fri` |
| Staf Geofront (Lilith, Adam) | `10.73.4.58/31` | 17.00 sampai 23.00, setiap hari | `10:00:00` sampai `16:00:00`, setiap hari |
| Dummy System (Dummy-Plug, Entry-Plug, Spy) | `10.73.4.37`, `10.73.4.34`, `10.73.4.86` | Tidak diizinkan | Selalu `REJECT` |
| Node lain | Selain daftar di atas | Bebas | `RETURN` di akhir chain |

Seluruh aturan dikelompokkan dalam chain khusus `PENPEN_VISITS` yang dipanggil di baris pertama `INPUT`. Untuk Pilot dan Staf Geofront, aturan `ACCEPT` dengan `-m time` dipasang tepat di atas aturan `REJECT` tanpa syarat waktu pada protokol yang sama. Jika paket datang dalam rentang waktu yang cocok, paket diterima; jika di luar jam kunjungan, paket turun satu baris dan terkena `REJECT`. Skrip lengkap beserta prosedur pengujian jadwal sementara dan pengembalian jadwal resmi ada di [`src/soal_14.sh`](./src/soal_14.sh).

```bash
# Pen-Pen
PILOT_START="01:00:00"
PILOT_STOP="09:00:00"
PILOT_DAYS="Mon,Tue,Wed,Thu,Fri"
STAF_START="10:00:00"
STAF_STOP="16:00:00"

iptables -N PENPEN_VISITS 2>/dev/null || true
iptables -F PENPEN_VISITS
iptables -C INPUT -j PENPEN_VISITS 2>/dev/null || iptables -I INPUT 1 -j PENPEN_VISITS

# Pilot
iptables -A PENPEN_VISITS -s 10.73.4.48/29 -p icmp --icmp-type echo-request \
    -m time --timestart "$PILOT_START" --timestop "$PILOT_STOP" --weekdays "$PILOT_DAYS" -j ACCEPT
iptables -A PENPEN_VISITS -s 10.73.4.48/29 -p icmp --icmp-type echo-request -j REJECT
iptables -A PENPEN_VISITS -s 10.73.4.48/29 -p tcp --dport 80 \
    -m time --timestart "$PILOT_START" --timestop "$PILOT_STOP" --weekdays "$PILOT_DAYS" -j ACCEPT
iptables -A PENPEN_VISITS -s 10.73.4.48/29 -p tcp --dport 80 -j REJECT

# Staf Geofront
iptables -A PENPEN_VISITS -s 10.73.4.58/31 -p icmp --icmp-type echo-request \
    -m time --timestart "$STAF_START" --timestop "$STAF_STOP" -j ACCEPT
iptables -A PENPEN_VISITS -s 10.73.4.58/31 -p icmp --icmp-type echo-request -j REJECT
iptables -A PENPEN_VISITS -s 10.73.4.58/31 -p tcp --dport 80 \
    -m time --timestart "$STAF_START" --timestop "$STAF_STOP" -j ACCEPT
iptables -A PENPEN_VISITS -s 10.73.4.58/31 -p tcp --dport 80 -j REJECT

# Dummy System
for IP in 10.73.4.37 10.73.4.34 10.73.4.86; do
    iptables -A PENPEN_VISITS -s "$IP" -p icmp --icmp-type echo-request -j REJECT
    iptables -A PENPEN_VISITS -s "$IP" -p tcp --dport 80 -j REJECT
done

iptables -A PENPEN_VISITS -j RETURN
```

Daftar aturan di Pen-Pen menampilkan 15 baris pada chain `PENPEN_VISITS` dengan port `80` berstatus `LISTEN`. Pengujian berlangsung pada `Fri Nov 27` pukul `18:28` sampai `18:37 UTC`. Saat jadwal resmi aktif (posisi di luar jam kunjungan), ping dari Unit-01 (`18:28:01 UTC`) dan Lilith (`18:29:15 UTC`) ditolak dengan `Destination Port Unreachable`, dan `nc -v -w 3 10.73.3.194 80` gagal dengan `Connection refused` (`exit code: 1`). Ketika variabel jam kunjungan digeser sementara agar mencakup jam uji (`18:31` sampai `18:32 UTC`), Unit-01 dan Lilith langsung mendapat balasan ping `2/2` serta banner `Welcome to Pen-Pen` dari port `80`. Sementara itu, Spy (`10.73.4.86`) pada pukul `18:37:22 UTC` tetap ditolak baik untuk ping maupun port `80`, lalu jadwal dikembalikan ke waktu resmi.

![Daftar 15 aturan chain PENPEN_VISITS dan port 80 LISTEN di Pen-Pen](./assets/soal_14-1.png)
![Uji di luar jadwal dan saat jadwal cocok dari Lilith dan Unit-01](./assets/soal_14-2.png)
![Spy selalu ditolak untuk ping maupun akses TCP port 80](./assets/soal_14-3.png)

## Soal 15. Banjir ping di pusat komando

Tokyo3-Core (`10.73.4.90`) dibatasi agar hanya menerima maksimal 5 ping per detik, sedangkan kelebihannya langsung dibuang. Pembatasan hanya dipasang untuk paket masuk (`INPUT`) bertipe `echo-request`, sehingga ping yang dikirim keluar oleh Tokyo3-Core sendiri tidak ikut dibatasi.

Pada [`src/soal_15.sh`](./src/soal_15.sh), paket `icmp --icmp-type echo-request` pada `INPUT` dilempar ke chain `TOKYO_PING_LIMIT`. Baris pertama chain memberi jatah `-m limit --limit 5/second --limit-burst 5 -j ACCEPT`, dan baris kedua membuang sisanya dengan `-j DROP`.

```bash
# Tokyo3-Core
CHAIN="TOKYO_PING_LIMIT"
iptables -N "$CHAIN" 2>/dev/null || true
iptables -F "$CHAIN"

iptables -C INPUT -p icmp --icmp-type echo-request -j "$CHAIN" 2>/dev/null || \
iptables -I INPUT 1 -p icmp --icmp-type echo-request -j "$CHAIN"

iptables -A "$CHAIN" -m limit --limit 5/second --limit-burst 5 -j ACCEPT
iptables -A "$CHAIN" -j DROP
```

Untuk menguji kondisi banjir, Lilith mengirim 50 ping dengan jeda 0,1 detik (`ping -i 0.1 -c 50 10.73.4.90`). Setelah pengujian selesai, `iptables -L TOKYO_PING_LIMIT -n -v --line-numbers` di Tokyo3-Core mencatat `30` paket (`2520` bytes) lolos melalui aturan `ACCEPT` dan `20` paket (`1680` bytes) dibuang pada aturan `DROP`. Pada pengujian ping normal dari Lilith ke `10.73.4.90` dengan jeda `sleep 3`, semua ping ke `10.73.4.90` diterima `100%` (`ttl=61`), dan ping keluar dari Tokyo3-Core ke `8.8.8.8` tetap berjalan normal `3/3` paket diterima (`ttl=111`, `rtt avg 22.144 ms`).

![Pemeriksaan chain INPUT dan TOKYO_PING_LIMIT sebelum aturan dibuat](./assets/soal_15-3.png)
![Counter ACCEPT 30 paket dan DROP 20 paket di TOKYO_PING_LIMIT setelah banjir ping](./assets/soal_15-4.png)
![Uji ping normal dari Lilith ke Tokyo3-Core dengan jeda waktu](./assets/soal_15-5.png)
![Ping keluar dari Tokyo3-Core ke 8.8.8.8 tetap berjalan tanpa batas](./assets/soal_15-2.png)

## Soal 16. Pencuri yang mencoba setiap pintu

Setiap percobaan koneksi TCP dari Dummy-Plug (`10.73.4.37`) ke port `22`, `23`, dan `3306` di Tokyo3-Core (`10.73.4.90`) harus dicatat di log kernel dengan prefix `"SCAN-NERV: "` lalu ditolak seketika, tanpa mengganggu akses port `80`, `8080`, maupun klien lain.

Pada [`src/soal_16.sh`](./src/soal_16.sh), aturan `LOG` dipasang tepat di atas aturan `REJECT`. Target `LOG` hanya mencatat paket lalu meneruskannya ke baris berikutnya, sehingga kalau ditaruh di bawah `REJECT`, paket tidak akan pernah sampai ke aturan pencatatan. Tambahan flag `--syn` pada aturan `LOG` memastikan hanya paket pembuka koneksi yang dicatat agar satu percobaan cukup menghasilkan satu baris log. Penolakan memakai `--reject-with tcp-reset` agar pengirim langsung mendapat `Connection refused`.

```bash
# Tokyo3-Core
iptables -A INPUT -s 10.73.4.37 -p tcp --syn \
    -m multiport --dports 22,23,3306 \
    -j LOG --log-prefix "SCAN-NERV: "

iptables -A INPUT -s 10.73.4.37 -p tcp \
    -m multiport --dports 22,23,3306 \
    -j REJECT --reject-with tcp-reset
```

Pengujian dari Dummy-Plug ke port `22`, `23`, dan `3306` semuanya berakhir dengan `exit code: 1` dalam waktu singkat, yakni `0m0.006s` (port `22`), `0m0.004s` (port `23`), dan `0m0.005s` (port `3306`). Akses Dummy-Plug ke port `80` tetap mengembalikan `Welcome to Tokyo3-Core` (`exit code: 0`) dan port `8080` mengembalikan `syifa imutz` (`exit code: 0`). Di Tokyo3-Core, counter aturan nomor 1 `LOG` (`prefix "SCAN-NERV: "`) tercatat `4` paket (`240` bytes) dan aturan nomor 2 `REJECT` (`tcp-reset`) tercatat `3` paket (`180` bytes).

![Uji penolakan seketika port 22, 23, 3306 serta keberhasilan port 80 dan 8080 dari Dummy-Plug](./assets/soal_16-1.png)
![Counter aturan LOG dan REJECT di Tokyo3-Core bertambah setelah pengujian](./assets/soal_16-2.png)

## Soal 17. Sihir hitam di jalur paket

Di router Fuyutsuki, setiap koneksi TCP dari Magi-Casper (`10.73.4.42`) yang menuju Zeruel (`10.73.4.66`) dialihkan diam-diam ke Pen-Pen (`10.73.3.194`). Casper tidak boleh menyadari pengalihan ini, sedangkan ping dari Casper ke Zeruel harus tetap dijawab oleh Zeruel sendiri.

Pengalihan dilakukan di tabel `nat` chain `PREROUTING` pada Fuyutsuki karena `PREROUTING` diproses sebelum keputusan routing. Aturan hanya mencocokkan `-s 10.73.4.42`, `-d 10.73.4.66`, dan `-p tcp` tanpa mengunci `--dport`, sehingga seluruh koneksi TCP dialihkan ke `10.73.3.194`, sedangkan ICMP ping tidak ikut terkena DNAT. Ketika Pen-Pen membalas lewat Fuyutsuki, `conntrack` otomatis menulis ulang alamat pengirim balasan agar tampak berasal dari `10.73.4.66`. Berkas lengkapnya ada di [`src/soal_17.sh`](./src/soal_17.sh).

```bash
# Fuyutsuki
iptables -t nat -C PREROUTING -s 10.73.4.42 -d 10.73.4.66 -p tcp \
    -j DNAT --to-destination 10.73.3.194 2>/dev/null || \
iptables -t nat -A PREROUTING -s 10.73.4.42 -d 10.73.4.66 -p tcp \
    -j DNAT --to-destination 10.73.3.194
```

Sebelum DNAT dipasang, pesan `"tes sebelum dialihkan"` dari Magi-Casper ke `10.73.4.66` port `9000` (`exit code: 0`) diterima langsung oleh Zeruel. Sesudah DNAT aktif di Fuyutsuki, pesan `"tes setelah dialihkan"` yang dikirim Casper ke alamat dan port yang sama (`exit code: 0`) justru mendarat di terminal Pen-Pen. Sementara itu, `ping -c 2 10.73.4.66` dari Casper tetap dibalas `2/2` paket (`ttl=61`). Di Fuyutsuki, `conntrack -L -p tcp` memperlihatkan aliran dengan arah asli `src=10.73.4.42 dst=10.73.4.66 dport=9000` dan arah balasan `src=10.73.3.194 dst=10.73.4.42 sport=9000` berstatus `[ASSURED]`, disertai counter `DNAT` sebesar `2` paket (`120` bytes) di `PREROUTING`.

![Sebelum DNAT aktif, pengiriman dari Casper ke 10.73.4.66 port 9000 masuk ke Zeruel](./assets/soal_17-3.png)
![Terminal Zeruel menerima pesan sebelum pengalihan](./assets/soal_17-4.png)
![Setelah DNAT aktif, pesan dari Casper ke 10.73.4.66 port 9000 sukses, sementara ping tetap ke Zeruel](./assets/soal_17-1.png)
![Pesan setelah dialihkan masuk di terminal Pen-Pen](./assets/soal_17-2.png)
![Tabel conntrack dan counter DNAT PREROUTING di Fuyutsuki](./assets/soal_17-5.png)

## Soal 18. Gerbang Monolith dan Radar

Shigeru menjadi gerbang keluar-masuk untuk zona Monolith (`10.73.4.64/29`) dan Radar (`10.73.4.72/29`). Aturan di Shigeru harus membolehkan node dalam zona memulai koneksi ke mana saja beserta menerima balasannya, memblokir koneksi baru dari luar zona, tetapi memberi pengecualian untuk permintaan ping dari subnet Terminal (`10.73.4.40/29`).

Pada [`src/soal_18.sh`](./src/soal_18.sh), skrip terlebih dahulu mencari antarmuka sisi Shigeru yang menghadap Gendou (`10.73.4.94`), yaitu `eth2`, lalu menyisipkan chain `ZONA_GATE` di posisi pertama `FORWARD`. Dengan penyaringan antarmuka masuk `-i "$UP"`, urutan tiga aturan di dalam `ZONA_GATE` bekerja sebagai gerbang satu arah:

1. `-m state --state ESTABLISHED,RELATED -j ACCEPT` meloloskan paket balasan untuk koneksi yang dimulai dari dalam zona.
2. `-s 10.73.4.40/29 -p icmp --icmp-type echo-request -j ACCEPT` membuka pengecualian ping masuk dari subnet Terminal.
3. `-j DROP` membuang seluruh koneksi baru lainnya dari arah luar agar pengirim tidak mendapat pesan `Destination Net Unreachable`.

```bash
# Shigeru
UP=$(ip -o -4 addr show | awk '$4 ~ /^10\.73\.4\.94\//{print $2}')

iptables -N ZONA_GATE 2>/dev/null || true
iptables -F ZONA_GATE
iptables -C FORWARD -j ZONA_GATE 2>/dev/null || iptables -I FORWARD 1 -j ZONA_GATE

iptables -A ZONA_GATE -i "$UP" -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A ZONA_GATE -i "$UP" -s 10.73.4.40/29 -p icmp --icmp-type echo-request -j ACCEPT
iptables -A ZONA_GATE -i "$UP" -j DROP
```

Saat diuji, Magi-Casper (`10.73.4.42`) yang termasuk subnet Terminal berhasil ping ke Zeruel `10.73.4.66` (`3/3` paket diterima, `ttl=61`). Sebaliknya, ping dari Lilith (`10.73.4.58`) ke `10.73.4.66` mengalami `100% packet loss` tanpa pesan `Destination Net Unreachable`. Dari dalam zona, Zeruel tetap bisa melakukan ping ke Lilith (`3/3` diterima, `ttl=60`) maupun ke `8.8.8.8` (`3/3` diterima, `ttl=110`). Di Shigeru, `iptables -L ZONA_GATE -n -v --line-numbers` mencatat `2` paket (`168` bytes) pada aturan `RELATED,ESTABLISHED`, `1` paket (`84` bytes) pada pengecualian Terminal, dan `3` paket (`252` bytes) pada aturan `DROP`.

![Ping dari Magi-Casper ke Zeruel berhasil](./assets/soal_18-1.png)
![Ping dari Lilith ke Zeruel dibuang dengan 100% packet loss](./assets/soal_18-2.png)
![Zeruel dari dalam zona tetap bisa ping ke Lilith dan 8.8.8.8](./assets/soal_18-3.png)
![Counter aturan chain ZONA_GATE pada antarmuka eth2 di Shigeru](./assets/soal_18-4.png)

## Soal 19. Hukuman untuk sang pengkhianat

Armisael (`10.73.4.67`) harus diisolasi total dari jaringan tanpa menyentuh konfigurasi firewall di dalam Armisael sendiri, dan tanpa membuat tetangga satu switch-nya, Zeruel (`10.73.4.66`), ikut terisolasi. Karena Armisael dan Zeruel berada pada segmen LAN yang sama (`10.73.4.64/29`), isolasi tidak cukup hanya dipasang di router Shigeru.

Pada [`src/soal_19.sh`](./src/soal_19.sh), pemblokiran dibagi ke dua mesin. Di **Shigeru**, dipasang empat aturan `DROP` (disisipkan di atas dengan `-I`) pada `INPUT -s 10.73.4.67`, `OUTPUT -d 10.73.4.67`, `FORWARD -s 10.73.4.67`, dan `FORWARD -d 10.73.4.67` untuk memutus jalur ke gateway maupun ke luar zona. Di **Zeruel**, dipasang dua aturan `DROP` pada `INPUT -s 10.73.4.67` dan `OUTPUT -d 10.73.4.67` untuk memutus komunikasi langsung satu switch yang tidak melewati router.

```bash
# Shigeru
for R in "INPUT -s 10.73.4.67" "OUTPUT -d 10.73.4.67" "FORWARD -s 10.73.4.67" "FORWARD -d 10.73.4.67"; do
  iptables -C $R -j DROP 2>/dev/null || iptables -I $R -j DROP
done

# Zeruel
iptables -C INPUT  -s 10.73.4.67 -j DROP 2>/dev/null || iptables -I INPUT  -s 10.73.4.67 -j DROP
iptables -C OUTPUT -d 10.73.4.67 -j DROP 2>/dev/null || iptables -I OUTPUT -d 10.73.4.67 -j DROP
```

Sebagai persiapan uji TCP, listener `nc -lk 9000` dinyalakan dan terverifikasi `LISTEN` di Zeruel, Armisael, dan Lilith. Saat diuji dari Armisael, ping ke `8.8.8.8`, `10.73.4.66` (Zeruel), dan `10.73.4.58` (Lilith) semuanya mengalami `100% packet loss`, sedangkan `nc -zv -w 3` ke `8.8.8.8:53`, `10.73.4.66:9000`, dan `10.73.4.58:9000` gagal dengan `timed out`. Sebaliknya, Zeruel tetap normal menjangkau `8.8.8.8` (`3/3` ping, port `53` `succeeded!`) dan Lilith (`3/3` ping, port `9000` `succeeded!`). Counter `iptables -L -n -v` mencatat `12` paket (`864` bytes) dibuang oleh Shigeru di `FORWARD` dan `6` paket (`432` bytes) dibuang oleh Zeruel di `INPUT`.

![Listener port 9000 aktif di Zeruel](./assets/soal_19-5.png)
![Listener port 9000 aktif di Armisael](./assets/soal_19-6.png)
![Listener port 9000 aktif di Lilith](./assets/soal_19-7.png)
![Seluruh uji ping dan nc dari Armisael gagal](./assets/soal_19-1.png)
![Zeruel tetap dapat menjangkau 8.8.8.8 dan Lilith dengan normal](./assets/soal_19-2.png)
![Aturan DROP Armisael dan counter FORWARD di Shigeru](./assets/soal_19-3.png)
![Aturan DROP Armisael dan counter INPUT di Zeruel](./assets/soal_19-4.png)

## Soal 20. Uji kebakaran Geofront

Tahap akhir menguji cadangan dan pemulihan konfigurasi pada tiga node dengan peran berbeda: Gendou (router utama), Shigeru (router cabang), dan Magi-Balthasar (host layanan). Pada masing-masing node, seluruh aturan firewall disimpan memakai `iptables-save` ke `/root/<nama>.rules`, sedangkan rute buatan sendiri (di luar rute `proto kernel` dan default route DHCP di Gendou) disimpan ke `/root/<nama>.sh` memakai `ip route replace`.

Simulasi "kebakaran" dilakukan dengan mengosongkan tabel `filter`, `nat`, dan rute buatan sendiri, lalu memulihkannya **dua kali berturut-turut** menggunakan `iptables-restore < /root/<nama>.rules` dan menjalankan `/root/<nama>.sh`. Karena `iptables-restore` mengganti isi tabel secara utuh sesuai berkas cadangan dan `ip route replace` menimpa rute yang sudah ada, pemulihan kedua tidak menduplikasi baris aturan maupun rute. Berkas lengkapnya ada di [`src/soal_20.sh`](./src/soal_20.sh).

| Node | Berkas cadangan | Isi yang disimpan | Hasil setelah pemulihan 1 & 2 |
| --- | --- | --- | --- |
| Gendou | `/root/gendou.rules`, `/root/gendou.sh` | Aturan `filter` + `nat` (`MASQUERADE`) dan 12 rute statis cabang | `filter: 3`, `nat: 5`, `rute-via: 12` |
| Shigeru | `/root/shigeru.rules`, `/root/shigeru.sh` | Aturan `filter` (`ZONA_GATE` + isolasi `10.73.4.67`) dan 2 rute | `filter: 12`, `nat: 4`, `rute-buatan: 2` |
| Magi-Balthasar | `/root/balthasar.rules`, `/root/balthasar.sh` | 3 aturan akses port `5000,5001` dan 1 `default route` | `filter: 6`, `nat: 4`, `rute-buatan: 1` |

Pada ketiga node, hitungan jumlah baris `iptables -S`, `iptables -t nat -S`, dan jumlah rute buatan antara `PEMULIHAN 1` dan `PEMULIHAN 2` tercatat sama persis tanpa duplikasi. Setelah pemulihan, Gendou kembali meneruskan trafik Unit-01 ke `8.8.8.8` (`3/3` paket diterima, `ttl=110`, counter `MASQUERADE` naik `1` paket `84` bytes), Shigeru kembali memulihkan `ZONA_GATE` beserta dua rutenya, dan Magi-Balthasar kembali bisa ping `8.8.8.8` (`3/3` diterima, `ttl=110`) dengan port `5000` serta `5001` tetap `LISTEN`.

![Gendou mencatat jumlah baris identik pada pemulihan 1 dan 2](./assets/soal_20-1.png)
![Unit-01 kembali bisa ping 8.8.8.8 melalui Gendou setelah pemulihan](./assets/soal_20-2.png)
![Simulasi kebakaran pada Shigeru diikuti pemulihan 1 dan 2 yang identik](./assets/soal_20-3.png)
![Magi-Balthasar mencatat jumlah baris identik dan rute pulih tanpa duplikasi](./assets/soal_20-4.png)
![Magi-Balthasar kembali menjangkau 8.8.8.8 dan port 5000/5001 tetap LISTEN](./assets/soal_20-5.png)

# Revisi
## Soal 3
![img](assets/revisi_soal3-1.png)<br>
![img](assets/revisi_soal_3-2.png)<br>
Perbaikan: Menambahkan script yang sebelumnya belum lengkap untuk node Asuka serta test ping dari Armisael ke Sachiel berhasil.