# DNS filter (AdGuard/NextDNS) (Recommended)

## Blokir iklan/malware di level DNS untuk semua perangkat lewat router, plus opsi kontrol orang tua.

### Setelah Monitoring & alert beres, jaringan Anda sudah punya visibilitas gangguan. Berikutnya tinggal kontrol konten dan kerapian operasional:
- DNS filter (AdGuard/NextDNS) (Recommended) — blokir iklan/malware di semua perangkat tanpa install aplikasi di klien, plus kontrol orang tua.
- Backup offsite & operasional — backup rutin keluar router, prosedur restore, dan dokumentasi.
- Fitur lanjutan lain — port forwarding aman, CAPsMAN multi-AP, hotspot voucher, atau failover 2 ISP.
Rekomendasi saya: DNS filter, karena sekali diatur di router, semua perangkat LAN/tamu/VPN otomatis terlindungi.

# 1. Backup & cek kondisi sekarang

Aktifkan Safe Mode:

/system backup save name=sebelum-dnsfilter
/export file=sebelum-dnsfilter

/ip dns print
/ip dhcp-server network print
/ip firewall nat print

Pastikan DHCP LAN & tamu memberi DNS router:

- LAN: dns-server=192.168.88.1
- Tamu: dns-server=192.168.89.1
  
Kalau belum:
/ip dhcp-server network set [find address=192.168.88.0/24] dns-server=192.168.88.1
/ip dhcp-server network set [find address=192.168.89.0/24] dns-server=192.168.89.1
(Perintah ini hanya perlu bila hasil print belum sesuai.)

# 2. Pilih & pasang layanan DNS filter

Opsi A — NextDNS via DoH (Recommended)

1. Daftar di nextdns.io → Add profile (nama: Rumah).
2. Buka tab Setup → salin URL DoH Anda:
https://dns.nextdns.io/<PROFILE_ID>
3. Di halaman profil, aktifkan blocklist seperti NextDNS Ads & Trackers Blocklist, OISD, dll. Bisa tambah Parental Control sesuai kebutuhan.
4. Konfigurasi di router:
   
/ip dns set servers=1.1.1.1,8.8.8.8 use-doh-server="https://dns.nextdns.io/<PROFILE_ID>" verify-doh-cert=no allow-remote-requests=yes
/ip dns cache flush

Cek:

/ip dns print

Pastikan use-doh-server muncul. servers berfungsi sebagai bootstrap/fallback untuk DoH.

verify-doh-cert=no dipakai agar sederhana. Untuk keamanan lebih ketat, nanti bisa import sertifikat CA dan ubah ke verify-doh-cert=yes.

### Opsi B — AdGuard DNS publik (paling simpel)

Tanpa akun, langsung pakai DNS publik AdGuard:

/ip dns set servers=94.140.14.14,94.140.15.15 use-doh-server="" allow-remote-requests=yes
/ip dns cache flush

Alternatif Family (blokir konten dewasa + safe search):

/ip dns set servers=94.140.14.15,94.140.15.16 use-doh-server="" allow-remote-requests=yes
/ip dns cache flush

# 3. Paksa semua klien memakai DNS router

Ini mencegah klien yang manually set DNS 8.8.8.8 untuk melewati filter.

Cek dulu apakah aturan "Paksa DNS" tamu sudah ada dari langkah Guest WiFi:

/ip firewall nat print

Tambahkan jika belum (jangan buat duplikat):

/ip firewall nat add chain=dstnat in-interface-list=LAN protocol=udp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS UDP LAN ke router"
/ip firewall nat add chain=dstnat in-interface-list=LAN protocol=tcp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS TCP LAN ke router"
/ip firewall nat add chain=dstnat in-interface-list=GUEST protocol=udp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS UDP tamu ke router"
/ip firewall nat add chain=dstnat in-interface-list=GUEST protocol=tcp dst-port=53 action=redirect to-ports=53 comment="Paksa DNS TCP tamu ke router"

⚠️ Jika Anda punya Active Directory/DNS internal di LAN, jangan redirect DNS server internal tersebut, atau kecualikan IP-nya (misalnya tambah aturan dst-address=<IP_DNS_INTERNAL> action=accept di atas aturan redirect). Untuk jaringan rumah sederhana, aturan di atas aman.

# 4. Opsional: blokir DoT (DNS over TLS) agar tidak ada jalan pintas

Sebagian HP/browser memakai Private DNS/DoT di port 853 dan bisa melewati redirect port 53. Tambahkan aturan drop, lalu pindahkan ke atas rule LAN ke internet dan Tamu ke internet di chain forward:

/ip firewall filter add chain=forward action=drop in-interface-list=LAN protocol=tcp dst-port=853 comment="Blokir DoT LAN"
/ip firewall filter add chain=forward action=drop in-interface-list=LAN protocol=udp dst-port=853 comment="Blokir DoT QUIC LAN"
/ip firewall filter add chain=forward action=drop in-interface-list=GUEST protocol=tcp dst-port=853 comment="Blokir DoT tamu"
/ip firewall filter add chain=forward action=drop in-interface-list=GUEST protocol=udp dst-port=853 comment="Blokir DoT QUIC tamu"

Lalu di Winbox: IP → Firewall → Filter Rules, drag keempat rule tersebut ke posisi sebelum rule LAN ke WAN dan Tamu ke WAN.

DoH di port 443 (misalnya Secure DNS di Chrome/Firefox) tidak bisa diblokir rapi tanpa mengganggu HTTPS. Nonaktifkan Use secure DNS di browser/HP bila ingin filter benar-benar ketat. Filter DNS bukan tembok mutlak — ini lapisan perlindungan, bukan satu-satunya.

# 5. Verifikasi

Dari router:

/ip dns print
/ip dns cache print
/resolve doubleclick.net
/ping google.com

Dari klien (LAN, tamu, dan VPN):

nslookup doubleclick.net
nslookup google.com

- Domain iklan seperti doubleclick.net → harus diblokir (0.0.0.0 atau respons block dari penyedia).
- google.com → tetap resolve normal dan browsing jalan.
- Coba ubah DNS manual di satu perangkat ke 8.8.8.8 → filter harus tetap bekerja karena redirect.
  
Cek counter redirect:

/ip firewall nat print stats

Jika memakai NextDNS, buka dashboard → Analytics/Logs untuk melihat query dari router dan memastikan DoH aktif. Tambah domain yang ingin dikecualikan/diblokir dari dashboard.

# 6. Troubleshooting

| **Gejala** | **Solusi** |
| :--- | :--- |
| Internet mati setelah ganti DNS | Cek /ping 1.1.1.1, /ip dns print, /log print. Rollback sementara ke servers=1.1.1.1,8.8.8.8 use-doh-server="" lalu flush |
| NextDNS DoH tidak jalan | Cek ID profil benar, koneksi internet, jam router (NTP), coba verify-doh-cert=no, cek /log print |
| Iklan masih muncul | Browser/HP pakai Secure DNS/DoH; nonaktifkan, atau cek apakah redirect NAT aktif (/ip firewall nat print stats) |
| Filter tidak jalan di tamu | Pastikan NAT redirect GUEST ada dan DHCP tamu dns-server=192.168.89.1 |
| Situs tertentu tidak bisa dibuka | Kemungkinan diblokir daftar filter; tambahkan ke allowlist di dashboard NextDNS, atau ganti daftar yang kurang agresif |
| DNS internal/domain kantor rusak | Jangan aktifkan redirect DNS untuk subnet/klien yang memakai DNS server internal; aturan redirect terlalu luas |
| Lambat setelah aktif | Flush cache sekali, lalu tunggu cache terisi; jangan flush berulang |

# 7. Backup & rollback

/system backup save name=dnsfilter-ok
/export file=dnsfilter-ok

Rollback DNS upstream:

/ip dns set use-doh-server="" servers=1.1.1.1,8.8.8.8
/ip dns cache flush

Lalu hapus aturan NAT ber-comment Paksa DNS ... dan rule Blokir DoT ... lewat Winbox/CLI.

Kalau sudah, langkah terakhir yang paling matang adalah Backup offsite & dokumentasi operasional (backup otomatis ke luar router, prosedur restore, catatan IP/kredensial). Mau lanjut ke situ?
