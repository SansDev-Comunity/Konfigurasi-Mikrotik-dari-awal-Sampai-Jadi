# Guest WiFi + isolasi (Recommended)

## Guest WiFi + isolasi (Recommended)

#### Oke, kita buat Guest WiFi terisolasi. Pendekatan yang dipakai: bridge dan subnet terpisah tanpa VLAN (lebih sederhana untuk satu AP).

Desain:

- SSID tamu: HomeGuest (virtual AP di radio yang sama) <br>
- Subnet tamu: 192.168.89.0/24, gateway 192.168.89.1 <br>
- Hanya boleh: internet + DHCP/DNS ke router <br>
- Tidak boleh: akses 192.168.88.0/24, Winbox/SSH router, atau akses ke perangkat LAN <br>
  
#### 1. Backup & cek interface

Aktifkan Safe Mode dulu di Winbox, lalu:

/system backup save name=sebelum-guest <br>
/export file=sebelum-guest <br>
/interface print <br>
/system package print <br>

Catat interface WiFi utama Anda:

- Paket wireless lama → biasanya wlan1 <br>
- Paket wifi baru (RouterOS v7) → biasanya wifi1 <br>
  
Pastikan status interface utama running.

#### 2. Buat profil keamanan WiFi tamu

Pilih sesuai paket WiFi Anda. <br>

Paket wireless (lama):

/interface wireless security-profiles add name=guest-sec authentication-types=wpa2-psk wpa2-pre-shared-key="PasswordTamuKuat" <br>

Paket wifi (baru):

/interface wifi security add name=guest-sec authentication-types=wpa2-psk,wpa3-psk passphrase="PasswordTamuKuat" <br>

#### 3. Buat virtual AP untuk tamu

Paket wireless:

/interface wireless add master-interface=wlan1 name=wlan-guest ssid="HomeGuest" mode=ap-bridge security-profile=guest-sec disabled=no <br>

Paket wifi:

/interface wifi add master-interface=wifi1 name=wifi-guest configuration.mode=ap configuration.ssid="HomeGuest" security=guest-sec disabled=no <br>

Kalau perintah paket wifi ditolak karena perbedaan versi, buat lewat Winbox: menu WiFi → Add New, pilih Master Interface wifi1, isi SSID HomeGuest, Security guest-sec, lalu OK.
Cek hasilnya:

/interface print

#### 4. Buat bridge dan IP untuk tamu

Penting: interface tamu jangan dimasukkan ke bridge-lan. <br>
/interfacGuest WiFi + isolasi (Recommended)e bridge add name=bridge-guest protocol-mode=none <br>

/interface bridge port add bridge=bridge-guest interface=wlan-guest <br>
Sesuaikan nama interface: ganti wlan-guest menjadi wifi-guest kalau memakai paket wifi baru. <br>

Beri IP gateway tamu:

/ip address add address=192.168.89.1/24 interface=bridge-guest <br>

#### 5. DHCP server untuk tamu

/ip pool add name=guest-pool ranges=192.168.89.10-192.168.89.254 <br>

/ip dhcp-server add name=dhcp-guest interface=bridge-guest address-pool=guest-pool lease-time=1h disabled=no <br>

/ip dhcp-server network add address=192.168.89.0/24 gateway=192.168.89.1 dns-server=192.168.89.1 <br>

Cek: 

/ip dhcp-server print <br>
/ip address print <br>

#### 6. Isolasi lewat firewall
Buat interface list GUEST:

/interface list add name=GUEST <br>
/interface list member add list=GUEST interface=bridge-guest <br>
/interface list member print <br>

Pastikan interface list LAN dan WAN dari langkah hardening masih benar:

- LAN → bridge-lan <br>
- WAN → ether1 atau pppoe-out1 <br>
 
Lalu ganti aturan filter dengan konfigurasi bersih berikut. Ini menghapus aturan lama, jadi pastikan Anda sudah backup/export di langkah 1:

/ip firewall filter remove [find] <br>

Tambahkan aturan baru:

/ip firewall filter <br>
add chain=input action=accept connection-state=established,related comment="Established/Related" <br>
add chain=input action=accept protocol=icmp comment="ICMP" <br>
add chain=input action=accept in-interface-list=LAN comment="Akses dari LAN" <br>
add chain=input action=accept in-interface-list=GUEST protocol=udp dst-port=67 comment="DHCP tamu" <br>
add chain=input action=accept in-interface-list=GUEST protocol=udp dst-port=53 dst-address=192.168.89.1 comment="DNS UDP tamu" <br>
add chain=input action=accept in-interface-list=GUEST protocol=tcp dst-port=53 dst-address=192.168.89.1 comment="DNS TCP tamu" <br>
add chain=input action=drop in-interface-list=GUEST comment="Blokir tamu ke router selain DNS/DHCP" <br>
add chain=input action=drop in-interface-list=WAN comment="Drop dari WAN" <br>

add chain=forward action=accept connection-state=established,related comment="Established/Related" <br>
add chain=forward action=drop connection-state=invalid comment="Drop invalid" <br>
add chain=forward action=drop in-interface-list=GUEST out-interface-list=LAN comment="Blokir tamu ke LAN" <br>
add chain=forward action=accept in-interface-list=LAN out-interface-list=WAN comment="LAN ke internet" <br>
add chain=forward action=accept in-interface-list=GUEST out-interface-list=WAN comment="Tamu ke internet" <br>
add chain=forward action=drop comment="Drop sisanya" <br>
NAT tidak perlu diubah — aturan masquerade ke WAN yang sudah ada otomatis berlaku untuk subnet tamu. <br>

Cek urutan aturan:

/ip firewall filter print <br>
Jika sebelumnya Anda menambahkan aturan proteksi brute-force, tambahkan lagi setelah ini (dan letakkan di urutan atas chain input). <br>

#### 7. Isolasi antar-klien tamu (opsional tapi disarankan)

Agar perangkat tamu tidak bisa saling berkomunikasi:
Paket wireless:

/interface wireless set [find name=wlan-guest] default-forwarding=no <br>
Paket wifi: buka Winbox → WiFi → pilih wifi-guest → Configuration → centang Isolate Clients. <br>

#### 8. Opsional: paksa DNS tamu lewat router

Berguna agar nanti bisa diterapkan filter DNS/orang tua:

/ip firewall nat add chain=dstnat in-interface-list=GUEST protocol=udp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS UDP tamu ke router" <br>
/ip firewall nat add chain=dstnat in-interface-list=GUEST protocol=tcp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS TCP tamu ke router" <br>

#### 9. Uji isolasi

Sambungkan HP/laptop ke SSID HomeGuest dengan password tamu. 
Harus berhasil: <br>
ping 192.168.89.1 <br>
ping 8.8.8.8 <br>
ping google.com <br>
Browsing internet juga jalan. <br>

Harus gagal:

ping 192.168.88.1      → timeout <br>
- Buka Winbox ke 192.168.88.1 → gagal <br>
- Akses perangkat LAN seperti printer/NAS → gagal <br>
- Buka Winbox ke 192.168.89.1 → juga gagal (manajemen router diblokir dari tamu) <br>
Dari LAN utama: internet dan Winbox ke 192.168.88.1 harus tetap normal. <br>

Cek di router:

/ip dhcp-server lease print <br>
/log print <br>

#### 10. Backup hasil
/system backup save name=guest-wifi-ok <br>
/export file=guest-wifi-ok <br>
Matikan Safe Mode setelah semua tersimpan dan teruji.

# Troubleshooting singkat

| Masalah | Cek | 
| :--- | :--- |
| SSID HomeGuest tidak muncul | /interface print — pastikan interface guest running, master AP aktif; untuk paket wifi coba buat virtual AP lewat Winbox |
| Tamu dapat IP tapi tidak bisa internet | Pastikan urutan firewall, GUEST/WAN list benar, dan NAT masquerade ke interface WAN |
| Tamu masih bisa ping LAN | Pastikan rule drop in-interface-list=GUEST out-interface-list=LAN ada sebelum rule accept lainnya, dan interface guest hanya ada di bridge-guest |
| DNS tamu gagal | Pastikan rule DNS UDP/TCP ada, /ip dns print menunjukkan allow-remote-requests=yes |
| Interface guest tidak bisa dibuat | Cek /system package print, pastikan paket wireless atau wifi sesuai perangkat |

### Kalau sudah berhasil, langkah berikutnya yang cocok: WireGuard VPN untuk akses remote, atau QoS untuk membatasi bandwidth tamu. Mau lanjut ke salah satunya?
