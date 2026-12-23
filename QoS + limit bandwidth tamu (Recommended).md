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
