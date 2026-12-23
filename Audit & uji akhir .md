Oke, kita lakukan Audit & uji akhir. Hampir semua langkah di bawah ini hanya membaca konfigurasi (read-only), jadi aman. Tujuannya memastikan semua lapisan yang sudah dibangun bekerja bersama, tidak ada rule yang saling menimpa, dan siap operasi.
Alat uji yang disiapkan:
- Laptop tersambung kabel LAN
- HP/device tersambung WiFi tamu (HomeGuest)
- HP dengan data seluler + aplikasi WireGuard
- Akses ke Telegram (untuk tes alert)
- Akses ke NAS/FTP server
Tandai setiap poin: ✅ PASS / ❌ FAIL / ⚠️ CATATAN.

# 0. Backup baseline dulu

/system backup save name=sebelum-audit
/export file=sebelum-audit

Cek versi, kesehatan, dan waktu:

/system resource print
/system package print
/system routerboard print
/system health print
/system clock print
/system ntp client print

Expected: versi RouterOS/firmware stabil, NTP sinkron, waktu WIB benar.

# 1. Audit dasar: interface, IP, DHCP, routing

/interface print
/interface bridge print
/interface bridge port print
/interface list member print
/ip address print
/ip route print
/ip dhcp-server print
/ip dhcp-server network print
/ip dhcp-server lease print

Checklist:

- ☐ bridge-lan berisi ether2–ether5 + WiFi utama; tidak berisi WiFi tamu / wg0
- ☐ bridge-guest hanya berisi WiFi tamu
- ☐ IP: 192.168.88.1/24 di bridge-lan, 192.168.89.1/24 di bridge-guest, 10.10.10.1/24 di wg0
- ☐ WAN di ether1/pppoe-out1 punya IP dan default route 0.0.0.0/0
- ☐ DHCP server aktif untuk LAN & tamu, dns-server menunjuk 192.168.88.1 dan 192.168.89.1
- ☐ Lease tamu berada di 192.168.89.x, lease LAN di 192.168.88.x
- ☐ List: LAN = bridge-lan + wg0; WAN = interface WAN; GUEST = bridge-guest
  
# 2. Audit keamanan: firewall, NAT, layanan, akun

/ip firewall filter print stats
/ip firewall nat print stats
/ip firewall filter print where action=fasttrack-connection
/ip service print
/user print
/user active print

Checklist urutan chain input:

- ☐ established,related → ICMP → akses LAN → DHCP/DNS tamu → drop GUEST → accept WireGuard UDP 13231 → drop WAN
- ☐ Rule WireGuard UDP berada di atas drop WAN
- ☐ Tidak ada rule yang mengizinkan tamu masuk ke router selain DNS/DHCP
  
Checklist chain forward:

- ☐ established,related → drop invalid → drop GUEST→LAN → VPN→LAN → drop DoT (jika dibuat) → LAN→WAN → GUEST→WAN → drop all
- ☐ VPN ke LAN berada sebelum Drop sisanya
- ☐ Drop DoT (port 853) berada sebelum rule accept LAN/GUEST ke WAN
- ☐ Rule terakhir drop ada dan counter-nya bertambah saat trafik tak diizinkan
  
Checklist NAT:

- ☐ masquerade out-interface WAN aktif dan counter bertambah
- ☐ Redirect DNS LAN & GUEST port 53 ada
- ☐ Tidak ada dst-nat/port-forward tak sengaja; jika ada yang disengaja, tujuannya spesifik
  
Checklist keamanan lain:

- ☐ FastTrack kosong (tidak ada output)
- ☐ /ip service print: telnet/ftp/www/api/api-ssl disabled; Winbox/SSH address hanya 192.168.88.0/24,10.10.10.0/24 (tidak ada 0.0.0.0/0, tidak ada subnet tamu)
- ☐ /user print: admin bawaan disabled; akun admin baru aktif; user read-only bila ada
- ☐ /user active print: tidak ada sesi login mencurigakan
  
/ip neighbor discovery-settings print
/tool mac-server print
/tool mac-server mac-winbox print
/tool bandwidth-server print
/ip proxy print
/ip upnp print
/ip smb print
/ip cloud print

- ☐ Discovery, MAC-server, mac-winbox dibatasi ke LAN
- ☐ Bandwidth-server disabled; proxy/UPnP/SMB kosong atau nonaktif
- ☐ IP Cloud: ddns-enabled: yes dan update-time: yes (untuk endpoint WireGuard dinamis)
  
# 3. Audit isolasi tamu
   
Dari perangkat tamu (SSID HomeGuest):
- ☐ Mendapat IP 192.168.89.x, gateway & DNS 192.168.89.1
- ☐ Ping 8.8.8.8 dan google.com → berhasil; browsing jalan
- ☐ Ping 192.168.88.1 → timeout/gagal
- ☐ Ping NAS/LAN 192.168.88.20 → gagal
- ☐ Buka Winbox ke 192.168.88.1 dan 192.168.89.1 → gagal
- ☐ Dua perangkat tamu tidak bisa saling ping (jika client isolation aktif)
- ☐ Speedtest tamu ≤ batas QoS (±3M up / 15M down; dibagi adil jika 2 tamu)
- ☐ Ubah DNS manual ke 8.8.8.8 → doubleclick.net tetap terblokir (redirect DNS bekerja)
  
Dari router:

/ip firewall filter print stats
/ip firewall nat print stats
/queue simple print stats
/ip dhcp-server lease print

- ☐ Counter rule drop GUEST→LAN, redirect DNS tamu, dan guest-limit bertambah saat perangkat tamu dipakai
  
# 4. Audit WireGuard VPN
/interface wireguard print
/interface wireguard peers print detail
/interface list member print
/ip service print
/ip cloud print

Checklist:

- ☐ wg0 aktif, listen port 13231, IP 10.10.10.1/24
- ☐ wg0 ada di list LAN
- ☐ Peer hanya perangkat yang berwenang; last-handshake terisi saat klien aktif
- ☐ Address Winbox/SSH memuat 10.10.10.0/24
  
Dari HP dengan data seluler + WireGuard aktif:

- ☐ Ping 10.10.10.1 berhasil
- ☐ Ping 192.168.88.1 berhasil
- ☐ Winbox ke 192.168.88.1 berhasil login
- ☐ Buka NAS/CCTV LAN berhasil
- ☐ Internet tetap jalan
- ☐ Putuskan VPN → akses ke LAN langsung gagal
  
Dari luar (HP data seluler, tanpa VPN):

- ☐ Akses Winbox port 8291 ke IP/DDNS publik → timeout
- ☐ Akses SSH 22, HTTP 80 → timeout
- ☐ Hanya UDP 13231 yang dibuka untuk VPN
- ☐ Endpoint DDNS (/ip cloud print) cocok dengan IP publik saat ini
  
# 5. Audit QoS
   
/queue type print
/queue simple print
/queue simple print stats
/ip firewall filter print where action=fasttrack-connection

- ☐ Tidak ada FastTrack aktif
- ☐ Urutan: perangkat kerja → hiburan → lan-utama → guest-limit
- ☐ Priority: kerja 1, LAN 4, hiburan 7, tamu 8
- ☐ PCQ classifier upload src-address, download dst-address
- ☐ Counter guest-limit, lan-utama, dan kerja-... bertambah saat trafik lewat
  
Tes perilaku:

- ☐ Speedtest laptop LAN ±90% kapasitas WAN (contoh 45/9 dari 50/10)
- ☐ Speedtest tamu terbatas sesuai konfigurasi
- ☐ Saat tamu streaming/download kencang, video meeting di laptop kerja tetap lancar
- ☐ Cek IPv6: jika tidak dipakai, /ipv6 settings print menunjukkan disable-ipv6: yes agar tidak jadi jalan pintas QoS

# 6. Audit DNS filter

/ip dns print
/ip dns cache print
/ip firewall nat print stats
/ip firewall filter print stats

- ☐ allow-remote-requests: yes
- ☐ NextDNS: use-doh-server terisi benar; atau AdGuard: servers=94.140.14.14,94.140.15.15
- ☐ Redirect DNS LAN/GUEST aktif dan counter bertambah
- ☐ Drop DoT 853 (jika dibuat) berada di urutan benar

Tes dari LAN, tamu, dan VPN:

- ☐ nslookup google.com → resolve normal, browsing lancar
- ☐ nslookup doubleclick.net → diblokir (0.0.0.0/NXDOMAIN)
- ☐ Coba DNS manual 8.8.8.8 di klien → tetap kena redirect/block
- ☐ Secure DNS/DoH di browser uji dimatikan agar tes mencerminkan kondisi terkendali
- ☐ NextDNS: dashboard Analytics menunjukkan query masuk
- ☐ Rollback siap: /ip dns set use-doh-server="" servers=1.1.1.1,8.8.8.8; /ip dns cache flush

# 7. Audit monitoring & alert

/tool netwatch print
/system logging print
/log print

- ☐ Semua host Netwatch status up (WAN 8.8.8.8, NAS, dll.)
- ☐ Interval WAN 30s, interval perangkat LAN 1m
- ☐ Tidak ada error berulang di /log print (script error, FTP gagal, link flap, login gagal beruntun)
- ☐ Remote syslog (jika dipakai) menerima log dari router
- ☐ Tes Telegram:

/tool fetch url="https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>&text=Audit%20MikroTik%20OK" keep-result=no check-certificate=no

- ☐ Uji end-to-end: cabut WAN ±1 menit → alert DOWN & UP masuk ke grup Telegram
- ☐ Monitoring eksternal (UptimeRobot/Healthchecks) aktif bila dipasang

# 8. Audit backup & dokumentasi

/file print detail
/system scheduler print
/system script print
/log print

- ☐ backup-harian.backup dan config-harian.rsc ada, ukuran > 0, timestamp hari ini
- ☐ Scheduler backup-harian 03:00 dan backup-offsite 03:15 aktif
- ☐ Script backup-lengkap, upload-offsite benar; policy memadai
- ☐ File di folder NAS mikrotik/ terupdate hari ini
- ☐ Salinan cloud/offline ada dan relatif baru (3-2-1 terpenuhi)
- ☐ Izin akses folder backup dibatasi; password NAS kuat; FTP tidak terbuka ke internet
- ☐ Tanggal tes restore terakhir tercatat; jika belum pernah, jadwalkan drill
- ☐ Dokumentasi sesuai kondisi nyata: IP plan, interface, SSID, port VPN, DNS provider, schedule, link dashboard, change log
- ☐ Kredensial hanya di password manager, tidak di dokumen biasa

# 9. Tes eksternal / sekilas keamanan

Dari jaringan seluler (di luar rumah):

- ☐ Port scan ringan ke IP/DDNS publik untuk TCP 8291, 22, 80, 443 → semua tertutup/timeout
- ☐ Ping publik boleh jalan (ICMP diizinkan) — catat jika ingin dibatasi
- ☐ http://IP_PUBLIK tidak menampilkan WebFig/login MikroTik
- ☐ Login WireGuard berhasil, tapi tanpa VPN tidak ada akses apa pun

Di router:

- ☐ Review /log print 24 jam terakhir: tidak ada anomali
- ☐ Tidak ada user/peer/queue/rule test yang tertinggal
- ☐ Password admin, WiFi, NAS, bot token, VPN keys tersimpan aman

# 10. Rapikan, backup akhir, laporan

Hapus objek uji yang tidak dipakai (misal Netwatch TES-ALERT), lalu backup:
/system backup save name=audit-ok
/export file=audit-ok
Copy ke NAS dan perbarui dokumentasi/change log.

/system backup save name=audit-ok
/export file=audit-ok
Copy ke NAS dan perbarui dokumentasi/change log.

# Template laporan audit

| Area	| Status	| Catatan / Tindakan |
| :--- | :--- | :--- |
| RouterOS & firmware |	✅/❌	|
| Interface, IP, DHCP, route | |	 	 
| Firewall & urutan rule | |	 	 
| Layanan & akun admin | |	 	 
| Isolasi tamu | |	 	 
| WireGuard VPN	| | 	 
| QoS | |	 
| DNS filter | |	 	 
| Monitoring & alert | |	 	 
| Backup & restore | |	 	 
| Dokumentasi	| | 	 
| Tes eksternal | |

# Prioritas perbaikan jika ada FAIL:

1. 🔴 Kritikal: layanan manajemen terbuka ke WAN, tamu bisa akses LAN, urutan firewall salah, backup gagal.
2. 🟠 Penting: DNS filter bisa di-bypass, QoS tidak bekerja, VPN tidak stabil.
3. 🟡 Minor: dokumentasi belum update, alert berisik/flapping, tuning angka QoS.
   
# Setelah audit

Jika semua PASS, jaringan sudah siap operasi normal. Jangan menambah fitur tanpa kebutuhan nyata. Lakukan rutinitas di dokumentasi (cek backup mingguan, review bulanan, uji restore 3–6 bulan, update RouterOS setelah backup).

Kalau ada temuan FAIL, kirim output perintah yang gagal atau gejalanya — saya bantu diagnosis dan perbaiki sampai lolos. Setelah audit bersih, tersisa hanya fitur opsional sesuai kebutuhan: port forwarding aman, VLAN IoT, hotspot, CAPsMAN, atau failover 2 ISP.
