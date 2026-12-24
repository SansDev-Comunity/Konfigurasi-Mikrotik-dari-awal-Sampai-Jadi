# Stop di sini & operasional rutin 

Siap 👍 Berhenti di sini adalah keputusan yang tepat. Jaringan Anda sudah lengkap dan siap produksi — jangan menambah konfigurasi tanpa kebutuhan nyata.

# Ringkasan kondisi akhir

✅ WAN/LAN berjalan, DHCP LAN & tamu <br>
✅ Hardening RouterOS, akun & layanan diamankan <br>
✅ Guest WiFi terisolasi <br>
✅ WireGuard VPN untuk akses remote <br>
✅ QoS + batas bandwidth tamu <br>
✅ Monitoring & alert Telegram <br>
✅ DNS filter (AdGuard/NextDNS) <br>
✅ Backup lokal + offsite, dokumentasi, audit selesai <br>

# Rutinitas operasional

| Frekuensi |	Yang dilakukan |
| :--- | :--- |
| Harian (otomatis) | backup 03:00, upload ke NAS 03:15 |
| Mingguan |	Cek file backup di NAS terupdate; cek bot Telegram masih merespons |
| Bulanan |	Cek kesehatan router, log, lease DHCP, user, peer WireGuard, update RouterOS (backup dulu) |
| 3–6 bulan |	Uji restore backup, review firewall/NAT/queue, perbarui dokumentasi |
| Setelah perubahan |	Buat backup baru + update change log |

Perintah cek cepat:

/file print
/system scheduler print
/system resource print
/system health print
/interface wireguard peers print
/log print

# Aturan emas

1. Backup dulu sebelum mengubah apa pun.
2. Jangan buka Winbox/SSH/HTTP ke WAN — akses luar lewat WireGuard.
3. Guest tetap hanya internet; jangan tambahkan subnet tamu ke layanan manajemen.
4. Update RouterOS saat jaringan sepi, setelah backup.
5. Dokumentasikan setiap perubahan; simpan kredensial di password manager, bukan dokumen biasa.
6. Jika ada perubahan besar, lakukan di luar jam kerja dan siapkan akses fisik/reset.
   
# Kalau suatu saat ada masalah

1. Cek alert Telegram / status Netwatch.
2. Cek /log print dan /ping 8.8.8.8.
3. Cek /ip firewall filter print stats dan /ip firewall nat print stats.
4. Jika perubahan terakhir memicu masalah → rollback dari backup:
   
/system backup load name=backup-harian.backup

5. Jika buntu, kirim output perintah/gejala ke saya untuk diagnosis.
   
Selamat — jaringan Anda sudah terkelola dengan baik. Kalau nanti butuh fitur opsional (VLAN IoT, failover 2 ISP, dsb.) atau ada gangguan, tinggal panggil saja. 👍
