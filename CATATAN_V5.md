# ARTA-C v5 — mekanisme wadah, rack, dan roda gigi (sudah diuji tabrakan di Blender)

## Yang salah di desain lama
- Servo 1 di braket lama (09) berjarak ±39 mm dari G2, padahal G1 harus berkait ke 12T (jarak 26 mm). Roda gigi tidak akan pernah berkait.
- Wadah belakang tidak punya rack sama sekali.
- G1 40T tidak muat di antara dinding kiri dan wadah (butuh 42 mm, tersedia 41 mm).
- Celah pemandu kiri/kanan dan tutup atas tidak sesuai tebal wadah + rack.

## Part baru yang perlu dicetak (folder stl_urut, awalan v5)
| File | Isi | Bahan | Jml |
|---|---|---|---|
| 19_wadah_belakang | Wadah belakang + rack m1 di sisi kiri, satu potong 119,25 x 176 | PLA | 1 |
| 10_gear_G1 | G1 44 gigi, m1, lubang spline Ø5,2 (ujung servo Ø5,0 + toleransi 0,2) | PETG | 1 |
| 11_gear_G2 | G2 dengan 12T diperpanjang jadi 10 mm (total tebal 14,6) | PETG | 1 |
| 09_braket_servo1 | Braket servo 1, pakai lubang dinding belakang yang sama | PLA | 1 |
| 13_pemandu_kiri | Jalur kiri untuk wadah + rack | PLA | 1 |
| 14_pemandu_kanan | Jalur kanan (180 mm, taruh diagonal di bed) | PLA | 1 |
| 15_landasan | Landasan jarak 25,0 mm, 4 celah miring "/", ruang jatuh kapsul di belakang | PLA | 1 |
| 01-A_dinding_atas | Tutup atas: celah 119,75 x 10,5 dengan bibir miring 0,8 mm | PLA | 1 |
Wadah depan tetap 20 (sudah lolos uji).

## Celah (kelonggaran) wadah saat masuk dan turun
- Kiri-kanan: 0,25 mm tiap sisi (tutup atas, pemandu kiri ke ujung gigi rack, pemandu kanan ke tepi wadah).
- Depan-belakang di pemandu: 0,5 mm tiap sisi. Ke landasan: 0,5 mm.
- Tutup atas sisi depan 1,4 mm → kubah boleh setinggi maksimal ±7,7 mm dari papan.
- Rack: gigi ditipiskan 0,1 mm (backlash ±0,9° di G2). Di Blender: 0 mm³ tumpang tindih dari 0° sampai 165°.

## Firmware servo 1 (berubah karena G1 sekarang 44T)
- 66 mm per radian = 1,152 mm per derajat; 1 baris (24,8 mm) = 21,53°.
- Baris 1 ≈ 21,0° (kalibrasi ±3°), baris k = 21,0 + 21,53 x (k-1); baris 7 ≈ 150,2°. 0° = masuk/keluar wadah.
- Titik patuk (tengah landasan) di tinggi z = 186,5 mm dari lantai.

## Baut
- G2: M3 x 45 (dinding 3 + G2 gabung spacer 31,9 + ring + mur nyloc). Spacer 12 sudah digabung ke 11.
- Braket servo 1, pemandu kiri, landasan: M3 x 10 dari luar dinding belakang (lubang lama dipakai).
- Pemandu kanan: M3 x 8 dari luar dinding kanan (lubang lama).
- Tutup atas: M3 x 10 countersink ke blok sudut TL/TR.

## Belum selesai
- Kereta (04), pelatuk, engkol, tuas, braket 08, dan corong (16-A, 16-B) sudah didesain ulang (lihat DAFTAR_FILE). GAMBAR_TEKNIK dan PDF masih versi lama.
- Semua part mekanisme baru baru diuji di Blender, belum diuji fisik.
- (Sudah selesai) Lubang baut dinding dan blok sudut: 25/25 bertemu pasangannya, dinding memakai sambungan tab/puzzle. Lihat DAFTAR_FILE.md.
- Dudukan ESP32-C3 belum ada.
- Batas servo 1: maksimum 152° (braket servo 2 di bawah wadah).

- 09_braket_servo1 disesuaikan dengan ukuran servo MG90S hasil ukur (jendela 23,6 x 12,0 mm; kabel di samping bawah servo membuat panjang total 23 mm; 04 dan 08 ikut dilebarkan). Servo 2 dan 3 menunggu desain ulang kereta.

- 01-G (dinding kanan bawah): lubang cas USB-C dibuat cekungan 13,0 x 7,5 mm dari luar (kedalaman 2,2 mm) untuk rumah karet kabel (sekitar 10 x 6 mm). Sisa dinding dalam 0,8 mm tetap ada sebagai penahan dengan bukaan 10 x 5 mm untuk colokan logam. Cetak ulang 01-G.

- Ujung putar servo MG90S diukur Ø5,0 mm, tinggi 3,5 mm. Lubang spline diperbarui menjadi Ø5,0 mm: 06 engkol (kantong 3,8 mm, naboh ditebalkan ke 5,3 mm), 07 tuas (kantong 3,6 mm), 10 G1 (tembus 5 mm). Cetak ulang 06, 07, 10 dan 01-G.

- 04_kereta (perbaikan pelatuk): pemandu atas pelatuk diperpanjang sepanjang seluruh langkah (sebelumnya pelatuk lepas dari pemandu atas setelah 3 mm pertama dan hanya bergantung pada baut engkol). Celah rel 03 dilonggarkan dari 0,3 ke 0,5 mm. Cetak ulang 04.

- 05_pelatuk: celah pin dilebarkan dari 3,4 ke 4,2 mm. Pin penghubung engkol ke pelatuk kini cetak (26-C_pin_pelatuk, 4 buah sebagai cadangan): poros Ø3,3 mm, kepala Ø6,0 x 1,6 mm, panjang total 11,3 mm. Lubang pin di engkol (06) menjadi Ø3,5 mm dalam 5,4 mm, pin dilem CA di ujung poros. Cetak ulang 05, 06 dan cetak 26-C (PETG, 100% infill, berdiri kepala di bawah).

- 01-H (dinding kanan atas): saklar geser vertikal. Ukuran badan dari pengguna sudah termasuk toleransi: 12,8 (p) x 7,0 (l) x 6,5 (t) mm, dipakai apa adanya sebagai ruang dalam rangka. Pentolan 4 x 4 x 5 mm diberi toleransi 0,5 mm per sisi: celah 5,0 (y) x 9,0 (z) mm. Rusuk 1,5 mm tinggi 4 mm, pusat y 11,0 z 123,0 mm. Cetak ulang 01-H.

- 06 engkol dan 07 tuas: lubang baut di sumbu servo dibuat Ø3,4 mm untuk baut Ø3 mm (sebelumnya Ø2,2). Cetak ulang 06 dan 07.

- Toleransi lubang ujung servo ditambah 0,2 mm: kantong spline 06, 07 dan lubang 10 menjadi Ø5,2 mm. Cetak ulang 06, 07, 10.

- 27_baut_cetak_M3x10 (BARU): 12 baut countersink cetak (10 dipakai + 2 cadangan) untuk dinding belakang: kepala Ø6,2 (kerucut 90° ke lubang countersink Ø6,58), leher Ø2,7 di dinding, ulir kasar pitch 1,0 mm (Ø luar 3,1 / inti 2,2) sepanjang 7 mm, total 10 mm, alur silang di kepala. Masuk ke lubang pilot Ø2,6 (ulir memotong sendiri). Dicetak kepala di bawah, tegak. Cocok untuk: sudut bawah 02-A/02-B, pemandu kiri 13, braket servo 1 (09), braket servo 2 (08), landasan 15 (2 lubang atas).

- 27-B_paku_cetak_M3x10 (BARU, alternatif tanpa ulir): 12 paku cetak untuk dinding belakang, dilem (Altco/CA). Kepala Ø6,2 kerucut 90°, leher Ø2,7 di dinding, batang Ø2,3 ke lubang pilot Ø2,6, 3 alur lem, panjang 10 mm. Cetak kepala di bawah, tegak. Lubang yang dipakai sama dengan 27_baut_cetak_M3x10.

- 01-H (saklar, revisi 2): dinding di belakang saklar ditipiskan dari dalam. Kantong badan 12,8 x 7,0 diperdalam sampai x166,8, tersisa kulit 1,2 mm di luar. Badan saklar maju 1,8 mm, jadi pentolan 5 mm menonjol sekitar 3,8 mm dari permukaan luar (sebelumnya 2 mm). Cetak ulang 01-H.

- 09_braket_servo1 (revisi): jendela badan servo dilebarkan dari 23,6 x 12,0 menjadi 24,2 (panjang, x) x 12,9 (lebar, z). Model servo MG90S ternyata lebar 12,2 dan panjang 22,8, jadi jendela 12,0 yang lama memang menjepit. Sisa celah sekitar 0,6 mm di panjang dan 0,35 mm per sisi di lebar. Cetak ulang 09.

- 08_braket_servo2: ditambah jalur kabel di muka belakang kedua blok ujung (menghadap dinding belakang): lebar 4,0 mm (z 9,5-13,5, pusat servo) x dalam 1,5 mm, dari tepi jendela badan sampai tepi luar braket, hanya di sisi kanan (x besar, blok x 109,55-117). Blok kiri polos. Cetak ulang 08.

- 21_kantong_jari (revisi sensor MAX30102, bukaan kecil): papan MAX30102 20,5 x 15,5 x 2,3 mm (2,8 mm dengan chip) masuk kantong 21,0 x 16,0 dari luar dinding bawah, posisi landscape (sisi 20,5 melintang jari), sisi komponen menghadap jari. Chip di tengah papan. Lantai rongga dinaikkan rata (+0,9 mm di tengah) jadi bantalan plastik tebal 0,6 mm menutup seluruh papan; hanya bukaan 6,6 x 6,6 mm di tengah yang memperlihatkan chip, ujung chip 0,1 mm di bawah permukaan bantalan. Jari menyentuh plastik dan chip, bukan papan. Papan direkatkan lem tembak di tepi. Cetak ulang 21.

- 09_braket_servo1 (jalur kabel): ditambah jalur kabel 4,0 mm lebar x 1,5 mm dalam di muka belakang blok kanan (x besar), setinggi pusat servo (z 169-173), dari tepi jendela badan sampai tepi luar braket. Blok kiri polos. Cetak ulang 09.

- 22_penahan_talang (baru, dari balok putih lama X_corong_belakang): rak datar 3 mm (102,6 x 18,8 mm) di z = 30-33 mm yang menjepit keempat sirip talang 16-A dari samping. Empat slot 2,1 mm (sirip 1,6 mm + celah 0,25 mm per sisi) terbuka ke belakang, tulang rak di depan (y 31-36,7). Menahan sirip supaya tidak miring ke kiri-kanan. Dipasang dari depan sebelum dinding depan, lalu lem Altco di tiap sirip. Cetak rebah, tanpa support.

- 16-B_luncur_depan (revisi lebar): bagian depan dilebarkan sesuai lubang keluar di 01-E (lubang x 17,0-46,75 mm, tinggi 11,0-32,75 mm). Dinding kiri dipindah ke x = 17,25 (sepanjang peluncur), dinding kanan depan ke x = 46,5, jadi lebar dalam depan sekitar 26 mm (dulu 12 mm). Celah 0,25 mm ke tepi lubang. Dinding kanan melebar hanya sampai y = 21,6 lalu ditutup pelat, karena pemandu kiri (13) mulai di y = 22,6. Cetak tetap rebah di sisi kiri tanpa support. Cetak ulang 16-B. Sisa objek putih lama X_corong_depan masih menimpa model ini di Blender, tidak ikut dicetak.

- 27-C_paku_poros_G2 (BARU, pengganti baut M3 x 45 + ring + mur nyloc di poros G2): 4 paku cetak (1 pelat, 3 cadangan). Kepala Ø6,2 x 1,6 mm di luar dinding belakang, leher Ø3,2 mm x 3 mm di lubang dinding (2 alur lem), poros Ø3,0 mm di G2 (lubang G2 Ø3,4 jadi G2 berputar bebas), ujung depan berbentuk kait belah (Ø3,9 mm, belahan 0,9 mm x 9,8 mm) yang menjepit muka depan G2 dengan celah aksial 0,3 mm. Panjang total 39,4 mm. Cetak rebah (sumbu horizontal, belahan tegak) supaya lengan kait kuat searah lapisan. Dipasang dari luar dinding setelah G2 di tempat, tekan sampai kepala menempel dinding, lem Altco hanya di leher dinding (jangan kena G2). Di Blender: 0 mm3 tumpang tindih dengan 01-D dan G2. Kepala menonjol 1,6 mm di luar dinding belakang (lubang G2 tidak punya countersink).

- 23_penutup_max30102 (BARU, revisi bentuk papan): sumbat penutup kantong papan MAX30102 di 21_kantong_jari, 2 buah (1 cadangan). Pelat polos 20,7 x 15,7 x 4,0 mm seperti papan (kantong 21,0 x 16,0, celah 0,15 mm per sisi, tepi depan dichamfer 0,4 mm), tanpa rusuk. Di tepi bawah ada takik kabel 6,6 x 3,0 mm menembus pelat, dan di punggung ada kotak penutup kabel 10,6 x 5,3 x 1,5 mm (menonjol 1,5 mm ke luar mulut kantong) yang menutupi takik dan alur kabel bawaan kantong jari. Kabel turun lewat alur 6 mm di dasar kantong jari. Dipasang dari luar sampai muka depan menyentuh punggung papan, lalu titik lem di tepi. Cetak muka depan (sisi papan) di bawah; support hanya untuk lidah kotak kabel kecil. Di Blender: 0 tumpang tindih dengan 21.
