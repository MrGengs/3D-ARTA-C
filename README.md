# ARTA-C Portable v2: dispenser obat TB konsep "pemanggang roti"

Pembaruan terakhir: 29 Nov 2026 (mengikuti isi folder `stl_urut/` versi v5b, 40 file STL).

Dokumen lain: [CARA_KERJA.md](CARA_KERJA.md) (rancangan cara kerja), [WIRING.md](WIRING.md) + `WIRING_DIAGRAM.png` (kabel), [RIWAYAT_REVISI.md](RIWAYAT_REVISI.md) (daftar perubahan dan part yang perlu dicetak ulang), [CATATAN_V5.md](CATATAN_V5.md) (ukuran rinci).

Ukuran luar kotak **168 × 226 × 54 mm** (lebar × tinggi × tebal). Dicetak 3D di **Bambu Lab A1 mini** (bed 180 mm).

## Status singkat

| Bagian | Status |
|---|---|
| Kotak (dinding, blok sudut, sambungan puzzle) | Selesai, sudah diaudit (1 bagian utuh, 0 non-manifold, 25/25 lubang baut bertemu pasangannya) |
| Wadah + rack, roda gigi G1/G2, braket servo 1, pemandu, landasan, tutup atas | Selesai, diuji tabrakan di Blender (batas servo 1 maksimum 152°) |
| Layar CYD, DHT22, LiPo 2 × 803040, USB-C, saklar geser | Selesai |
| Kereta (04), pelatuk (05), engkol (06), tuas servo 2 (07), braket servo 2 (08), rel (03) | Desain baru, sudah dicek tabrakan. Siap cetak |
| Corong baki: 16-A talang belakang, 16-B peluncur depan | Desain baru (talang miring di belakang wadah, peluncur 28,4° ke lubang keluar). Siap cetak, disambung lem |
| Kantong jari 21 + penutup 23, penahan talang 22, paku poros G2 27-C | Desain baru, sudah dicek (manifold, tabrakan). Belum diuji fisik |
| Dudukan ESP32-CAM, XL6009, TP4056 | Belum ada. Tempel sementara dengan double tape busa |
| Animasi (`animasi/`) | Masih memakai dinding versi lama, belum ada sambungan puzzle dan fitur terbaru |
| `GAMBAR_TEKNIK_...pdf` dan gambar `rakit/langkah_*.png` | Masih versi lama (sebelum v5), jangan dijadikan acuan |

## Cara kerja

1. Blister obat tetap utuh. PMO menjepitnya di **wadah** (`19` belakang + `20` depan, dikunci pasak).
2. Wadah dimasukkan **dari celah di atas** (celah tutup atas 119,75 × 10,5 mm). Wadah menyembul di atas seperti roti di pemanggang.
3. **Servo 1** memutar G1 (44T) → G2 (36T) dengan pinion 12T yang menggigit **rack di sisi kiri wadah belakang**. Wadah turun satu baris per langkah (24,8 mm = 21,53° di servo).
4. **Servo 2** menggerakkan kereta pelatuk ke kolom 1–4 (jarak kolom 25,0 mm). *(desain baru, belum diuji fisik)*
5. **Servo 3** menekan pelatuk ke kubah sampai kaplet tembus foil ke belakang. **Landasan** (`15`) menahan dorongan dan punya 4 celah miring "/" untuk kaplet jatuh. *(belum diuji fisik)*
6. Kaplet meluncur lewat corong ke baki ambil. *(talang 16-A dan peluncur 16-B, belum diuji fisik)*

### Ukuran blister dan wadah (terukur)

- Blister 103,5 × 179 mm, 4 kolom × 7 baris = 28 kaplet, kubah miring "/".
- Jarak pusat kubah **25,0 mm (kiri-kanan) × 24,8 mm (atas-bawah)**.
- Wadah 117 × 176 mm. Kelonggaran kiri-kanan 0,25 mm per sisi, depan-belakang 0,5 mm per sisi.
- Tutup atas menyisakan tinggi kubah maksimal ±7,7 mm dari papan blister (tinggi kubah asli belum diukur).

## Isi di dinding depan

- **Layar ESP32-2432S028 (CYD 2,8")**: jendela 69 × 50 mm, papan 1,5 mm, papan + kaca 5,5 mm. Kaca rata dengan dinding luar, sentuh bisa dipakai. Dijepit 4 klem sudut (`17`, M3 × 6).
- **DHT22** (sensor saja, tanpa papan): kantong 25 × 15 × 7,7 mm.
- **LiPo 2 × 803040** ditumpuk, paralel (±2000 mAh): kantong 44 × 31 mm. Celah kabel hanya di satu ujung (8 mm).
- **Lubang keluar obat** di bawah DHT22 dan **kantong jari PPG** (`21`) di bawah layar.
- **ESP32-CAM** di dinding depan atas (`01-F`).

## Isi di dinding samping

- **Dinding kanan**: lubang **USB-C tegak** (4,6 × 10 mm) di `01-G`, **saklar geser** di `01-H` (lubang 7,5 × 3,9 mm, bingkai 12,9 × 6,9 mm). Saklar hanya memutus daya (hidup/mati).
- **Dinding kiri**: polos, tanpa lubang (`01-I`, `01-J`). Lubang USB-C dan saklar lama sudah ditutup.

## Part cetak (folder `stl_urut/`, 40 file)

Daftar lengkap dan arah pasang blok sudut ada di `stl_urut/DAFTAR_FILE.md`. Cara mencetak ada di [PANDUAN_CETAK.md](PANDUAN_CETAK.md), cara merakit di [PANDUAN_RAKIT.md](PANDUAN_RAKIT.md).

| Kelompok | File |
|---|---|
| Dinding (10) | 01-A atas, 01-B bawah, 01-C/D belakang bawah/atas, 01-E/F depan bawah/atas, 01-G/H kanan bawah/atas, 01-I/J kiri bawah/atas |
| Blok sudut (4) | 02-A bawah kiri, 02-B bawah kanan, 02-C atas kanan, 02-D atas kiri |
| Mekanisme wadah v5 | 09 braket servo 1, 10 G1 44T, 11 G2 36T/12T (sudah menyatu dengan spacer), 13 pemandu kiri, 14 pemandu kanan, 15 landasan |
| Wadah | 19 wadah belakang (rack), 20 wadah depan (28 jendela), 26-A/26-B pasak wadah |
| Layar dan sensor | 17 klem layar (4 pcs), 21 kantong jari PPG, 23 penutup MAX30102 |
| Pelatuk | 03 rel, 04 kereta, 05 pelatuk, 06 engkol, 07 tuas, 08 braket servo 2, 26-C pin pelatuk |
| Corong | 16-A talang, 16-B luncur depan, 22 penahan talang |
| Pengencang cetak | 27 baut M3×10, 27-B paku M3×10, 27-C paku poros G2 |
| **Belum didesain** | dudukan ESP32-CAM, XL6009, TP4056 |

Dinding bawah+atas dari satu sisi dicetak terpisah (supaya muat bed 180 mm) lalu disambung. Antar dinding memakai **sambungan puzzle/tab** (36 tab, kelonggaran 0,10–0,15 mm), jadi dinding samping tidak sekadar dibaut ke blok sudut.

## Elektronik

Kabel lengkap: [WIRING.md](WIRING.md). Pemetaan pin masih **usulan** (belum ada firmware).

| Komponen | Letak | Catatan |
|---|---|---|
| ESP32-2432S028 (CYD) | dinding depan, jendela layar | jadwal, layar LVGL, MAX30102 (I2C IO27/IO22), speaker |
| ESP32-CAM | dinding depan atas | 3 servo (GPIO13/14/15), DHT22 (GPIO2), kamera, ESP-NOW ke CYD |
| 3 × MG90S | wadah, kereta, pelatuk | langsung ke pin ESP32-CAM, **tanpa PCA9685** |
| DHT22 | kantong di dinding depan | pull-up 10 kΩ ke 3V3 |
| MAX30102 (20,5 × 15,5 mm) | kantong jari `21`, ditutup `23` | |
| LiPo 2 × 803040 paralel | kantong baterai dinding depan | ±2000 mAh. Samakan tegangan sebelum diparalel |
| TP4056 ber-proteksi (belum dibeli) | di balik dinding kanan | USB-C tegak lewat `01-G`. Posisi konektor belum dicek dengan modul asli |
| XL6009 step-up, disetel **5,11 V** | dalam kotak | catatan: spesifikasi input minimal 5 V, uji dengan beban dari LiPo |
| Kapasitor 470 µF 50 V | rel 5,11 V dekat servo/CAM | |
| Saklar geser 3 kaki (12,5 × 6,5 × 6 mm) | dinding kanan atas | di jalur baterai ke XL6009. Cek rating arus (≥ 2 A) |

ESP32-C3, PCA9685, IP5306, dan buzzer terpisah **tidak dipakai lagi**.

## Gerakan servo (untuk firmware)

| Servo | Posisi |
|---|---|
| Servo 1 (wadah) | 0° = masuk/keluar wadah. Baris 1 ≈ 21,0° (kalibrasi ±3°), lalu **+21,53° per baris**: 21,0 · 42,5 · 64,1 · 85,6 · 107,1 · 128,7 · 150,2°. **Batas maksimum 152°** (di atas ±154° wadah menabrak braket servo 2). |
| Servo 2 (kereta) | Jarak kolom 25,0 mm. *Tuas 154,5 mm: sudut = 90° + atan(((kolom − 2,5) × 25)/154,5), kolom 1…4 ≈ 76,4° / 85,4° / 94,6° / 103,6°. Arah dikalibrasi saat uji.* |
| Servo 3 (pelatuk) | 0° = naik, 180° = tembus. Gerak pelan, tahan 0,5 detik, kembali. *Engkol baru: langkah 12,6 mm; 0° = pelatuk mundur.* |

Simpan baris dan kolom terakhir di NVS agar tidak hilang saat mati daya.

## Yang masih terbuka

- Uji fisik kereta, pelatuk, engkol, tuas, braket 08, dan corong 16 (semua baru, baru diuji di Blender).
- Apakah tinggi kotak 226 mm cukup untuk jarak turun wadah ±325 mm (wadah menyembul di atas tutup).
- Dudukan ESP32-CAM, XL6009, TP4056 (ukuran modul belum dikonfirmasi).
- Posisi USB-C terhadap modul TP4056 asli, dan tinggi kubah blister.
- Firmware dan pemetaan pin (usulan di WIRING.md). Uji beban XL6009 dari LiPo.
- Pembaruan animasi dan gambar teknik.

## Catatan

- Gaya untuk menembus foil blister sekitar 20–30 N. Uji dengan blister asli. Bila MG90S kurang kuat, pertimbangkan MG946R pada braket yang lebih besar.
- Hasil PPG (nadi, SpO₂) hanya untuk pemantauan, bukan diagnosis. Tekanan darah dan gula darah dari PPG hanya estimasi eksperimental.
