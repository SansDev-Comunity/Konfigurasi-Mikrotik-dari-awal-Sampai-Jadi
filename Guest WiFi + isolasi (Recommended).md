# Guest WiFi + isolasi (Recommended)

## Guest WiFi + isolasi (Recommended)

#### Oke, kita buat Guest WiFi terisolasi. Pendekatan yang dipakai: bridge dan subnet terpisah tanpa VLAN (lebih sederhana untuk satu AP).
Desain:
- SSID tamu: HomeGuest (virtual AP di radio yang sama)
- Subnet tamu: 192.168.89.0/24, gateway 192.168.89.1
- Hanya boleh: internet + DHCP/DNS ke router
- Tidak boleh: akses 192.168.88.0/24, Winbox/SSH router, atau akses ke perangkat LAN
  
#### 1. Backup & cek interface
Aktifkan Safe Mode dulu di Winbox, lalu:
/system backup save name=sebelum-guest
/export file=sebelum-guest
/interface print
/system package print
Catat interface WiFi utama Anda:
- Paket wireless lama → biasanya wlan1
- Paket wifi baru (RouterOS v7) → biasanya wifi1
Pastikan status interface utama running.

#### 2. Buat profil keamanan WiFi tamu
Pilih sesuai paket WiFi Anda.
Paket wireless (lama):
/interface wireless security-profiles add name=guest-sec authentication-types=wpa2-psk wpa2-pre-shared-key="PasswordTamuKuat"
Paket wifi (baru):
/interface wifi security add name=guest-sec authentication-types=wpa2-psk,wpa3-psk passphrase="PasswordTamuKuat"

#### 3. Buat virtual AP untuk tamu
Paket wireless:
/interface wireless add master-interface=wlan1 name=wlan-guest ssid="HomeGuest" mode=ap-bridge security-profile=guest-sec disabled=no
Paket wifi:
/interface wifi add master-interface=wifi1 name=wifi-guest configuration.mode=ap configuration.ssid="HomeGuest" security=guest-sec disabled=no
Kalau perintah paket wifi ditolak karena perbedaan versi, buat lewat Winbox: menu WiFi → Add New, pilih Master Interface wifi1, isi SSID HomeGuest, Security guest-sec, lalu OK.
Cek hasilnya:
/interface print

#### 4. Buat bridge dan IP untuk tamu
Penting: interface tamu jangan dimasukkan ke bridge-lan.
/interfacGuest WiFi + isolasi (Recommended)e bridge add name=bridge-guest protocol-mode=none

/interface bridge port add bridge=bridge-guest interface=wlan-guest
Sesuaikan nama interface: ganti wlan-guest menjadi wifi-guest kalau memakai paket wifi baru.
Beri IP gateway tamu:
/ip address add address=192.168.89.1/24 interface=bridge-guest

#### 5. DHCP server untuk tamu
/ip pool add name=guest-pool ranges=192.168.89.10-192.168.89.254

/ip dhcp-server add name=dhcp-guest interface=bridge-guest address-pool=guest-pool lease-time=1h disabled=no

/ip dhcp-server network add address=192.168.89.0/24 gateway=192.168.89.1 dns-server=192.168.89.1
Cek:
/ip dhcp-server print
/ip address print

#### 6. Isolasi lewat firewall
Buat interface list GUEST:
/interface list add name=GUEST
/interface list member add list=GUEST interface=bridge-guest
/interface list member print
Pastikan interface list LAN dan WAN dari langkah hardening masih benar:
- LAN → bridge-lan
- WAN → ether1 atau pppoe-out1
Lalu ganti aturan filter dengan konfigurasi bersih berikut. Ini menghapus aturan lama, jadi pastikan Anda sudah backup/export di langkah 1:
/ip firewall filter remove [find]
Tambahkan aturan baru:
/ip firewall filter
add chain=input action=accept connection-state=established,related comment="Established/Related"
add chain=input action=accept protocol=icmp comment="ICMP"
add chain=input action=accept in-interface-list=LAN comment="Akses dari LAN"
add chain=input action=accept in-interface-list=GUEST protocol=udp dst-port=67 comment="DHCP tamu"
add chain=input action=accept in-interface-list=GUEST protocol=udp dst-port=53 dst-address=192.168.89.1 comment="DNS UDP tamu"
add chain=input action=accept in-interface-list=GUEST protocol=tcp dst-port=53 dst-address=192.168.89.1 comment="DNS TCP tamu"
add chain=input action=drop in-interface-list=GUEST comment="Blokir tamu ke router selain DNS/DHCP"
add chain=input action=drop in-interface-list=WAN comment="Drop dari WAN"

add chain=forward action=accept connection-state=established,related comment="Established/Related"
add chain=forward action=drop connection-state=invalid comment="Drop invalid"
add chain=forward action=drop in-interface-list=GUEST out-interface-list=LAN comment="Blokir tamu ke LAN"
add chain=forward action=accept in-interface-list=LAN out-interface-list=WAN comment="LAN ke internet"
add chain=forward action=accept in-interface-list=GUEST out-interface-list=WAN comment="Tamu ke internet"
add chain=forward action=drop comment="Drop sisanya"
NAT tidak perlu diubah — aturan masquerade ke WAN yang sudah ada otomatis berlaku untuk subnet tamu.
Cek urutan aturan:
/ip firewall filter print
Jika sebelumnya Anda menambahkan aturan proteksi brute-force, tambahkan lagi setelah ini (dan letakkan di urutan atas chain input).

#### 7. Isolasi antar-klien tamu (opsional tapi disarankan)
Agar perangkat tamu tidak bisa saling berkomunikasi:
Paket wireless:
/interface wireless set [find name=wlan-guest] default-forwarding=no
Paket wifi: buka Winbox → WiFi → pilih wifi-guest → Configuration → centang Isolate Clients.

#### 8. Opsional: paksa DNS tamu lewat router
Berguna agar nanti bisa diterapkan filter DNS/orang tua:
/ip firewall nat add chain=dstnat in-interface-list=GUEST protocol=udp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS UDP tamu ke router"
/ip firewall nat add chain=dstnat in-interface-list=GUEST protocol=tcp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS TCP tamu ke router"

#### 9. Uji isolasi
Sambungkan HP/laptop ke SSID HomeGuest dengan password tamu.
Harus berhasil:
ping 192.168.89.1
ping 8.8.8.8
ping google.com
Browsing internet juga jalan.
Harus gagal:
ping 192.168.88.1      → timeout
- Buka Winbox ke 192.168.88.1 → gagal
- Akses perangkat LAN seperti printer/NAS → gagal
- Buka Winbox ke 192.168.89.1 → juga gagal (manajemen router diblokir dari tamu)
Dari LAN utama: internet dan Winbox ke 192.168.88.1 harus tetap normal.
Cek di router:
/ip dhcp-server lease print
/log print

#### 10. Backup hasil
/system backup save name=guest-wifi-ok <br>
/export file=guest-wifi-ok <br>
Matikan Safe Mode setelah semua tersimpan dan teruji.
