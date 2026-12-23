# Monitoring & alert (Recommended)

### Oke, kita pasang Monitoring & alert dengan:

- Netwatch memantau WAN dan perangkat LAN penting.
- Telegram bot mengirim notifikasi saat up/down.
- Logging tetap rapi (plus opsi remote syslog).
- Opsional: pemantau eksternal untuk kasus router mati.
  
### Tidak perlu membuka port baru di WAN.

# 1. Siapkan Telegram bot

1. Di Telegram, chat @BotFather → /newbot → ikuti langkahnya.
2. Simpan token bot, contoh 123456789:AAExampleToken.
3. Masukkan bot ke grup keluarga/team (disarankan grup), lalu kirim /start di grup.
4. Ambil Chat ID:
- Untuk chat pribadi: kirim pesan ke bot, lalu buka di browser:
https://api.telegram.org/bot<TOKEN>/getUpdates
- Untuk grup: tambahkan bot ke grup, kirim /start, buka URL yang sama, cari "chat":{"id": -100...}.
5. Simpan CHAT_ID (bisa negatif untuk grup).
  
Aktifkan Safe Mode lalu backup:

/system backup save name=sebelum-monitoring
/export file=sebelum-monitoring

Cek dasar:

/ping api.telegram.org
/system clock print

# 2. Tes kirim pesan dari router

Ganti <TOKEN> dan <CHAT_ID> dulu:

/tool fetch url="https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>&text=Test%20MikroTik%20monitoring%20OK" keep-result=no check-certificate=no
Jika pesan masuk ke Telegram, lanjut. Jika gagal, cek:

- Token/chat ID salah
- Tidak ada DNS/internet
- Jam router belum benar (NTP)
- Coba lihat pesan error di terminal
  
check-certificate=no dipakai agar tidak repot sertifikat CA. Token bot bersifat rahasia — jangan dibagikan di screenshot/export publik.

# 3. Pasang Netwatch untuk WAN

Satu perintah panjang berikut membuat Netwatch ke 8.8.8.8 dengan notifikasi Telegram saat putus dan pulih. Ganti <TOKEN> dan <CHAT_ID>.
/tool netwatch add host=8.8.8.8 interval=30s timeout=1s comment="WAN-Internet" up-script="/tool fetch url=\"https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>&text=Internet%20UP%20kembali\" keep-result=no check-certificate=no" down-script="/tool fetch url=\"https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>&text=Internet%20DOWN%20terputus\" keep-result=no check-certificate=no"

Alternatif lewat Winbox: Tools → Netwatch → +:

- Host: 8.8.8.8
- Interval: 30s, Timeout: 1s
- Comment: WAN-Internet
- Up Script / Down Script: paste perintah /tool fetch ... tanpa tanda kutip terluar escaping.
  
Cek:

/tool netwatch print

# 4. Tambah pemantauan perangkat LAN penting

Contoh untuk NAS 192.168.88.20 — ganti IP, nama, dan teks pesan sesuai perangkat Anda:

/tool netwatch add host=192.168.88.20 interval=1m timeout=1s comment="NAS" up-script="/tool fetch url=\"https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>&text=NAS%20UP%20kembali\" keep-result=no check-certificate=no" down-script="/tool fetch url=\"https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>&text=NAS%20DOWN%20tidak%20merespons\" keep-result=no check-certificate=no"

Ide perangkat yang dipantau:

- NAS/server
- NVR CCTV
- Access point / switch penting
- Printer tidak wajib
  
Untuk cek layanan tertentu (bukan sekadar ping), di Winbox Netwatch pilih Type: tcp-conn dan isi Port (misal 443 atau 8291 untuk NAS/router).

Jangan memantau terlalu banyak perangkat dengan interval terlalu rapat; Telegram bisa dibanjiri alert.

# 5. Uji end-to-end

1. Matikan koneksi WAN selama ±1 menit (cabut kabel modem/ONT atau restart modem, lakukan saat sepi).
2. Tunggu >30 detik + timeout → Telegram harus menerima Internet DOWN terputus.
3. Sambungkan kembali → Telegram menerima Internet UP kembali.
4. Cek log router:
   
/log print

5. Matikan perangkat LAN yang dipantau (misal NAS) → alert LAN DOWN harus masuk; nyalakan → UP.
   
Jika alert tidak masuk:

/tool netwatch print
/tool fetch url="https://api.telegram.org/bot<TOKEN>/getMe" keep-result=no check-certificate=no

Pastikan token benar dan tidak ada salah ketik saat mengedit script Netwatch.

# 6. Logging

Log default ada di memory (/log print) dan hilang saat reboot. Jika punya NAS/server syslog (192.168.88.20), tambahkan remote syslog:

/system logging action add name=remote-syslog target=remote remote=192.168.88.20 remote-port=514 syslog-facility=local0

/system logging add topics=error action=remote-syslog
/system logging add topics=warning action=remote-syslog
/system logging add topics=system,info action=remote-syslog

Aktifkan Syslog Server di NAS/server tujuan (UDP 514). Jika tidak punya server syslog, /log print sudah cukup untuk troubleshooting harian.

# 7. Pengaman lapisan kedua: monitoring eksternal (opsional)

Router tidak bisa mengirim alert saat router itu sendiri mati, reboot, atau listrik padam. Karena itu gunakan layanan eksternal gratis seperti UptimeRobot / Healthchecks.io:

- Buat monitor ICMP ping ke DDNS/IP publik router (xxxx.sn.mynetname.net or nama DDNS lain) tiap 5 menit.
- Atau monitor TCP port 13231? WireGuard UDP tidak bisa dicek TCP; lebih baik monitor port yang memang terbuka atau pakai heartbeat dari router via script /tool fetch tiap 5 menit ke URL healthchecks.io (opsional nanti).
- Saat ini firewall Anda masih mengizinkan ping dari WAN (rule accept protocol=icmp), jadi monitor ICMP bisa dibuat. Jika nanti ingin membatasi ICMP, izinkan hanya IP monitor.

Ini melengkapi Netwatch untuk mendeteksi "router mati".

# 8. Simpan hasil & rapikan

/system backup save name=monitoring-ok
/export file=monitoring-ok

Matikan Safe Mode. Simpan file backup di tempat aman karena berisi token bot dan konfigurasi Netwatch.

Tips:

- Jika token bot bocor: chat @BotFather → /revoke → ganti token di semua script Netwatch.
- Gunakan grup khusus alerts agar notifikasi tidak tercampur chat pribadi.
- Hapus monitor yang tidak perlu:
  
/tool netwatch remove [find comment="NAS"]

# Troubleshooting cepat

| **Gejala** | **Solusi** |
| :--- | :--- |
| Test Telegram gagal | Cek token/chat ID, /ping api.telegram.org, jam/NTP, coba check-certificate=no |
| Alert WAN tidak masuk saat kabel dicabut | Interval 30s + timeout 1s; tunggu cukup lama; cek script down-script tidak salah kutip |
| Alert masuk tapi status terbalik | Cek up-script vs down-script; up = pulih, down = putus |
| Alert LAN masuk sendiri saat sepi | Perangkat sleep/hemat daya atau mati sesaat; perbesar interval atau pakai tcp-conn ke port layanan |
| Router reboot, tidak ada alert | rt	Wajar — untuk kasus ini pakai monitoring eksternal (langkah 7) |
| Log hilang setelah reboot | Tambahkan remote syslog (langkah 6) |

Setelah monitoring jalan, langkah berikutnya yang cocok: DNS filter (AdGuard/NextDNS) untuk blokir iklan/malware, atau backup offsite + dokumentasi. Mau lanjut yang mana?
