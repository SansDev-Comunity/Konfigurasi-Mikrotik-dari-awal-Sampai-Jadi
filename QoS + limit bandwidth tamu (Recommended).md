# QoS + limit bandwidth tamu (Recommended)

## Prioritaskan trafik kerja/meeting dan batasi kecepatan tamu agar tidak mengganggu jaringan utama.

Oke, kita atur QoS + limit bandwidth. Kita pakai Simple Queue + PCQ supaya:

- Tamu dibatasi total dan adil per perangkat.
- Jaringan utama diprioritaskan di atas tamu.
- Perangkat kerja bisa diberi prioritas lebih tinggi.
- Perangkat hiburan bisa dibatasi.

⚠️ Semua angka di bawah adalah contoh untuk WAN 50 Mbps download / 10 Mbps upload. Ganti sesuai hasil speedtest Anda. Format limit selalu upload/download.

# 1. Ukur kecepatan WAN & backup

Tes speedtest dari laptop yang tersambung kabel ke router saat jaringan sepi. Catat hasil upload/download.

Aktifkan Safe Mode, lalu:

/system backup save name=sebelum-qos
/export file=sebelum-qos

Pastikan tidak ada FastTrack (FastTrack melewati antrean QoS):

/ip firewall filter print where action=fasttrack-connection

Jika ada, nonaktifkan:

/ip firewall filter disable [find action=fasttrack-connection]

# 2. Konfigurasi angka contoh (WAN 50/10)

| **Kebutuhan** | **Upload** | **Download** | **	Keterangano** |		
| :--- | :--- | :--- | :--- |
| LAN utama |	9M | 45M | 90% WAN, sisakan 10% untuk kelancaran |
| Tamu total | 3M | 15M | Batas total semua tamu |
| Tamu per perangkat | 3M | 15M | Pakai PCQ agar adil saat banyak tamu |
| Laptop kerja | min 1M / max 9M | min 4M / max 45M | Prioritas tertinggi |
| Smart TV/hiburan | 1M | 18M | Prioritas rendah |

# 3. Buat tipe antrean PCQ untuk tamu
   
/queue type add name=pcq-upload-guest kind=pcq pcq-classifier=src-address pcq-rate=3M
/queue type add name=pcq-download-guest kind=pcq pcq-classifier=dst-address pcq-rate=15M

PCQ di sini membuat pembagian adil antar-IP tamu: satu tamu bisa memakai jatah penuh saat sendiri, saat banyak tamu otomatis dibagi rata.

# 4. Buat antrean QoS
   
Urutan penting: perangkat khusus harus di atas lan-utama. Buat sesuai urutan ini.

### a. Prioritas perangkat kerja (opsional)

Tentukan dulu IP tetap laptop kerja — lebih baik lewat DHCP static lease. Lalu buat antrean sebelum lan-utama:

/queue simple add name=kerja-laptop target=192.168.88.10/32 limit-at=1M/4M max-limit=9M/45M priority=1 comment="Prioritas laptop kerja"

Untuk perangkat kerja lain, ulangi dengan name dan target berbeda. Jumlahkan limit-at semua perangkat kerja jangan sampai melebihi kapasitas WAN.

### b. Batasi perangkat hiburan (opsional)

/queue simple add name=hiburan-tv target=192.168.88.50/32 max-limit=1M/10M priority=7 comment="Smart TV"

# c. Prioritaskan jaringan utama

/queue simple add name=lan-utama target=192.168.88.0/24 max-limit=9M/45M priority=4 comment="Prioritas LAN utama"
Karena perangkat kerja dan hiburan sudah punya antrean sendiri di atasnya, sisa perangkat LAN akan masuk ke antrean ini.

# d. Batasi WiFi tamu

/queue simple add name=guest-limit target=192.168.89.0/24 max-limit=3M/15M priority=8 queue=pcq-upload-guest/pcq-download-guest comment="Batas tamu total"

Catatan:

- guest-limit berlaku untuk total semua tamu.
- Kalau ingin batas lebih ketat per tamu (misalnya maksimal 1M/5M per orang), turunkan pcq-rate di /queue type menjadi 1M dan 5M.
- limit-at pada laptop kerja = jaminan minimum saat jaringan sibuk.
- Priority: angka kecil = lebih tinggi (1 tertinggi, 8 terendah).

# 5. Cek antrean
   
/queue simple print
/queue simple print stats
/queue type print

Pastikan urutannya:

1. kerja-...
2. hiburan-...
3. lan-utama
4. guest-limit

Kalau urutan salah, drag di Winbox Queues → Simple Queues atau pindahkan via CLI.  

# 6. Uji
   
1. Dari HP tamu, speedtest → total tidak boleh lebih dari ±15 Mbps download / 3 Mbps upload.
2. Dua tamu bersamaan → kecepatan dibagi adil.
3. Dari laptop LAN, speedtest → sekitar 45/9 Mbps (sedikit di bawah WAN karena 10% headroom; ini normal).
4. Saat tamu streaming/download, coba video meeting dari laptop kerja → harus tetap lancar.
5. Lihat statistik antrean di Winbox atau:
   
/queue simple print stats

Counter bytes/rate pada guest-limit harus naik saat tamu memakai internet.

# 7. Yang perlu diingat

- QoS hanya memengaruhi trafik yang melewati router; transfer LAN-ke-LAN lewat switch tidak terpengaruh.
- Kalau nanti menambah antrean perangkat LAN lain, letakkan di atas lan-utama.
- Jika IPv6 aktif di WAN Anda, trafik IPv6 bisa melewati batas IPv4. Sebaiknya nonaktifkan IPv6 jika tidak dipakai (/ipv6 settings set disable-ipv6=yes), atau perlu aturan QoS IPv6 terpisah.
- Trafik VPN (10.10.10.0/24) tidak masuk lan-utama; kalau perlu dibatasi/diprioritaskan, buat antrean terpisah untuk target tersebut.
  
# 8. Simpan hasil

/system backup save name=qos-ok
/export file=qos-ok

Rollback cepat:

/queue simple remove [find name="guest-limit"]

# Troubleshooting


| **Gejala** | **Sosial** |
| :--- | :--- |
| Batas tamu tidak bekerja | Pastikan IP tamu di 192.168.89.0/24, antrean tidak disabled, dan tidak ada FastTrack |
| Satu tamu terlalu lambat | Naikkan pcq-rate atau set pcq-rate sama dengan batas total |
| Laptop kerja tetap lag saat sibuk | Pastikan antreannya ada di atas lan-utama, kabel/WiFi bagus, dan pertimbangkan turunkan max-limit LAN utama ke 85% |
| Counter antrean tetap 0 | Pastikan target cocok dengan IP klien dan trafik memang lewat router |
| Kecepatan LAN terasa turun | Wajar karena dibatasi 90% WAN untuk headroom; naikkan ke 95% jika perlu |

Kalau Anda kirim hasil speedtest WAN (upload/download), saya bisa hitungkan angka antrean yang pas untuk jaringan Anda. Setelah QoS selesai, langkah berikutnya yang cocok: Monitoring & alert atau DNS filter.
