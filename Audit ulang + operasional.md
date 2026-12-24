# Audit ulang + operasional

Oke, kita lakukan audit ulang pasca-IoT lalu masuk operasional rutin. Ini cukup dilakukan sekali setelah perubahan — tidak perlu mengulang audit penuh setiap bulan.
Tandai ✅ PASS / ❌ FAIL.

# 1. Audit dasar segmen IoT
   
/interface bridge print
/interface bridge port print
/interface list member print
/ip address print
/ip dhcp-server print
/ip dhcp-server network print
/ip dhcp-server lease print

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
