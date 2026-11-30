# Praktikum Komunikasi Data dan Jaringan Komputer Modul 5 - Kelompok K-52

| Nama | NRP | Bagian |
|---|---|---|
| Reyhan Adi Satrio | 5027251080 | Soal 1-10 |
| Muhammad Rifki Pribadi | 5027251087 | Soal 11-20 |

---

## Daftar Isi

- [Ringkasan](#ringkasan)
- [Topologi dan konvensi](#topologi-dan-konvensi)
- [Persiapan sebelum demo](#persiapan-sebelum-demo)
- [Babak 1: Membangun Geofront](#babak-1-membangun-geofront)
  - [Soal 1: VLSM dan pohon IP](#soal-1-markas-tanpa-peta-vlsm)
  - [Soal 2: IP router dan forwarding](#soal-2-geofront-gelap-gulita-ip-router)
  - [Soal 3: Routing statis](#soal-3-pulau-pulau-yang-terpisah-routing-statis)
  - [Soal 4: NAT dan internet](#soal-4-haus-kabar-dari-dunia-luar-nat)
  - [Soal 5: Firewall Gendou](#soal-5-pintu-depan-dikunci-rapat-firewall-gendou)
  - [Soal 6: IP statis host](#soal-6-alamat-para-pilot-ip-statis-host)
  - [Soal 7: Listener MAGI](#soal-7-membangunkan-magi-listener)
  - [Soal 8: Kondisi normal layanan](#soal-8-mengenali-kondisi-normal)
- [Babak 2: Sabotase](#babak-2-sabotase)
  - [Soal 9: break_routing.sh](#soal-9-jalur-belakang-diutak-atik-break_routingsh)
  - [Soal 10: break_nat.sh](#soal-10-para-pilot-terkunci-di-dalam-break_natsh)
- [Babak 3: Pengamanan dan pemulihan jaringan](#babak-3-pengamanan-dan-pemulihan-jaringan-soal-1120)
  - [Soal 11: Casper menolak ping masuk](#soal-11)
  - [Soal 12: Pemulihan firewall Casper](#soal-12)
  - [Soal 13: Pembatasan akses layanan Balthasar](#soal-13)
  - [Soal 14: Jadwal akses Pen-Pen](#soal-14)
  - [Soal 15: Pembatasan laju ping Tokyo3-Core](#soal-15)
  - [Soal 16: Pencatatan dan penolakan pemindaian port](#soal-16)
  - [Soal 17: Pengalihan TCP dengan DNAT](#soal-17)
  - [Soal 18: Perlindungan zona Shigeru](#soal-18)
  - [Soal 19: Isolasi Armisael](#soal-19)
  - [Soal 20: Pemulihan konfigurasi dan uji idempotensi](#soal-20)
- [Evaluasi dokumentasi 11–20](#evaluasi-dokumentasi-soal-1120)
- [Alur demo singkat](#alur-demo-singkat)
- [Kendala dan catatan teknis](#kendala-dan-catatan-teknis)
- [Lampiran: script semua router](#lampiran-script-semua-router)

---

## Ringkasan

| Soal | Inti | Status | Bukti utama |
|---|---|---|---|
| 1 | VLSM 17 LAN + 16 link, pohon IP | Selesai | Tabel VLSM, `1_pohon_vlsm.png` |
| 2 | IP semua router, `ip_forward=1`, Gendou DHCP dari NAT1 | Selesai | `ip -br addr` 17 router |
| 3 | Routing statis dengan rute minimum dan ringkasan | Selesai | Armisael ping Lilith, Sachiel, Comm-Net |
| 4 | NAT `MASQUERADE` di Gendou, DNS | Selesai | Ping 8.8.8.8 dan deb.debian.org, counter NAT |
| 5 | Policy INPUT/FORWARD DROP di Gendou + 4 izin | Selesai | `iptables -S`, Armisael tetap online |
| 6 | IP statis 25 host, bertahan setelah restart | Selesai | Unit-01 setelah Stop/Start |
| 7 | `netcat-traditional`, listener MAGI | Selesai | Pesan diterima di Casper, Balthasar (5000/5001), Melchior |
| 8 | Layanan Pen-Pen dan Tokyo3-Core | Selesai | 3 balasan, port 22 `Connection refused` seketika |
| 9 | Sabotase routing di Shigeru | Selesai | 4 penyebab ditemukan lewat `diff`, Lilith ping Armisael kembali |
| 10 | Sabotase NAT di Misato dan Gendou | Selesai | 2 penyebab, Unit-01 ping 8.8.8.8 kembali, NAT di Gendou |
| 11 | Casper menolak ping masuk | Lihat analisis dan evaluasi bukti | 3 foto pada [Soal 11](#soal-11) |
| 12 | Pemulihan firewall Casper | Lihat analisis dan evaluasi bukti | 4 foto pada [Soal 12](#soal-12) |
| 13 | Pembatasan akses layanan Balthasar | Lihat analisis dan evaluasi bukti | 4 foto pada [Soal 13](#soal-13) |
| 14 | Jadwal akses Pen-Pen | Lihat analisis dan evaluasi bukti | 6 foto pada [Soal 14](#soal-14) |
| 15 | Pembatasan laju ping Tokyo3-Core | Lihat analisis dan evaluasi bukti | 3 foto pada [Soal 15](#soal-15) |
| 16 | Pencatatan dan penolakan pemindaian port | Lihat analisis dan evaluasi bukti | 2 foto pada [Soal 16](#soal-16) |
| 17 | Pengalihan TCP dengan DNAT | Lihat analisis dan evaluasi bukti | 4 foto pada [Soal 17](#soal-17) |
| 18 | Perlindungan zona Shigeru | Lihat analisis dan evaluasi bukti | 3 foto pada [Soal 18](#soal-18) |
| 19 | Isolasi Armisael | Lihat analisis dan evaluasi bukti | 5 foto pada [Soal 19](#soal-19) |
| 20 | Pemulihan konfigurasi dan uji idempotensi | Lihat analisis dan evaluasi bukti | 5 foto pada [Soal 20](#soal-20) |

**Prefix kelompok:** `192.237.0.0/16`. Seluruh alokasi terpakai berada di `192.237.0.0/21` (`192.237.0.0` sampai `192.237.4.171`). Aturan NAT dan firewall memakai `/16`. Ini keputusan kelompok, karena soal tidak menyebut angka prefix. Fungsinya sama dengan `/21`, sebab tidak ada alamat lain di `192.237.0.0/16` yang dipakai di topologi ini.

**Image semua node:** `ardhptr21/debinet` (Debian 13 trixie).

---

## Topologi dan konvensi

![Topologi GNS3](img/2a_topologi_gns3.png)

**Pemetaan interface**

- **Gendou:** `eth0` NAT1 (DHCP), `eth1` Yui, `eth2` Hikari, `eth3` Asuka, `eth4` Kaji, `eth5` Misato, `eth6` Shigeru, `eth7` Fuyutsuki, `eth8` Switch-Cmd (Tokyo3-Core).
- **Router anak:** `eth0` selalu uplink ke parent.
  - Yui: `eth1` Shinji, `eth2` Rei, `eth3` Mari, `eth4` Switch-Hangar.
  - Hikari: `eth1` Kaworu, `eth2` Switch-Comm.
  - Asuka: `eth1` Kensuke, `eth2` Ritsuko, `eth3` Switch-Archive.
  - Shigeru: `eth1` Makoto, `eth2` Switch-Monolith.
  - Fuyutsuki: `eth1` Maya, `eth2` Toji, `eth3` Switch-Terminal.
  - Router ujung: `eth1` adalah LAN switch-nya.
- **Host:** hanya `eth0` yang tersambung. `eth1` sampai `eth3` bawaan template dan tidak dipakai.

**Aturan alamat (glosarium):** gateway LAN adalah IP usable pertama subnet. Node di switch mendapat IP berikutnya sesuai urutan kiri ke kanan pada gambar topologi. Urutan sudah dicek di GNS3: Medic-Bay di kiri Pen-Pen, Entry-Plug di kiri Dummy-Plug, Casper-Balthasar-Melchior, Unit-01/02/00, Lilith di kiri Adam, Zeruel di kiri Armisael.

**Cara membaca TTL di bukti ping:** balasan berangkat dengan TTL 64 dan berkurang 1 tiap router yang dilewati. Jadi TTL 60 berarti balasan melewati 4 router.

---

## Persiapan sebelum demo

Yang **bertahan** saat node atau project di-restart: isi `/root` (semua script, `/root/debs`, `/root/baseline`) dan `/etc/network` (konfigurasi IP host). Yang **hilang** di router: IP, rute, `ip_forward`, aturan `iptables`, `resolv.conf`. Listener soal 7-8 juga mati. Program hasil `apt` bisa hilang setelah reset.

Urutan pemulihan:

1. Start semua node. Host langsung mendapat IP sendiri dari `/etc/network/interfaces` (soal 6).
2. **Gendou dulu:** `bash /root/gendou.sh`. Script ini memulihkan DHCP, IP, forwarding, 21 rute, NAT, dan firewall.
3. Router lain (urutan bebas), selalu cek prompt `root@NAMA` sebelum menempel:
   ```
   bash /root/<nama>.sh
   ```
   Nama huruf kecil: `hikari kaworu asuka kensuke ritsuko kaji misato shigeru makoto fuyutsuki maya toji yui rei mari shinji`.
4. Isi DNS router yang perlu mengunduh (Shigeru, Misato, Gendou):
   ```
   grep -q nameserver /etc/resolv.conf || echo "nameserver 192.168.122.1" > /etc/resolv.conf
   ```
5. Nyalakan layanan: `bash /root/casper.sh`, `bash /root/balthasar.sh`, `bash /root/melchior.sh`, `bash /root/pen-pen.sh`, `bash /root/tokyo3-core.sh`. Kalau paket hilang, script memasang ulang `netcat-traditional` sendiri. Karena itu Gendou harus sudah online.
6. Cek cepat:

   ```
   # di Gendou
   ip route | wc -l          # harus 31
   ping -c 2 8.8.8.8
   # di Armisael
   ping -c 2 192.237.4.74    # Lilith, TTL 60
   ping -c 2 8.8.8.8
   ```

Kalau satu link macet satu arah (ARP `FAILED`, `Destination Host Unreachable` dari router sendiri) padahal konfigurasi benar, lihat [Kendala](#kendala-dan-catatan-teknis).

---

# Babak 1: Membangun Geofront

## Soal 1: Markas tanpa peta (VLSM)

**Soal:** bagi prefix kelompok dengan VLSM untuk 17 LAN dan 16 link antar-router. Pakai prefix terkecil yang muat, dan urutkan dari kebutuhan terbesar. Tampilkan tabel, pohon IP dengan subnet jalur Dummy-Plug ke Armisael dilingkari, dan jelaskan hitungan satu subnet.

**Cara kerja:**

1. Kebutuhan alamat tiap LAN = **jumlah host + 1 (gateway) + 2 (network dan broadcast)**.
2. Bulatkan ke pangkat 2 terdekat ke atas. Prefix = 32 - log2(blok).
3. Alokasikan dari blok terbesar ke terkecil, berurutan dari `192.237.0.0`. Kalau ukurannya sama, LAN didahulukan sebelum link.
4. Link router-router selalu `/30` (2 IP usable).

**Hitungan satu subnet: Switch-Quarters (Rei), 500 host**

- Butuh 500 + 1 + 2 = **503** alamat.
- Pangkat 2 terdekat yang memuat 503 adalah 2^9 = **512**. Jadi prefix = 32 - 9 = **/23**.
- Network `192.237.0.0/23`, netmask `255.255.254.0`.
- Rentang `192.237.0.0` sampai `192.237.1.255`. Satu `/23` mencakup dua blok `/24`.
- Gateway (IP usable pertama) `192.237.0.1`. Host pertama `192.237.0.2`, host terakhir `192.237.1.254`, broadcast `192.237.1.255`.
- Sisa: 512 - 503 = **9** alamat.

Catatan: gateway Hikari mulai di `192.237.2.1` karena `192.237.0.0` sampai `192.237.1.255` sudah habis dipakai Quarters. Quarters tetap memiliki 510 IP usable, bukan 254.

### Tabel VLSM LAN

| No | LAN | Router | Host | Butuh | Blok | Network | Netmask | Gateway | Host terakhir | Broadcast | Sisa |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Switch-Quarters | Rei | 500 | 503 | 512 | `192.237.0.0/23` | 255.255.254.0 | 192.237.0.1 | 192.237.1.254 | 192.237.1.255 | 9 |
| 2 | Switch-Comm | Hikari | 200 | 203 | 256 | `192.237.2.0/24` | 255.255.255.0 | 192.237.2.1 | 192.237.2.254 | 192.237.2.255 | 53 |
| 3 | Switch-Hangar | Yui | 100 | 103 | 128 | `192.237.3.0/25` | 255.255.255.128 | 192.237.3.1 | 192.237.3.126 | 192.237.3.127 | 25 |
| 4 | Switch-Bunker | Kensuke | 55 | 58 | 64 | `192.237.3.128/26` | 255.255.255.192 | 192.237.3.129 | 192.237.3.190 | 192.237.3.191 | 6 |
| 5 | Switch-Medic | Maya | 26 | 29 | 32 | `192.237.3.192/27` | 255.255.255.224 | 192.237.3.193 | 192.237.3.222 | 192.237.3.223 | 3 |
| 6 | Switch-Relay | Kaworu | 25 | 28 | 32 | `192.237.3.224/27` | 255.255.255.224 | 192.237.3.225 | 192.237.3.254 | 192.237.3.255 | 4 |
| 7 | Switch-Garden | Shinji | 14 | 17 | 32 | `192.237.4.0/27` | 255.255.255.224 | 192.237.4.1 | 192.237.4.30 | 192.237.4.31 | 15 |
| 8 | Switch-Dock | Mari | 12 | 15 | 16 | `192.237.4.32/28` | 255.255.255.240 | 192.237.4.33 | 192.237.4.46 | 192.237.4.47 | 1 |
| 9 | Switch-Lab | Ritsuko | 5 | 8 | 8 | `192.237.4.48/29` | 255.255.255.248 | 192.237.4.49 | 192.237.4.54 | 192.237.4.55 | 0 |
| 10 | Switch-Terminal | Fuyutsuki | 3 | 6 | 8 | `192.237.4.56/29` | 255.255.255.248 | 192.237.4.57 | 192.237.4.62 | 192.237.4.63 | 2 |
| 11 | Switch-Cage | Misato | 3 | 6 | 8 | `192.237.4.64/29` | 255.255.255.248 | 192.237.4.65 | 192.237.4.70 | 192.237.4.71 | 2 |
| 12 | Switch-Dogma | Toji | 2 | 5 | 8 | `192.237.4.72/29` | 255.255.255.248 | 192.237.4.73 | 192.237.4.78 | 192.237.4.79 | 3 |
| 13 | Switch-Monolith | Shigeru | 2 | 5 | 8 | `192.237.4.80/29` | 255.255.255.248 | 192.237.4.81 | 192.237.4.86 | 192.237.4.87 | 3 |
| 14 | Switch-Radar | Makoto | 4 | 7 | 8 | `192.237.4.88/29` | 255.255.255.248 | 192.237.4.89 | 192.237.4.94 | 192.237.4.95 | 1 |
| 15 | Switch-Archive | Asuka | 1 | 4 | 4 | `192.237.4.96/30` | 255.255.255.252 | 192.237.4.97 | 192.237.4.98 | 192.237.4.99 | 0 |
| 16 | Switch-Intel | Kaji | 1 | 4 | 4 | `192.237.4.100/30` | 255.255.255.252 | 192.237.4.101 | 192.237.4.102 | 192.237.4.103 | 0 |
| 17 | Switch-Cmd | Gendou | 1 | 4 | 4 | `192.237.4.104/30` | 255.255.255.252 | 192.237.4.105 | 192.237.4.106 | 192.237.4.107 | 0 |

Kolom **Butuh** = host + 1 gateway + 2 (network dan broadcast). **Sisa** = blok - butuh. Host pertama selalu gateway + 1.

### Tabel link antar-router (/30)

| No | Parent | Child | Network | IP parent | IP child | If parent | If child |
|---|---|---|---|---|---|---|---|
| 1 | Gendou | Hikari | `192.237.4.108/30` | 192.237.4.109 | 192.237.4.110 | eth2 | eth0 |
| 2 | Gendou | Yui | `192.237.4.112/30` | 192.237.4.113 | 192.237.4.114 | eth1 | eth0 |
| 3 | Gendou | Asuka | `192.237.4.116/30` | 192.237.4.117 | 192.237.4.118 | eth3 | eth0 |
| 4 | Gendou | Kaji | `192.237.4.120/30` | 192.237.4.121 | 192.237.4.122 | eth4 | eth0 |
| 5 | Gendou | Misato | `192.237.4.124/30` | 192.237.4.125 | 192.237.4.126 | eth5 | eth0 |
| 6 | Gendou | Shigeru | `192.237.4.128/30` | 192.237.4.129 | 192.237.4.130 | eth6 | eth0 |
| 7 | Gendou | Fuyutsuki | `192.237.4.132/30` | 192.237.4.133 | 192.237.4.134 | eth7 | eth0 |
| 8 | Hikari | Kaworu | `192.237.4.136/30` | 192.237.4.137 | 192.237.4.138 | eth1 | eth0 |
| 9 | Yui | Rei | `192.237.4.140/30` | 192.237.4.141 | 192.237.4.142 | eth2 | eth0 |
| 10 | Yui | Mari | `192.237.4.144/30` | 192.237.4.145 | 192.237.4.146 | eth3 | eth0 |
| 11 | Yui | Shinji | `192.237.4.148/30` | 192.237.4.149 | 192.237.4.150 | eth1 | eth0 |
| 12 | Asuka | Kensuke | `192.237.4.152/30` | 192.237.4.153 | 192.237.4.154 | eth1 | eth0 |
| 13 | Asuka | Ritsuko | `192.237.4.156/30` | 192.237.4.157 | 192.237.4.158 | eth2 | eth0 |
| 14 | Fuyutsuki | Maya | `192.237.4.160/30` | 192.237.4.161 | 192.237.4.162 | eth1 | eth0 |
| 15 | Fuyutsuki | Toji | `192.237.4.164/30` | 192.237.4.165 | 192.237.4.166 | eth2 | eth0 |
| 16 | Shigeru | Makoto | `192.237.4.168/30` | 192.237.4.169 | 192.237.4.170 | eth1 | eth0 |

**Total:** LAN 1132 + link 64 = **1196 alamat**, berakhir di `192.237.4.171`.

### Pohon IP

Subnet yang dilingkari merah adalah jalur Dummy-Plug ke Armisael:
Lab `192.237.4.48/29`, lalu link Ritsuko-Asuka `192.237.4.156/30`, link Asuka-Gendou `192.237.4.116/30`, link Gendou-Shigeru `192.237.4.128/30`, dan Monolith `192.237.4.80/29`.

![Pohon VLSM](img/1_pohon_vlsm.png)

---

## Soal 2: Geofront gelap gulita (IP router)

**Soal:** pasang topologi di GNS3, beri IP ke tiap interface router sesuai soal 1, dan aktifkan IP forwarding di semua router. Hanya Gendou yang mendapat alamat lewat DHCP dari NAT1. Tunjukkan `ip -br` tiap router dan ping dua ujung tiap link.

**Cara kerja:** tiap router punya script `/root/<nama>.sh` yang aman dijalankan berulang (`ip addr replace`, bukan `add`). Isinya ada di [Lampiran](#lampiran-script-semua-router). Gendou mengambil `eth0` dari NAT1 dengan `dhclient`. Paket `.deb` `dhclient` disimpan di `/root/debs`, supaya bisa dipasang ulang tanpa internet kalau hilang setelah reset.

**Perintah demo (di tiap router):**

```
ip -br addr; cat /proc/sys/net/ipv4/ip_forward
```

**Hasil yang diharapkan:** setiap interface memiliki IP sesuai tabel link dan LAN, dan baris terakhir bernilai `1`.

**Gendou**

![ip -br Gendou](img/2b_ipbr_Gendou.png)

**Yui**

![ip -br Yui](img/2b_ipbr_Yui.png)


**Rei**

![ip -br Rei](img/2b_ipbr_Rei.png)

**Mari**

![ip -br Mari](img/2b_ipbr_Mari.png)

**Hikari**

![ip -br Hikari](img/2b_ipbr_Hikari.png)

**Kaworu**

![ip -br Kaworu](img/2b_ipbr_Kaworu.png)

**Asuka**

![ip -br Asuka](img/2b_ipbr_Asuka.png)

**Kensuke**

![ip -br Kensuke](img/2b_ipbr_Kensuke.png)

**Ritsuko**

![ip -br Ritsuko](img/2b_ipbr_Ritsuko.png)

**Kaji**

![ip -br Kaji](img/2b_ipbr_Kaji.png)

**Misato**

![ip -br Misato](img/2b_ipbr_Misato.png)

**Shigeru**

![ip -br Shigeru](img/2b_ipbr_Shigeru.png)

**Fuyutsuki**

![ip -br Fuyutsuki](img/2b_ipbr_Fuyutsuki.png)

**Maya**

![ip -br Maya](img/2b_ipbr_Maya.png)

**Toji**

![ip -br Toji](img/2b_ipbr_Toji.png)


**Ping dua ujung link (contoh dari router anak ke parent):**

```
# contoh di Hikari
ping -c 2 192.237.4.109
```

**DHCP Gendou:**

```
ip -br addr show eth0; ip route | grep default
```

---

## Soal 3: Pulau-pulau yang terpisah (routing statis)

**Soal:** hubungkan semua subnet dengan routing statis dan jumlah rute sesedikit mungkin. Router selain Gendou cukup punya satu default route ke atas dan rute untuk subnet di bawahnya. Gendou memakai default route ke NAT1. Subnet satu cabang yang bisa digabung tepat menjadi satu CIDR harus diringkas. Buktikan Armisael bisa ping Lilith, Sachiel, dan Comm-Net.

**Analogi:** Gendou adalah kantor pusat yang punya buku alamat lengkap: "LAN ini lewat cabang Yui, LAN itu lewat cabang Asuka". Router cabang cukup tahu dua hal: alamat di bawahnya, dan "selain itu, serahkan ke atasan" (default route).

**Rute per router (tambahan di luar rute terhubung):**

| Router | Rute ke bawah | Default route |
|---|---|---|
| Gendou | 21 rute (lihat script Gendou) | `192.168.122.1` (NAT1, dari DHCP) |
| Hikari | `192.237.3.224/27` via 192.237.4.138 (Kaworu) | `192.237.4.109` (Gendou) |
| Kaworu | - | `192.237.4.137` (Hikari) |
| Asuka | `192.237.3.128/26` via 192.237.4.154 (Kensuke)<br>`192.237.4.48/29` via 192.237.4.158 (Ritsuko) | `192.237.4.117` (Gendou) |
| Kensuke | - | `192.237.4.153` (Asuka) |
| Ritsuko | - | `192.237.4.157` (Asuka) |
| Kaji | - | `192.237.4.121` (Gendou) |
| Misato | - | `192.237.4.125` (Gendou) |
| Shigeru | `192.237.4.88/29` via 192.237.4.170 (Makoto) | `192.237.4.129` (Gendou) |
| Makoto | - | `192.237.4.169` (Shigeru) |
| Fuyutsuki | `192.237.3.192/27` via 192.237.4.162 (Maya)<br>`192.237.4.72/29` via 192.237.4.166 (Toji) | `192.237.4.133` (Gendou) |
| Maya | - | `192.237.4.161` (Fuyutsuki) |
| Toji | - | `192.237.4.165` (Fuyutsuki) |
| Yui | `192.237.0.0/23` via 192.237.4.142 (Rei)<br>`192.237.4.32/28` via 192.237.4.146 (Mari)<br>`192.237.4.0/27` via 192.237.4.150 (Shinji) | `192.237.4.113` (Gendou) |
| Rei | - | `192.237.4.141` (Yui) |
| Mari | - | `192.237.4.145` (Yui) |
| Shinji | - | `192.237.4.149` (Yui) |

**Ringkasan CIDR di Gendou:** subnet yang bersebelahan dan berada di satu cabang digabung.

- `192.237.4.80/29` (Monolith) + `192.237.4.88/29` (Radar) menjadi `192.237.4.80/28` lewat Shigeru.
- Link `192.237.4.144/30` + `192.237.4.148/30` menjadi `192.237.4.144/29` lewat Yui.
- Link `192.237.4.152/30` + `192.237.4.156/30` menjadi `192.237.4.152/29` lewat Asuka.
- Link `192.237.4.160/30` + `192.237.4.164/30` menjadi `192.237.4.160/29` lewat Fuyutsuki.

Hasilnya, Gendou memiliki **21 rute statis**. Ditambah default dan 9 rute terhubung, totalnya `ip route | wc -l` = **31**.

**IP sementara node uji (soal 3-5).** IP permanen baru dibuat di soal 6. Saat soal 3, Armisael masih memakai `.82`, lalu dipindah ke `.83` di soal 6 sesuai urutan kiri-ke-kanan.

```
# Armisael (sementara)
ip addr add 192.237.4.82/29 dev eth0; ip route add default via 192.237.4.81
# Lilith / Sachiel / Comm-Net
ip addr add 192.237.4.74/29 dev eth0;  ip route add default via 192.237.4.73
ip addr add 192.237.3.130/26 dev eth0; ip route add default via 192.237.3.129
ip addr add 192.237.2.2/24 dev eth0;   ip route add default via 192.237.2.1
```

![IP sementara Armisael](img/3_ip_armisael.png)
![IP sementara node uji](img/3_ip_node_uji.png)

**Tabel rute:**

![Rute Gendou (31 baris)](img/3_gendou_route.png)
![Rute Hikari](img/3_route_Hikari.png)
![Rute Asuka](img/3_route_Asuka.png)
![Rute Shigeru](img/3_route_Shigeru.png)
![Rute Fuyutsuki](img/3_route_Fuyutsuki.png)
![Rute Yui](img/3_route_Yui.png)

**Bukti semua gateway LAN terjangkau dari Gendou:**

```
for ip in 192.237.0.1 192.237.2.1 192.237.3.1 192.237.3.129 192.237.3.193 192.237.3.225 192.237.4.1 192.237.4.33 192.237.4.49 192.237.4.57 192.237.4.65 192.237.4.73 192.237.4.81 192.237.4.89 192.237.4.97 192.237.4.101 192.237.4.105; do ping -c 1 -W 1 $ip >/dev/null && echo "$ip OK" || echo "$ip GAGAL"; done
```

![17 gateway OK](img/3_ping_semua_gateway.png)

**Bukti utama (diminta soal):**

```
# di Armisael
ping -c 3 192.237.4.74     # Lilith
ping -c 3 192.237.3.130    # Sachiel
ping -c 3 192.237.2.2      # Comm-Net
```

**Hasil:** semua 0% loss, dengan TTL 60, 60, dan 61.

- Lilith: balasan melewati Toji, Fuyutsuki, Gendou, Shigeru (4 router, TTL 60).
- Sachiel: balasan melewati Kensuke, Asuka, Gendou, Shigeru (4 router, TTL 60).
- Comm-Net: balasan melewati Hikari, Gendou, Shigeru (3 router, TTL 61).

![Armisael ping Lilith, Sachiel, Comm-Net](img/3_ping_armisael.png)

---

## Soal 4: Haus kabar dari dunia luar (NAT)

**Soal:** beri seluruh jaringan akses internet lewat Gendou. Konfigurasinya tidak boleh perlu diubah saat IP NAT1 berganti. Hanya traffic dari prefix internal yang keluar lewat NAT1 yang diterjemahkan, sedangkan traffic antar-LAN tetap membawa alamat asli. Node juga harus bisa me-resolve domain. Buktikan ping 8.8.8.8 dan deb.debian.org dari Armisael dan Lilith, dan tunjukkan counter NAT.

**Analogi:** NAT seperti kantor pos di gerbang kompleks. Surat warga yang keluar kompleks ditempeli alamat kantor pos sebagai pengirim, supaya balasan dari luar bisa kembali. Surat antar-warga di dalam kompleks tidak disentuh.

**Konfigurasi (bagian dari `/root/gendou.sh`):**

```
iptables -t nat -C POSTROUTING -s 192.237.0.0/16 -o eth0 -j MASQUERADE 2>/dev/null || \
iptables -t nat -A POSTROUTING -s 192.237.0.0/16 -o eth0 -j MASQUERADE
```

**Kenapa begini:**

- **`MASQUERADE`, bukan `SNAT --to-source`:** `MASQUERADE` selalu memakai IP `eth0` saat itu. Jadi kalau DHCP NAT1 memberi IP baru, aturan tidak perlu diubah.
- **`-s 192.237.0.0/16 -o eth0`:** hanya paket dari prefix internal yang keluar ke NAT1 yang diterjemahkan. Paket antar-LAN tidak keluar lewat `eth0`, jadi alamat aslinya tetap.
- **Pola `-C ... || -A ...`:** aturan hanya ditambahkan kalau belum ada, jadi script aman dijalankan berulang.
- **DNS:** host memakai `nameserver 192.168.122.1`, ditulis otomatis oleh baris `up` di `/etc/network/interfaces` (soal 6). Saat soal 4, DNS host diisi manual dengan nilai yang sama.

**Bukti:**

![Armisael ping 8.8.8.8 dan deb.debian.org](img/4_ping_armisael.png)
![Lilith ping 8.8.8.8 dan deb.debian.org](img/4_ping_lilith.png)

```
# di Gendou
iptables -t nat -L POSTROUTING -n -v
```

![Counter MASQUERADE](img/4_counter_nat.png)

**Traffic antar-LAN tetap membawa alamat asli:** `tcpdump` di Lilith saat Armisael melakukan ping menunjukkan sumber `192.237.4.82` (IP Armisael saat itu), bukan IP Gendou.

```
# di Lilith (sambil Armisael ping Lilith)
timeout 30 tcpdump -n -i eth0 icmp -c 3
```

![Alamat asli antar-LAN](img/4_antar_lan_asli.png)

Catatan: counter NAT hanya bertambah untuk paket pertama tiap aliran, karena tabel `nat` hanya diperiksa saat koneksi baru dibuat. Jadi 3 ping dalam satu aliran terhitung 1.

---

## Soal 5: Pintu depan dikunci rapat (firewall Gendou)

**Soal:** di Gendou, ubah policy INPUT dan FORWARD menjadi DROP, lalu izinkan: (a) balasan koneksi yang sudah ada, (b) internal ke internet, (c) antar-LAN, (d) internal ke Gendou sendiri. Loopback dan DHCP dari NAT1 tetap jalan, dan koneksi baru dari sisi NAT1 tidak boleh masuk. Semuanya ditulis di script Gendou. Tunjukkan `iptables -S` dan buktikan ping 8.8.8.8 dari Armisael masih berhasil.

**Konfigurasi (bagian akhir `/root/gendou.sh`):**

```
ipt() { iptables -C "$@" 2>/dev/null || iptables -A "$@"; }
ipt INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT    # (a) balasan
ipt INPUT -i lo -j ACCEPT                                          # loopback
ipt INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT           # DHCP dari NAT1
ipt INPUT -s 192.237.0.0/16 -j ACCEPT                              # (d) internal ke Gendou
ipt FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT  # (a) balasan
ipt FORWARD -s 192.237.0.0/16 -o eth0 -j ACCEPT                    # (b) internal ke internet
ipt FORWARD -s 192.237.0.0/16 -d 192.237.0.0/16 -j ACCEPT          # (c) antar-LAN
iptables -P INPUT DROP
iptables -P FORWARD DROP
```

**Kenapa urutannya begini:** semua aturan izin dipasang **lebih dulu**, baru policy diubah ke DROP di akhir. Kalau terbalik, ada jeda saat semua lalu lintas terputus, termasuk koneksi yang sedang dipakai.

**Kenapa koneksi baru dari NAT1 tertolak:** paket baru dari `eth0` tidak cocok dengan aturan izin mana pun. Ia bukan balasan, bukan dari `192.237.0.0/16`, dan bukan DHCP. Jadi paket itu jatuh ke policy DROP. Balasan dari internet tetap masuk lewat aturan `ESTABLISHED,RELATED`.

**Bukti:**

```
# di Gendou
iptables -S
iptables -L -n -v --line-numbers
iptables -S -v
```

![iptables -S dan -L di Gendou](img/5_iptables_gendou.png)
![Counter tiap aturan](img/5_iptables_gendou_counter.png)

```
# di Armisael
ping -c 2 8.8.8.8; ping -c 2 deb.debian.org; ping -c 2 192.237.4.74; ping -c 2 192.237.4.129
```

**Hasil:** internet, DNS, antar-LAN (Lilith), dan Gendou sendiri (`.129`) tetap berhasil setelah policy DROP.

![Armisael setelah firewall](img/5_ping_armisael.png)

### Script lengkap Gendou (`/root/gendou.sh`, soal 2 sampai 5)

```bash
#!/bin/bash
# gendou.sh - Gendou: rute (soal 3), NAT (soal 4), firewall (soal 5). Aman dijalankan berulang.

# eth0: DHCP dari NAT1
ip link set eth0 up
command -v dhclient >/dev/null || dpkg -i /root/debs/isc-dhcp-common_*.deb /root/debs/isc-dhcp-client_*.deb
pidof dhclient >/dev/null || dhclient eth0

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

# Link ke router lain dan LAN Cmd
ip addr replace 192.237.4.113/30 dev eth1   # Yui
ip addr replace 192.237.4.109/30 dev eth2   # Hikari
ip addr replace 192.237.4.117/30 dev eth3   # Asuka
ip addr replace 192.237.4.121/30 dev eth4   # Kaji
ip addr replace 192.237.4.125/30 dev eth5   # Misato
ip addr replace 192.237.4.129/30 dev eth6   # Shigeru
ip addr replace 192.237.4.133/30 dev eth7   # Fuyutsuki
ip addr replace 192.237.4.105/30 dev eth8   # Switch-Cmd
for i in 1 2 3 4 5 6 7 8; do ip link set eth$i up; done
# --- static routes ---
ip route replace 192.237.2.0/24   via 192.237.4.110   # Hikari
ip route replace 192.237.3.224/27 via 192.237.4.110
ip route replace 192.237.4.136/30 via 192.237.4.110
ip route replace 192.237.3.128/26 via 192.237.4.118   # Asuka
ip route replace 192.237.4.48/29  via 192.237.4.118
ip route replace 192.237.4.96/30  via 192.237.4.118
ip route replace 192.237.4.152/29 via 192.237.4.118
ip route replace 192.237.4.100/30 via 192.237.4.122   # Kaji
ip route replace 192.237.4.64/29  via 192.237.4.126   # Misato
ip route replace 192.237.4.80/28  via 192.237.4.130   # Shigeru
ip route replace 192.237.4.168/30 via 192.237.4.130
ip route replace 192.237.3.192/27 via 192.237.4.134   # Fuyutsuki
ip route replace 192.237.4.56/29  via 192.237.4.134
ip route replace 192.237.4.72/29  via 192.237.4.134
ip route replace 192.237.4.160/29 via 192.237.4.134
ip route replace 192.237.0.0/23   via 192.237.4.114   # Yui
ip route replace 192.237.3.0/25   via 192.237.4.114
ip route replace 192.237.4.0/27   via 192.237.4.114
ip route replace 192.237.4.32/28  via 192.237.4.114
ip route replace 192.237.4.140/30 via 192.237.4.114
ip route replace 192.237.4.144/29 via 192.237.4.114
# --- NAT (soal 4) ---
iptables -t nat -C POSTROUTING -s 192.237.0.0/16 -o eth0 -j MASQUERADE 2>/dev/null || iptables -t nat -A POSTROUTING -s 192.237.0.0/16 -o eth0 -j MASQUERADE
# --- Firewall Gendou (soal 5): aturan izin ---
ipt() { iptables -C "$@" 2>/dev/null || iptables -A "$@"; }
ipt INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
ipt INPUT -i lo -j ACCEPT
ipt INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT
ipt INPUT -s 192.237.0.0/16 -j ACCEPT
ipt FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
ipt FORWARD -s 192.237.0.0/16 -o eth0 -j ACCEPT
ipt FORWARD -s 192.237.0.0/16 -d 192.237.0.0/16 -j ACCEPT
# --- policy terkunci (soal 5), paling akhir ---
iptables -P INPUT DROP
iptables -P FORWARD DROP
```

---

## Soal 6: Alamat para pilot (IP statis host)

**Soal:** beri IP statis dan gateway ke semua node non-router sesuai aturan glosarium. Simpan agar bertahan setelah restart. Tunjukkan `ip -br` dan ping ke gateway di Unit-01.

**Temuan cara persistensi** (dibuktikan dengan membaca skrip start container, bukan menebak):

- PID 1 container adalah `dumb-init -- /etc/debinet-init.sh`.
- Sebelum itu, skrip GNS3 `/gns3/init.sh` menjalankan **`ifup -a -f`** setiap node menyala. `ifup` ini applet busybox dari `/gns3/bin`, bukan paket `ifupdown`, yang memang tidak terpasang di image.
- `mount` menunjukkan `/etc/network` dan `/root` di-*bind mount* dari volume GNS3, jadi isinya bertahan.

Kesimpulannya: cukup tulis `/etc/network/interfaces`. GNS3 akan memasangnya sendiri setiap node start.

**Contoh konfigurasi (Unit-01):**

```
cat > /etc/network/interfaces << 'EOF'
auto eth0
iface eth0 inet static
    address 192.237.4.66
    netmask 255.255.255.248
    gateway 192.237.4.65
    up echo nameserver 192.168.122.1 > /etc/resolv.conf
EOF
ip addr flush dev eth0
/gns3/bin/busybox ifup eth0
```

Baris `up echo nameserver ...` menulis DNS setiap interface naik, sehingga DNS host juga bertahan.

**Tabel IP host (25 node):**

| Node | IP | Gateway | Switch (router) |
|---|---|---|---|
| Quarters | `192.237.0.2/23` | 192.237.0.1 | Quarters (Rei) |
| Comm-Net | `192.237.2.2/24` | 192.237.2.1 | Comm (Hikari) |
| Hangar-Crew | `192.237.3.2/25` | 192.237.3.1 | Hangar (Yui) |
| Sachiel | `192.237.3.130/26` | 192.237.3.129 | Bunker (Kensuke) |
| Medic-Bay | `192.237.3.194/27` | 192.237.3.193 | Medic (Maya) |
| Pen-Pen | `192.237.3.195/27` | 192.237.3.193 | Medic (Maya) |
| Relay-Node | `192.237.3.226/27` | 192.237.3.225 | Relay (Kaworu) |
| Garden-Staff | `192.237.4.2/27` | 192.237.4.1 | Garden (Shinji) |
| Dock-Crew | `192.237.4.34/28` | 192.237.4.33 | Dock (Mari) |
| Entry-Plug | `192.237.4.50/29` | 192.237.4.49 | Lab (Ritsuko) |
| Dummy-Plug | `192.237.4.51/29` | 192.237.4.49 | Lab (Ritsuko) |
| Magi-Casper | `192.237.4.58/29` | 192.237.4.57 | Terminal (Fuyutsuki) |
| Magi-Balthasar | `192.237.4.59/29` | 192.237.4.57 | Terminal (Fuyutsuki) |
| Magi-Melchior | `192.237.4.60/29` | 192.237.4.57 | Terminal (Fuyutsuki) |
| Unit-01 | `192.237.4.66/29` | 192.237.4.65 | Cage (Misato) |
| Unit-02 | `192.237.4.67/29` | 192.237.4.65 | Cage (Misato) |
| Unit-00 | `192.237.4.68/29` | 192.237.4.65 | Cage (Misato) |
| Lilith | `192.237.4.74/29` | 192.237.4.73 | Dogma (Toji) |
| Adam | `192.237.4.75/29` | 192.237.4.73 | Dogma (Toji) |
| Zeruel | `192.237.4.82/29` | 192.237.4.81 | Monolith (Shigeru) |
| Armisael | `192.237.4.83/29` | 192.237.4.81 | Monolith (Shigeru) |
| Radar-Array | `192.237.4.90/29` | 192.237.4.89 | Radar (Makoto) |
| Archive-Vault | `192.237.4.98/30` | 192.237.4.97 | Archive (Asuka) |
| Spy | `192.237.4.102/30` | 192.237.4.101 | Intel (Kaji) |
| Tokyo3-Core | `192.237.4.106/30` | 192.237.4.105 | Cmd (Gendou) |

Seluruh 25 host sudah diterapkan dan ping ke gateway masing-masing 0% loss.

**Script cadangan:** `/root/ip-host.sh` bisa ditempel di host mana pun. Script ini membaca hostname, memilih IP yang sesuai, dan menolak berjalan kalau ditempel di router.

<details>
<summary>Isi <code>ip-host.sh</code></summary>

```bash
#!/bin/bash
# ip-host.sh - IP statis host (soal 6). Satu script yang sama untuk semua 25 host.
# Nama node dibaca dari hostname. Kalau bukan host yang dikenal (mis. router), tidak ada yang diubah.
nama=$(hostname); nama=${nama%%.*}
ip link show eth0 >/dev/null 2>&1 || { echo "GAGAL: eth0 tidak ada. Tidak ada yang diubah."; exit 1; }
case "$nama" in
  Quarters)        ip=192.237.0.2;    mask=255.255.254.0;   gw=192.237.0.1 ;;
  Comm-Net)        ip=192.237.2.2;    mask=255.255.255.0;   gw=192.237.2.1 ;;
  Hangar-Crew)     ip=192.237.3.2;    mask=255.255.255.128; gw=192.237.3.1 ;;
  Sachiel)         ip=192.237.3.130;  mask=255.255.255.192; gw=192.237.3.129 ;;
  Medic-Bay)       ip=192.237.3.194;  mask=255.255.255.224; gw=192.237.3.193 ;;
  Pen-Pen)         ip=192.237.3.195;  mask=255.255.255.224; gw=192.237.3.193 ;;
  Relay-Node)      ip=192.237.3.226;  mask=255.255.255.224; gw=192.237.3.225 ;;
  Garden-Staff)    ip=192.237.4.2;    mask=255.255.255.224; gw=192.237.4.1 ;;
  Dock-Crew)       ip=192.237.4.34;   mask=255.255.255.240; gw=192.237.4.33 ;;
  Entry-Plug)      ip=192.237.4.50;   mask=255.255.255.248; gw=192.237.4.49 ;;
  Dummy-Plug)      ip=192.237.4.51;   mask=255.255.255.248; gw=192.237.4.49 ;;
  Magi-Casper)     ip=192.237.4.58;   mask=255.255.255.248; gw=192.237.4.57 ;;
  Magi-Balthasar)  ip=192.237.4.59;   mask=255.255.255.248; gw=192.237.4.57 ;;
  Magi-Melchior)   ip=192.237.4.60;   mask=255.255.255.248; gw=192.237.4.57 ;;
  Unit-01)         ip=192.237.4.66;   mask=255.255.255.248; gw=192.237.4.65 ;;
  Unit-02)         ip=192.237.4.67;   mask=255.255.255.248; gw=192.237.4.65 ;;
  Unit-00)         ip=192.237.4.68;   mask=255.255.255.248; gw=192.237.4.65 ;;
  Lilith)          ip=192.237.4.74;   mask=255.255.255.248; gw=192.237.4.73 ;;
  Adam)            ip=192.237.4.75;   mask=255.255.255.248; gw=192.237.4.73 ;;
  Zeruel)          ip=192.237.4.82;   mask=255.255.255.248; gw=192.237.4.81 ;;
  Armisael)        ip=192.237.4.83;   mask=255.255.255.248; gw=192.237.4.81 ;;
  Radar-Array)     ip=192.237.4.90;   mask=255.255.255.248; gw=192.237.4.89 ;;
  Archive-Vault)   ip=192.237.4.98;   mask=255.255.255.252; gw=192.237.4.97 ;;
  Spy)             ip=192.237.4.102;  mask=255.255.255.252; gw=192.237.4.101 ;;
  Tokyo3-Core)     ip=192.237.4.106;  mask=255.255.255.252; gw=192.237.4.105 ;;
  *) echo "GAGAL: '$nama' bukan host yang dikenal (router?). Tidak ada yang diubah."; exit 1 ;;
esac

cat > /etc/network/interfaces << CFG
auto eth0
iface eth0 inet static
    address $ip
    netmask $mask
    gateway $gw
    up echo nameserver 192.168.122.1 > /etc/resolv.conf
CFG

ip addr flush dev eth0
/gns3/bin/busybox ifup -f eth0
echo "== $nama =="
ip -br addr show eth0
ip route
# pemeriksaan hasil: IP harus benar-benar terpasang di eth0
if ip -4 -o addr show dev eth0 | grep -q " $ip/"; then
  echo "OK: $nama memakai $ip (gateway $gw)"
else
  echo "GAGAL: $ip tidak terpasang di eth0"; exit 1
fi
```

</details>

**Bukti (setelah Unit-01 di-Stop lalu di-Start di GNS3, tanpa mengetik apa pun):**

```
# di Unit-01
ip -br addr
ping -c 3 192.237.4.65
```

**Hasil:** `eth0 192.237.4.66/29` kembali sendiri, dan ping ke gateway 0% loss.

![Unit-01 setelah restart](img/6_unit01_restart.png)

---

## Soal 7: Membangunkan MAGI (listener)

**Soal:** pasang `iptables` dan `netcat-traditional` lewat `/root/<nama>.sh`, lalu nyalakan listener sesuai glosarium: **Casper 5000, Balthasar 5000 dan 5001, Melchior 5000**. Dari Lilith, kirim pesan ke ketiganya dan ke port 5001 Balthasar. Tampilkan pesan yang diterima di tiap node.

**Analogi:** listener adalah petugas loket yang menunggu di nomor loket (port) tertentu. `nc` dari Lilith adalah tamu yang datang membawa surat. Surat yang diterima dicatat di buku (`/root/pesan-<port>.log`).

**Hal penting di script:**

- `nc` bawaan image adalah **OpenBSD netcat**, jadi dipakai **`nc.traditional`** secara eksplisit.
- `nc -l` berhenti setelah satu koneksi, sehingga listener dibungkus `while true` supaya terus hidup.
- Script memeriksa `ss -ltn` lebih dulu. Kalau port sudah didengar, listener tidak dinyalakan lagi, jadi script aman dijalankan berulang tanpa listener ganda.
- `apt-get` memakai `-o Acquire::Check-Date=false`, karena jam node tidak sesuai jam asli dan `trixie-security` menolak tanggal yang dianggap tidak valid.

**`/root/balthasar.sh`** (Casper dan Melchior identik, hanya baris `listen 5001` dihapus):

```
#!/bin/bash
# balthasar.sh - soal 7: pasang iptables + netcat-traditional, nyalakan listener TCP 5000 dan 5001
export DEBIAN_FRONTEND=noninteractive
APT="-o Acquire::Check-Date=false -o Acquire::ForceIPv4=true"

# 1. paket (dilewati kalau sudah ada)
if ! command -v nc.traditional >/dev/null || ! command -v iptables >/dev/null; then
  apt-get $APT update
  apt-get $APT install -y iptables netcat-traditional
fi

# 2. listener: dinyalakan hanya kalau port belum didengar
listen() {
  port=$1
  if ss -ltn | grep -q ":$port "; then
    echo "port $port sudah mendengar, dilewati"
  else
    setsid nohup bash -c "while true; do nc.traditional -l -p $port >> /root/pesan-$port.log; done" >/dev/null 2>&1 &
    sleep 1
    echo "listener port $port dinyalakan"
  fi
}
listen 5000
listen 5001
```

**Mengirim dari Lilith:**

```
ping -c 2 192.237.4.58
echo "Pesan dari Lilith ke Casper port 5000"    | nc -N 192.237.4.58 5000; echo "rc=$?"
echo "Pesan dari Lilith ke Balthasar port 5000" | nc -N 192.237.4.59 5000; echo "rc=$?"
echo "Pesan dari Lilith ke Balthasar port 5001" | nc -N 192.237.4.59 5001; echo "rc=$?"
echo "Pesan dari Lilith ke Melchior port 5000"  | nc -N 192.237.4.60 5000; echo "rc=$?"
```

`-N` membuat `nc` (OpenBSD) di Lilith menutup koneksi setelah pesan terkirim. Ping ber-TTL 62 karena balasan melewati Fuyutsuki dan Toji.

![Lilith mengirim](img/7_lilith_kirim.png)

**Membaca pesan di tiap node:**

```
ss -ltn | grep -E ':(5000|5001) '
cat /root/pesan-5000.log      # Balthasar juga: cat /root/pesan-5001.log
```

![Casper menerima](img/7_casper_pesan.png)
![Balthasar menerima di 5000 dan 5001](img/7_balthasar_pesan.png)
![Melchior menerima](img/7_melchior_pesan.png)

**Hasil:** setiap node menerima pesannya sendiri, pesan Balthasar tidak tertukar antar port, dan baris `LISTEN` tetap ada setelah pesan diterima.

---

## Soal 8: Mengenali kondisi normal

**Soal:** Pen-Pen dan Tokyo3-Core harus melayani dulu. Port 80 menjawab `Welcome to {hostname}`, dan port 8080 di Tokyo3-Core menjawab `syifa imutz`. Tunjukkan `nc` dari Lilith ke ketiga port itu, dan tunjukkan bahwa port yang tidak dilayani (misalnya 22) langsung gagal, bukan menggantung.

**Konsep:** port tanpa layanan dibalas kernel dengan paket **RST**, sehingga klien langsung mendapat `Connection refused`. Bandingkan dengan firewall `DROP` nanti: paket dibuang diam-diam, dan klien menunggu sampai timeout. Kondisi normal ini menjadi pembanding untuk soal-soal firewall berikutnya.

**`/root/tokyo3-core.sh`** (Pen-Pen sama, hanya baris `serve 80`):

```
#!/bin/bash
# tokyo3-core.sh - soal 8: pasang iptables + netcat-traditional, nyalakan layanan yang menjawab
export DEBIAN_FRONTEND=noninteractive
APT="-o Acquire::Check-Date=false -o Acquire::ForceIPv4=true"

# 1. paket (dilewati kalau sudah ada)
if ! command -v nc.traditional >/dev/null || ! command -v iptables >/dev/null; then
  apt-get $APT update
  apt-get $APT install -y iptables netcat-traditional
fi

# 2. layanan: tiap koneksi dijawab satu kalimat lalu ditutup. Dinyalakan hanya kalau port belum didengar
serve() {
  port=$1; text=$2
  if ss -ltn | grep -q ":$port "; then
    echo "port $port sudah mendengar, dilewati"
  else
    setsid nohup bash -c "while true; do echo '$text' | nc.traditional -l -p $port -q 1; done" >/dev/null 2>&1 &
    sleep 1
    echo "layanan port $port dinyalakan"
  fi
}
serve 80 "Welcome to $(hostname)"
serve 8080 "syifa imutz"
```

`-q 1` membuat `nc.traditional` menutup koneksi 1 detik setelah jawaban terkirim, lalu loop segera membuka listener baru.

**Bukti dari Lilith:**

```
ping -c 2 192.237.3.195
nc -w 2 192.237.3.195 80
nc -w 2 192.237.4.106 80
nc -w 2 192.237.4.106 8080
time nc -v -w 5 192.237.3.195 22
time nc -v -w 5 192.237.4.106 22
```

![Tiga balasan](img/8_nc_lilith.png)

**Hasil:** `Welcome to Pen-Pen`, `Welcome to Tokyo3-Core`, `syifa imutz`. Ping ke Pen-Pen ber-TTL 61 (Maya, Fuyutsuki, Toji).

![Port 22 langsung ditolak](img/8_port22_gagal.png)

**Hasil:** kedua port 22 `Connection refused` dalam **0,003 detik**. Port itu langsung gagal, tidak menggantung sampai timeout 5 detik.

---

# Babak 2: Sabotase

**Metode yang dipakai untuk soal 9 dan 10:** script asisten dijalankan tanpa membaca isinya. Sebagai gantinya, kondisi router difoto **sebelum** dan **sesudah** sabotase dengan perintah yang sama, lalu dibandingkan dengan `diff`. Setiap baris selisih (selain tanggal) adalah calon penyebab. Dengan cara ini penyebab kedua dan ketiga tidak terlewat, dan setelah perbaikan bisa dibuktikan bahwa kondisi kembali **persis** seperti semula.

```
# foto kondisi (Soal 9, di Shigeru)
{ date; ip -br addr; ip route; ip rule; ip route show table all | grep -v -E '^(local|broadcast)'; \
  sysctl net.ipv4.ip_forward net.ipv4.conf.all.rp_filter net.ipv4.conf.all.forwarding; \
  iptables -S; iptables -t nat -S; iptables -t mangle -S; ip neigh; } > /root/baseline/sebelum.txt 2>&1
```

**Mengambil script ke node:** link Drive biasa mengembalikan halaman HTML `Google Drive - Virus scan warning`, bukan file. Yang berhasil adalah alamat unduhan langsung. Keutuhan file dicek dengan ukuran dan `sha256sum`, tanpa membuka isinya:

```
curl -L -o /root/break_routing.sh "https://drive.usercontent.google.com/download?id=1ub7LjL2BdZdVq6n_AbuqcO416Z8QJGVs&export=download&confirm=t"
wc -c /root/break_routing.sh                 # 1684
sha256sum /root/break_routing.sh | cut -c1-16   # 643d8498126f0b5f
# break_nat.sh: id 1oX7r9BmMPumqrIb71Vbk43Y6CQEOvDRJ, 2146 byte, cbadcd7e97a3b26b
```

Router tidak menyimpan DNS setelah reset. Karena itu `nameserver 192.168.122.1` diisi dulu sebelum `curl`.

![Unduhan break_routing.sh terverifikasi](img/9_bukti_curl_break_routing.png)

---

## Soal 9: Jalur belakang diutak-atik (`break_routing.sh`)

**Soal:** Lilith tidak mendapat jawaban dari Armisael, padahal Armisael masih bisa ping gateway-nya sendiri. Jalankan `break_routing.sh` di Shigeru, temukan semua penyebab, perbaiki, jelaskan gejalanya, lalu buktikan Lilith bisa ping Armisael kembali.

**Kondisi normal (sebelum sabotase):** Lilith ke Armisael 0% loss, TTL 60. Shigeru: `ip_forward = 1`, default via `192.237.4.129` (Gendou).


**Menjalankan sabotase dan membandingkan:**

```
# di Shigeru
sh /root/break_routing.sh
{ ...perintah foto yang sama... } > /root/baseline/sesudah.txt 2>&1
diff /root/baseline/sebelum.txt /root/baseline/sesudah.txt
```

![Diff sebelum dan sesudah sabotase](img/9_diff_sebelum_sesudah.png)

**Gejala:**

![Lilith gagal ping Armisael](img/9_gejala_lilith.png)
![Armisael masih bisa ping gateway](img/9_gejala_armisael.png)

### Empat penyebab

| # | Selisih di `diff` | Arti |
|---|---|---|
| 1 | `net.ipv4.ip_forward = 0` (juga `conf.all.forwarding = 0`) | Shigeru berhenti meneruskan paket antar-interface |
| 2 | `default via 192.237.4.170 dev eth1` (tadinya `via 192.237.4.129 dev eth0`) | Jalan keluar dibelokkan ke Makoto. Default Makoto kembali ke Shigeru, jadi paket berputar |
| 3 | `blackhole 192.237.4.72/29` | Semua paket menuju LAN Dogma (tempat Lilith) dibuang diam-diam |
| 4 | `90: from all iif eth2 lookup 100` + `unreachable default table 100` | Paket yang **masuk dari Monolith** (`eth2`) dipaksa memakai tabel 100, yang isinya hanya "tidak ada jalan" |

**Kenapa Armisael masih bisa ping gateway:** paket itu ditujukan ke `192.237.4.81`, alamat milik Shigeru sendiri. Linux memeriksa tabel `local` lebih dulu (aturan prioritas 0), sebelum aturan prioritas 90. Paket diterima Shigeru sendiri dan tidak perlu diteruskan, jadi penyebab 1, 3, dan 4 tidak berlaku. Balasannya keluar lewat rute terhubung `192.237.4.80/29`.

**Kenapa Lilith gagal:** pada jalur pergi, paket Lilith tiba di Shigeru dan harus diteruskan ke Armisael, tetapi `ip_forward = 0` menjatuhkannya (penyebab 1). Seandainya diteruskan, balasan Armisael masuk dari `eth2` dan jatuh ke tabel 100 yang `unreachable` (penyebab 4), lalu tujuan Dogma terkena `blackhole` (penyebab 3). Penyebab 2 merusak semua jalur keluar lain. Setiap penyebab cukup untuk memutus sendiri, jadi keempatnya harus diperbaiki.

### Perbaikan

```
# di Shigeru
sysctl -w net.ipv4.ip_forward=1                       # penyebab 1
ip route replace default via 192.237.4.129 dev eth0   # penyebab 2
ip route del blackhole 192.237.4.72/29                # penyebab 3
ip rule del iif eth2 lookup 100 priority 90           # penyebab 4
ip route flush table 100                              # penyebab 4
{ ...perintah foto yang sama... } > /root/baseline/pulih.txt 2>&1
diff /root/baseline/sebelum.txt /root/baseline/pulih.txt
```

**Hasil:** `diff` hanya menyisakan baris tanggal. Rute, aturan, dan forwarding kembali persis seperti kondisi normal. `sysctl ip_forward=1` ikut mengembalikan `conf.all.forwarding`.

![Diff setelah perbaikan](img/9_diff_pulih.png)

```
# di Lilith
ping -c 3 192.237.4.83
```

**Hasil:** 0% loss, TTL 60, sama seperti sebelum sabotase.

![Lilith ping Armisael pulih](img/9_pulih_ping_lilith.png)

---

## Soal 10: Para pilot terkunci di dalam (`break_nat.sh`)

**Soal:** Unit-01, Unit-02, dan Unit-00 di Cage tidak bisa ping 8.8.8.8, padahal Spy di Intel baik-baik saja dan ping Cage ke Lilith normal. Jalankan `break_nat.sh` di Misato dan di Gendou. Jelaskan kenapa Cage terdampak tapi Intel tidak, buktikan Unit-01 bisa ping 8.8.8.8, dan sebutkan di router mana alamat sumber diterjemahkan.

**Kondisi normal:** Unit-01 dan Spy ping 8.8.8.8 0% loss, TTL 110. NAT Gendou hanya berisi `MASQUERADE` untuk `192.237.0.0/16`, dan tabel NAT Misato kosong.

![Unit-01 normal](img/10_sebelum_unit01.png)

**Sabotase (Misato dulu, lalu Gendou), foto, dan `diff`:**

```
sh /root/break_nat.sh
{ date; ip -br addr; ip route; ip rule; sysctl net.ipv4.ip_forward; iptables -S; iptables -t nat -S; iptables -t mangle -S; } > /root/baseline/sesudah.txt 2>&1
diff /root/baseline/sebelum.txt /root/baseline/sesudah.txt
```

![Diff Misato](img/10_diff_misato.png)
![Diff Gendou](img/10_diff_gendou.png)

**Gejala:**

![Unit-01 gagal ke internet, normal ke Lilith](img/10_gejala_unit01.png)
![Spy tetap online](img/10_gejala_spy.png)

### Dua penyebab

| Router | Aturan yang ditambahkan | Arti |
|---|---|---|
| Misato | `-A POSTROUTING -s 192.237.4.64/29 ! -d 192.237.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1` | Paket Cage yang menuju luar diubah pengirimnya menjadi `172.31.99.1`. Alamat itu tidak bisa dibalas, dan juga tidak cocok dengan `MASQUERADE` Gendou (`-s 192.237.0.0/16`) |
| Gendou | `-I POSTROUTING 1 -s 192.237.4.64/29 -o eth0 -j RETURN` | Disisipkan **sebelum** `MASQUERADE`, sehingga paket Cage keluar dari rantai tanpa diterjemahkan. Alamat privat `192.237.4.x` keluar ke NAT1 dan balasannya tidak bisa kembali |

**Kenapa Cage terdampak tapi Intel tidak:** kedua aturan hanya cocok untuk sumber **`192.237.4.64/29`**, subnet Cage. Spy berada di `192.237.4.100/30`, jadi tidak pernah cocok. Kedua aturan juga hanya berlaku untuk traffic keluar (`! -d 192.237.0.0/16` di Misato, `-o eth0` di Gendou). Itu sebabnya Cage ke Lilith tetap normal.

### Perbaikan bertahap

Perbaikan dilakukan satu per satu untuk membuktikan bahwa kedua penyebab sama-sama harus dihapus.

```
# 1) Misato
iptables -t nat -D POSTROUTING -s 192.237.4.64/29 ! -d 192.237.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1
# uji tengah di Unit-01
ping -c 3 -W 2 8.8.8.8
```

**Hasil uji tengah:** masih 100% loss. Satu perbaikan belum cukup, karena aturan `RETURN` di Gendou masih aktif.

![Uji tengah masih gagal](img/10_uji_tengah_unit01.png)

```
# 2) Gendou
iptables -t nat -D POSTROUTING -s 192.237.4.64/29 -o eth0 -j RETURN
iptables -t nat -Z POSTROUTING      # nolkan counter supaya bukti bersih
# di Unit-01
ping -c 3 -W 2 8.8.8.8
```

**Hasil:** 0% loss, TTL 110.

![Unit-01 pulih](img/10_pulih_unit01.png)

### Router yang menerjemahkan alamat sumber: Gendou

```
# di Gendou dan di Misato
iptables -t nat -L POSTROUTING -n -v
```

![Counter MASQUERADE Gendou](img/10_counter_gendou.png)
![NAT Misato kosong](img/10_nat_misato_kosong.png)

Setelah counter dinolkan, `MASQUERADE` Gendou mencatat **1 paket, 84 byte**, yaitu paket ping pertama Unit-01. Misato tidak memiliki aturan NAT sama sekali, jadi Misato hanya meneruskan paket tanpa menerjemahkan.

**Kondisi pulih penuh:**

![Diff pulih Gendou](img/10_diff_pulih_gendou.png)
![Diff pulih Misato](img/10_diff_pulih_misato.png)

Kedua `diff` hanya menyisakan baris tanggal.

---

# Babak 3: Pengamanan dan pemulihan jaringan (Soal 11–20)

**Penanggung jawab:** Muhammad Rifki Pribadi — 5027251087  
**Kelompok:** K-52 · **Lingkungan:** Operation Geofront, GNS3 Group C

Bagian ini disusun dari panduan konfigurasi dan 39 tangkapan layar dalam arsip praktikum. Konfigurasi menjelaskan rancangan, sedangkan hasil pengujian merujuk pada keluaran yang terlihat di foto. Pengujian tidak dijalankan ulang saat penyusunan laporan ini. Keterbatasan dokumentasi dicatat agar hasil yang diharapkan tidak tertukar dengan hasil yang sudah dibuktikan.

### Alamat yang digunakan

| Node/kelompok | Alamat IPv4 |
|---|---|
| Magi-Casper / Magi-Balthasar / Magi-Melchior | 192.237.4.58 / 192.237.4.59 / 192.237.4.60 |
| Gateway Terminal (Fuyutsuki) | 192.237.4.57 |
| Subnet Terminal | 192.237.4.56/29 |
| Unit-01 / Unit-02 / Unit-00 | 192.237.4.66 / 192.237.4.67 / 192.237.4.68 |
| Sachiel | 192.237.3.130 |
| Lilith / Adam | 192.237.4.74 / 192.237.4.75 |
| Entry-Plug / Dummy-Plug / Spy | 192.237.4.50 / 192.237.4.51 / 192.237.4.102 |
| Pen-Pen | 192.237.3.195 |
| Tokyo3-Core | 192.237.4.106 |
| Zeruel / Armisael | 192.237.4.82 / 192.237.4.83 |

### Urutan pengerjaan dan pembacaan bukti

1. Pastikan IP, routing, DNS, dan listener dari soal sebelumnya sudah aktif.
2. Terapkan pengamanan host pada soal 11–16, kemudian DNAT dan zona pada soal 17–18.
3. Pasang listener yang dibutuhkan sebelum mengaktifkan isolasi soal 19.
4. Simpan konfigurasi akhir dan lakukan uji pemulihan soal 20. Armisael harus tetap terisolasi sesudahnya.

Perintah pada blok pengujian dijalankan di node yang disebut pada komentar, bukan seluruhnya pada satu console. Opsi `nc -N` mengikuti varian netcat pada host penguji; `nc.traditional` pada panduan memakai `-w`. Script lengkap ditampilkan dalam bagian yang dapat dibuka di tiap soal dan tetap tersedia pada [panduan Web Console](PANDUAN-web-console-soal-11-20.md).

---

<a id="soal-11"></a>

## Soal 11: Casper menolak ping masuk

**Node:** Magi-Casper.

### Tujuan

Menolak ICMP echo-request menuju Casper tanpa memblokir ping yang dimulai oleh Casper sendiri. Layanan TCP 5000 tetap tersedia.

### Konfigurasi dan cara kerja

Aturan ditempatkan pada chain `HANTU` yang dipanggil dari `INPUT`. Hanya ICMP `echo-request` yang dibuang; balasan `echo-reply` tidak cocok dengan aturan tersebut. Karena itu, kebijakan ini tidak dengan sendirinya melarang Casper melakukan ping keluar.

<details>
<summary>Konfigurasi lengkap: /root/casper.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# casper.sh - soal 7 (listener TCP 5000) + soal 11 (Casper jadi hantu). Aman dijalankan berulang.
export DEBIAN_FRONTEND=noninteractive
APT="-o Acquire::Check-Date=false -o Acquire::ForceIPv4=true"

# 1. paket (dilewati kalau sudah ada)
if ! command -v nc.traditional >/dev/null || ! command -v iptables >/dev/null; then
  apt-get $APT update
  apt-get $APT install -y iptables netcat-traditional
fi

# 2. listener TCP 5000 (dinyalakan hanya kalau belum mendengar)
listen() {
  port=$1
  if ss -ltn | grep -q ":$port "; then
    echo "port $port sudah mendengar, dilewati"
  else
    setsid nohup bash -c "while true; do nc.traditional -l -p $port >> /root/pesan-$port.log; done" >/dev/null 2>&1 &
    sleep 1
    echo "listener port $port dinyalakan"
  fi
}
listen 5000

# 3. soal 11: tolak ping MASUK saja (echo-request). Ping KELUAR tetap jalan,
#    karena balasannya (echo-reply) adalah jenis paket lain. Policy tidak diubah, TCP 5000 tidak tersentuh.
iptables -N HANTU 2>/dev/null; iptables -F HANTU
iptables -A HANTU -p icmp --icmp-type echo-request -j DROP
iptables -C INPUT -j HANTU 2>/dev/null || iptables -I INPUT 1 -j HANTU
```

</details>

### Langkah pengujian

```bash
# Magi-Balthasar dan Lilith
ping -c 3 -W 2 192.237.4.58
# Magi-Casper
ping -c 3 192.237.4.59
ping -c 3 192.237.4.74
iptables -L HANTU -n -v
```

### Hasil dan analisis

| Pengujian | Hasil pada dokumentasi | Interpretasi |
|---|---|---|
| Balthasar → Casper | 3 dikirim, 0 diterima; 100% loss | Sesuai target pemblokiran ping masuk |
| Casper → Balthasar | 3 dikirim, 3 diterima; 0% loss | Ping keluar ke host satu LAN berfungsi |
| Lilith → Casper | `Destination Host Unreachable`; 100% loss | Ada masalah keterjangkauan, belum menjadi bukti DROP firewall |
| Casper → Lilith | `Destination Host Unreachable` | Ping keluar lintas jaringan belum berhasil pada foto ini |

**Kesimpulan:** pengujian satu LAN mendukung perilaku yang diinginkan. Pengujian lintas jaringan masih menunjukkan kendala jalur/IP; kegagalan tersebut tidak boleh seluruhnya diatribusikan kepada firewall.

### Dokumentasi

**Gambar 11.1.** Ping keluar Casper ke Balthasar berhasil, sedangkan tujuan Lilith masih menghasilkan Destination Host Unreachable.

![Dokumentasi soal 11, gambar 1](<img/11_casper_keluar.png>)

**Gambar 11.2.** Balthasar tidak menerima balasan ping dari Casper: 100% packet loss.

![Dokumentasi soal 11, gambar 2](img/11_coba_ping_casper(balthasar).png)

**Gambar 11.3.** Percobaan Lilith menuju Casper mengalami Destination Host Unreachable; bukti kendala keterjangkauan.

![Dokumentasi soal 11, gambar 3](<img/11_coba_ping_casper(lilith).png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-12"></a>

## Soal 12: Pemulihan firewall Casper

**Node:** Magi-Casper; Unit-00 dan Balthasar sebagai penguji.

### Tujuan

Memulihkan layanan TCP 5000 dan akses keluar Casper setelah skenario sabotase, sambil mempertahankan penolakan ping masuk dan kebijakan INPUT DROP.

### Konfigurasi dan cara kerja

Panduan memuat pengambilan snapshot sebelum/sesudah `break_fw.sh`, kemudian pembangunan ulang firewall. Aturan izin disusun sebelum kebijakan akhir `INPUT DROP`: loopback, koneksi `ESTABLISHED,RELATED`, dan TCP 5000. Ping masuk tetap dibuang. Default route Casper diarahkan ke `192.237.4.57`.

Foto yang tersedia tidak memuat perbandingan snapshot atau isi aturan hasil sabotase. Dengan demikian, penyebab spesifik perubahan firewall tidak dapat dipastikan dari dokumentasi ini. Script pemulihan di bawah adalah konfigurasi dalam panduan, bukan hasil rekonstruksi `diff` yang tidak tersedia.

<details>
<summary>Konfigurasi lengkap: /root/casper-fix.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# casper-fix.sh - soal 12: perbaikan setelah break_fw.sh. Firewall Casper DIBANGUN ULANG dari nol
# supaya penyebab apa pun di tabel filter ikut bersih. Tujuan hardening tetap:
#   policy INPUT = DROP, ping masuk ditolak, semua masuk yang tidak diizinkan dibuang.
# Aman dijalankan berulang.

# 0. buka sementara supaya tidak terkunci saat flush
iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT
iptables -F; iptables -X
iptables -t nat -F; iptables -t mangle -F

# 1. aturan izin (urutan penting)
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   # balasan ping 8.8.8.8, DNS, apt
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP                # tetap hantu (soal 11)
iptables -A INPUT -p tcp --dport 5000 -j ACCEPT                           # layanan MAGI (Unit-00 dkk)

# 2. keluar bebas, masuk selain di atas dibuang
iptables -P OUTPUT ACCEPT
iptables -P FORWARD DROP
iptables -P INPUT DROP

# 3. pastikan jalur keluar dan DNS utuh
ip route replace default via 192.237.4.57
grep -q nameserver /etc/resolv.conf || echo "nameserver 192.168.122.1" > /etc/resolv.conf
```

</details>

### Langkah pengujian

```bash
# Unit-00 (nc yang mendukung opsi -N)
echo cek | nc -N -w 3 192.237.4.58 5000; echo rc=$?
# Magi-Casper
tail -5 /root/pesan-5000.log
iptables -S
apt-get -o Acquire::Check-Date=false update
# Magi-Balthasar
ping -c 2 -W 2 192.237.4.58
```

### Hasil dan analisis

| Pengujian | Hasil pada dokumentasi | Interpretasi |
|---|---|---|
| Unit-00 → Casper:5000 | `rc=0` | Pengiriman TCP berhasil |
| Log Casper | Memuat `cek` dan `cek-dari-unit00` | Pesan tercatat di penerima; teks pengiriman kedua tidak terlihat pada foto pengirim |
| Balthasar → Casper (ping) | 100% loss | Ping masuk tetap tidak memperoleh balasan |
| `apt-get update` | Repository terjangkau, tetapi validasi OpenPGP gagal | Konektivitas HTTP terlihat; pembaruan paket belum berhasil sepenuhnya |

**Kesimpulan:** layanan TCP telah dapat digunakan dan ping masuk tetap terblokir. Foto APT memperlihatkan error signature/`--not-after`, sehingga tidak dilaporkan sebagai keberhasilan penuh. Perlu pemeriksaan waktu sistem, keyring, dan metadata repository. Bukti `INPUT DROP` serta snapshot sebelum/sesudah perlu dilengkapi.

### Dokumentasi

**Gambar 12.1.** Repository dapat dihubungi, tetapi APT gagal memvalidasi signature. Pembaruan belum berhasil sepenuhnya.

![Dokumentasi soal 12, gambar 1](<img/12_apt_casper.png>)

**Gambar 12.2.** Log TCP 5000 di Casper memuat pesan cek dan cek-dari-unit00.

![Dokumentasi soal 12, gambar 2](<img/12_cek_log_casper.png>)

**Gambar 12.3.** Ping Balthasar menuju Casper tetap tidak memperoleh balasan setelah pemulihan.

![Dokumentasi soal 12, gambar 3](<img/12_uji_balthasar.png>)

**Gambar 12.4.** Pengiriman TCP dari Unit-00 ke Casper port 5000 selesai dengan rc=0.

![Dokumentasi soal 12, gambar 4](<img/12_uji_unit00.png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-13"></a>

## Soal 13: Pembatasan akses layanan Balthasar

**Node:** Magi-Balthasar.

### Tujuan

Mengizinkan Casper dan kelompok Pilot mengakses TCP 5000/5001; sumber lainnya ditolak segera menggunakan TCP reset.

### Konfigurasi dan cara kerja

Chain `BRANKAS` memuat izin untuk Casper (`192.237.4.58`) dan Pilot (`192.237.4.66`, `.67`, `.68`, serta `192.237.3.130`). Aturan terakhir menolak koneksi ke kedua port menggunakan `REJECT --reject-with tcp-reset`. Penolakan aktif menghasilkan kegagalan cepat, berbeda dari timeout ketika paket dibuang.

<details>
<summary>Konfigurasi lengkap: /root/balthasar.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# balthasar.sh - soal 7 (listener 5000, 5001) + soal 13 (brankas). Aman dijalankan berulang.
export DEBIAN_FRONTEND=noninteractive
APT="-o Acquire::Check-Date=false -o Acquire::ForceIPv4=true"

if ! command -v nc.traditional >/dev/null || ! command -v iptables >/dev/null; then
  apt-get $APT update
  apt-get $APT install -y iptables netcat-traditional
fi

listen() {
  port=$1
  if ss -ltn | grep -q ":$port "; then
    echo "port $port sudah mendengar, dilewati"
  else
    setsid nohup bash -c "while true; do nc.traditional -l -p $port >> /root/pesan-$port.log; done" >/dev/null 2>&1 &
    sleep 1
    echo "listener port $port dinyalakan"
  fi
}
listen 5000
listen 5001

# --- soal 13: hanya Casper + semua Pilot yang boleh ke TCP 5000 dan 5001 ---
CASPER="192.237.4.58"
PILOT="192.237.4.66 192.237.4.67 192.237.4.68 192.237.3.130"   # Unit-01, Unit-02, Unit-00, Sachiel

iptables -N BRANKAS 2>/dev/null; iptables -F BRANKAS
for src in $CASPER $PILOT; do
  iptables -A BRANKAS -s $src -p tcp -m multiport --dports 5000,5001 -j ACCEPT
done
# selain itu: ditolak SEKETIKA dengan TCP RST (bukan DROP yang membuat klien menggantung)
iptables -A BRANKAS -p tcp -m multiport --dports 5000,5001 -j REJECT --reject-with tcp-reset
iptables -C INPUT -j BRANKAS 2>/dev/null || iptables -I INPUT 1 -j BRANKAS
# policy INPUT tidak diubah, jadi ping/balasan/lalu lintas lain tidak terganggu
```

</details>

### Langkah pengujian

```bash
# Unit-01
time sh -c 'echo cek | nc -N -w 3 192.237.4.59 5000'; echo rc=$?
time sh -c 'echo cek | nc -N -w 3 192.237.4.59 5001'; echo rc=$?
# Lilith dan Magi-Melchior
nc -v -z -w 5 192.237.4.59 5000; echo rc=$?
nc -v -z -w 5 192.237.4.59 5001; echo rc=$?
# Pemeriksaan penerima: harus di Magi-Balthasar
tail /root/pesan-5000.log /root/pesan-5001.log
iptables -L BRANKAS -n -v
```

### Hasil dan analisis

| Penguji | TCP 5000 | TCP 5001 |
|---|---|---|
| Unit-01 | `rc=0` | `rc=0` |
| Lilith | `Connection refused`, `rc=1` | `Connection refused`, `rc=1` |
| Magi-Melchior | `Connection refused`, `rc=1` | `Connection refused`, `rc=1` |

**Kesimpulan:** uji akses yang diizinkan dan ditolak sesuai rancangan untuk ketiga penguji tersebut. Foto pemeriksaan log justru diambil di **Magi-Melchior**, sehingga pesan `No chain/target/match by that name` bukan bukti kegagalan chain di Balthasar. Log, counter BRANKAS, serta akses Casper dan Pilot lainnya perlu diperiksa di node yang tepat.

### Dokumentasi

**Gambar 13.1.** Koneksi Lilith ke kedua port Balthasar ditolak segera dengan Connection refused.

![Dokumentasi soal 13, gambar 1](<img/13_tes_lilith.png>)

**Gambar 13.2.** Pemeriksaan log dan BRANKAS dilakukan di Melchior, bukan Balthasar; foto ini dicatat sebagai kendala pengujian.

![Dokumentasi soal 13, gambar 2](<img/13_tes_log_melchior.png>)

**Gambar 13.3.** Koneksi Melchior ke TCP 5000 dan 5001 Balthasar ditolak.

![Dokumentasi soal 13, gambar 3](<img/13_tes_melchior.png>)

**Gambar 13.4.** Unit-01 dapat mengirim ke kedua port Balthasar dengan rc=0.

![Dokumentasi soal 13, gambar 4](<img/13_tes_unit-01.png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-14"></a>

## Soal 14: Jadwal akses Pen-Pen

**Node:** Pen-Pen.

### Tujuan

Mengatur akses ping dan TCP 80 berdasarkan kelompok sumber, hari, dan waktu kunjungan.

### Konfigurasi dan cara kerja

| Kelompok | Anggota | Waktu akses (WIB) |
|---|---|---|
| Pilot | Unit-01, Unit-02, Unit-00, Sachiel | Senin–Jumat, 08.00–16.00 |
| Staf | Lilith, Adam | Setiap hari, 17.00–23.00 |
| Dummy | Entry-Plug, Dummy-Plug, Spy | Selalu diblokir |
| Lainnya | Sumber di luar kelompok di atas | Tidak dibatasi oleh chain KUNJUNGAN; mengikuti aturan INPUT berikutnya |

Script menggunakan `--utc`, sehingga waktu WIB dikurangi tujuh jam: Pilot `01:00–09:00 UTC` dan Staf `10:00–16:00 UTC`. Pengujian pada panduan menyesuaikan variabel jadwal agar cocok/tidak cocok dengan waktu saat pengujian; ini menguji pencocokan aturan, bukan otomatis membuktikan jadwal produksi telah dikembalikan.

<details>
<summary>Konfigurasi lengkap: /root/pen-pen.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# pen-pen.sh - soal 8 (port 80) + soal 14 (jam kunjungan) + listener 9000 (soal 17)
# ---------------- JADWAL (iptables membaca UTC = WIB - 7 jam) ----------------
# Bisa ditimpa dari luar untuk uji:  PILOT_DAYS=Tue bash /root/pen-pen.sh
PILOT_START="${PILOT_START:-01:00}"                       # 08.00 WIB
PILOT_STOP="${PILOT_STOP:-09:00}"                         # 16.00 WIB
PILOT_DAYS="${PILOT_DAYS:-Mon,Tue,Wed,Thu,Fri}"           # Senin-Jumat
STAF_START="${STAF_START:-10:00}"                         # 17.00 WIB
STAF_STOP="${STAF_STOP:-16:00}"                           # 23.00 WIB (setiap hari)
# -----------------------------------------------------------------------------
export DEBIAN_FRONTEND=noninteractive
APT="-o Acquire::Check-Date=false -o Acquire::ForceIPv4=true"

if ! command -v nc.traditional >/dev/null || ! command -v iptables >/dev/null; then
  apt-get $APT update
  apt-get $APT install -y iptables netcat-traditional
fi

serve() {
  port=$1; text=$2
  if ss -ltn | grep -q ":$port "; then echo "port $port sudah mendengar, dilewati"
  else
    setsid nohup bash -c "while true; do echo '$text' | nc.traditional -l -p $port -q 1; done" >/dev/null 2>&1 &
    sleep 1; echo "layanan port $port dinyalakan"
  fi
}
listen() {
  port=$1
  if ss -ltn | grep -q ":$port "; then echo "port $port sudah mendengar, dilewati"
  else
    setsid nohup bash -c "while true; do nc.traditional -l -p $port >> /root/pesan-$port.log; done" >/dev/null 2>&1 &
    sleep 1; echo "listener port $port dinyalakan"
  fi
}
serve 80 "Welcome to $(hostname)"
listen 9000                                               # soal 17

# --- soal 14: jam kunjungan. Berlaku untuk ping (echo-request) dan TCP 80 dari mana pun ---
PILOT="192.237.4.66,192.237.4.67,192.237.4.68,192.237.3.130"   # Unit-01, Unit-02, Unit-00, Sachiel
STAF="192.237.4.74,192.237.4.75"                               # Lilith, Adam
DUMMY="192.237.4.50,192.237.4.51,192.237.4.102"                # Entry-Plug, Dummy-Plug, Spy

iptables -N KUNJUNGAN 2>/dev/null; iptables -F KUNJUNGAN
for m in "-p icmp --icmp-type echo-request" "-p tcp --dport 80"; do
  iptables -A KUNJUNGAN $m -s $DUMMY -j DROP                                  # tidak pernah
  iptables -A KUNJUNGAN $m -s $PILOT -m time --utc --timestart $PILOT_START --timestop $PILOT_STOP --weekdays $PILOT_DAYS -j ACCEPT
  iptables -A KUNJUNGAN $m -s $PILOT -j DROP                                  # pilot di luar jadwal
  iptables -A KUNJUNGAN $m -s $STAF  -m time --utc --timestart $STAF_START --timestop $STAF_STOP -j ACCEPT
  iptables -A KUNJUNGAN $m -s $STAF  -j DROP                                  # staf di luar jadwal
done
# sumber lain ("Lainnya") tidak cocok aturan mana pun, kembali ke INPUT dan lolos (bebas)
iptables -C INPUT -j KUNJUNGAN 2>/dev/null || iptables -I INPUT 1 -j KUNJUNGAN
```

</details>

### Langkah pengujian

```bash
# Pen-Pen: periksa waktu dan aturan aktif
date -u
iptables -S KUNJUNGAN
# Unit-01, Lilith, dan Spy: ulangi saat jadwal cocok/tidak cocok
ping -c 3 -W 2 192.237.3.195
# Kembalikan jadwal standar setelah simulasi (di Pen-Pen)
bash /root/pen-pen.sh
```

### Hasil dan analisis

| Penguji | Jadwal cocok | Jadwal tidak cocok |
|---|---|---|
| Unit-01 | 0% loss | 100% loss |
| Lilith | 0% loss | 100% loss |
| Spy | 100% loss | 100% loss |

**Kesimpulan:** enam foto mendukung pengaturan akses ICMP berdasarkan kondisi jadwal untuk tiga perwakilan kelompok. Dokumentasi TCP 80, sumber “lainnya”, waktu sistem, dan aturan jadwal aktif belum tersedia; pengujian itu tidak dinyatakan sudah lulus.

### Dokumentasi

**Gambar 14.1.** Lilith dapat melakukan ping Pen-Pen saat jadwal cocok.

![Dokumentasi soal 14, gambar 1](<img/14_tes_lilith_cocok.png>)

**Gambar 14.2.** Lilith tidak memperoleh balasan di luar jadwal uji.

![Dokumentasi soal 14, gambar 2](<img/14_tes_lilith_tidakcocok.png>)

**Gambar 14.3.** Spy tetap diblokir walaupun jadwal uji cocok.

![Dokumentasi soal 14, gambar 3](<img/14_tes_spy_cocok.png>)

**Gambar 14.4.** Spy tetap diblokir saat jadwal tidak cocok.

![Dokumentasi soal 14, gambar 4](<img/14_tes_spy_tidakcocok.png>)

**Gambar 14.5.** Unit-01 menerima seluruh balasan ping saat jadwal cocok.

![Dokumentasi soal 14, gambar 5](<img/14_tes_uni-01_cocok.png>)

**Gambar 14.6.** Unit-01 mengalami 100% packet loss saat jadwal tidak cocok.

![Dokumentasi soal 14, gambar 6](<img/14_tes_uni-01_tidakcocok.png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-15"></a>

## Soal 15: Pembatasan laju ping Tokyo3-Core

**Node:** Tokyo3-Core.

### Tujuan

Membatasi echo-request masuk rata-rata lima paket per detik tanpa mengganggu ping yang dimulai oleh Tokyo3-Core.

### Konfigurasi dan cara kerja

Chain `NERV` menerima ICMP echo-request menggunakan `-m limit --limit 5/second --limit-burst 5`, kemudian membuang echo-request yang tidak lolos pembatasan. Batas ini berlaku pada rule secara agregat, bukan lima paket per detik untuk setiap alamat sumber. Token awal/burst menjelaskan mengapa jumlah paket diterima tidak selalu tepat lima dikali durasi uji.

<details>
<summary>Konfigurasi lengkap: /root/tokyo3-core.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# tokyo3-core.sh - soal 8 (80, 8080) + soal 15 (batas ping) + soal 16 (jebakan pemindai port)
export DEBIAN_FRONTEND=noninteractive
APT="-o Acquire::Check-Date=false -o Acquire::ForceIPv4=true"

if ! command -v nc.traditional >/dev/null || ! command -v iptables >/dev/null; then
  apt-get $APT update
  apt-get $APT install -y iptables netcat-traditional
fi

serve() {
  port=$1; text=$2
  if ss -ltn | grep -q ":$port "; then echo "port $port sudah mendengar, dilewati"
  else
    setsid nohup bash -c "while true; do echo '$text' | nc.traditional -l -p $port -q 1; done" >/dev/null 2>&1 &
    sleep 1; echo "layanan port $port dinyalakan"
  fi
}
serve 80 "Welcome to $(hostname)"
serve 8080 "syifa imutz"

# --- firewall: satu chain NERV, dibangun ulang tiap script dijalankan ---
DUMMY="192.237.4.51"     # Dummy-Plug
iptables -N NERV 2>/dev/null; iptables -F NERV

# soal 16: catat SETIAP koneksi baru (SYN) ke port sensitif, lalu banting dengan RST
iptables -A NERV -s $DUMMY -p tcp --syn -m multiport --dports 22,23,3306 -j LOG --log-prefix "SCAN-NERV: " --log-level 4
iptables -A NERV -s $DUMMY -p tcp -m multiport --dports 22,23,3306 -j REJECT --reject-with tcp-reset

# soal 15: HANYA echo-request masuk, maks 5/detik. Echo-reply (balasan ping milik Tokyo3-Core sendiri) tidak ikut terhitung
iptables -A NERV -p icmp --icmp-type echo-request -m limit --limit 5/second --limit-burst 5 -j ACCEPT
iptables -A NERV -p icmp --icmp-type echo-request -j DROP

# chain dipasang di posisi 1 supaya tidak ada ACCEPT lain yang mendahului
iptables -C INPUT -j NERV 2>/dev/null || iptables -I INPUT 1 -j NERV
```

</details>

### Langkah pengujian

```bash
# Lilith
ping -i 0.1 -c 50 192.237.4.106
ping -i 3 -c 5 192.237.4.106
# Tokyo3-Core
iptables -L NERV -n -v --line-numbers
ping -i 0.1 -c 50 192.237.4.74
```

### Hasil dan analisis

| Pengujian | Hasil |
|---|---|
| Ping cepat menuju Tokyo3-Core | 50 dikirim, 30 diterima; 40% loss |
| Ping lambat menuju Tokyo3-Core | 5 dikirim, 5 diterima; 0% loss |
| Counter ICMP pada NERV | ACCEPT 35 paket; DROP 20 paket |
| Ping cepat dari Tokyo3-Core ke Lilith | 50 dikirim, 50 diterima; 0% loss |

**Kesimpulan:** pembatasan bekerja pada echo-request masuk. Total 35 paket ACCEPT konsisten dengan 30 balasan pada uji cepat ditambah 5 pada uji lambat; 20 paket DROP sesuai kehilangan pada uji cepat.

### Dokumentasi

**Gambar 15.1.** Uji cepat mengalami 40% loss; uji lambat menerima 5 dari 5 paket.

![Dokumentasi soal 15, gambar 1](<img/15_sebgaianhilang_0%packetloss.png>)

**Gambar 15.2.** Ping keluar Tokyo3-Core menerima 50 dari 50 balasan.

![Dokumentasi soal 15, gambar 2](<img/15_tokyo_0%loss.png>)

**Gambar 15.3.** Counter ICMP NERV memperlihatkan 35 paket ACCEPT dan 20 paket DROP.

![Dokumentasi soal 15, gambar 3](<img/15_tokyo_counterDROPnaik.png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-16"></a>

## Soal 16: Pencatatan dan penolakan pemindaian port

**Node:** Tokyo3-Core; Dummy-Plug sebagai penguji.

### Tujuan

Mencatat koneksi baru dari Dummy-Plug ke port sensitif dan menolaknya segera, sementara port layanan 80/8080 tetap dapat diakses.

### Konfigurasi dan cara kerja

Aturan `LOG` mencatat paket TCP SYN dari `192.237.4.51` menuju port `22,23,3306` dengan prefix `SCAN-NERV:`. Karena target LOG tidak menghentikan evaluasi, paket kemudian mencapai aturan REJECT dengan TCP reset. Kedua aturan berada sebelum aturan pembatasan ICMP dalam script Tokyo3-Core yang sama.

### Langkah pengujian

```bash
# Dummy-Plug
for p in 22 23 3306; do
  time nc -w 5 192.237.4.106 "$p"
  echo "port $p rc=$?"
done
nc -w 3 192.237.4.106 80
nc -w 3 192.237.4.106 8080
# Tokyo3-Core
iptables -L NERV -n -v --line-numbers
```

### Hasil dan analisis

| Pengujian | Hasil pada dokumentasi |
|---|---|
| Port 22, 23, 3306 dari Dummy-Plug | Masing-masing `rc=1`, selesai sekitar 2–5 ms |
| Port 80 | Balasan `Welcome to Tokyo3-Core` |
| Port 8080 | Balasan layanan `syifa imutz` |
| Rule LOG dan REJECT | Masing-masing 3 paket, 180 byte |

**Kesimpulan:** penolakan cepat dan layanan yang tetap tersedia didukung bukti. Counter menunjukkan rule LOG dilewati, tetapi foto isi kernel log dengan prefix `SCAN-NERV:` belum disertakan. Script lengkap ada pada nomor 15.

### Dokumentasi

**Gambar 16.1.** Tiga port sensitif gagal dengan cepat, sedangkan port 80 dan 8080 mengirim balasan layanan.

![Dokumentasi soal 16, gambar 1](<img/16_tes_dummy-plug.png>)

**Gambar 16.2.** Counter LOG dan REJECT masing-masing mencatat 3 paket dari Dummy-Plug.

![Dokumentasi soal 16, gambar 2](<img/16_tokyo3-core_rejectnaik.png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-17"></a>

## Soal 17: Pengalihan TCP dengan DNAT

**Node:** Fuyutsuki, Magi-Casper, Pen-Pen, dan Zeruel.

### Tujuan

Mengalihkan koneksi TCP dari Casper yang ditujukan ke Zeruel agar diterima oleh Pen-Pen.

### Konfigurasi dan cara kerja

DNAT dipasang pada `PREROUTING` di Fuyutsuki dengan sumber `192.237.4.58`, tujuan awal `192.237.4.82`, dan protokol TCP. Tujuan diubah menjadi `192.237.3.195`; nomor port dipertahankan. Aturan ini mencakup TCP secara umum, sedangkan pengujian menggunakan port 9000. ICMP tidak cocok dengan rule ini. Jalur balasan Pen-Pen melalui Fuyutsuki memungkinkan conntrack melakukan translasi balik.

<details>
<summary>Konfigurasi lengkap: /root/fuyutsuki.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# fuyutsuki.sh - konfigurasi Fuyutsuki (aman dijalankan berulang). Soal 2-3 + soal 17 (DNAT jebakan)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.134/30   dev eth0   # uplink ke Gendou
ip addr replace 192.237.4.161/30   dev eth1   # link ke Maya
ip addr replace 192.237.4.165/30   dev eth2   # link ke Toji
ip addr replace 192.237.4.57/29    dev eth3   # gateway LAN Switch-Terminal
for i in 0 1 2 3; do ip link set eth$i up; done
# --- static routes ---
ip route replace 192.237.3.192/27  via 192.237.4.162   # Maya
ip route replace 192.237.4.72/29   via 192.237.4.166   # Toji
ip route replace default via 192.237.4.133   # Gendou

# pasang iptables kalau belum ada (butuh Gendou online)
if ! command -v iptables >/dev/null; then
  grep -q nameserver /etc/resolv.conf || echo "nameserver 192.168.122.1" > /etc/resolv.conf
  DEBIAN_FRONTEND=noninteractive apt-get -o Acquire::Check-Date=false -o Acquire::ForceIPv4=true update
  DEBIAN_FRONTEND=noninteractive apt-get -o Acquire::Check-Date=false -o Acquire::ForceIPv4=true install -y iptables
fi

# --- soal 17: TCP dari Casper ke Zeruel dialihkan ke Pen-Pen. Ping tidak (-p tcp saja) ---
# DNAT di PREROUTING. Balasan Pen-Pen lewat Fuyutsuki lagi (Maya -> Fuyutsuki), jadi conntrack
# otomatis mengubah sumber balasan kembali menjadi IP Zeruel. Tidak perlu MASQUERADE.
iptables -t nat -C PREROUTING -s 192.237.4.58 -d 192.237.4.82 -p tcp -j DNAT --to-destination 192.237.3.195 2>/dev/null || \
iptables -t nat -A PREROUTING -s 192.237.4.58 -d 192.237.4.82 -p tcp -j DNAT --to-destination 192.237.3.195
```

</details>

### Langkah pengujian

```bash
# Pastikan listener TCP 9000 aktif di Pen-Pen dan Zeruel
# Magi-Casper
echo "pesan rahasia untuk Zeruel" | nc.traditional -w 3 192.237.4.82 9000
# Pen-Pen dan Zeruel, masing-masing
cat /root/pesan-9000.log
# Fuyutsuki
iptables -t nat -L PREROUTING -n -v
```

### Hasil dan analisis

| Titik pemeriksaan | Hasil |
|---|---|
| Pengirim Casper | Mengirim pesan ke IP Zeruel, port 9000 |
| Log Pen-Pen | Memuat `pesan rahasia untuk Zeruel` |
| Log Zeruel | Kosong pada foto |
| Counter DNAT Fuyutsuki | 1 paket, 60 byte; tujuan hasil translasi Pen-Pen |

**Kesimpulan:** pengalihan TCP terbukti dari penerima pesan dan counter DNAT. Instalasi paket `conntrack` gagal (`Unable to locate package`), sehingga tabel conntrack tidak terekam. Counter NAT lazimnya menghitung paket awal koneksi yang memasuki pemrosesan NAT, bukan seluruh payload.

### Dokumentasi

**Gambar 17.1.** Counter DNAT aktif menuju Pen-Pen; paket conntrack belum tersedia sehingga tabel koneksi tidak ditampilkan.

![Dokumentasi soal 17, gambar 1](<img/17_Fuyutsuki_cek.png>)

**Gambar 17.2.** Casper mengirim pesan ke alamat Zeruel pada TCP 9000.

![Dokumentasi soal 17, gambar 2](<img/17_magi-casper_echo.png>)

**Gambar 17.3.** Pesan yang ditujukan ke Zeruel tercatat pada log Pen-Pen.

![Dokumentasi soal 17, gambar 3](<img/17_pen-pen_catlog.png>)

**Gambar 17.4.** Log Zeruel kosong pada pemeriksaan yang didokumentasikan.

![Dokumentasi soal 17, gambar 4](<img/17_zeruel_catlog.png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-18"></a>

## Soal 18: Perlindungan zona Shigeru

**Node:** Shigeru.

### Tujuan

Melindungi zona internal Shigeru dari koneksi baru arah luar, dengan pengecualian ping dari subnet Terminal.

### Konfigurasi dan cara kerja

Pada chain `ZONA`, koneksi `ESTABLISHED,RELATED` diizinkan lebih dahulu. Berikutnya, ICMP echo-request dari `192.237.4.56/29` yang masuk lewat `eth0` diterima. Trafik masuk dari `eth0` lainnya dibuang. Trafik dari interface internal yang tidak cocok akan kembali ke chain FORWARD dan mengikuti kebijakan berikutnya. Pengujian nomor ini dilakukan sebelum isolasi Armisael pada nomor 19.

<details>
<summary>Konfigurasi lengkap: /root/shigeru-fw.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# shigeru-fw.sh - soal 18 (zona sensitif) dan soal 19 (isolasi Armisael). Aman dijalankan berulang.
#   bash /root/shigeru-fw.sh 18   -> hanya soal 18
#   bash /root/shigeru-fw.sh 19   -> soal 18 + 19 (default)
LEVEL="${1:-19}"
# eth0 = sisi menghadap Gendou (luar). eth1 = Makoto/Radar, eth2 = Monolith (dalam zona).
OUT_IF=eth0
TERMINAL="192.237.4.56/29"
ARMISAEL="192.237.4.83"

# pasang iptables kalau belum ada (butuh Gendou online)
if ! command -v iptables >/dev/null; then
  grep -q nameserver /etc/resolv.conf || echo "nameserver 192.168.122.1" > /etc/resolv.conf
  DEBIAN_FRONTEND=noninteractive apt-get -o Acquire::Check-Date=false -o Acquire::ForceIPv4=true update
  DEBIAN_FRONTEND=noninteractive apt-get -o Acquire::Check-Date=false -o Acquire::ForceIPv4=true install -y iptables
fi

# lepas dulu kedua chain dari FORWARD supaya urutannya selalu benar
for c in ZONA ISOLASI; do while iptables -D FORWARD -j $c 2>/dev/null; do :; done; done

# --- soal 18 ---
iptables -N ZONA 2>/dev/null; iptables -F ZONA
iptables -A ZONA -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT                      # balasan koneksi dari dalam
iptables -A ZONA -i $OUT_IF -s $TERMINAL -p icmp --icmp-type echo-request -j ACCEPT        # satu-satunya pengecualian
iptables -A ZONA -i $OUT_IF -j DROP                                                        # semua yang datang dari arah Gendou
iptables -I FORWARD 1 -j ZONA
# traffic dari dalam (eth1/eth2) tidak cocok aturan DROP, jadi bebas ke mana saja

# --- soal 19: isolasi Armisael dari luar Armisael ---
iptables -N ISOLASI 2>/dev/null; iptables -F ISOLASI
if [ "$LEVEL" -ge 19 ]; then
  iptables -A ISOLASI -s $ARMISAEL -j DROP
  iptables -A ISOLASI -d $ARMISAEL -j DROP
  iptables -I FORWARD 1 -j ISOLASI          # di atas ZONA
  # ke/dari Shigeru sendiri (gateway Armisael) lewat INPUT dan OUTPUT, bukan FORWARD
  iptables -C INPUT  -s $ARMISAEL -j DROP 2>/dev/null || iptables -I INPUT  1 -s $ARMISAEL -j DROP
  iptables -C OUTPUT -d $ARMISAEL -j DROP 2>/dev/null || iptables -I OUTPUT 1 -d $ARMISAEL -j DROP
fi
```

</details>

### Langkah pengujian

```bash
# Shigeru: jalankan sebelum aturan isolasi nomor 19 dipasang
bash /root/shigeru-fw.sh 18
# Magi-Casper
ping -c 3 192.237.4.82
# Lilith
ping -c 3 -W 2 192.237.4.82
# Shigeru
iptables -L ZONA -n -v --line-numbers
```

### Hasil dan analisis

| Pengujian | Hasil |
|---|---|
| Casper → Zeruel | 3 dikirim, 3 diterima; 0% loss |
| Lilith → Zeruel | 3 dikirim, 0 diterima; 100% loss |
| Chain ZONA | Counter ESTABLISHED/RELATED, izin Terminal, dan DROP bernilai nonnol |

**Kesimpulan:** pengecualian ping Terminal dan pemblokiran ping Lilith didukung bukti. Counter pada foto bukan rekap lengkap semua pengujian; jangan menyamakannya langsung dengan seluruh jumlah paket pada foto lain. Uji koneksi baru TCP dan inisiasi koneksi dari dalam zona belum tercakup di tiga foto ini.

**Catatan urutan:** menjalankan script dengan argumen `18` setelah mode `19` tidak menghapus rule INPUT/OUTPUT isolasi Armisael yang sudah terpasang. Untuk mengulang pengujian kondisi awal, periksa rule tersisa terlebih dahulu.

### Dokumentasi

**Gambar 18.1.** Chain ZONA memperlihatkan aturan koneksi established, pengecualian ICMP Terminal, dan DROP dari eth0.

![Dokumentasi soal 18, gambar 1](<img/18_tes_shigeru.png>)

**Gambar 18.2.** Ping Lilith ke Zeruel tidak memperoleh balasan.

![Dokumentasi soal 18, gambar 2](<img/18_tesping_lilith.png>)

**Gambar 18.3.** Ping Casper dari subnet Terminal ke Zeruel berhasil.

![Dokumentasi soal 18, gambar 3](<img/18_tesping_magi-casper.png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-19"></a>

## Soal 19: Isolasi Armisael

**Node:** Shigeru dan Zeruel; Armisael sebagai host yang diisolasi.

### Tujuan

Memutus komunikasi IPv4 Armisael dengan internet dan host lain tanpa mengubah firewall Armisael sendiri, sambil mempertahankan akses host pembanding.

### Konfigurasi dan cara kerja

Shigeru memblokir sumber maupun tujuan `192.237.4.83` pada chain `ISOLASI` di FORWARD, serta akses Armisael ke/dari router melalui INPUT/OUTPUT. Chain isolasi ditempatkan sebelum ZONA agar aturan established tidak meloloskan trafik Armisael.

Zeruel dan Armisael berada pada LAN yang sama. Komunikasi langsung keduanya tidak melewati Shigeru, sehingga perlu aturan tambahan pada INPUT/OUTPUT Zeruel. Pemblokiran berdasarkan IP ini membatasi trafik IPv4; bukan penghapusan konektivitas Ethernet/ARP.

<details>
<summary>Konfigurasi lengkap: /root/listener9000.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# listener9000.sh - dipakai di Armisael dan Lilith (soal 19). Salin sebagai /root/armisael.sh dan /root/lilith.sh.
export DEBIAN_FRONTEND=noninteractive
APT="-o Acquire::Check-Date=false -o Acquire::ForceIPv4=true"
command -v nc.traditional >/dev/null || { apt-get $APT update; apt-get $APT install -y netcat-traditional; }
ss -ltn | grep -q ":9000 " && { echo "9000 sudah mendengar"; exit 0; }
setsid nohup bash -c "while true; do nc.traditional -l -p 9000 >> /root/pesan-9000.log; done" >/dev/null 2>&1 &
sleep 1; echo "listener 9000 dinyalakan"
```

</details>

<details>
<summary>Konfigurasi lengkap: /root/zeruel.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# zeruel.sh - listener TCP 9000 (soal 17, 19) + isolasi Armisael dari sisi Zeruel (soal 19)
# Zeruel dan Armisael satu switch, jadi lalu lintas mereka tidak lewat Shigeru. Satu-satunya cara
# memutusnya tanpa menyentuh Armisael adalah menolak alamat Armisael di Zeruel sendiri.
# Urutan: jalankan SEBELUM isolasi (butuh internet untuk apt) atau pasang netcat lebih dulu.
export DEBIAN_FRONTEND=noninteractive
APT="-o Acquire::Check-Date=false -o Acquire::ForceIPv4=true"
if ! command -v nc.traditional >/dev/null || ! command -v iptables >/dev/null; then
  apt-get $APT update
  apt-get $APT install -y iptables netcat-traditional
fi

ss -ltn | grep -q ":9000 " || { setsid nohup bash -c "while true; do nc.traditional -l -p 9000 >> /root/pesan-9000.log; done" >/dev/null 2>&1 & sleep 1; }

ARMISAEL="192.237.4.83"
iptables -N ISOLASI 2>/dev/null; iptables -F ISOLASI
iptables -A ISOLASI -s $ARMISAEL -j DROP
iptables -A ISOLASI -d $ARMISAEL -j DROP
iptables -C INPUT  -j ISOLASI 2>/dev/null || iptables -I INPUT  1 -j ISOLASI
iptables -C OUTPUT -j ISOLASI 2>/dev/null || iptables -I OUTPUT 1 -j ISOLASI
```

</details>

### Langkah pengujian

```bash
# Jalankan listener di Armisael dan Lilith sebelum isolasi
bash /root/listener9000.sh
# Zeruel
bash /root/zeruel.sh
# Shigeru
bash /root/shigeru-fw.sh 19
# Armisael
ping -c 2 -W 2 8.8.8.8
ping -c 2 -W 2 192.237.4.82
ping -c 2 -W 2 192.237.4.74
nc -w 3 -z 8.8.8.8 53; echo rc=$?
nc -w 3 -z 192.237.4.82 9000; echo rc=$?
nc -w 3 -z 192.237.4.74 9000; echo rc=$?
# Zeruel: kontrol konektivitas host lain
ping -c 2 8.8.8.8
ping -c 2 192.237.4.74
nc -w 3 -z 8.8.8.8 53; echo rc=$?
nc -w 3 -z 192.237.4.74 9000; echo rc=$?
```

### Hasil dan analisis

| Pengujian | Hasil |
|---|---|
| Ping Armisael → internet, Zeruel, Lilith | Seluruhnya 100% loss |
| TCP Armisael → internet:53, Zeruel:9000, Lilith:9000 | `rc=1`, waktu tunggu sekitar 3 detik |
| Ping Zeruel → internet dan Lilith | 0% loss |
| TCP Zeruel → internet:53 dan Lilith:9000 | Berhasil, `rc=0` |
| DROP sumber Armisael di Shigeru | 10 paket, 696 byte |
| DROP sumber Armisael di Zeruel | 5 paket, 348 byte |

**Kesimpulan:** isolasi trafik yang dimulai Armisael terbukti untuk tujuan dan protokol yang diuji; Zeruel tetap berkomunikasi normal. Rule arah menuju Armisael tersedia dalam konfigurasi, tetapi counter tujuan pada foto masih nol. Uji dari host lain menuju Armisael diperlukan untuk melengkapi bukti dua arah.

### Dokumentasi

**Gambar 19.1.** Shigeru mencatat 10 paket DROP dengan sumber Armisael.

![Dokumentasi soal 19, gambar 1](<img/19_counter_shigeru.png>)

**Gambar 19.2.** Zeruel mencatat 5 paket DROP dengan sumber Armisael pada komunikasi satu LAN.

![Dokumentasi soal 19, gambar 2](<img/19_counter_zeruel.png>)

**Gambar 19.3.** Lanjutan hasil uji Armisael memperlihatkan rc=1 dan timeout TCP sekitar tiga detik.

![Dokumentasi soal 19, gambar 3](<img/19_tesping_armisael(2).png>)

**Gambar 19.4.** Ping Armisael ke internet, Zeruel, dan Lilith gagal; perintah TCP juga terlihat pada awal pengujian.

![Dokumentasi soal 19, gambar 4](<img/19_tesping_armisael.png>)

**Gambar 19.5.** Host pembanding Zeruel berhasil melakukan ping dan koneksi TCP ke internet serta Lilith.

![Dokumentasi soal 19, gambar 5](<img/19_tesping_zeruel.png>)

[Kembali ke daftar isi](#daftar-isi)

---

<a id="soal-20"></a>

## Soal 20: Pemulihan konfigurasi dan uji idempotensi

**Node:** Gendou, Fuyutsuki, dan Shigeru.

### Tujuan

Menyimpan firewall, mensimulasikan hilangnya aturan/rute, lalu memulihkan dua kali untuk memeriksa kestabilan konfigurasi.

### Konfigurasi dan cara kerja

Script menyimpan firewall dengan `iptables-save`, menghapus rule dan rute `proto boot`, lalu memulihkan menggunakan `iptables-restore` dan script konfigurasi router. Pemulihan dilakukan dua kali. Penggunaan `ip route replace` dan pemeriksaan rule sebelum penambahan membantu mencegah duplikasi.

Nilai tabel berikut adalah **jumlah baris keluaran perintah**, bukan jumlah rule murni: `iptables -S` juga menampilkan policy dan deklarasi chain. Kesamaan jumlah baris merupakan bukti awal idempotensi, tetapi belum membuktikan kesamaan isi secara penuh.

<details>
<summary>Konfigurasi lengkap: /root/kebakaran.sh</summary>

Sumber: panduan konfigurasi pada arsip.

```bash
#!/bin/bash
# kebakaran.sh <nama> - soal 20: simpan, hapus, pulihkan 2x, bandingkan jumlah baris.
# Contoh: bash /root/kebakaran.sh gendou   (butuh /root/gendou.sh = script rute node itu)
N="$1"; [ -n "$N" ] || { echo "pakai: $0 <nama>"; exit 1; }
[ -f /root/$N.sh ] || { echo "GAGAL: /root/$N.sh tidak ada"; exit 1; }
cnt() { echo "  iptables -S      : $(iptables -S | wc -l) baris"
        echo "  iptables -t nat -S: $(iptables -t nat -S | wc -l) baris"
        echo "  ip route         : $(ip route | wc -l) baris"; }

echo "== 1. SEBELUM =="; cnt
iptables-save > /root/$N.rules
echo "tersimpan: /root/$N.rules ($(wc -l < /root/$N.rules) baris)"

echo "== 2. HAPUS semua rule (termasuk nat) dan rute buatan sendiri =="
for t in filter nat mangle raw; do
  iptables -t $t -F 2>/dev/null; iptables -t $t -X 2>/dev/null
done
iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT
ip route flush proto boot        # rute yang ditambah lewat 'ip route add/replace'. Rute DHCP dan connected tidak ikut
cnt

restore() {
  iptables-restore < /root/$N.rules     # tanpa --noflush: tabel diganti utuh, jadi tidak dobel
  bash /root/$N.sh >/dev/null 2>&1
}
echo "== 3. PULIH ke-1 =="; restore; cnt
S1=$(iptables -S | wc -l); N1=$(iptables -t nat -S | wc -l); R1=$(ip route | wc -l)
echo "== 4. PULIH ke-2 =="; restore; cnt
S2=$(iptables -S | wc -l); N2=$(iptables -t nat -S | wc -l); R2=$(ip route | wc -l)

if [ "$S1" = "$S2" ] && [ "$N1" = "$N2" ] && [ "$R1" = "$R2" ]; then
  echo "HASIL: SAMA (filter $S1, nat $N1, rute $R1). Tidak ada rule/rute dobel."
else
  echo "HASIL: BEDA! filter $S1->$S2, nat $N1->$N2, rute $R1->$R2"
fi
```

</details>

### Langkah pengujian

```bash
# Jalankan pada console router masing-masing, Gendou lebih dahulu
bash /root/kebakaran.sh gendou
bash /root/kebakaran.sh fuyutsuki
bash /root/kebakaran.sh shigeru
# Lilith
ping -c 2 8.8.8.8
ping -c 2 -W 2 192.237.4.82
# Armisael: harus tetap terisolasi setelah pemulihan
ping -c 2 -W 2 192.237.4.82
ping -c 2 -W 2 8.8.8.8
```

### Hasil dan analisis

| Router | Sebelum (filter / NAT / rute) | Setelah dihapus | Pulih ke-1 | Pulih ke-2 |
|---|---|---|---|---|
| Gendou | 10 / 5 / 31 | 3 / 4 / 9 | 10 / 5 / 31 | 10 / 5 / 31 |
| Fuyutsuki | 3 / 5 / 7 | 3 / 4 / 4 | 3 / 5 / 7 | 3 / 5 / 7 |
| Shigeru | 14 / 4 / 5 | 3 / 4 / 3 | 14 / 4 / 5 | 14 / 4 / 5 |

| Uji setelah pemulihan | Hasil | Makna |
|---|---|---|
| Gendou → 8.8.8.8 | Balasan ping terlihat | Router pusat kembali memiliki akses keluar |
| Lilith → 8.8.8.8 | 0% loss | Akses internet host normal pulih |
| Lilith → Zeruel | 100% loss | Pembatasan zona tetap berlaku |
| Armisael → Zeruel dan 8.8.8.8 | 100% loss | Isolasi tetap berlaku; ini hasil yang diharapkan |

**Kesimpulan:** ketiga router menampilkan `HASIL: SAMA` dan jumlah baris kembali seperti kondisi awal. Pengujian membuktikan pemulihan internet serta keberlanjutan pembatasan zona/isolasi pada skenario yang terlihat. Uji DNAT ulang setelah pemulihan belum tersedia. Untuk verifikasi lebih kuat, bandingkan isi keluaran `iptables -S`, `iptables -t nat -S`, dan `ip route` antar-pemulihan, bukan hanya jumlah baris.

### Dokumentasi

**Gambar 20.1.** Gendou kembali ke 10 baris filter, 5 NAT, dan 31 rute pada kedua pemulihan; balasan internet terlihat.

![Dokumentasi soal 20, gambar 1](<img/20_kebakaran_gendou.png>)

**Gambar 20.2.** Shigeru kembali ke 14 baris filter, 4 NAT, dan 5 rute pada kedua pemulihan.

![Dokumentasi soal 20, gambar 2](<img/20_kebakaran_shigeru.png>)

**Gambar 20.3.** Fuyutsuki kembali ke 3 baris filter, 5 NAT, dan 7 rute pada kedua pemulihan.

![Dokumentasi soal 20, gambar 3](<img/20_kebakran_fuyutsuki.png>)

**Gambar 20.4.** Armisael tetap tidak dapat menjangkau Zeruel maupun internet setelah pemulihan.

![Dokumentasi soal 20, gambar 4](<img/20_tesping_armisael.png>)

**Gambar 20.5.** Internet Lilith pulih, sementara akses ping ke Zeruel tetap diblokir.

![Dokumentasi soal 20, gambar 5](<img/20_tesping_lilith.png>)

[Kembali ke daftar isi](#daftar-isi)

---

## Evaluasi dokumentasi soal 11–20

| Soal | Bukti utama yang tersedia | Pelengkap dokumentasi |
|---|---|---|
| 11 | Ping satu LAN keluar berhasil dan ping masuk gagal | Ulangi lintas jaringan setelah masalah keterjangkauan pulih |
| 12 | TCP 5000 berhasil; ping masuk tetap gagal | Snapshot sabotase, INPUT DROP, dan APT tanpa error |
| 13 | Unit-01 diterima; Lilith/Melchior ditolak | Log/counter di Balthasar dan uji semua sumber yang diizinkan |
| 14 | Enam pengujian ping cocok/tidak cocok | TCP 80, sumber lainnya, serta waktu dan jadwal standar aktif |
| 15 | 40% loss pada laju tinggi; laju rendah dan keluar 0% | Bukti utama tersedia |
| 16 | Tiga penolakan cepat dan counter LOG/REJECT | Isi kernel log dengan prefix SCAN-NERV |
| 17 | Pesan tiba di Pen-Pen; Zeruel kosong; DNAT aktif | Tabel conntrack dan uji ICMP pembanding |
| 18 | Casper diizinkan; Lilith diblokir | Uji TCP dari luar dan koneksi baru dari dalam zona |
| 19 | Armisael gagal; host pembanding normal | Uji koneksi menuju Armisael dari host lain |
| 20 | Jumlah baris stabil dua pemulihan; kebijakan tetap berlaku | Perbandingan isi konfigurasi dan uji ulang DNAT |

## Alur demo singkat

Jalankan [Persiapan sebelum demo](#persiapan-sebelum-demo) lebih dulu. Selalu cek prompt sebelum menempel.

| Soal | Node | Perintah | Yang ditunjukkan |
|---|---|---|---|
| 1 | - | Buka tabel VLSM dan pohon IP | Hitungan Quarters /23, jalur dilingkari |
| 2 | Tiap router | `ip -br addr; cat /proc/sys/net/ipv4/ip_forward` | IP sesuai tabel, nilai `1` |
| 2 | Router anak | `ping -c 2 <IP parent>` | 0% loss |
| 2 | Gendou | `ip -br addr show eth0; ip route \| grep default` | IP dari DHCP NAT1 |
| 3 | Gendou | `ip route; ip route \| wc -l` | 21 rute statis, total 31 |
| 3 | Armisael | `ping -c 3 192.237.4.74; ping -c 3 192.237.3.130; ping -c 3 192.237.2.2` | 0% loss, TTL 60/60/61 |
| 4 | Armisael, Lilith | `ping -c 3 8.8.8.8; ping -c 3 deb.debian.org` | Berhasil |
| 4 | Gendou | `iptables -t nat -L POSTROUTING -n -v` | Counter `MASQUERADE` bertambah |
| 5 | Gendou | `iptables -S` | Policy DROP + 7 aturan izin |
| 5 | Armisael | `ping -c 2 8.8.8.8` | Tetap berhasil |
| 6 | GNS3 + Unit-01 | Stop/Start Unit-01, lalu `ip -br addr; ping -c 3 192.237.4.65` | IP kembali sendiri |
| 7 | Lilith | 4 perintah `echo ... \| nc -N ...` | `rc=0` |
| 7 | Casper, Balthasar, Melchior | `ss -ltn \| grep -E ':(5000\|5001) '; cat /root/pesan-*.log` | Pesan diterima |
| 8 | Lilith | `nc -w 2` ke 3.195:80, 4.106:80, 4.106:8080; `time nc -v -w 5 <ip> 22` | 3 balasan, port 22 refused seketika |
| 9 | Shigeru | foto `sebelum.txt`, `sh /root/break_routing.sh`, foto `sesudah.txt`, `diff` | 4 penyebab |
| 9 | Lilith, Armisael | `ping 192.237.4.83` / `ping 192.237.4.81` | Gejala sesuai soal |
| 9 | Shigeru, Lilith | 5 perintah perbaikan, `diff` pulih, `ping 192.237.4.83` | Pulih, TTL 60 |
| 10 | Misato, Gendou | foto, `sh /root/break_nat.sh`, foto, `diff` | 1 aturan per router |
| 10 | Unit-01, Spy | `ping 8.8.8.8` | Cage gagal, Intel berhasil |
| 10 | Misato, Unit-01, Gendou, Unit-01 | Hapus SNAT, ping, hapus RETURN, ping | Gagal dulu, lalu berhasil |
| 10 | Gendou, Misato | `iptables -t nat -L POSTROUTING -n -v` | Hanya Gendou yang menerjemahkan |

**Catatan saat mengulang sabotase di depan asisten:**

- `break_routing.sh` menolak jalan kalau aturan `iif ... lookup 100` masih ada. Setelah perbaikan soal 9 aturan itu sudah terhapus, jadi script bisa dijalankan ulang.
- `break_nat.sh` menghapus lalu menambah aturannya sendiri, jadi aman diulang.
- Ambil ulang foto `sebelum.txt` tepat sebelum menjalankan sabotase, supaya pembandingnya sesuai kondisi saat demo.

---

## Kendala dan catatan teknis

1. **Konfigurasi router tidak autostart.** IP, rute, dan `iptables` router hilang saat node di-reset, jadi `/root/<nama>.sh` harus dijalankan ulang (Gendou dulu). Image ini menjalankan `/root/init.sh` saat start (lihat `/etc/debinet-init.sh`), sehingga autostart router bisa ditambahkan. Mekanisme itu belum diuji dan belum dipakai.
2. **Link GNS3 macet satu arah.** Pernah terjadi di Fuyutsuki-Gendou dan Ritsuko-Asuka: ARP `FAILED` padahal konfigurasi benar.
   - Obat pertama: `ip link set eth0 down; ip link set eth0 up; bash /root/<nama>.sh` di node anak.
   - Kalau tetap gagal, `tcpdump` di kedua ujung membuktikan balasan ARP tidak sampai.
   - Suspend/Resume link dan restart node tidak menolong. Yang berhasil: hapus kabel di GNS3, sambung ulang di port yang sama, lalu jalankan ulang script kedua ujung.
3. **Jam node tidak sesuai jam asli**, sehingga `apt-get update` gagal di `trixie-security`. Solusinya `-o Acquire::Check-Date=false`. Ini perlu diperhatikan untuk aturan berbasis waktu (soal 14).
4. **DNS router kosong setelah reset.** Isi `nameserver 192.168.122.1` sebelum `curl` atau `apt`. Host tidak terdampak karena DNS ditulis oleh `/etc/network/interfaces`.
5. **Unduhan Google Drive.** Link biasa memberi halaman `Virus scan warning`. Pakai `drive.usercontent.google.com/download?id=...&confirm=t` dan cek `wc -c` serta `sha256sum` sebelum menjalankan file.
6. **Salah menempel ke node lain.** Perintah Gendou pernah tertempel di Shigeru dan menimpa rute ke Makoto. Selalu cek prompt `root@NAMA`, dan jangan ikut menempel baris prompt atau output.
7. **Nama script Gendou.** Soal menyebut `gendo.sh`, sedangkan node bernama Gendou dan script disimpan di `/root/gendou.sh`. Kalau asisten meminta nama persis, buat tautan: `ln -sf /root/gendou.sh /root/gendo.sh`.

---

## Lampiran: script semua router

Semua script aman dijalankan berulang (`ip addr replace`, `ip route replace`). Script Gendou ada di [Soal 5](#script-lengkap-gendou-rootgendoush-soal-2-sampai-5).

<details>
<summary><code>/root/hikari.sh</code></summary>

```bash
#!/bin/bash
# hikari.sh - konfigurasi Hikari (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.110/30   dev eth0   # uplink ke Gendou
ip addr replace 192.237.4.137/30   dev eth1   # link ke Kaworu
ip addr replace 192.237.2.1/24     dev eth2   # gateway LAN Switch-Comm
for i in 0 1 2; do ip link set eth$i up; done
# --- static routes ---
ip route replace 192.237.3.224/27  via 192.237.4.138   # Kaworu
ip route replace default via 192.237.4.109   # Gendou
```

</details>

<details>
<summary><code>/root/kaworu.sh</code></summary>

```bash
#!/bin/bash
# kaworu.sh - konfigurasi Kaworu (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.138/30   dev eth0   # uplink ke Hikari
ip addr replace 192.237.3.225/27   dev eth1   # gateway LAN Switch-Relay
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.137   # Hikari
```

</details>

<details>
<summary><code>/root/asuka.sh</code></summary>

```bash
#!/bin/bash
# asuka.sh - konfigurasi Asuka (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.118/30   dev eth0   # uplink ke Gendou
ip addr replace 192.237.4.153/30   dev eth1   # link ke Kensuke
ip addr replace 192.237.4.157/30   dev eth2   # link ke Ritsuko
ip addr replace 192.237.4.97/30    dev eth3   # gateway LAN Switch-Archive
for i in 0 1 2 3; do ip link set eth$i up; done
# --- static routes ---
ip route replace 192.237.3.128/26  via 192.237.4.154   # Kensuke
ip route replace 192.237.4.48/29   via 192.237.4.158   # Ritsuko
ip route replace default via 192.237.4.117   # Gendou
```

</details>

<details>
<summary><code>/root/kensuke.sh</code></summary>

```bash
#!/bin/bash
# kensuke.sh - konfigurasi Kensuke (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.154/30   dev eth0   # uplink ke Asuka
ip addr replace 192.237.3.129/26   dev eth1   # gateway LAN Switch-Bunker
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.153   # Asuka
```

</details>

<details>
<summary><code>/root/ritsuko.sh</code></summary>

```bash
#!/bin/bash
# ritsuko.sh - konfigurasi Ritsuko (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.158/30   dev eth0   # uplink ke Asuka
ip addr replace 192.237.4.49/29    dev eth1   # gateway LAN Switch-Lab
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.157   # Asuka
```

</details>

<details>
<summary><code>/root/kaji.sh</code></summary>

```bash
#!/bin/bash
# kaji.sh - konfigurasi Kaji (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.122/30   dev eth0   # uplink ke Gendou
ip addr replace 192.237.4.101/30   dev eth1   # gateway LAN Switch-Intel
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.121   # Gendou
```

</details>

<details>
<summary><code>/root/misato.sh</code></summary>

```bash
#!/bin/bash
# misato.sh - konfigurasi Misato (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.126/30   dev eth0   # uplink ke Gendou
ip addr replace 192.237.4.65/29    dev eth1   # gateway LAN Switch-Cage
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.125   # Gendou
```

</details>

<details>
<summary><code>/root/shigeru.sh</code></summary>

```bash
#!/bin/bash
# shigeru.sh - konfigurasi Shigeru (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.130/30   dev eth0   # uplink ke Gendou
ip addr replace 192.237.4.169/30   dev eth1   # link ke Makoto
ip addr replace 192.237.4.81/29    dev eth2   # gateway LAN Switch-Monolith
for i in 0 1 2; do ip link set eth$i up; done
# --- static routes ---
ip route replace 192.237.4.88/29   via 192.237.4.170   # Makoto
ip route replace default via 192.237.4.129   # Gendou
```

</details>

<details>
<summary><code>/root/makoto.sh</code></summary>

```bash
#!/bin/bash
# makoto.sh - konfigurasi Makoto (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.170/30   dev eth0   # uplink ke Shigeru
ip addr replace 192.237.4.89/29    dev eth1   # gateway LAN Switch-Radar
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.169   # Shigeru
```

</details>

<details>
<summary><code>/root/fuyutsuki.sh</code></summary>

```bash
#!/bin/bash
# fuyutsuki.sh - konfigurasi Fuyutsuki (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.134/30   dev eth0   # uplink ke Gendou
ip addr replace 192.237.4.161/30   dev eth1   # link ke Maya
ip addr replace 192.237.4.165/30   dev eth2   # link ke Toji
ip addr replace 192.237.4.57/29    dev eth3   # gateway LAN Switch-Terminal
for i in 0 1 2 3; do ip link set eth$i up; done
# --- static routes ---
ip route replace 192.237.3.192/27  via 192.237.4.162   # Maya
ip route replace 192.237.4.72/29   via 192.237.4.166   # Toji
ip route replace default via 192.237.4.133   # Gendou
```

</details>

<details>
<summary><code>/root/maya.sh</code></summary>

```bash
#!/bin/bash
# maya.sh - konfigurasi Maya (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.162/30   dev eth0   # uplink ke Fuyutsuki
ip addr replace 192.237.3.193/27   dev eth1   # gateway LAN Switch-Medic
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.161   # Fuyutsuki
```

</details>

<details>
<summary><code>/root/toji.sh</code></summary>

```bash
#!/bin/bash
# toji.sh - konfigurasi Toji (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.166/30   dev eth0   # uplink ke Fuyutsuki
ip addr replace 192.237.4.73/29    dev eth1   # gateway LAN Switch-Dogma
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.165   # Fuyutsuki
```

</details>

<details>
<summary><code>/root/yui.sh</code></summary>

```bash
#!/bin/bash
# yui.sh - konfigurasi Yui (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.114/30   dev eth0   # uplink ke Gendou
ip addr replace 192.237.4.149/30   dev eth1   # link ke Shinji
ip addr replace 192.237.4.141/30   dev eth2   # link ke Rei
ip addr replace 192.237.4.145/30   dev eth3   # link ke Mari
ip addr replace 192.237.3.1/25     dev eth4   # gateway LAN Switch-Hangar
for i in 0 1 2 3 4; do ip link set eth$i up; done
# --- static routes ---
ip route replace 192.237.0.0/23    via 192.237.4.142   # Rei
ip route replace 192.237.4.32/28   via 192.237.4.146   # Mari
ip route replace 192.237.4.0/27    via 192.237.4.150   # Shinji
ip route replace default via 192.237.4.113   # Gendou
```

</details>

<details>
<summary><code>/root/rei.sh</code></summary>

```bash
#!/bin/bash
# rei.sh - konfigurasi Rei (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.142/30   dev eth0   # uplink ke Yui
ip addr replace 192.237.0.1/23     dev eth1   # gateway LAN Switch-Quarters
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.141   # Yui
```

</details>

<details>
<summary><code>/root/mari.sh</code></summary>

```bash
#!/bin/bash
# mari.sh - konfigurasi Mari (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.146/30   dev eth0   # uplink ke Yui
ip addr replace 192.237.4.33/28    dev eth1   # gateway LAN Switch-Dock
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.145   # Yui
```

</details>

<details>
<summary><code>/root/shinji.sh</code></summary>

```bash
#!/bin/bash
# shinji.sh - konfigurasi Shinji (aman dijalankan berulang)

# IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward

ip addr replace 192.237.4.150/30   dev eth0   # uplink ke Yui
ip addr replace 192.237.4.1/27     dev eth1   # gateway LAN Switch-Garden
for i in 0 1; do ip link set eth$i up; done
# --- static routes ---
ip route replace default via 192.237.4.149   # Yui
```

</details>

