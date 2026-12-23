# 1. Wajib dulu: update, waktu, backup

#### Cek & update RouterOS (backup dulu sebelum update!)
/system package update check-for-updates
/system package update install

#### Zona waktu + NTP agar log dan sertifikat benar
/system clock set time-zone-name=Asia/Jakarta
/system ntp client set enabled=yes servers=id.pool.ntp.org

#### Backup rutin (bisa dijadikan scheduler)
/system backup save name=backup-harian
/export file=config-harian
Simpan file backup ke PC/cloud. Tanpa backup, perubahan kecil bisa membuat repot.

# 2. Hardening keamanan

#### Matikan layanan yang tidak dipakai
/ip service disable telnet,ftp,www,api,api-ssl

#### Batasi akses manajemen hanya dari LAN
/ip service set winbox address=192.168.88.0/24
/ip service set ssh address=192.168.88.0/24

#### Matikan server yang tidak perlu
/tool bandwidth-server set enabled=no

#### Batasi discovery/MAC access ke LAN
/ip neighbor discovery-settings set discover-interface-list=LAN
/tool mac-server set allowed-interface-list=LAN
/tool mac-server mac-winbox set allowed-interface-list=LAN
Tambahan:
- Buat user cadangan selain admin.
- Aktifkan SSH key, nonaktifkan password login jika perlu.
- Blokir akses DNS/DHCP liar dari LAN bila jaringan lebih besar.

# 3. Optimasi WiFi & jaringan

- Set country = Indonesia, pilih channel yang tidak ramai.
- 2.4 GHz: lebar kanal 20 MHz; 5 GHz: 40/80 MHz sesuai kondisi.
- Aktifkan WPA2/WPA3, matikan WPS.
- Buat DHCP static lease untuk printer, NAS, CCTV, kamera.
- Aktifkan DNS cache dan filter (opsional AdGuard/NextDNS).
- Atur QoS/Simple Queue jika ada yang suka download besar/streaming.

# 4. Fitur lanjutan sesuai kebutuhan

- Guest WiFi terpisah — SSID tamu tidak bisa akses perangkat LAN.
- WireGuard VPN — akses jaringan rumah/kantor dari luar tanpa membuka port ke publik.
- Port Forwarding — untuk CCTV/NAS/server, wajib dibatasi firewall.
- Hotspot — untuk kafe/hotel dengan voucher.
- CAPsMAN — kalau punya beberapa AP MikroTik.
- Failover / load balancing — jika ada 2 ISP.
- Monitoring — SNMP/Zabbix/The Dude, atau Netwatch kirim alert ke Telegram/email.
  
# 5. Perawatan rutin
- Cek kesehatan: /system resource print, /system health print, /interface monitor-traffic
- Review log: /log print
- Backup sebelum update, update berkala saja (stabil > tergesa-gesa).
- Dokumentasikan topologi, IP, dan kredensial.

# Untuk jaringan rumah, prioritas biasanya: hardening + WiFi guest + WireGuard VPN.
Untuk kantor/kafe, lanjut ke VLAN, QoS, hotspot, dan monitoring.
Mau saya bantu susun langkah detail untuk yang mana?

Oke, kita lanjut ke hardening + update dengan aman. Sebagian perintah mungkin sudah Anda jalankan sebelumnya — gunakan ini sebagai verifikasi dan penyempurnaan.
⚠️ Aturan penting: sebelum mengubah firewall/manajemen, aktifkan Safe Mode di Winbox (tombol Safe Mode) atau tekan Ctrl+X di terminal. Kalau koneksi terputus, perubahan otomatis dibatalkan.

# 0. Backup dulu & aktifkan Safe Mode
/system backup save name=sebelum-hardening
/export file=sebelum-hardening
Lalu aktifkan Safe Mode.

# 1. Set waktu & update RouterOS

Waktu yang benar penting untuk log, sertifikat, dan update:
/system clock set time-zone-name=Asia/Jakarta
/system ntp client set enabled=yes servers=id.pool.ntp.org
Cek internet lalu update:
/ping 8.8.8.8

/system package update set channel=stable <br>
/system package update check-for-updates <br>
/system package update print <br>
Jika ada versi baru, install: <br>
/system package update install <br>
Router akan reboot otomatis (kalau tidak, jalankan /system reboot). Tunggu 2–5 menit sampai kembali online. <br>
Setelah RouterOS terbaru terpasang, cek firmware RouterBOARD: <br>
/system routerboard print <br>
Kalau upgrade-firmware lebih tinggi dari current-firmware: <br>
/system routerboard upgrade <br>
/system reboot <br>
Lewati langkah RouterBOARD jika perangkat Anda CHR/x86 (tidak punya menu routerboard). <br>
Verifikasi versi: <br>
/system resource print <br>

# 2. Amankan akun

Buat akun admin baru, lalu tes login sebelum menonaktifkan admin bawaan: <br>
/user add name=admin-anda group=full password="PasswordSangatKuat" <br>
/user print <br>

1. Buka sesi Winbox/SSH baru.
2. Login dengan admin-anda.
3. Pastikan semua menu bisa diakses.
4. Baru nonaktifkan akun admin:
/user disable admin
Opsional, buat akun read-only untuk monitoring:
/user add name=monitor group=read password="PasswordMonitoring"
Jangan menonaktifkan admin sebelum akun baru benar-benar berhasil login.

# 3. Batasi layanan manajemen

Pastikan hanya LAN yang bisa mengakses router: <br>
/ip service disable telnet,ftp,www,api,api-ssl <br>
/ip service set winbox address=192.168.88.0/24 <br>
/ip service set ssh address=192.168.88.0/24 <br>
/ip service print <br>
Jika nanti ada VLAN terpisah, tambahkan subnet VLAN tersebut ke address Winbox/SSH (dipisah koma). <br>
Buat interface list LAN/WAN untuk memudahkan pengaturan berikutnya: <br>
/interface list add name=LAN <br>
/interface list add name=WAN <br>

/interface list member add list=LAN interface=bridge-lan <br>
/interface list member add list=WAN interface=ether1 <br>
Jika WAN memakai PPPoE, ganti ether1 dengan pppoe-out1. Cek dengan /interface list member print. <br>
Batasi akses MAC dan discovery hanya dari LAN: <br>
/ip neighbor discovery-settings set discover-interface-list=LAN <br>
/tool mac-server set allowed-interface-list=LAN <br>
/tool mac-server mac-winbox set allowed-interface-list=LAN <br>
Matikan layanan yang tidak perlu: <br>
/tool bandwidth-server set enabled=no <br>
/ip cloud set ddns-enabled=no update-time=no <br>
ip cloud hanya dinonaktifkan jika tidak memakai DDNS MikroTik/Back To Home VPN. Kalau nanti butuh akses remote, aktifkan lagi  <br> atau pakai WireGuard. <br>
Nonaktifkan server yang tidak terpakai jika ada (opsional): <br>
/ip proxy print <br>
/ip upnp print <br>
/ip smb print <br>
Hapus/nonaktifkan bila muncul dan tidak dibutuhkan.

4. Pastikan firewall sudah benar

Cek aturan yang ada:

/ip firewall filter print <br>
/ip firewall nat print <br>

Aturan minimal yang harus ada (sesuaikan ether1 dengan pppoe-out1 bila PPPoE): <br>

/ip firewall filter <br>
add chain=input action=accept connection-state=established,related comment="Established/Related" <br>
add chain=input action=accept protocol=icmp comment="ICMP" <br>
add chain=input action=accept in-interface=bridge-lan comment="Akses dari LAN" <br>
add chain=input action=drop in-interface=ether1 comment="Drop dari WAN" <br>

add chain=forward action=accept connection-state=established,related comment="Established/Related" <br>
add chain=forward action=drop connection-state=invalid comment="Drop invalid" <br>
add chain=forward action=accept in-interface=bridge-lan out-interface=ether1 comment="LAN ke WAN" <br>
add chain=forward action=drop comment="Drop sisanya" <br>

Pastikan:
- Rule drop dari WAN ada di chain input. <br>
- NAT masquerade masih mengarah ke interface WAN yang benar. <br>
- Tidak ada port forwarding (dst-nat) yang tidak Anda buat sendiri. <br>
Opsional, aktifkan proteksi SYN flood: <br>
/ip settings set tcp-syncookies=yes

Proteksi brute force SSH/Winbox (opsional) <br>

Kalau ingin melindungi dari percobaan login berulang, tambahkan aturan berikut lalu geser ke urutan paling atas di chain input (drag di Winbox): <br>

/ip firewall filter <br>
add chain=input protocol=tcp dst-port=22,8291 connection-state=new src-address-list=ssh_stage3 action=add-src-to-address-list address-list=ssh_blacklist address-list-timeout=1w comment="Brute force stage 3" <br>
add chain=input protocol=tcp dst-port=22,8291 connection-state=new src-address-list=ssh_stage2 action=add-src-to-address-list address-list=ssh_stage3 address-list-timeout=1m comment="Brute force stage 2" <br>
add chain=input protocol=tcp dst-port=22,8291 connection-state=new src-address-list=ssh_stage1 action=add-src-to-address-list address-list=ssh_stage2 address-list-timeout=1m comment="Brute force stage 1" <br>
add chain=input protocol=tcp dst-port=22,8291 connection-state=new action=add-src-to-address-list address-list=ssh_stage1 address-list-timeout=1m comment="Brute force track" <br>
add chain=input protocol=tcp dst-port=22,8291 connection-state=new src-address-list=ssh_blacklist action=drop comment="Drop brute force" <br>

# 5. IPv6 (opsional)
   
Jika ISP tidak memberikan IPv6 dan Anda tidak memakainya, bisa dinonaktifkan untuk mengurangi permukaan serangan: <br>
/ipv6 settings set disable-ipv6=yes <br>
Jika memakai IPv6, wajib buat firewall IPv6 juga — jangan biarkan IPv6 terbuka tanpa filter. Kalau ragu, cek dulu: <br>
/ipv6 address print <br>

# 6. Backup otomatis
   
Buat jadwal backup harian jam 03:00: <br>

/system scheduler add name=backup-harian start-time=03:00:00 interval=1d on-event="/system backup save name=backup-harian" <br>

Cek: <br>

/system scheduler print <br>
/file print <br>

Salin backup-harian.backup dan file export ke PC/cloud secara berkala. File backup berisi konfigurasi sensitif, simpan di tempat aman. <br>
Export konfigurasi non-rahasia: <br>
/export file=hardening-selesai

# 7. Verifikasi akhir

/ping 8.8.8.8 <br>
/ping google.com <br>
/ip firewall filter print <br>
/ip firewall nat print <br>
/ip service print <br>
/interface list member print <br>

# Tes dari perangkat lain:

1. Dari LAN: browsing, buka Winbox ke 192.168.88.1 → harus bisa. <br>
2. Dari luar (HP pakai data seluler, bukan WiFi): coba akses IP publik ke port 8291/22 atau ping → harus gagal/timeout. <br>
3. Drone/WiFi guest belum ada — nanti kita tambahkan terpisah. <br>
   
Jika semua lolos:

/system backup save name=hardening-ok <br>
/export file=hardening-ok <br>
Lalu matikan Safe Mode. <br>

# Checklist hardening

- ☐ RouterOS & firmware sudah versi terbaru <br>
- ☐ Akun admin baru aktif, akun admin bawaan nonaktif <br>
- ☐ Telnet/FTP/HTTP/API mati, Winbox/SSH hanya dari LAN <br>
- ☐ Interface list LAN/WAN dibuat <br>
- ☐ MAC server & discovery dibatasi ke LAN <br>
- ☐ Firewall input/forward benar, NAT masih jalan <br>
- ☐ IPv6 ditangani (dimatikan atau difilter) <br>
- ☐ Backup otomatis jalan <br>
- ☐ Akses dari luar sudah dites gagal <br>
Kalau ada langkah yang error atau bingung di bagian tertentu, kirim output perintahnya — nanti saya bantu sesuaikan dengan kondisi perangkat Anda. Setelah ini selesai, langkah berikutnya yang cocok: Guest WiFi terpisah atau WireGuard VPN.
