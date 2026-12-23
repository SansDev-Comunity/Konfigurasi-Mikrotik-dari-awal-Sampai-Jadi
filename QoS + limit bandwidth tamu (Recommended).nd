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
