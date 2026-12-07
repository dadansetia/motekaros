# Motekar OS

**Sistem siap pakai untuk mini PC di tempat usaha.** Nyalakan, desktop langsung tampil tanpa login. Aplikasi dipasang lewat Motekar Launcher.

> **Status: dalam pengembangan.** Rilis percobaan **0.0.2** bisa [diunduh](https://github.com/dadansetia/motekaros/releases/latest). Baru terbukti jalan di mesin virtual, belum di komputer asli; jangan dipakai untuk pekerjaan penting.

## Yang sudah dibuat

- **Desktop sederhana**: taskbar, menu, dan ikon aplikasi
- **Motekar Launcher** untuk memasang aplikasi (perlu akun Motekar). Aplikasi yang sudah terpasang dirancang tetap bisa dibuka tanpa internet
- **Berkas**: folder pengguna dan flashdisk
- **Dialog Buka dan Simpan** untuk aplikasi
- **Ikon, huruf, dan emoji** untuk banyak aksara, termasuk Sunda dan Jawa
- **Brankas sandi** untuk menyimpan sesi dan sandi aplikasi
- **Pengaturan**: pembaruan sistem dan jaringan kabel (otomatis atau IP manual)
- **Volume suara** dari taskbar
- **Update bertanda tangan** dengan dua slot sistem: bila versi baru gagal menyala, mesin kembali ke versi sebelumnya
- **Dirakit khusus** dari kernel Linux dengan Buildroot

## Belum didukung

- Menyambung ke Wi-Fi (driver sudah ada sejak 0.1.0, layar pilih jaringannya belum) dan Bluetooth
- Akselerasi grafis (tampilan digambar prosesor)
- Printer
- Video dan audio di halaman web

## Perkiraan spesifikasi

Masih berupa perkiraan dan belum terbukti di perangkat asli.

| Komponen | Minimal | Disarankan |
|---|---|---|
| Prosesor | 64-bit (x86_64), 2 inti | 4 inti |
| RAM | 2 GB | 4 GB |
| Penyimpanan | SSD atau eMMC 16 GB (8 GB sampai 0.0.2) | SSD 32 GB atau lebih |
| Boot | UEFI, Secure Boot dimatikan. BIOS 32-bit didukung sejak 0.0.2 (teruji di mesin virtual) | UEFI 64-bit |
| Jaringan | Port LAN, atau adaptor USB ke LAN (Realtek, ASIX) | |

## Unduhan

File rilis ada di halaman [Releases](https://github.com/dadansetia/motekaros/releases). Untuk memasang, ambil yang terbaru.

| Berkas | Untuk |
|---|---|
| `motekaros-VERSI-x86_64-installer.img.xz` | **Memasang pertama kali lewat USB** |
| `motekaros-VERSI-x86_64-update.raucb` | Update mesin yang sudah terpasang (diambil sendiri oleh mesin) |
| `motekaros-VERSI-x86_64-source.tar` | Source code dan lisensi komponen sumber terbuka |
| `latest.txt` | Nomor versi terbaru |
| `SHA256SUMS` | Memeriksa unduhan |

## Memasang

**Semua isi disk komputer tujuan akan dihapus.** Cadangkan dulu data yang penting.

1. Unduh berkas `installer.img.xz`, lalu tulis ke USB (minimal 4 GB): di Windows dengan Rufus atau balenaEtcher, di Linux dengan GNOME Disks atau balenaEtcher.
2. Di komputer tujuan, matikan Secure Boot dan nyalakan dari USB (mode UEFI).
3. Pilih nomor disk tujuan, lalu ketik `HAPUS`.
4. Buat sandi admin untuk komputer itu (minimal 8 huruf). Bila dikosongkan, akun admin dikunci.
5. Setelah muncul `Selesai`, tekan Enter, cabut USB, lalu nyalakan lagi.

Sesudah terpasang, disarankan memasang sandi BIOS dan mematikan boot dari USB. Disk belum dienkripsi.

## Update

Mesin memeriksa rilis baru sendiri, mengunduhnya, dan memasangnya. Versi baru berlaku setelah mesin dinyalakan ulang. Pemeriksaan juga bisa dijalankan lewat **Menu > Pengaturan**.

## Lisensi

Motekar OS boleh diunduh, dipakai, dan dibagikan gratis apa adanya. Menjual atau mengubahnya tidak diizinkan. Ketentuan lengkap ada di [LICENSE](./LICENSE).

Komponen sumber terbuka di dalamnya (antara lain kernel Linux, GRUB, GTK, dan WebKitGTK) tunduk pada lisensinya masing-masing.

Repositori ini hanya berisi informasi dan file rilis, bukan source code Motekar.
