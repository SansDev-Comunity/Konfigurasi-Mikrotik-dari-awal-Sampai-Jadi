# Konfigurasi-Mikrotik-dari-awal-Sampai-Jadi

Berikut panduan step-by-step konfigurasi mikrotik dari nol sampai internet jalan, memakai RouterOS v7 <br>
(Sebagai gambaran, sebagian besar perintah sama di V6).

### Topologi Yang di Pakai

1. Ether 1 = WAN (ke modem ONT/ISP) <br>
2. Ether 2 - ether 5 + Wifi = LAN digabung ke bridge-lan <br>
3. IP LAN = 192.168.88.1/24

# 1. Persiapan

### Yang di Butuhkan

- Perangkat MikroTik (RB, hEX, hAP, CCR, dll.)
- Kabel LAN
- Modem/ONT ISP
- PC/laptop dengan Winbox (unduh dari situs resmi MikroTik) atau browser/SSH

### Catat dari ISP:

- Metode koneksi: DHCP otomatis, PPPoE, atau IP statis
- Username/password PPPoE (jika ada)
- IP gateway/DNS (jika static)
- Apakah perlu VLAN ID tertentu (beberapa ISP menerapkan ini)

### Akses awal biasanya:

IP default : 192.168.88.1
User       : admin
Password   : kosong (pada perangkat/versi baru, cek stiker perangkat)

# 2. Reset konfigurasi

### Lewat Winbox:

System > Reset Configuration → centang No Defaults dan Skip Backup → Reset.
Lewat CLI:
/system reset-configuration no-defaults=yes skip-backup=yes

⚠️ Setelah reset tanpa default config, IP 192.168.88.1 hilang.
Cara masuk lagi:
- Buka Winbox → tab Neighbors → klik MAC address perangkat, atau
- Gunakan kabel console/serial.
Kalau masih pemula, bisa juga reset dengan konfigurasi default saja (/system reset-configuration), lalu lanjut menyesuaikan.

# 3. Login dan ganti password

### Klik perangkat di Winbox → login → buka New Terminal, lalu:

/user set admin password="PasswordKuatAnda"
/system identity set name="RB-HOME"
Cek nama interface:
/interface print
Pastikan nama interface sesuai perangkat, misalnya ether1, ether2, wlan1 atau wifi1.

# 4. Buat bridge LAN

### Ini menggabungkan port LAN dan WiFi ke satu jaringan. <br>
/interface bridge add name=bridge-lan protocol-mode=none

/interface bridge port add bridge=bridge-lan interface=ether2
/interface bridge port add bridge=bridge-lan interface=ether3
/interface bridge port add bridge=bridge-lan interface=ether4
/interface bridge port add bridge=bridge-lan interface=ether5
Sesuaikan jumlah port dengan perangkat Anda. Kalau interface tidak ada, perintah akan error — itu normal, lanjutkan yang tersedia.
Beri IP gateway LAN:
/ip address add address=192.168.88.1/24 interface=bridge-lan

# 5. Buat DHCP Server untuk LAN
/ip pool add name=lan-pool ranges=192.168.88.10-192.168.88.254

/ip dhcp-server add name=dhcp-lan interface=bridge-lan address-pool=lan-pool lease-time=1d disabled=no

/ip dhcp-server network add address=192.168.88.0/24 gateway=192.168.88.1 dns-server=192.168.88.1
Cek:
/ip dhcp-server print
/ip dhcp-server lease print

# 6. Konfigurasi WAN

Pilih salah satu sesuai ISP.

A. WAN DHCP (otomatis dari modem/ISP)
/ip dhcp-client add interface=ether1 use-peer-dns=yes add-default-route=yes disabled=no

B. WAN PPPoE
/interface pppoe-client add name=pppoe-out1 interface=ether1 user="USER_PPPOE" password="PASS_PPPOE" add-default-route=yes use-peer-dns=yes disabled=no

C. WAN IP Statis

/ip address add address=IP_PUBLIK/24 interface=ether1
/ip route add dst-address=0.0.0.0/0 gateway=GATEWAY_ISP
/ip dns set servers=DNS_ISP1,DNS_ISP2
Cek koneksi dari router:
/ip address print
/ip route print
/ping 8.8.8.8
Jika ping 8.8.8.8 berhasil, berarti WAN sudah benar. Untuk PPPoE, cek status:
/interface pppoe-client monitor pppoe-out1
Harus connected.

# 7. NAT (Masquerade)

Agar semua perangkat LAN bisa keluar ke internet:

- Jika WAN-nya DHCP/static di ether1:
/ip firewall nat add chain=srcnat out-interface=ether1 action=masquerade
- Jika WAN-nya PPPoE, gunakan nama interface PPPoE:
/ip firewall nat add chain=srcnat out-interface=pppoe-out1 action=masquerade
Cek:
/ip firewall nat print

# 8. DNS

/ip dns set allow-remote-requests=yes servers=1.1.1.1,8.8.8.8
Tes resolusi DNS:
/ping google.com
Kalau berhasil, DNS sudah jalan.

# 9. Firewall dasar

Ini melindungi router dari akses luar, tapi LAN tetap bisa mengakses router dan internet.
Ganti ether1 dengan pppoe-out1 jika memakai PPPoE.

/ip firewall filter
add chain=input action=accept connection-state=established,related comment="Established/Related"
add chain=input action=accept protocol=icmp comment="ICMP"
add chain=input action=accept in-interface=bridge-lan comment="Akses dari LAN"
add chain=input action=drop in-interface=ether1 comment="Drop dari WAN"

add chain=forward action=accept connection-state=established,related comment="Established/Related"
add chain=forward action=drop connection-state=invalid comment="Drop invalid"
add chain=forward action=accept in-interface=bridge-lan out-interface=ether1 comment="LAN ke WAN"
add chain=forward action=drop comment="Drop sisanya"
Jika memakai PPPoE, ganti in-interface=ether1 dan out-interface=ether1 pada aturan di atas menjadi pppoe-out1.

# 11. Amankan akses manajemen

Matikan layanan yang tidak perlu dan batasi akses hanya dari LAN:

/ip service disable telnet,ftp,www,api,api-ssl
/ip service set winbox address=192.168.88.0/24
/ip service set ssh address=192.168.88.0/24
Dengan firewall di langkah 9, akses dari WAN ke router sudah diblokir.

# 12. Uji dari perangkat klien

Sambungkan laptop/HP ke LAN atau WiFi HomeNet.
Cek klien:

- Mendapat IP 192.168.88.x
- Gateway 192.168.88.1
- DNS 192.168.88.1

Tes:
ping 192.168.88.1
ping 8.8.8.8
ping google.com
Di Windows:
ipconfig /all
Jika ketiga ping berhasil, konfigurasi selesai. ✅

# 13. Backup konfigurasi
Lakukan setelah semua berjalan:

/system backup save name=backup-awal
/export file=config-awal
Simpan file backup ke PC. Untuk restore nanti:
/system backup load name=backup-awal
atau via Winbox: Files → drag file backup → System > Backup > Restore.

# Troubleshooting cepat


| Gejala | Cek | 
| :--- | :--- |
| Klien tidak dapat IP | /ip dhcp-server print, pastikan interface benar dan disabled=no |
| Dapat IP tapi tidak bisa internet | /ip route print, pastikan ada default route 0.0.0.0/0 |
| Ping 8.8.8.8 dari router gagal | Cek WAN: /ip dhcp-client print atau /interface pppoe-client monitor pppoe-out1 |
| Ping IP jalan, domain gagal | /ip dns print, /ping google.com |
| Internet putus setelah firewall | Cek urutan rule /ip firewall filter print dan pastikan NAT masquerade benar interface-nya |
| PPPoE tidak connect | Cek user/password, kabel ke modem, dan /log print |
| WiFi tidak muncul | Pastikan interface WiFi disabled=no dan sudah jadi member bridge-lan |
| Tidak bisa akses router dari LAN | Pastikan IP 192.168.88.1/24 ada di bridge-lan dan firewall mengizinkan in-interface=bridge-lan |

Perintah diagnosa berguna:

/log print <br>
/interface print <br>
/ip address print <br>
/ip route print <br>
/ip firewall nat print <br>
/ip firewall filter print <br>
/ip dhcp-server lease print <br>
/tool traceroute 8.8.8.8 <br>
Kalau Anda beri tahu tipe perangkat MikroTik dan jenis koneksi ISP (DHCP/PPPoE/static, ada VLAN atau tidak), saya bisa buatkan <br> 
skrip lengkap yang siap copy-paste sesuai perangkat Anda. <br>

### Mantap 👍 Kalau koneksi dasar sudah jalan, langkah berikutnya tergantung tujuan jaringan Anda. Urutan yang saya sarankan:
