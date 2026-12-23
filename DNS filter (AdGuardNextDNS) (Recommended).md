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
