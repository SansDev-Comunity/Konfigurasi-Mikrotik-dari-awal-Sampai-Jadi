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

# 2. Reset konfigurasi

### Lewat Winbox:

System > Reset Configuration → centang No Defaults dan Skip Backup → Reset.
Lewat CLI:
/system reset-configuration no-defaults=yes skip-backup=yes

⚠️ Setelah reset tanpa default config, IP 192.168.88.1 hilang.
Cara masuk lagi:
- Buka Winbox → tab Neighbors → klik MAC address perangkat, atau
- Gunakan kabel console/serial.
Kalau masih pemula, bisa juga reset dengan konfigurasi default saja (/system reset-configuration), lalu lanjut menyesuaikan.

# 3. Login dan ganti password

### Klik perangkat di Winbox → login → buka New Terminal, lalu:

/user set admin password="PasswordKuatAnda"
/system identity set name="RB-HOME"
Cek nama interface:
/interface print
Pastikan nama interface sesuai perangkat, misalnya ether1, ether2, wlan1 atau wifi1.

# 4. Buat bridge LAN

### Ini menggabungkan port LAN dan WiFi ke satu jaringan. <br>
/interface bridge add name=bridge-lan protocol-mode=none

/interface bridge port add bridge=bridge-lan interface=ether2
/interface bridge port add bridge=bridge-lan interface=ether3
/interface bridge port add bridge=bridge-lan interface=ether4
/interface bridge port add bridge=bridge-lan interface=ether5
Sesuaikan jumlah port dengan perangkat Anda. Kalau interface tidak ada, perintah akan error — itu normal, lanjutkan yang tersedia.
Beri IP gateway LAN:
/ip address add address=192.168.88.1/24 interface=bridge-lan
