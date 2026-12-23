# 1. Wajib dulu: update, waktu, backup

### Cek & update RouterOS (backup dulu sebelum update!)
/system package update check-for-updates
/system package update install

### Zona waktu + NTP agar log dan sertifikat benar
/system clock set time-zone-name=Asia/Jakarta
/system ntp client set enabled=yes servers=id.pool.ntp.org

### Backup rutin (bisa dijadikan scheduler)
/system backup save name=backup-harian
/export file=config-harian
Simpan file backup ke PC/cloud. Tanpa backup, perubahan kecil bisa membuat repot.
