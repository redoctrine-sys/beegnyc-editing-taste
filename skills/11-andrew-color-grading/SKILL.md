---
name: 11-andrew-color-grading
description: Urutan keputusan color grading — color management dulu, tahan highlights, mute warna lingkungan, pop satu-dua warna, grain jauh dari mid-tone. Dari tutorial 11 Andrew yang pemetaan ID dan momennya probable; angka slider-nya tidak boleh disalin mentah.
---

# 11 — Color Grading: Muted Semua, Pop Satu Warna (Andrew)

## Sumber dan status verifikasi

- Entri: Andrew color — kandidat *Cinematic Color Grading Made Simple*
  (**probable**, belum pasti ID ini adalah video tersebut)
- URL: https://www.youtube.com/watch?v=RNwucCAbc-Q&t=186s
- Momen yang ditunjuk link: 3:06 — **probable** berada di antara pembahasan
  contrast/color boost (2:58) dan warna muted dengan satu-dua warna pop
  (3:11) menurut breakdown transkrip kandidat.
- Status: `transkrip_breakdown_probable` — **sedang-lemah**. Isi urutan
  grading di bawah terbaca dari breakdown transkrip video kandidat, tetapi
  pemetaan kandidat ↔ ID dan posisi momennya belum dibuktikan dari halaman
  video langsung. Karena itu skill ini **pendukung**, bukan aturan kuat.
- Contoh visual tercatat: halaman color DaVinci Resolve, contrast/color
  boost, grain; contoh hue pop adalah merah.
- Keputusan audio: tidak ada. Catatan samping sumber: sketch LUT
  over-promise (menjanjikan berlebihan).
- Tidak relevan: jualan LUT, white balance kamera, XML Premiere, sketch.

### Batas pemakaian skill ini

- **Boleh [hati-hati]**: urutan keputusan dan hubungan muted-versus-pop
  di bawah.
- **Tidak boleh**: menyalin angka slider sebagai resep; mengklaim judul/ID
  sudah pasti; mengutip kalimat Andrew.
- Penjelasan *kenapa* tiap langkah bekerja dan prosedur QC adalah
  **[opini editor]**.

## Urutan keputusan yang tercatat [hati-hati: breakdown probable]

1. **Color management disesuaikan dengan layar tujuan** sebelum menilai
   warna apa pun.
2. **One-click grade** sebagai titik mulai (bukan hasil akhir).
3. **Highlights −50** (ditahan/diturunkan).
4. **Gamma naik, lift turun** (tengah diangkat, hitam diperdalam).
5. **Color boost −2** (saturasi keseluruhan diturunkan sedikit).
6. **Hue vs Sat: pop satu warna** — satu hue dinaikkan saturasinya secara
   selektif sementara sisanya tetap muted.
7. **Grain dijauhkan dari mid-tone.**

Angka −50 dan −2 adalah nilai yang tercatat untuk footage contohnya.
Footage lain, kamera lain, dan ruang warna lain akan membutuhkan nilai
lain. Yang dipindahkan adalah **arah dan urutannya**, bukan angkanya.

## Kenapa urutan ini bekerja [opini editor]

- **Color management dulu:** menilai warna di ruang yang salah berarti
  semua keputusan sesudahnya mengoreksi kesalahan tampilan, bukan gambar.
  What-breaks: grade yang "pas" di monitor edit berubah di layar penonton.
- **Highlights ditahan:** area paling terang adalah yang pertama merebut
  mata dan yang pertama kehilangan detail. Menahannya memberi ruang bagi
  subjek dan teks untuk memimpin, dan mencegah langit/lampu putih meledak.
- **Gamma naik + lift turun:** kontras dibangun dari dua arah — tengah
  gambar (tempat wajah dan subjek berada) lebih terang dan terbaca, hitam
  tetap pekat sehingga gambar tidak terasa pudar. Ini kontras yang menjaga
  keterbacaan, bukan kontras yang menghancurkan bayangan.
- **Saturasi global turun, satu hue naik:** perhatian diarahkan oleh
  kelangkaan. Bila semua warna jenuh, tidak ada yang pop dan mata tidak
  diarahkan ke mana pun. Mute lingkungan dulu, lalu beri satu (maksimal
  dua) warna hak untuk menonjol — warna itu sebaiknya warna yang memang
  memimpin cerita: produk, pakaian subjek, tanda bahaya, elemen merek.
- **Grain jauh dari mid-tone:** mid-tone adalah tempat wajah, kulit, dan
  teks berada. Grain di sana merusak keterbacaan dan terasa sebagai kotoran
  di subjek; grain di bayangan/highlight memberi tekstur film tanpa
  mengganggu pusat perhatian.

Prinsip payungnya: **grade adalah flavor terakhir.** Cahaya dan kontras
yang benar di gambar asal mengalahkan grade apa pun; grade yang dipakai
untuk menyelamatkan gambar gelap/kontras rusak biasanya hanya memindahkan
masalahnya.

## Prosedur menerapkan [opini editor]

1. **Tetapkan layar tujuan** dan color management-nya. Semua penilaian
   sesudah ini mengacu ke sana.
2. **Samakan antar-shot dulu (shot matching)** sebelum look: shot-shot dalam
   satu scene harus terasa satu dunia. Look yang bagus di satu shot tetapi
   melompat antar-shot terasa sebagai kesalahan.
3. **Titik mulai netral:** koreksi dasar sampai gambar jujur (tidak terlalu
   gelap/terang, highlights tidak meledak). One-click/LUT boleh sebagai
   titik mulai; jangan berhenti di sana dan jangan percaya janji "satu klik
   jadi sinematik" — catatan sumber sendiri menyebutnya over-promise.
4. **Bentuk kontras:** tahan highlights, angkat tengah seperlunya, pekatkan
   hitam seperlunya. Cek wajah dan teks tetap terbaca di tiap langkah.
5. **Mute global:** turunkan saturasi keseluruhan sampai lingkungan tenang.
   Berhenti sebelum kulit terlihat mati — kulit adalah alarm saturasi
   paling sensitif. **[opini editor]**
6. **Pilih warna pop:** satu hue yang memimpin cerita. Naikkan selektif
   (Hue vs Sat atau padanannya). Periksa warna itu tidak ikut mengangkat
   benda lain yang tidak dimaksud (mis. pop merah ikut memerahkan kulit).
7. **Tekstur terakhir:** grain/tekstur sesudah warna selesai, dijauhkan dari
   mid-tone, dan konsisten antar-shot. Grain yang berubah-ubah antar-shot
   terasa sebagai noise, bukan gaya.
8. **Konsistensi look:** urutan dan rasa yang sama untuk seluruh video.
   Perubahan grade antar-bagian hanya bila perubahan rasa itu adalah beat
   cerita (mis. masa lalu vs masa kini) dan disengaja terlihat.

## Contoh penerapan [contoh buatan, bukan dari video]

- **Vlog kota:** bangunan dan jalan di-mute ke abu-abu hangat; jaket merah
  subjek satu-satunya warna pop. Mata mengikuti subjek di keramaian tanpa
  perlu zoom.
- **Produk:** latar dan meja netral muted; warna produk di-pop. Bila semua
  properti ikut jenuh, produk kehilangan keistimewaannya.
- **Dokumenter arsip + kini:** arsip lebih muted dan grain lebih terasa di
  bayangan; kini lebih bersih dengan satu warna pop yang sama sebagai
  benang penghubung.

## QC [opini editor]

1. **Squint test:** kecilkan mata/blur-kan pratinjau; elemen paling menonjol
   harus elemen yang memang memimpin cerita. Bila yang menonjol adalah
   langit atau papan iklan, pop-nya salah alamat.
2. **Kulit test:** wajah tidak oranye, tidak abu-abu mati, tidak ikut warna
   pop.
3. **Teks test:** teks/label di atas gambar tetap terbaca; highlights di
   belakang teks tidak meledak.
4. **Antar-shot test:** putar scene utuh; tidak ada lompatan terang/warna
   yang tidak disengaja.
5. **Layar lain test:** cek di ponsel dan di layar yang lebih gelap/terang
   dari monitor edit. Grade yang hanya bekerja di satu monitor belum selesai.
6. **Grain test:** pause di wajah; mid-tone bersih, tekstur terasa di
   bayangan/highlight.

## Anti-pattern

- Menyalin angka slider tutorial ke footage lain sebagai resep.
- Semua warna jenuh lalu berharap subjek menonjol sendiri.
- Pop warna yang tidak berhubungan dengan cerita hanya karena terlihat
  "sinematik".
- Grain merata termasuk di wajah dan teks.
- LUT satu klik sebagai hasil akhir; grade berbeda-beda tiap shot tanpa
  alasan beat.
- Menilai warna sebelum color management layar tujuan beres.

## Yang wajib dicek live sebelum skill ini diperkuat

- Apakah ID `RNwucCAbc-Q` benar *Cinematic Color Grading Made Simple* dan
  siapa kreatornya.
- Isi sekitar 3:06 langsung dari video; apakah urutan dan angka di atas
  persis seperti breakdown-nya.
- Konteks footage contohnya (kamera/ruang warna), supaya arah keputusan
  bisa dinilai tanpa menebak kondisi awalnya.

Sampai cek itu dilakukan, perlakukan skill ini sebagai pendukung
berlabel probable: urutan keputusannya boleh dipakai hati-hati, angkanya
tidak boleh diwariskan.
