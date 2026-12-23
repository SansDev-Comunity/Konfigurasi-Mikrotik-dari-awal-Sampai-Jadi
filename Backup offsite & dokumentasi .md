# Backup offsite & dokumentasi 

## Upload backup harian ke NAS/cloud, uji restore, dan buat dokumentasi jaringan.

Oke, kita selesaikan bagian Backup offsite + dokumentasi operasional. Prinsipnya: backup 3-2-1 — 3 salinan, 2 media berbeda, 1 di luar lokasi.

Pola yang kita pakai:

1. Router buat backup harian otomatis (binary .backup + export .rsc).
2. Router upload hasil backup ke NAS/FTP server di LAN.
3. NAS sinkron ke cloud / media eksternal (offsite).
4. Ada prosedur restore yang jelas dan pernah diuji.

# 1. Cek kondisi backup sekarang

Aktifkan Safe Mode:

/system backup save name=sebelum-offsite
/export file=sebelum-offsite

/file print
/system scheduler print
/system script print

# 2. Buat script backup lokal lengkap

Script ini membuat dua file sekaligus:

- backup-harian.backup → backup biner lengkap (untuk restore cepat)
- config-harian.rsc → export konfigurasi teks (untuk migrasi/edit)
  
/system script add name=backup-lengkap policy=read,write,policy,test,sensitive source="/system backup save name=backup-harian; /export file=config-harian"

Hapus scheduler lama backup-harian jika sudah ada (cek hasil /system scheduler print):

/system scheduler remove [find name="backup-harian"]

Tes manual:

/system script run backup-lengkap
/file print

Pastikan kedua file muncul dan ukurannya tidak 0.

Buat jadwal harian jam 03:00:

/system scheduler add name=backup-harian start-time=03:00:00 interval=1d on-event="/system script run backup-lengkap" policy=read,write,policy,test,sensitive comment="Backup lokal harian"

# 3. Siapkan upload offsite ke NAS

Asumsi NAS/server FTP ada di 192.168.88.20 (sesuaikan IP Anda).
Di NAS:

1. Aktifkan layanan FTP.
2. Buat folder backup/mikrotik — upload FTP tidak membuat folder otomatis, jadi buat dulu.
3. Buat user khusus mikrotik-backup dengan akses hanya ke folder tersebut.
4. Batasi akses FTP hanya dari IP router 192.168.88.1.
5. Gunakan password kuat tanpa spasi/tanda kutip/titik koma (agar aman ditulis di script).

Tes upload manual dari router:

/tool fetch upload=yes mode=ftp address=192.168.88.20 port=21 src-path=backup-harian.backup dst-path=mikrotik/backup-harian.backup user=mikrotik-backup password="PASSWORD_NAS" keep-result=no

Cek folder di NAS — file harus muncul. Jika gagal: pastikan folder mikrotik sudah ada, user/password benar, FTP tidak diblokir, dan NAS mengizinkan koneksi dari 192.168.88.1.

Buat script upload:

/system script add name=upload-offsite policy=read,write,policy,test,sensitive source="/tool fetch upload=yes mode=ftp address=192.168.88.20 port=21 src-path=backup-harian.backup dst-path=mikrotik/backup-harian.backup user=mikrotik-backup password=PASSWORD_NAS keep-result=no; /tool fetch upload=yes mode=ftp address=192.168.88.20 port=21 src-path=config-harian.rsc dst-path=mikrotik/config-harian.rsc user=mikrotik-backup password=PASSWORD_NAS keep-result=no"
Jadwalkan jam 03:15 (setelah backup selesai):
/system scheduler add name=backup-offsite start-time=03:15:00 interval=1d on-event="/system script run upload-offsite" policy=read,write,policy,test,sensitive comment="Upload backup ke NAS"

Tes manual:

/system script run upload-offsite
/log print

Cek file di NAS muncul/terupdate.

⚠️ FTP tidak terenkripsi. Karena itu hanya untuk jaringan internal yang aman. Jangan buka FTP ke internet. Jika NAS berada di luar lokasi, lewatkan lewat VPN atau gunakan metode tarik dari NAS/PC (SCP/SFTP) + sinkron cloud.

# 4. Bila tidak punya NAS

Pilih salah satu:

### A. PC/Raspberry Pi/Linux sebagai penarik backup:
- Aktifkan SSH/SFTP di router dan siapkan user khusus.
- Cron di PC/NAS mengambil file dari router lalu sinkron ke cloud dengan rclone, misalnya:
scp admin@192.168.88.1:backup-harian.backup /srv/backup/router/
rclone copy /srv/backup/router/ cloud:backup-router
- Ini lebih aman untuk tujuan internet karena data diambil dari dalam, bukan router upload ke luar.
### B. NAS sinkron ke cloud:
- Gunakan fitur Cloud Sync/Snapshot pada NAS (Synology, QNAP, TrueNAS) untuk menyalin folder backup/mikrotik ke cloud.
- Aktifkan versioning/snapshot agar punya beberapa versi harian — karena nama file router ditimpa tiap hari.
### C. Manual berkala:
- Copy backup-harian.backup dan config-harian.rsc lewat Winbox → Files, atau dari NAS, ke flashdisk/cloud bulanan.
Apa pun pilihannya: folder backup di NAS/cloud harus dibatasi aksesnya karena berisi kredensial VPN, token bot, PSK WiFi, dan password router.

# 5. Prosedur restore (wajib dipahami)

### A. Restore backup biner di router yang sama

1. Upload file backup-harian.backup ke router lewat Winbox → Files (drag & drop).
2. Winbox: System → Backup → Restore → pilih file → Restore.
3. Router reboot; koneksi putus sementara; login lagi dengan kredensial pada saat backup dibuat.

Atau via CLI:

/system backup load name=backup-harian.backup

Catatan:

- Cocok untuk router yang sama (model/arsitektur dan RouterOS yang sama/kompatibel).
- Jangan pakai backup biner dari router lama untuk router model berbeda.
- Backup biner berisi data sensitif — simpan aman.
  
### B. Restore konfigurasi teks ke router pengganti

1. Siapkan router pengganti dengan RouterOS versi setara/lebih baru.
2. Reset konfigurasi (bisa ke default atau kosong) — pastikan Anda paham cara masuk lagi.
3. Upload config-harian.rsc ke router.
4. Import:

/import file-name=config-harian.rsc

5. Periksa ulang interface, IP, DHCP, WiFi, firewall, NAT, Queue, WireGuard, Netwatch, DNS.
6. Kredensial dan key yang disembunyikan di export default perlu diisi ulang:
- Password admin
- PSK WiFi
- Private key WireGuard & peer
- Password PPPoE
- Token bot Telegram
- Password user NAS/FTP
  
Untuk keperluan migrasi yang lengkap, simpan juga export berisi rahasia di tempat terenkripsi (jangan di router/cloud publik):
/export show-sensitive file=config-lengkap
Amankan file ini di password manager/arsip terenkripsi; setelah itu hapus dari router.

# 6. Uji restore (drill)

Jangan menunggu darurat untuk mencoba restore.

Cara paling aman:

1. Siapkan router cadangan model sama, atau RouterOS CHR di VM untuk uji import .rsc.
2. Restore backup ke perangkat uji.
3. Cek: ping gateway, internet, WiFi, DHCP, login admin, VPN, DNS filter, QoS.
4. Catat tanggal dan hasil uji restore.
   
Uji di router produksi (opsional, saat sepi):

- Pastikan backup baru saja dibuat dan Anda punya akses fisik/reset button.
- Lakukan restore backup fresh saat jaringan sepi, tunggu reboot, cek koneksi.
- Jika gagal, restore backup known-good sebelumnya atau reset lalu konfigurasi dari export.
- Lakukan paling sering 3–6 bulan sekali atau setelah perubahan besar.

# 7. Dokumentasi jaringan

Simpan dokumentasi di password manager/notes yang di-backup. Jangan tulis password di dokumen biasa.

Template inventaris

| Kategori |	Isi yang dicatat |
| :--- | :--- |
| Identitas |	Nama jaringan, alamat/lokasi, nama pemilik |
| Perangkat	 | Model MikroTik, serial, RouterOS versi, status garansi |
| WAN/ISP |	Nama ISP, jenis koneksi (PPPoE/DHCP/static), paket speed, kontak support, kredensial di password manager |
| Modem/ONT |	Merek/model, mode (bridge/route), IP admin, kredensial di password manager |
| Alamat IP |	LAN 192.168.88.0/24 gw .1, Guest 192.168.89.0/24 gw .1, VPN 10.10.10.0/24 gw .1 |
| Interface |	ether1 WAN, ether2-5 LAN, bridge-lan, bridge-guest, wg0 |
| WiFi |	SSID utama, SSID tamu, band, keamanan; password di password manager |
| Perangkat statis |	NAS, NVR, AP, printer, laptop kerja — nama, MAC, IP |
| Layanan |	Winbox/SSH (LAN hanya/VPN), WireGuard UDP 13231, DNS filter upstream |
| Keamanan |	Ringkasan aturan firewall/NAT, daftar admin, lokasi backup | 
| Backup |	Jadwal, lokasi lokal/NAS/cloud, tanggal tes restore terakhir |
| Maintenance |	Tanggal update RouterOS terakhir, perubahan terakhir + cara rollback |

# Diagram sederhana


```Internet/ISP
    │
[Modem/ONT] ── ether1 (WAN) ── MikroTik ── bridge-lan (ether2-5 + WiFi Utama)
                                   │            │
                                   │            ├── Laptop/PC kerja
                                   │            ├── NAS 192.168.88.20
                                   │            └── CCTV/NVR
                                   │
                                   ├── bridge-guest (SSID HomeGuest) ── 192.168.89.0/24 (hanya internet)
                                   └── wg0 WireGuard ── 10.10.10.0/24 (akses remote)
```
              
# Change log

Buat catatan setiap perubahan:

| Tanggal |	Perubahan |	Oleh |	Rollback |
| :--- | :--- |  :--- | :--- |
| 2026-12-23 |	Pasang DNS filter NextDNS |	Admin |	/ip dns set use-doh-server="" servers=1.1.1.1,8.8.8.8 |
| 2026-12-23 |	Jadwal upload backup ke NAS |	Admin	| Hapus scheduler backup-offsite |

# 8. Rutinitas perawatan

| Frekuensi |	Kegiatan |
| :--- | :--- |
| Harian (otomatis) |	Backup lokal 03:00, upload NAS 03:15 |
| Mingguan |	Cek /file print, /system scheduler print, apakah file backup NAS terupdate |
| Bulanan |	Cek /system resource print, /system health print, /log print, lease DHCP, user admin, peer WireGuard, koneksi Netwatch |
| Bulanan |	Cek update RouterOS (/system package update check-for-updates), backup dulu sebelum update |
| 3–6 bulan |	Uji restore, review aturan firewall/NAT/queue, update password WiFi bila perlu, perbarui dokumentasi |
| Setelah perubahan besar |	Buat backup, export, update change log |

Perintah cek cepat:

/file print
/system scheduler print
/system script print
/system resource print
/system health print
/interface wireguard peers print
/ip dhcp-server lease print
/log print

# 9. Simpan hasil konfigurasi operasional

/system backup save name=operasional-ok
/export file=operasional-ok

Salin backup-harian.backup dan config-harian.rsc ke NAS, lalu matikan Safe Mode.

Dengan ini siklus lengkap sudah tertutup: instalasi → hardening → isolasi tamu → VPN → QoS → monitoring → DNS filter → backup & dokumentasi.

Kalau Anda punya NAS/cloud tertentu (Synology, TrueNAS, Google Drive, dll.) atau ingin nama file backup bertanggal otomatis, sebutkan saja — saya bisa sesuaikan script dan alur sinkronisasinya.
