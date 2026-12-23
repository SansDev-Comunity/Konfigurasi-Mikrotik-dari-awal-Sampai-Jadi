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
