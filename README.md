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
