# jelajah demak 3d

game web 3d menjelajahi kabupaten demak naik motor, dibuat untuk tuan muhamad rafi.
peta jalannya dari data asli openstreetmap (© kontributor openstreetmap, lisensi odbl),
pusat di masjid agung demak (-6.8946963, 110.6373455).

## cara main

- buka `index.html` di browser (perlu folder `assets/` di sebelahnya, isinya three.js).
- tekan tombol **mulai jalan**.
- bebas keliling: alun-alun, simpang enam, jalan pantura semarang–kudus, sampai desa dan
  kecamatan lain (karangawen, mranggen, sayung, gajah, dempet, bonang, wedung, dll).
  nama desa/kecamatan terdekat muncul di layar dan sebagai label melayang.

## kontrol

- keyboard: `w a s d` atau tombol panah untuk gas, rem/mundur, dan belok.
- layar sentuh: tombol gas, rem, kiri, kanan di bawah layar.
- tombol kamera: ganti jarak kamera. tombol klakson: bunyi klakson.
- tombol ulang: balik ke titik awal dekat masjid agung.

## isi dunia

- 9.035 ruas jalan asli openstreetmap: jalan utama se-kabupaten + jalan lokal pusat kota,
  aspal abu gelap dengan marka tengah putus-putus.
- 6.089 bangunan asli (disampling dari 68 ribu bangunan osm dalam radius 9 km),
  kotak dinding krem dengan atap genteng cokelat/merah, digambar instanced per chunk.
- 1.422 nama tempat (kota, desa, dusun), sungai, dan petak sawah dari data osm.
- masjid agung atap tumpang tiga + serambi tiang putih, menara baja lattice + bulan sabit,
  alun-alun + bendera berkibar, kantor bupati, tulisan simpang enam demak.
- motor matic dengan bagian bergerak terpisah: ban depan/belakang berputar, setang belok,
  badan miring saat menikung. warga jalan kaki dan kendaraan lalu lalang
  (motor, mobil, becak, andong) mengikuti jalan asli.
- minimap dari data jalan asli + kompas utara.

## performa

- pixelratio dikunci 1, tanpa shadow map (bayangan blob), material lambert/basic.
- dunia dibagi chunk 1,2 km; hanya chunk dalam radius ±2,9 km dari pemain yang digambar,
  sisanya disembunyikan. fog menutup jarak pandang.
