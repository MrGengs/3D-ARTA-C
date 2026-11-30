# Wiring ARTA-C Portable v2

Pembaruan: 29 Nov 2026. Gambar: [WIRING_DIAGRAM.png](WIRING_DIAGRAM.png) (sumber [WIRING_DIAGRAM.svg](WIRING_DIAGRAM.svg)).

Dokumen ini **menggantikan** `rakit/diagram_kabel.png`, karena diagram lama masih memakai PCA9685, IP5306, dan LiPo 103450.

## Status isi dokumen

| Jenis | Isi |
|---|---|
| **Sudah pasti (dari Anda)** | Tanpa PCA9685, servo langsung ke pin pengendali. XL6009 disetel 5,11 V. Kapasitor 470 µF 50 V di rel servo. LiPo 2 × 803040 paralel. DHT22 (bukan DHT11). MAX30102 20,5 × 15,5 mm di kantong jari. Layar CYD ESP32-2432S028. ESP32-CAM. USB-C di dinding kanan, saklar geser di dinding kanan atas. |
| **Usulan (belum ada firmware)** | Pemetaan pin ESP32-CAM, pemakaian I2C CYD untuk MAX30102, letak saklar di sisi masuk XL6009, TP4056 ber-proteksi. Dipilih dari batas pin yang diketahui, supaya bisa dipakai langsung. Kalau Anda mengubahnya, perbarui tabel di bawah. |
| **Perkiraan** | Angka arus di bagian "Anggaran daya" memakai nilai umum lembar data, belum diukur. |

ESP32-C3 **tidak dipakai** di rancangan ini (README lama masih menyebutnya). Pengendali ada dua: CYD dan ESP32-CAM.

## 1. Jalur daya

```
USB-C 5 V ──> TP4056 (IN+/IN-) ──> B+/B- ──> LiPo 2 x 803040 (paralel)
                                              │ B+
                                              ▼
                                        saklar geser
                                              │
                                              ▼
                                   XL6009 IN+  ... OUT+ = 5,11 V ──> rel 5 V
                                   XL6009 IN-  ... OUT- = GND
```

| Dari | Ke | Catatan |
|---|---|---|
| USB-C 5 V | TP4056 IN+ / IN- | Lubang `01-G` (cekungan 13 × 7,5 mm untuk rumah karet kabel) |
| TP4056 B+ / B- | Dua LiPo paralel | Samakan tegangan kedua sel dulu (selisih kecil), baru disambung. Pakai TP4056 yang **ada chip proteksi** (DW01 + FS8205), supaya sel tidak over-discharge |
| LiPo B+ | Saklar geser, lalu XL6009 IN+ | Saklar memutus semua modul. Pengecasan tetap jalan saat saklar mati |
| LiPo B- | XL6009 IN- dan GND bersama | |
| XL6009 OUT+ | Rel 5,11 V | Setel dulu tanpa beban, ukur dengan multimeter |
| Kapasitor 470 µF 50 V | Rel 5,11 V ke GND | Dekat titik cabang ke servo dan ESP32-CAM. Kaki panjang (+) ke rel, pita putih (-) ke GND |

Rel 5,11 V dibagi ke: **CYD VIN (5 V)**, **ESP32-CAM 5V**, dan **V+ ketiga servo**. Semua GND disatukan di satu titik.

### Hal yang harus dicek di daya

1. **XL6009 resminya butuh input minimal 5 V.** Dari LiPo 3,0–3,7 V sebagian modul tetap menyala, sebagian tidak mau start atau turun saat servo menarik arus. Uji dengan beban servo sebelum menutup casing. Kalau tidak stabil, ganti dengan modul boost yang masuk dari 2,5–3 V (kelas arus 2 A).
2. **Rating saklar.** Saklar geser kecil biasanya hanya 0,3–0,5 A. Arus dari baterai bisa sampai sekitar 2 A. Cek lembar data saklar yang dibeli, atau pakai saklar yang kuat minimal 2–3 A.
3. **Mengecas sambil dipakai.** TP4056 tidak punya jalur daya terpisah, jadi mengecas dengan saklar hidup membuat penghentian pengisian kurang akurat. Biasakan mengecas dengan saklar mati.
4. **Setel XL6009 5,11 V sebelum menyambung CYD, CAM, dan servo.** Trimpot XL6009 sangat sensitif, jadi tutup dengan setetes lem atau cat setelah pas.
5. **Satu servo bergerak sekali waktu** (dibatasi firmware).

### Anggaran daya (perkiraan, belum diukur)

| Beban | Arus tipikal di 5 V |
|---|---|
| CYD (layar menyala, Wi-Fi/ESP-NOW) | 250–400 mA |
| ESP32-CAM (aktif, kamera hidup) | 180–300 mA (lampu flash tidak dipakai) |
| MAX30102 + DHT22 | kurang dari 30 mA |
| Satu servo MG90S bergerak | 150–300 mA, tertahan (stall) sampai sekitar 700 mA |
| **Puncak (satu servo + semua modul)** | **sekitar 1,4 A di 5 V ≈ 2,3 A dari baterai** (efisiensi boost sekitar 85 %) |

Dua sel 803040 paralel kira-kira 2000 mAh, jadi puncak 2,3 A sekitar 1,1 C. Masih di batas, tetapi hanya sesaat. Ukur arus asli dengan USB meter atau multimeter saat servo menekan foil.

## 2. Pemetaan pin

### ESP32-CAM (pengendali servo, DHT22, kamera)

| Pin | Fungsi | Catatan |
|---|---|---|
| 5V | Dari rel 5,11 V | Pin 5V, bukan 3V3 |
| GND | GND bersama | |
| **GPIO13** | Sinyal **servo 1** (wadah naik turun) | Bebas dipakai |
| **GPIO14** | Sinyal **servo 2** (kereta kiri kanan) | Bebas dipakai |
| **GPIO15** | Sinyal **servo 3** (pelatuk) | Pin strapping, bisa memberi sinyal singkat saat boot. Servo bisa sedikit berkedut |
| **GPIO2** | Data **DHT22** | Pin strapping. Resistor pull-up 10 kΩ ke 3V3. **Lepas kabel DATA saat memprogram** lewat FTDI dengan GPIO0 ke GND |
| 3V3 | VCC DHT22 | |

Pin yang **dihindari**: GPIO0 (mode program), GPIO4 (lampu flash/SD), GPIO12 (strapping tegangan flash, bisa gagal boot bila tinggi saat menyala), GPIO16 (PSRAM). Pin kamera internal (GPIO 5, 18, 19, 21, 22, 23, 25, 26, 27, 32, 34, 35, 36, 39) tidak boleh dipakai. Pin bebas yang tersisa hanya 2, 12, 13, 14, 15, jadi semua sudah terpakai.

### CYD ESP32-2432S028 (layar, jadwal, MAX30102)

| Pin | Fungsi | Catatan |
|---|---|---|
| VIN 5 V | Dari rel 5,11 V | Lewat konektor 5 V CYD |
| CN1 **IO27** | **SDA** MAX30102 | |
| CN1 **IO22** | **SCL** MAX30102 | |
| CN1 3V3 | VIN MAX30102 | |
| CN1 GND | GND MAX30102 | |
| Speaker bawaan (IO26) | Bunyi pengingat | Buzzer terpisah tidak wajib |

Layar, sentuhan, dan kartu SD memakai pin internal CYD, jangan dipakai lagi.

### Sensor

| Sensor | Pin | Catatan |
|---|---|---|
| **MAX30102** (di kantong jari `21`) | VIN 3V3, GND, SDA IO27, SCL IO22. INT tidak dipakai | Papan 20,5 × 15,5 mm, sisi chip menghadap jari. Kabel keluar lewat takik penutup `23` dan alur 6 mm di dasar kantong jari |
| **DHT22** (sensor saja) | pin 1 VCC 3V3, pin 2 DATA ke GPIO2 + pull-up 10 kΩ ke 3V3, pin 4 GND | Pin 3 tidak dipakai |
| **Servo 1/2/3** (MG90S) | Kabel coklat/hitam = GND, merah = rel 5,11 V, oranye/kuning = sinyal | Sinyal 3,3 V dari ESP32 biasanya cukup untuk MG90S. Bila servo bergetar, tambahkan resistor 330 Ω seri di sinyal |

### Komunikasi antar papan

CYD dan ESP32-CAM tidak memakai kabel data. Keduanya bertukar pesan lewat **ESP-NOW** (alamat MAC dipasangkan sekali saat setup). Isi pesan ada di [CARA_KERJA.md](CARA_KERJA.md).

## 3. Urutan menyalakan dan menguji

1. Rangkai jalur daya tanpa beban. Ukur output XL6009 = 5,11 V.
2. Tambah kapasitor, lalu CYD. Cek layar menyala.
3. Tambah ESP32-CAM. Cek tegangan rel tidak turun di bawah 4,8 V saat kamera hidup.
4. Sambung satu servo tanpa lengan. Uji posisi nol dan akhir. Ukur arus saat bergerak.
5. Sambung servo kedua dan ketiga, satu per satu.
6. Sambung MAX30102 dan DHT22. Pindai I2C di CYD (alamat 0x57 untuk MAX30102).
7. Baru pasang lengan, G1, engkol, tuas di mekanik.

## 4. Pembagian kabel di dalam casing

| Jalur | Dari → Ke | Catatan |
|---|---|---|
| Daya | Baterai dan XL6009 (dinding depan) → braket servo 1 (belakang atas), braket servo 2 (belakang bawah), kereta (servo 3) | Sisakan kabel sekitar 15 cm |
| Servo 1 | Braket `09`, jalur kabel 4 × 1,5 mm di blok kanan | |
| Servo 2 | Braket `08`, jalur kabel 4 × 1,5 mm di blok kanan | |
| Servo 3 | Kabel ikut bergerak bersama kereta di rel | Pakai kabel serabut halus, beri gelung supaya tidak tertarik |
| MAX30102 | Kantong jari `21` → turun ke dinding depan | Lewat penutup `23` |
| DHT22 | Kantong DHT22 di dinding depan | |

Kabel yang menyeberang dari dinding depan ke mekanik di belakang sebaiknya pakai konektor, supaya dinding depan bisa dibuka. Pastikan tidak ada kabel masuk jalur wadah, rack, atau roda gigi.

## 5. Yang belum ada

- Dudukan ESP32-CAM dan XL6009 + TP4056 di dalam kotak. Tempel sementara dengan double tape busa.
- Firmware yang memakai pemetaan pin di atas. Pemetaan ini usulan, jadi perbarui dokumen ini kalau pin diganti.
