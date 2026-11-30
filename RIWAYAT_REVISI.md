# Riwayat revisi v5b (27 sampai 29 Nov 2026)

Ringkasan semua perubahan sejak v5. Rincian ukuran tiap perubahan ada di [CATATAN_V5.md](CATATAN_V5.md). Semua file STL di `stl_urut/` sudah dalam posisi cetak dan lolos cek: satu bagian utuh, 0 sisi non-manifold, luas STL sama dengan model di Blender.

Kolom **Cetak ulang** berarti file di folder berbeda dari versi yang mungkin sudah Anda cetak. Abaikan bila sudah dicetak dari file terbaru.

## Part yang berubah

| Part | Perubahan | Cetak ulang |
|---|---|---|
| `01-G` dinding kanan bawah | Lubang USB-C diberi cekungan 13,0 × 7,5 mm, dalam 2,2 mm, untuk rumah karet kabel. Sisa dinding 0,8 mm tetap jadi penahan | Ya |
| `01-H` dinding kanan atas | Saklar: dinding belakang saklar ditipiskan (kulit 1,2 mm). Pentolan menonjol sekitar 3,8 mm (dulu 2 mm) | Ya |
| `04` kereta | Pemandu atas pelatuk diperpanjang sepanjang langkah. Celah rel 0,3 → 0,5 mm | Ya |
| `05` pelatuk | Celah pin 3,4 → 4,2 mm | Ya |
| `06` engkol | Lubang spline Ø5,2 mm, lubang baut sumbu Ø3,4 mm, lubang pin Ø3,5 mm dalam 5,4 mm, naboh 5,3 mm | Ya |
| `07` tuas | Kantong spline Ø5,2 mm, lubang baut sumbu Ø3,4 mm | Ya |
| `08` braket servo 2 | Jalur kabel 4,0 × 1,5 mm di blok **kanan** saja | Ya |
| `09` braket servo 1 | Jendela badan servo 24,2 × 12,9 mm (dulu 23,6 × 12,0, menjepit). Jalur kabel 4,0 × 1,5 mm di blok kanan. Segitiga yang menutupi di tampilan Bambu Studio diperbaiki | Ya |
| `10` G1 | Lubang spline Ø5,2 mm tembus 5 mm | Ya |
| `16-B` peluncur depan | Bagian depan dilebarkan sesuai lubang keluar `01-E`: lebar dalam 12 → sekitar 26 mm | Ya |
| `21` kantong jari | Kantong papan MAX30102 20,5 × 15,5 (landscape), bantalan 0,6 mm, bukaan chip 6,6 × 6,6 mm. Jari menyentuh plastik dan chip, bukan papan | Ya |

## Part baru

| Part | Isi |
|---|---|
| `22_penahan_talang` | Rak datar 102,6 × 18,8 × 3 mm dengan 4 slot yang menjepit sirip talang `16-A`. Dibuat dari balok putih lama `X_corong_belakang`. Cetak rebah, tanpa support |
| `23_penutup_max30102` | 2 sumbat berbentuk papan 20,7 × 15,7 × 4 mm untuk menutup kantong MAX30102, dengan takik kabel dan kotak penutup kabel. Cetak muka papan di bawah, support kecil di lidah kotak |
| `26-C_pin_pelatuk` | Pin cetak penghubung engkol ke pelatuk (4 pcs) |
| `27_baut_cetak_M3x10` | 12 baut cetak countersink ber-ulir untuk dinding belakang |
| `27-B_paku_cetak_M3x10` | 12 paku cetak (alternatif baut), dilem |
| `27-C_paku_poros_G2` | 4 paku poros G2 dengan kait belah di ujung. Menggantikan baut M3 × 45 + ring + mur nyloc |

## Elektronik yang berubah

| Dulu | Sekarang |
|---|---|
| PCA9685 untuk servo | **Dihapus.** Servo langsung ke pin ESP32-CAM |
| ESP32-C3 sebagai pengendali utama | **Tidak dipakai.** CYD (jadwal dan UI) + ESP32-CAM (servo dan DHT22) |
| LiPo 103450 | LiPo 2 × 803040 paralel |
| IP5306 | TP4056 ber-proteksi (belum dibeli) |
| Rel 5 V dari IP5306 | XL6009 step-up disetel **5,11 V**, kapasitor **470 µF 50 V** di rel servo dan CAM |
| DHT11 di GPIO13 | DHT22 di GPIO2 + pull-up 10 kΩ |
| Buzzer di GPIO14 | Speaker bawaan CYD |
| Saklar di output 5 V | Saklar di jalur B+ ke XL6009 |
| MAX30102 di I2C bersama PCA9685 | MAX30102 sendiri di I2C CYD (IO27/IO22), papan 20,5 × 15,5 mm |

Pemetaan pin lengkap ada di [WIRING.md](WIRING.md).

## Perbaikan alat bantu

- Ekspor STL: bidang besar (n-gon) dari hasil boolean bisa memunculkan segitiga yang menutupi saat dibuka di slicer. Ekspor sekarang memakai segitiga yang sudah dihitung, dan semua STL dibandingkan luasnya dengan Blender (28 file dicek, semua sama).

## Dokumen yang diperbarui atau baru

| Dokumen | Status |
|---|---|
| `WIRING.md`, `WIRING_DIAGRAM.png/.svg` | Baru |
| `CARA_KERJA.md` | Baru |
| `RIWAYAT_REVISI.md` | Baru (file ini) |
| `README.md`, `PANDUAN_RAKIT.md`, `PANDUAN_CETAK.md`, `stl_urut/DAFTAR_FILE.md` | Diperbarui |
| `GAMBAR_TEKNIK_...pdf`, `PANDUAN_*.pdf`, `rakit/langkah_*.png`, `rakit/diagram_kabel.png` | **Masih versi lama**, jangan dijadikan acuan |
| Animasi (`animasi/`) | Berkas `.blend` terbaru: `Arta-C_v5b_rakitan_baru.blend`. Objek putih lama `X_*` dan `E_PCA9685` masih ada di adegan, tidak ikut dicetak |
