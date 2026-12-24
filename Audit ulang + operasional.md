# Audit ulang + operasional

Oke, kita lakukan audit ulang pasca-IoT lalu masuk operasional rutin. Ini cukup dilakukan sekali setelah perubahan — tidak perlu mengulang audit penuh setiap bulan.
Tandai ✅ PASS / ❌ FAIL.

# 1. Audit dasar segmen IoT
   
/interface bridge print <br>
/interface bridge port print <br>
/interface list member print <br>
/ip address print <br>
/ip dhcp-server print <br>
/ip dhcp-server network print <br>
/ip dhcp-server lease print <br>

Checklist:

- ☐ bridge-iot hanya berisi wlan-iot/wifi-iot (+ ether5 jika dipakai)
- ☐ bridge-iot tidak ada di list LAN atau GUEST
- ☐ list IOT hanya berisi bridge-iot
- ☐ bridge-lan tidak berubah: ether2-5 + WiFi utama; wg0 tidak jadi bridge port
- ☐ IP: 192.168.90.1/24 di bridge-iot; tidak bentrok dengan subnet lain
- ☐ DHCP dhcp-iot aktif, network .90.0/24 gateway .90.1, DNS .90.1
- ☐ Perangkat IoT mendapat lease 192.168.90.x

# 2. Audit firewall & NAT setelah penambahan IoT
   
/ip firewall filter print stats
/ip firewall nat print stats

Chain input — pastikan urutannya:

- ☐ established/related → ICMP → LAN accept
- ☐ DHCP/DNS GUEST → drop GUEST
- ☐ DHCP/DNS IOT → drop IOT
- ☐ WireGuard UDP accept → drop WAN
  
Chain forward — urutannya:

- ☐ established/related → drop invalid
- ☐ drop GUEST→LAN → drop IOT→LAN
- ☐ VPN→LAN accept
- ☐ drop DoT (LAN/GUEST/IOT) sebelum accept
- ☐ LAN→WAN → GUEST→WAN → IOT→WAN → LAN→IoT
- ☐ drop semua (paling bawah)
- ☐ Rule baru IoT di atas rule Drop sisanya
- ☐ Tidak ada rule IoT yang tidak sengaja mengizinkan IoT→LAN
  
NAT:

- ☐ masquerade out-interface WAN masih ada dan counter naik
- ☐ Redirect DNS IoT UDP/TCP ada dan counter naik
- ☐ Tidak ada dst-nat/port-forward tak dikenal

Layanan & akun (regresi):

- ☐ /ip service print: Winbox/SSH tetap hanya 192.168.88.0/24,10.10.10.0/24 — tanpa subnet IoT
- ☐ admin bawaan masih disabled; FastTrack kosong
- ☐ /tool bandwidth-server disabled; IP Cloud/DDNS sesuai kondisi

# 3. Uji matriks isolasi

Gunakan perangkat nyata di tiap segmen.

| Dari → Ke	| Harusnya |
| :--- | :--- |
| IoT → internet | ✅ boleh |
| IoT → NAS/LAN 192.168.88.x |	❌ gagal |
| IoT → tamu 192.168.89.x |	❌ gagal |
| IoT → Winbox router 192.168.88.1 / 192.168.90.1 |	❌ gagal |
| LAN → IoT 192.168.90.x (HTTP/app) |	✅ boleh |
| Tamu → IoT 192.168.90.x	| ❌ gagal |
| VPN → IoT 192.168.90.x	| ✅ boleh (karena LAN list mencakup wg0) |
| Tamu → LAN/Winbox	| ❌ gagal (regresi) |
| LAN → internet	| ✅ boleh (regresi) |

Tes konfigurasi DNS IoT:
- ☐ Set DNS manual 8.8.8.8 di perangkat IoT → doubleclick.net tetap diblokir (redirect DNS IoT + DNS filter)
- ☐ Perangkat IoT tetap bisa resolve google.com dan layanan cloud

Dari router:

/ip firewall filter print stats
/ip firewall nat print stats
/ip dhcp-server lease print

- ☐ Counter Blokir IoT ke LAN, IoT ke internet, LAN ke IoT, dan redirect DNS IoT bergerak saat diuji
  
# 4. Audit QoS & VPN (regresi)
   
/queue simple print
/queue simple print stats
/ip firewall filter print where action=fasttrack-connection
/interface wireguard peers print detail

- ☐ Tidak ada FastTrack aktif
- ☐ Urutan antrean tetap: kerja → hiburan → lan-utama → guest-limit (dan iot-limit jika dibuat)
- ☐ Speedtest LAN & tamu sesuai batas sebelumnya; laptop kerja tetap prioritas
- ☐ Jika iot-limit dibuat: counter naik saat IoT dipakai; jika tidak dibuat: catat bahwa IoT belum dibatasi (itu pilihan)
- ☐ WireGuard masih handshake dari data seluler; akses LAN tetap normal; akses IoT lewat VPN berhasil

# 5. Audit monitoring, backup, dokumentasi

/tool netwatch print
/file print detail
/system scheduler print
/log print

- ☐ Semua Netwatch up; tidak ada alert palsu beruntun
- ☐ Bot Telegram masih merespons (tes /tool fetch ... sendMessage ...)
- ☐ Scheduler backup 03:00 & upload 03:15 tetap aktif
- ☐ Jalankan backup manual sekarang:
  
/system script run backup-lengkap
/system script run upload-offsite

- ☐ File backup-harian.backup dan config-harian.rsc baru & terunggah ke NAS
- ☐ /log print: tidak ada error script/FTP/login
- ☐ Dokumentasi diperbarui: SSID HomeIoT, subnet 192.168.90.0/24, interface bridge-iot/wlan-iot/wifi-iot, aturan IoT, keputusan
  iot-limit  
- ☐ Change log ditambah entri: “Tambah segmentasi IoT + audit ulang PASS”
  
# 6. Backup final
   
/system backup save name=iot-final
/export file=iot-final

Salin ke NAS/cloud, matikan Safe Mode.

# 7. Jika ada temuan FAIL

Prioritas perbaikan:

1. 🔴 Kritikal: IoT masih bisa akses LAN/NAS, tamu bisa akses IoT, LAN utama jadi terganggu, backup gagal.
2. 🟠 Penting: DNS filter IoT bisa di-bypass, QoS tidak sesuai, WireGuard putus.
3. 🟡 Minor: dokumentasi belum update, iot-limit belum dipasang, client isolation belum aktif.

Perbaiki → ulangi bagian yang gagal → backup lagi.

# 8. Kembali ke operasional rutin
   
Setelah semua PASS, tidak ada lagi yang perlu dikonfigurasi. Jalankan jadwal rutin yang sudah ada:

| Waktu |	Kegiatan |
| :--- | :--- |
| Harian otomatis |	Backup 03:00, upload 03:15 |
| Mingguan |	Cek file backup di NAS, alert Telegram, sekilas /log print |
| Bulanan |	Cek kesehatan router, lease DHCP (IoT/tamu/LAN), update RouterOS setelah backup |
| 3–6 bulan |	Uji restore, review firewall/NAT/queue, perbarui dokumentasi |

Perintah cek mingguan:

/file print <br>
/system scheduler print <br>
/system resource print <br>
/log print <br>
/tool netwatch print <br>

Selesai — setelah audit ulang ini PASS, jaringan Anda punya 4 segmen terkelola (LAN, tamu, IoT, VPN), semua backup & monitoring berjalan, dan Anda bisa berhenti mengonfigurasi. Kalau nanti butuh fitur opsional lain atau ada temuan FAIL, tinggal lanjut ke sini.
