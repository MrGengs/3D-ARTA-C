# Daftar file STL ARTA-C

Aturan nama: **nomor kelompok - huruf urutan _ nama part**. Total 40 file STL (pembaruan 29 Nov 2026). Semua file sudah diaudit (satu bagian utuh, 0 non-manifold, tanpa permukaan dobel). 25 lubang baut dinding sudah diuji bertemu pasangannya.

## Kotak (dinding), sambungan tab/puzzle antar dinding
| File | Isi |
|---|---|
| 01-A_dinding_atas | Tutup atas, celah wadah |
| 01-B_dinding_bawah | |
| 01-C_dinding_belakang_bawah, 01-D_dinding_belakang_atas | |
| 01-E_dinding_depan_bawah | Layar CYD rata dinding, DHT22, LiPo 2 x 803040, kotak IP5306 |
| 01-F_dinding_depan_atas | ESP32-CAM |
| 01-G_dinding_kanan_bawah | Lubang USB-C tegak |
| 01-H_dinding_kanan_atas | Saklar geser 12,5 x 6,5 |
| 01-I_dinding_kiri_bawah, 01-J_dinding_kiri_atas | Polos |

## Blok sudut (perhatikan posisi pasang)
- 02-A_sudut_bawah_kiri: lubang tegak menghadap BAWAH
- 02-B_sudut_bawah_kanan: lubang tegak menghadap BAWAH
- 02-C_sudut_atas_kanan
- 02-D_sudut_atas_kiri

## Mekanisme wadah
09_braket_servo1, 10_gear_G1 (44T, PETG), 11_gear_G2 (36T + 12T + spacer menyatu, PETG, tinggi 31,9 mm), 13_pemandu_kiri, 14_pemandu_kanan, 15_landasan

## Wadah
- 19_wadah_belakang (dengan rack), 20_wadah_depan (28 jendela)
- 26-A_pasak_1.9mm (8 pcs) dan 26-B_pasak_2.0mm (8 pcs): cetak keduanya, pakai yang pas

## Layar dan sensor
- 17_klem_layar (4 pcs: 2 pendek di sisi USB layar, 2 panjang di seberangnya)
- 21_kantong_jari (PLA hitam): kantong papan MAX30102 20,5 × 15,5 mm, bantalan 0,6 mm, bukaan chip 6,6 × 6,6 mm

## Mekanisme pelatuk (siap cetak)
03_rel_kereta (tetap), 04_kereta, 05_pelatuk, 06_engkol_servo3, 07_tuas_servo2, 08_braket_servo2.
- Servo 3 digantung di kereta (kuping servo dijepit 2 sekrup M2 ke pelat kereta), engkol ber-sekrup M2 di spline, pin = 26-C_pin_pelatuk cetak (poros Ø3,3 mm masuk lubang engkol Ø3,5 mm dengan lem CA, kepala Ø6 mm menahan pelatuk, tanpa baut dan ring).
- Servo 2 di bawah wadah (braket 08, 2 sekrup ke dinding belakang + 2 sekrup M2 ke kuping), tuas 07 panjang dengan pin tegak yang masuk alur di kereta.

## Corong baki (kaplet jatuh)
- 16-A_talang_belakang: talang miring di belakang wadah, menampung kaplet dari landasan (rebah, tanpa support)
- 16-B_luncur_depan: peluncur selebar lubang keluar di 01-E (sudah dilebarkan), plus awal talang. Sambung ke 16-A dengan lem di x = 50,2 mm

## Batas firmware servo 1
Maksimum 152 derajat (di atas itu wadah menabrak braket servo 2). Baris 1 ≈ 21°, +21,53° per baris, baris 7 ≈ 150°.

## Data servo MG90S (hasil ukur jangka sorong)
- Badan 22,5 x 11,5 mm, tinggi dasar sampai atas badan 24 mm, tinggi total sampai ujung gerigi 28 mm
- Kuping: tebal 2 mm, total 32 mm, lubang bulat Ø3 mm, dasar badan sampai atas kuping 19,5 mm
- Lingkaran hitam di atas badan Ø11 mm (menempel di ujung badan), gerigi logam (ujung putar) Ø5,0 mm, tinggi 3,5 mm di atas lingkaran Ø11 mm (total 5,5 mm dari ujung badan)
- 09_braket_servo1 sudah disesuaikan: jendela badan 23,6 x 12,0 mm (kabel di samping bawah servo membuat panjang total 23 mm; jendela 08 dan celah badan di 04 juga dilebarkan), poros tepat pada pusat G1. Jarak antar lubang kuping masih perkiraan 27,8 mm


## Part tambahan
- 27_baut_cetak_M3x10: 12 baut cetak M3 x 10 countersink untuk dinding belakang (satu plat 4 x 3, kepala di bawah)

- 27-B_paku_cetak_M3x10: 12 paku cetak (alternatif baut, dilem) untuk dinding belakang, satu plat 4 x 3
- 22_penahan_talang: rak datar penahan horizontal untuk sirip talang 16-A (slot menjepit 4 sirip). Cetak rebah, tanpa support. Lem ke sirip dengan Altco
- 27-C_paku_poros_G2: 4 paku poros G2 (pengganti M3 x 45 + mur), ujung kait belah, cetak rebah, lem Altco hanya di leher dinding
- 23_penutup_max30102: 2 sumbat penutup kantong papan MAX30102 (pelat seperti papan + kotak penutup kabel di bawah, cetak muka papan di bawah)
