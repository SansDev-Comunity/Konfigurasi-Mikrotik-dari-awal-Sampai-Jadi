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
