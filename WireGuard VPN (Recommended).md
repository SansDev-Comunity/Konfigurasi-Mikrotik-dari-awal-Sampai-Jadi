# WireGuard VPN (Recommended).
## Buat akses remote aman ke LAN/router/NAS dari HP/laptop tanpa membuka Winbox ke publik.

Oke, kita lanjut ke WireGuard VPN. Tujuannya: Anda bisa mengakses router dan perangkat LAN dari luar dengan aman, tanpa membuka Winbox/SSH ke internet.
Desain:

- Interface WireGuard: wg0, port UDP 13231
- Subnet VPN: 10.10.10.0/24
- Router: 10.10.10.1, klien pertama: 10.10.10.2
- Split tunnel (hanya akses LAN) atau full tunnel (semua internet lewat rumah)
- Winbox/SSH tetap tertutup dari WAN; hanya UDP WireGuard yang terbuka
  
# 1. Cek prasyarat
   
/system resource print
/ip address print
/interface pppoe-client print
/ip firewall nat print

Pastikan:

- RouterOS v7 (WireGuard sudah bawaan)
- WAN Anda PPPoE/DHCP/static, dan interface WAN sudah masuk ke interface list WAN (misalnya ether1 atau pppoe-out1)
- Firewall Anda sudah memakai interface list LAN, GUEST, WAN
  
### Aktifkan Safe Mode lalu backup:

/system backup save name=sebelum-wireguard
/export file=sebelum-wireguard

# 2. Buat interface WireGuard
   
/interface wireguard add name=wg0 listen-port=13231 mtu=1420
/interface wireguard print detail <br>

RouterOS otomatis membuat pasangan key. Catat Public Key router — lihat di Winbox Interfaces → WireGuard → double-click wg0, atau output terminal di atas.
Jangan bagikan Private Key router. Public Key itulah yang nanti dimasukkan ke aplikasi klien.
Beri IP VPN: <br>

/ip address add address=10.10.10.1/24 interface=wg0 <br>

Masukkan wg0 ke list LAN (karena VPN ini tepercaya):

/interface list member add list=LAN interface=wg0 <br>
/interface list member print <br>

Karena sebelumnya Winbox/SSH dibatasi, tambahkan subnet VPN ke alamat yang diizinkan:

/ip service set winbox address=192.168.88.0/24,10.10.10.0/24 <br>
/ip service set ssh address=192.168.88.0/24,10.10.10.0/24 <br>

Sesuaikan 192.168.88.0/24 dengan alamat yang sudah Anda pakai. Jangan tambahkan subnet tamu 192.168.89.0/24 ke Winbox/SSH.

# 3. Atur firewall
   
a. Buka port WireGuard di WAN
/ip firewall filter add chain=input action=accept protocol=udp dst-port=13231 in-interface-list=WAN comment="WireGuard UDP"
Penting: aturan ini harus berada di atas rule Drop dari WAN / drop in-interface-list=WAN. Caranya di Winbox: IP → Firewall → Filter Rules, lalu drag rule WireGuard UDP ke atas rule drop WAN. Cek:
/ip firewall filter print

b. Izinkan VPN mengakses LAN

/ip firewall filter add chain=forward action=accept in-interface=wg0 out-interface=bridge-lan comment="VPN ke LAN"
Pindahkan rule ini agar berada sebelum rule Drop sisanya. Cek urutannya.
Catatan:
- Akses internet VPN tidak perlu NAT baru — rule masquerade out-interface WAN yang lama sudah berlaku untuk subnet 10.10.10.0/24.
- Akses internet dari VPN juga sudah diizinkan oleh rule LAN ke WAN karena wg0 sudah masuk list LAN.
- Kalau firewall Anda masih memakai in-interface=bridge-lan (bukan in-interface-list=LAN), sesuaikan rule input LAN dan forward LAN→WAN agar memakai in-interface-list=LAN.
Cek ulang:
/ip firewall filter print
/ip firewall nat print

# 4. Siapkan endpoint publik / DDNS

Kalau IP publik Anda statis, pakai IP publik itu langsung.
Kalau dinamis, aktifkan kembali IP Cloud MikroTik:
/ip cloud set ddns-enabled=yes update-time=yes
/ip cloud print
Catat dns-name (contoh xxxxx.sn.mynetname.net). Endpoint VPN = <dns-name>:13231.
Cek double NAT / CGNAT:
Bandingkan public-address di /ip cloud print dengan IP yang ada di /ip address print / PPPoE.
- Jika sama → aman, langsung bisa.
- Jika berbeda dan IP WAN router privat (192.168.x.x, 10.x.x.x): modem ISP dalam mode router. Solusi: jadikan modem bridge, atau buka/forward UDP 13231 di modem ke IP WAN MikroTik.
- Jika IP WAN 100.64.x.x dan publik berbeda → kemungkinan CGNAT. WireGuard direct tidak bisa masuk. Opsi: minta IP publik ke ISP, atau gunakan alternatif seperti Back To Home VPN (RouterOS baru) / Tailscale / ZeroTier.
  
# 5. Buat peer untuk perangkat klien

Install WireGuard di HP/laptop. Buat tunnel baru → pilih Create from scratch / Add empty tunnel (jangan import). Aplikasi akan membuat key pair otomatis.
1. Nama: hp-android (atau laptop)
2. Copy Public key milik klien.
3. Di router, tambahkan peer:
/interface wireguard peers add interface=wg0 public-key="PUBLIC_KEY_KLIEN" allowed-address=10.10.10.2/32 comment="hp-android"
Untuk perangkat kedua, gunakan key berbeda dan IP berbeda:
/interface wireguard peers add interface=wg0 public-key="PUBLIC_KEY_KLIEN_2" allowed-address=10.10.10.3/32 comment="laptop"
/interface wireguard peers print
Alternatif lewat Winbox: Interfaces → WireGuard → Peers → +, isi Interface wg0, Public Key klien, Allowed Address 10.10.10.2/32.

# 6. Isi konfigurasi di aplikasi WireGuard
   
Di aplikasi klien, isi:

| **Field** | **Nilai** | 
| :--- | :--- |
| Address |	10.10.10.2/32 (sesuai IP di peer) |
| Listen port |	kosongkan |
| MTU	| 1420 (kalau bermasalah coba 1380) |
| DNS |	192.168.88.1 |
| Endpoint |	dns-name-anda.sn.mynetname.net:13231 atau IP_PUBLIK:13231 |
| Persistent keepalive |	25 |
| Allowed IPs |	Split tunnel: 192.168.88.0/24, 10.10.10.0/24 <br> Full tunnel: 0.0.0.0/0 |

Keterangan:
- Split tunnel → hanya akses LAN/router/NAS yang lewat VPN; internet HP tetap pakai data seluler. Cocok untuk akses perangkat rumah.
- Full tunnel → semua internet lewat koneksi rumah. Pastikan router memang ingin dijadikan jalur internet.
- Isi Public Key router di field peer pada aplikasi klien.
- Jika IPv6 di router dinonaktifkan, jangan masukkan ::/0 di Allowed IPs full tunnel.
Simpan lalu aktifkan tunnel.

# 7. Uji koneksi
   
Sambungkan klien lewat data seluler (matikan WiFi rumah), lalu nyalakan WireGuard. <br>

Dari router: <br>

/interface wireguard peers print <br> 
/interface wireguard peers print detail <br>
/ping 10.10.10.2 <br>

Dari klien:

ping 10.10.10.1 <br>
ping 192.168.88.1 <br>

Lalu:

- Buka Winbox ke 192.168.88.1 dari laptop klien → harus bisa masuk. <br>
- Akses NAS/printer/CCTV LAN → harus bisa. <br>
- Browsing internet tetap jalan. <br>
- Jika full tunnel, cek IP publik Anda di browser → harus IP rumah/ISP Anda. <br>
  
Cek juga dari jaringan utama: 

- SSID tamu HomeGuest tetap tidak bisa mengakses LAN dan Winbox. <br>
- Winbox/SSH dari internet langsung tetap gagal/timeout. <br>
  
# 8. Backup dan keamanan
   
/system backup save name=wireguard-ok <br>
/export file=wireguard-ok <br>

Lalu matikan Safe Mode.
Tips keamanan:

- Satu key pair per perangkat; jangan berbagi key antar perangkat. <br>
- Cabut akses perangkat dengan menghapus peer-nya: <br>
  
/interface wireguard peers remove [find comment="hp-android"] <br>

- Nonaktifkan sementara: <br>
  
/interface wireguard peers disable [find comment="hp-android"] <br>

- Jangan buka Winbox/SSH/HTTP ke WAN; cukup UDP 13231. <br>
- Backup berisi private key WireGuard — simpan file backup di tempat aman. <br>

# 9. Troubleshooting

| **Gejala** | **Penyebab & Solusi** | 
| :--- | :--- |
| Handshake tidak pernah terjadi | Cek Endpoint (IP/DDNS + port), pastikan rule WireGuard UDP di atas drop WAN, cek modem/double NAT, cocokkan Public Key router di klien dan Public Key klien di peer router |
| Handshake jalan tapi tidak bisa ping 10.10.10.1 | Cek Address klien 10.10.10.2/32, Allowed IPs klien memuat 10.10.10.0/24, Allowed Address di peer router 10.10.10.2/32 |
| Bisa ping router tapi tidak bisa akses perangkat LAN | Pastikan rule VPN ke LAN berada sebelum Drop sisanya; Allowed IPs klien memuat 192.168.88.0/24 |
| Ping 192.168.88.1 jalan, tapi Winbox gagal | /ip service print — tambahkan 10.10.10.0/24 ke address Winbox dan SSH |
| Bisa akses LAN tapi internet full tunnel tidak jalan | Allowed IPs klien 0.0.0.0/0, DNS 192.168.88.1, wg0 harus masuk list LAN, cek urutan rule LAN ke WAN dan NAT masquerade |
| Internet lambat/website tertentu macet | Coba MTU klien 1380 (atau /interface wireguard set wg0 mtu=1380) |
| HP tetap pakai data seluler saat split tunnel | Normal untuk split tunnel; itu hanya merutekan subnet LAN lewat VPN |
| IP publik berubah-ubah dan koneksi putus | Pastikan /ip cloud print menunjukkan ddns-enabled: yes dan update-time: yes; lebih baik pakai hostname DDNS di Endpoint |

### Kalau WireGuard sudah berhasil, langkah berikutnya yang cocok adalah QoS / batas bandwidth tamu atau Monitoring & alert. Mau lanjut yang mana?
