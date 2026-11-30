# Cara kerja ARTA-C Portable v2

Pembaruan: 29 Nov 2026. Dokumen ini menjelaskan rancangan: apa yang bergerak, urutannya, dan apa yang dilakukan firmware. Untuk kabel lihat [WIRING.md](WIRING.md), untuk merakit lihat [PANDUAN_RAKIT.md](PANDUAN_RAKIT.md).

## Status

| Bagian | Status |
|---|---|
| Mekanik (wadah, roda gigi, rack, kereta, pelatuk, corong) | Didesain dan diuji tabrakan di Blender. **Belum diuji fisik** |
| Pemetaan pin dan alur firmware di bawah | **Rancangan**. Firmware belum ditulis |
| Sudut servo 1 | Dihitung dari model (kalibrasi ±3° saat uji) |
| Sudut servo 2 dan 3 | Dihitung dari model, dikalibrasi saat uji |

## 1. Gambaran

ARTA-C membantu pasien TB meminum obat dengan teratur. Satu blister berisi **28 kaplet** (4 kolom × 7 baris) dimasukkan utuh. Pada waktu minum, alat mengeluarkan satu kaplet ke baki ambil. Layar menunjukkan jadwal, sisa kaplet, suhu, dan kelembapan. Sensor jari MAX30102 memantau nadi dan SpO₂.

Bentuknya seperti pemanggang roti: wadah blister dimasukkan dari celah di atas, lalu turun satu baris tiap langkah.

## 2. Blok sistem

```
            ┌────────────── CYD (ESP32-2432S028) ──────────────┐
 pasien ──> │ layar sentuh, jadwal, mode, sisa kaplet, log     │
            │ MAX30102 (I2C IO27/IO22): nadi dan SpO2          │
            └───────────────┬──────────────────────────────────┘
                            │ ESP-NOW (nirkabel)
            ┌───────────────┴──────────────────────────────────┐
            │ ESP32-CAM                                        │
            │ servo 1 (GPIO13) wadah naik turun                │
            │ servo 2 (GPIO14) kereta kiri kanan               │
            │ servo 3 (GPIO15) pelatuk                         │
            │ DHT22 (GPIO2) suhu dan kelembapan                │
            │ kamera: verifikasi wajah (opsional)              │
            └──────────────────────────────────────────────────┘
```

Pembagian tugas: **CYD memutuskan** (jadwal, pengguna, penghitung), **ESP32-CAM menggerakkan** (servo) dan membaca lingkungan. Alasannya, CYD hanya punya dua pin bebas (IO27 dan IO22), sudah dipakai I2C MAX30102. Pin servo yang cukup ada di ESP32-CAM.

## 3. Mekanik: apa menggerakkan apa

| Part | Fungsi |
|---|---|
| `19` wadah belakang + `20` wadah depan (+ pasak `26-A/B`) | Menjepit blister 103,5 × 179 mm. `19` punya **rack** di sisi kiri |
| Servo 1 → `10` G1 44T → `11` G2 36T + pinion 12T | Pinion menggigit rack. **Satu baris turun = 24,8 mm = 21,53° di servo 1** |
| `13` pemandu kiri, `14` pemandu kanan | Jalur luncur wadah. Celah kiri-kanan 0,25 mm |
| `15` landasan | Menahan dorongan pelatuk. Punya 4 celah miring "/" (jarak 25,0 mm) yang sejajar kubah blister |
| `03` rel + `04` kereta | Kereta bergeser kiri-kanan ke kolom 1–4 |
| Servo 2 → `07` tuas (154,5 mm) → alur di kereta | Menggeser kereta ke kolom |
| Servo 3 → `06` engkol → pin `26-C` → `05` pelatuk | Mendorong pelatuk (langkah 12,6 mm) ke kubah |
| `16-A` talang + `22` penahan, `16-B` peluncur | Jalur jatuh kaplet ke lubang keluar di `01-E` |

### Jalur satu kaplet

1. Servo 1 menurunkan wadah sampai baris yang dituju sejajar dengan titik patuk (tinggi z = 186,5 mm).
2. Servo 2 menggeser kereta ke kolom yang dituju.
3. Servo 3 mendorong pelatuk ke kubah. Kubah pecah ke belakang, foil tembus, kaplet jatuh.
4. Kaplet melewati celah miring landasan `15`, masuk **talang** `16-A` (miring, dijepit oleh rak `22` di sirip bawah), meluncur di **peluncur** `16-B` (28,4°), lalu keluar di lubang dinding depan `01-E` ke baki.

## 4. Pemetaan kaplet dan sudut servo

Kaplet diberi nomor `n` = 0…27 dari baris 1 kolom 1.

```
baris k  = n div 4 + 1     (1…7)
kolom c  = n mod 4 + 1     (1…4)
```

| Servo | Rumus | Nilai |
|---|---|---|
| Servo 1 (wadah) | 21,0 + 21,53 × (k − 1) | baris 1…7 = 21,0 · 42,5 · 64,1 · 85,6 · 107,1 · 128,7 · 150,2°. **Batas 152°**. 0° = wadah masuk/keluar |
| Servo 2 (kereta) | 90° + atan(((c − 2,5) × 25,0) / 154,5) | kolom 1…4 ≈ 76,4 · 85,4 · 94,6 · 103,6° (arah ± bergantung pemasangan, dikalibrasi) |
| Servo 3 (pelatuk) | 0° mundur, naik pelan ke tembus, tahan 0,5 detik, kembali 0° | Sudut tembus disetel saat uji (langkah engkol 12,6 mm) |

Simpan kalibrasi (offset tiap baris dan kolom) di NVS supaya tidak hilang saat mati daya.

## 5. Satu siklus dosis (rancangan)

| Langkah | Pelaku | Aksi |
|---|---|---|
| 1 | CYD | Waktu minum tiba. Layar menampilkan pengingat dan bunyi lewat speaker |
| 2 | CYD → CAM | (Opsional) `VERIFY_FACE`. CAM mengenali wajah pasien, balas `FACE{ok}` |
| 3 | CYD | Simpan `pending = n` di NVS **sebelum** bergerak |
| 4 | CYD → CAM | `DISPENSE{id, baris, kolom}` |
| 5 | CAM | Servo 3 pastikan mundur. Servo 1 ke sudut baris. Servo 2 ke sudut kolom. Servo 3 patuk, tahan 0,5 detik, kembali. **Satu servo bergerak sekali waktu** |
| 6 | CAM → CYD | `DONE{id}` (atau `ERR{id, kode}`) |
| 7 | CYD | Naikkan penghitung `n + 1`, kurangi sisa, hapus `pending`, catat waktu |
| 8 | Pasien | Mengambil kaplet di baki. Layar menampilkan "sudah diminum" |
| 9 | CYD | (Opsional) Pengukuran jari: pasien menaruh jari di kantong, MAX30102 mengukur 20–30 detik. Hasil dicatat bersama dosis |

Jumlah kaplet per dosis adalah pengaturan (nilai awal 1). Kalau lebih dari satu, ulangi langkah 4–7 untuk tiap kaplet.

### Mode

| Mode | Perilaku |
|---|---|
| **Otomatis** | Mengikuti jadwal. Obat keluar setelah pasien menekan "Minum sekarang" atau setelah verifikasi wajah lolos |
| **Manual** | Tombol di layar "Keluarkan 1 kaplet" dengan konfirmasi. Ada batas jumlah per hari yang bisa disetel |
| **Isi blister** | Wadah kembali ke 0°. Layar meminta blister baru. Setelah wadah masuk, penghitung `n` kembali ke 0 |

### Jika mati daya saat bergerak

Saat boot, kalau `pending` masih ada, alat **tidak mengulang otomatis** (agar tidak keluar dua kali). Layar meminta pasien atau PMO mengecek baki dan blister, lalu memilih "Sudah keluar" atau "Ulangi".

## 6. Sensor

| Sensor | Pembacaan | Catatan |
|---|---|---|
| **DHT22** (di CAM) | Suhu dan kelembapan tiap 60 detik (minimal 2 detik antar baca), dikirim `ENV{suhu, rh}` ke CYD | Ambang peringatan bisa disetel. Contoh awal 30 °C dan 75 % RH, sesuaikan dengan petunjuk penyimpanan obat |
| **MAX30102** (di CYD) | Nadi dan SpO₂ dari sinyal merah dan IR. Deteksi jari lewat nilai IR | Hanya pemantauan, **bukan diagnosis**. Tekanan darah dan gula dari PPG hanya estimasi eksperimental |
| **Kamera** (di CAM) | Verifikasi wajah pasien | Opsional, belum ada firmware |

Belum ada sensor yang memastikan kaplet benar-benar jatuh ke baki. Kalau perlu, tambahkan sensor sinar putus (IR break-beam) di baki, atau cek lewat kamera.

## 7. Pesan ESP-NOW (rancangan)

| Arah | Pesan | Isi |
|---|---|---|
| CYD → CAM | `DISPENSE` | id, baris, kolom |
| CYD → CAM | `HOME` | semua servo ke posisi awal (servo 3, servo 2, servo 1 ke 0°) |
| CYD → CAM | `VERIFY_FACE` | id |
| CYD → CAM | `SET_CAL` | offset sudut |
| CAM → CYD | `ACK` | id (dalam 500 ms, kirim ulang 3 kali bila tidak ada) |
| CAM → CYD | `DONE` / `ERR` | id, kode |
| CAM → CYD | `ENV` | suhu, kelembapan |
| CAM → CYD | `FACE` | id, ok, skor |

Pesan `DISPENSE` dengan `id` yang sama tidak diproses dua kali.

## 8. Data yang disimpan di NVS

`n` (penghitung kaplet), `pending`, id blister, mode, jadwal, kalibrasi servo, riwayat dosis (waktu, hasil nadi dan SpO₂), ambang suhu.

## 9. Batas keamanan

- Servo 1 maksimum **152°**. Di atasnya wadah menabrak braket servo 2.
- Satu servo bergerak sekali waktu, supaya arus puncak kecil.
- Urutan `HOME`: servo 3 mundur → servo 2 ke tengah → servo 1 ke 0°.
- Servo 3 bergerak pelan (gaya tembus foil sekitar 20–30 N, perlu diuji dengan blister asli). Bila MG90S kurang kuat, pertimbangkan servo yang lebih besar pada braket baru.

## 10. Yang belum diputuskan

- Firmware belum ditulis. Pemetaan pin di atas usulan.
- Uji fisik semua mekanik baru (kereta, pelatuk, engkol, tuas, braket 08, corong 16, penahan 22).
- Dudukan ESP32-CAM, XL6009, dan TP4056 di dalam kotak.
- Verifikasi wajah dan pemakaian dosis lebih dari satu kaplet.
