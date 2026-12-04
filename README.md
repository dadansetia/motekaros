# Motekar OS

**Sistem siap pakai untuk mini PC di tempat usaha.** Nyalakan, desktop langsung tampil tanpa login. Aplikasi dipasang lewat Motekar Launcher.

> **Status: dalam pengembangan.** Belum ada rilis yang bisa diunduh, dan baru diuji di mesin virtual, belum di komputer asli.

## Yang sudah dibuat

- **Desktop sederhana**: taskbar, menu, dan ikon aplikasi
- **Motekar Launcher** untuk memasang aplikasi (perlu akun Motekar). Aplikasi yang sudah terpasang dirancang tetap bisa dibuka tanpa internet
- **Berkas**: folder pengguna dan flashdisk
- **Pengaturan**: pembaruan sistem dan jaringan kabel (otomatis atau IP manual)
- **Volume suara** dari taskbar
- **Update bertanda tangan** dengan dua slot sistem: bila versi baru gagal menyala, mesin kembali ke versi sebelumnya
- **Dirakit khusus** dari kernel Linux dengan Buildroot

## Belum didukung

- Wi-Fi
- Akselerasi grafis (tampilan digambar prosesor)
- Printer

## Perkiraan spesifikasi

Masih berupa sasaran dan belum diuji di perangkat asli.

| Komponen | Minimal | Disarankan |
|---|---|---|
| Prosesor | 64-bit (x86_64), 2 inti | 4 inti |
| RAM | 2 GB | 4 GB |
| Penyimpanan | SSD 8 GB | SSD 32 GB atau lebih |
| Boot | UEFI, Secure Boot dimatikan | |
| Jaringan | Kabel LAN | |

## Unduhan

File rilis nantinya tersedia di halaman [Releases](https://github.com/dadansetia/motekaros/releases).

| Berkas | Untuk |
|---|---|
| `motekaros-VERSI-x86_64-installer.img.xz` | Memasang pertama kali lewat USB |
| `motekaros-VERSI-x86_64-update.raucb` | Update mesin yang sudah terpasang (diambil sendiri oleh mesin) |
| `motekaros-VERSI-x86_64-sumber.tar` | Source code dan lisensi komponen sumber terbuka |
| `latest.txt` | Nomor versi terbaru |
| `SHA256SUMS` | Memeriksa unduhan |

## Memasang

**Semua isi disk komputer tujuan akan dihapus.** Cadangkan dulu data yang penting.

1. Unduh berkas `installer.img.xz`, lalu tulis ke USB (minimal 4 GB) dengan Rufus atau balenaEtcher.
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
