 # VLAN IoT / perangkat pintar

 ### Isolasi smart TV, kamera, lampu, dan perangkat IoT ke segmen terpisah dari LAN kerja.

Oke, kita buat segmentasi IoT untuk perangkat pintar (smart TV, kamera, lampu, stopkontak, robot vacuum, dll.).
Pendekatan yang saya sarankan untuk kondisi Anda sekarang: bridge + subnet terpisah (192.168.90.0/24) dengan SSID khusus HomeIoT. Secara fungsi ini setara VLAN untuk isolasi (sama seperti pola Guest WiFi yang sudah berhasil), tanpa risiko mengubah bridge VLAN filtering yang bisa memutus LAN stabil. Jika nanti butuh 802.1Q VLAN penuh (multi-AP/trunk), migrasi bisa dilakukan terpisah.

Desain:

- SSID IoT: HomeIoT (virtual AP di radio 2.4GHz, karena mayoritas IoT hanya 2.4GHz)
- Subnet: 192.168.90.0/24, gateway 192.168.90.1
- IoT → internet: boleh
- IoT → LAN/LAN kerja/NAS/VPN: diblokir
- LAN → IoT: boleh (untuk kontrol/perangkat yang perlu diakses dari LAN)
- Tamu → IoT: diblokir
- Tetap kena DNS filter (redirect DNS)
  
⚠️ Konsekuensi penting: karena beda subnet, fitur mDNS/casting (Chromecast, AirPlay, Google Cast, printer discovery) dari HP di LAN ke perangkat IoT bisa tidak jalan. Smart TV/speaker yang butuh casting sebaiknya tetap di WiFi utama HomeNet; perangkat cloud-only (lampu, stopkontak, kamera, vacuum) cocok di HomeIoT.

# 0. Backup & cek kondisi

Aktifkan Safe Mode:

/system backup save name=sebelum-iot
/export file=sebelum-iot

/interface print
/system package print
/interface bridge port print
/interface list member print
/ip firewall filter print
/ip firewall nat print

Catat:

- Nama radio 2.4GHz Anda (wlan1 / wifi1 — cek dari /interface print)
- Paket WiFi: wireless atau wifi
- LAN list = bridge-lan + wg0
- GUEST list = bridge-guest
  
# 1. Buat profil keamanan IoT

Gunakan WPA2-PSK saja agar kompatibel dengan perangkat IoT lama.

Paket wireless:

/interface wireless security-profiles add name=iot-sec authentication-types=wpa2-psk wpa2-pre-shared-key="PasswordIoTKuat"

Paket wifi (v7):

/interface wifi security add name=iot-sec authentication-types=wpa2-psk passphrase="PasswordIoTKuat"
Gunakan password berbeda dari WiFi utama/tamu.

# 2. Buat virtual AP HomeIoT

Sesuaikan nama master interface dengan radio 2.4GHz Anda.

Paket wireless:

/interface wireless add master-interface=wlan1 name=wlan-iot ssid="HomeIoT" mode=ap-bridge security-profile=iot-sec disabled=no

Paket wifi:

/interface wifi add master-interface=wifi1 name=wifi-iot configuration.mode=ap configuration.ssid="HomeIoT" security=iot-sec disabled=no
Jika sintaks paket wifi ditolak versi tertentu, buat via Winbox: WiFi → Add New, Master Interface = radio 2.4GHz, SSID HomeIoT, Security iot-sec.

Cek:

/interface print
Pastikan interface wlan-iot/wifi-iot status running.

# 3. Buat bridge & IP IoT
   
/interface bridge add name=bridge-iot protocol-mode=none
/interface bridge port add bridge=bridge-iot interface=wlan-iot

Ganti wlan-iot menjadi wifi-iot jika pakai paket wifi.

Isolasi antar-klien IoT (opsional — aktifkan jika IoT tidak perlu saling komunikasi langsung; bisa memutus pairing lokal):

/interface wireless set [find name=wlan-iot] default-forwarding=no

Untuk paket wifi: Winbox → WiFi → pilih wifi-iot → Configuration → centang Isolate Clients.

Beri IP gateway:

/ip address add address=192.168.90.1/24 interface=bridge-iot

Opsional — port kabel khusus IoT: jika ingin satu port LAN (misal ether5) khusus IoT:

/interface bridge port remove [find interface=ether5]
/interface bridge port add bridge=bridge-iot interface=ether5

Hanya lakukan jika ether5 memang tidak dipakai ke AP/switch lain. Port tersebut akan masuk jaringan IoT.

# 4. DHCP server IoT
   
/ip pool add name=iot-pool ranges=192.168.90.10-192.168.90.254
/ip dhcp-server add name=dhcp-iot interface=bridge-iot address-pool=iot-pool lease-time=12h disabled=no
/ip dhcp-server network add address=192.168.90.0/24 gateway=192.168.90.1 dns-server=192.168.90.1

Cek:

/ip dhcp-server print
/ip address print

# 5. Interface list & NAT DNS

/interface list add name=IOT
/interface list member add list=IOT interface=bridge-iot

Jangan masukkan bridge-iot ke list LAN atau GUEST.

Paksa DNS IoT lewat router (redirect seperti LAN/GUEST):

/ip firewall nat add chain=dstnat in-interface-list=IOT protocol=udp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS UDP IoT ke router"
/ip firewall nat add chain=dstnat in-interface-list=IOT protocol=tcp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS TCP IoT ke router"

Tidak perlu NAT baru untuk internet — masquerade out-interface WAN yang sudah ada otomatis berlaku untuk subnet IoT.

# 6. Firewall IoT

a. Input router

/ip firewall filter add chain=input action=accept in-interface-list=IOT protocol=udp dst-port=67 comment="DHCP IoT"
/ip firewall filter add chain=input action=accept in-interface-list=IOT protocol=udp dst-port=53 dst-address=192.168.90.1 comment="DNS UDP IoT"
/ip firewall filter add chain=input action=accept in-interface-list=IOT protocol=tcp dst-port=53 dst-address=192.168.90.1 comment="DNS TCP IoT"
/ip firewall filter add chain=input action=drop in-interface-list=IOT comment="Blokir IoT ke router selain DNS/DHCP"

Urutan yang benar di chain input: rule DHCP/DNS IoT sebelum rule drop in-interface-list=IOT. Idealnya kelompokkan sebelum rule drop WAN. Pindahkan via Winbox jika perlu.

b. Forward

/ip firewall filter add chain=forward action=drop in-interface-list=IOT out-interface-list=LAN comment="Blokir IoT ke LAN"
/ip firewall filter add chain=forward action=drop in-interface-list=IOT protocol=tcp dst-port=853 comment="Blokir DoT IoT"
/ip firewall filter add chain=forward action=drop in-interface-list=IOT protocol=udp dst-port=853 comment="Blokir DoT QUIC IoT"
/ip firewall filter add chain=forward action=accept in-interface-list=IOT out-interface-list=WAN comment="IoT ke internet"
/ip firewall filter add chain=forward action=accept in-interface-list=LAN out-interface-list=IOT comment="LAN ke IoT"

Penting: semua rule di atas harus berada sebelum rule terakhir Drop sisanya di chain forward. Di Winbox: IP → Firewall → Filter Rules, drag ke posisi yang benar.

Urutan akhir yang diharapkan:

 1. established,related accept
 2. drop invalid
 3. Blokir GUEST ke LAN
 4. Blokir IoT ke LAN
 5. VPN ke LAN accept
 6. Drop DoT (LAN/GUEST/IOT)
 7. LAN ke WAN accept
 8. TAMU ke internet accept
 9. IoT ke internet accept
10. LAN ke IoT accept
11. Drop sisanya
    
Cek:

/ip firewall filter print
/ip firewall nat print
Rule Blokir IoT ke LAN memakai out-interface-list=LAN (berisi bridge-lan + wg0), jadi IoT juga tidak bisa mengakses VPN client maupun router lewat jalan lain. Input IoT drop mencegah Winbox/SSH/WebFig dari IoT.

# 7. Opsional: QoS untuk IoT
Saat ini antrean lan-utama/guest-limit tidak mencakup 192.168.90.0/24. Kalau ingin IoT tidak menghabiskan bandwidth:
/queue simple add name=iot-limit target=192.168.90.0/24 max-limit=2M/20M priority=7 comment="Batas IoT"
Angka contoh untuk WAN 50/10 — sesuaikan. Jika smart TV streaming 4K ada di IoT, naikkan batas download atau tetap taruh TV di LAN utama.

# 8. Uji
Dari perangkat IoT yang tersambung HomeIoT:
- ☐ Dapat IP 192.168.90.x, gateway 192.168.90.1, DNS 192.168.90.1
- ☐ Bisa internet/aplikasi cloud (lampu, kamera, TV)
- ☐ ping 192.168.88.1 → gagal
- ☐ ping 192.168.88.20 (NAS) → gagal
- ☐ Winbox ke 192.168.88.1 / 192.168.90.1 → gagal
- ☐ Manual DNS 8.8.8.8 → doubleclick.net tetap diblokir (redirect DNS)
- ☐ Ping/akses ke perangkat tamu 192.168.89.x → gagal

Dari laptop LAN:

- ☐ Akses perangkat IoT (misal buka web UI kamera /ping 192.168.90.x bila device merespons) → berhasil
- ☐ Internet/Winbox ke router tetap normal

Dari tamu:

- ☐ Akses 192.168.90.x → gagal

Dari router:

/ip dhcp-server lease print
/ip firewall filter print stats
/ip firewall nat print stats
/interface bridge port print
Counter rule IoT (Blokir IoT ke LAN, IoT ke internet, LAN ke IoT, redirect DNS IoT) harus bertambah saat perangkat IoT dipakai.

# 9. Troubleshooting

| Gejala | Solusi |
| :--- | :--- |
| SSID HomeIoT tidak muncul |	Pastikan master radio 2.4GHz aktif; cek /interface print; jika paket wifi buat virtual AP via Winbox |
| IoT tidak dapat IP |	Cek DHCP server di bridge-iot, member bridge port, rule DHCP IoT sebelum drop IOT |
| Dapat IP tapi tidak ada internet |	Pastikan rule IoT ke internet sebelum Drop sisanya, NAT masquerade WAN aktif, dan IOT list berisi bridge-iot |
| IoT masih bisa akses LAN/NAS |	Cek urutan Blokir IoT ke LAN sebelum rule accept; pastikan bridge-iot tidak masuk list LAN/GUEST |
| LAN tidak bisa membuka perangkat IoT |	Rule LAN ke IoT kurang/tertutup; perangkat mungkin memblokir ping — tes via HTTP/app; pastikan memakai IP IoT |
| IoT tidak bisa resolve DNS	Cek rule DNS | UDP/TCP dst 192.168.90.1, NAT redirect, dan /ip dns print allow-remote-requests=yes |
| Chromecast/AirPlay tidak ketemu dari HP |	Murni keterbatasan mDNS lintas subnet; pindahkan perangkat casting ke HomeNet |
| Perangkat IoT tidak bisa pairing satu sama lain |	Matikan client isolation (default-forwarding=yes / hapus Isolate Clients) |
| IoT lama gagal konek |	Pastikan security profile wpa2-psk (bukan WPA3-only), dan SSID 2.4GHz |

# 10. Backup, dokumentasi, rollback

/system backup save name=iot-ok
/export file=iot-ok

Perbarui dokumentasi:

SSID HomeIoT, password (di password manager), subnet 192.168.90.0/24
Interface: bridge-iot → wlan-iot/wifi-iot, opsional ether5
Aturan firewall/NAT baru + queue iot-limit (jika dipakai)

Rollback tercepat:

/system backup load name=sebelum-iot.backup

atau hapus objek IoT satu per satu lalu reboot.

Setelah ini, jaringan Anda punya 4 segmen: LAN utama 192.168.88.0/24, tamu 192.168.89.0/24, IoT 192.168.90.0/24, dan VPN 10.10.10.0/24. Kalau nanti Anda ingin migrasi ke 802.1Q VLAN penuh (misalnya menambah AP kedua yang di-trunk), beri tahu — migrasi bridge VLAN filtering perlu jendela maintenance dan akses konsol karena menyentuh bridge-lan yang sedang aktif.
