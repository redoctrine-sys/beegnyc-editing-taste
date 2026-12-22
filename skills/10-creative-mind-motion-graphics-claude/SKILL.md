---
name: 10-creative-mind-motion-graphics-claude
description: Motion graphics hibrida AI/kode — fondasi desain dan aset kustom dulu, AI/kode menggerakkan, polish terakhir. Dari tutorial 10 Creative Mind yang baru terverifikasi di level judul/deskripsi; momen persis dan detail workflow-nya belum terbaca.
---

# 10 — Motion Graphics dengan AI/Kode (Creative Mind)

## Sumber dan status verifikasi

- Tutorial: *Create Insane Motion Graphics With Claude Better Than 89% Of
  The Editors* — Creative Mind
- URL: https://www.youtube.com/watch?v=tsGB-DIwZbo&t=316s
- Momen yang ditunjuk link: 5:16 — **isi momen tidak terbaca**.
- Status: `judul_deskripsi` — **lemah**. Yang terverifikasi hanya dari judul
  dan deskripsi: workflow-nya hibrida Claude + Remotion + After Effects,
  dipasangkan dengan design fundamentals dan custom visuals — bukan
  "prompt jadi video".
- Urutan yang tercatat dari deskripsi: fondasi desain dan aset kustom dulu,
  AI/kode menggerakkan, After Effects memoles. **[hati-hati: level deskripsi]**
- Contoh visual spesifik terverifikasi: tidak ada. Contoh audio: tidak
  terverifikasi.
- Klaim "better than 89% of the editors" adalah hype judul, **bukan fakta**
  dan bukan tolok ukur. Jangan dikutip sebagai hasil.
- Tidak relevan: tutorial Hindi yang ditautkan, promosi tool/diskon,
  konteks talking-head/Reels.

### Batas pemakaian skill ini

- **Boleh [hati-hati]**: premis hibrida di atas — AI/kode sebagai mesin
  gerak di atas fondasi desain dan aset kustom, dengan tahap polish manusia.
- **Tidak boleh**: mengklaim prompt, kode, pengaturan, atau langkah persis
  dari video; menyebut apa yang terjadi di 5:16; menjanjikan kualitas
  "mengalahkan editor" dari workflow ini.
- Seluruh prosedur di bawah adalah **[opini editor]** yang mengoperasikan
  premis tersebut. Nama tool (Claude/Remotion/After Effects) boleh diganti
  padanannya; yang dipegang adalah urutan keputusannya, bukan mereknya.

## Prinsip: yang membedakan bukan jumlah gerakan

What-breaks: tanpa fondasi desain dan aset kustom, motion hasil AI/kode
menjadi slop generik — semua elemen bergerak, tidak ada hierarki, penonton
tidak tahu harus melihat ke mana. Gerakan adalah penguat hierarki, bukan
penggantinya. Uji sederhananya: bekukan satu frame di tengah animasi.
Bila frame diam itu sudah tidak terbaca (apa yang penting, apa urutannya),
animasi tidak akan menyelamatkannya; ia hanya membuat kebingungan bergerak.

Tiga lapis keputusan, berurutan:

1. **Desain** — apa yang penting, urutan baca, palet, tipografi, ruang.
2. **Gerak** — apa yang masuk/keluar/berubah, kapan, dengan akselerasi apa,
   dan di mana mata harus mendarat.
3. **Polish** — easing halus, blur gerak seperlunya, bunyi, kompresi akhir.

AI/kode paling kuat di lapis 2 (menghasilkan dan mengulang gerakan secara
konsisten) dan membantu lapis 1 bila diberi token yang jelas. Lapis 1 dan
penilaian akhir lapis 3 tetap keputusan manusia.

## Prosedur [opini editor]

### 1. Kunci token desain sebelum generate apa pun

Tulis spesifikasi kecil yang akan diberikan ke AI/kode dan dipakai ulang di
semua scene:

- palet terbatas (warna latar, teks, aksen; aksen hanya untuk yang penting);
- tipografi: font, ukuran relatif judul/isi/label, berat;
- grid dan safe area: margin, posisi elemen berulang (judul, label, logo);
- hierarki: dalam satu frame, hanya satu elemen yang paling penting;
- gaya aset: ilustrasi/foto/ikon, garis/isi, tingkat detail.

Token yang sama di semua scene adalah pembeda "sistem" versus "hasil
generate lepas". Bila tiap scene palet dan posisinya bergeser sendiri,
video terasa dibuat banyak tangan.

### 2. Siapkan aset kustom

- Aset yang membawa identitas (logo, karakter, diagram khas, data asli)
  dibuat/disiapkan manusia; jangan minta generator mengarangnya.
- Aset generik (bentuk dasar, ikon umum) boleh dari kode/library, asal
  gayanya mengikuti token.
- Periksa lisensi aset dan font sebelum dipakai, bukan sesudah render.

### 3. Tulis beat gerak per scene

Untuk tiap scene, satu kalimat: penonton melihat apa dulu, lalu apa yang
berubah, dan keadaan akhir yang harus sempat dibaca. Gerakan tanpa
perubahan informasi/emosi adalah dekorasi — hapus atau jadikan diam.

Tetapkan juga **jangkar**: elemen yang tetap di posisi sama antar-scene
(judul, subjek utama) supaya mata tidak mencari ulang tiap perpindahan.

### 4. Generate/gerakkan dengan kode, iterasi kecil

- Minta AI/kode mengerjakan satu scene atau satu pola gerak per iterasi,
  dengan token dan beat tertulis di brief-nya — bukan "buat animasi keren".
- Pola yang berhasil dijadikan komponen/fungsi yang dipakai ulang
  (masuk teks, sorot angka, pindah scene), bukan digenerate ulang dengan
  hasil berbeda tiap kali.
- Simpan versi yang lulus; iterasi berikutnya mengubah satu variabel
  (timing, easing, posisi) supaya sebab-akibat perbaikan jelas.

### 5. Timing dan settle

- Gerakan punya akselerasi masuk dan **settle**: berhenti cukup lama untuk
  dibaca sebelum gerakan berikutnya. Animasi yang tidak pernah diam tidak
  pernah selesai menyampaikan.
- Durasi mengikuti jumlah informasi: label satu kata boleh cepat, diagram
  butuh hold. Bila penonton harus menonton ulang untuk membaca, timing-nya
  gagal — bukan penontonnya yang lambat.
- Satu gerakan besar pada satu waktu; gerakan kecil pendukung boleh
  bersamaan asal tidak merebut hierarki.

### 6. Polish manusia

- Haluskan easing, samakan rasa gerak antar-scene, rapikan tepi dan
  anti-alias, tambahkan bunyi seperlunya (klik/whoosh mengikuti massa dan
  kecepatan elemen, bukan di semua gerakan).
- Tahap ini boleh di After Effects atau padanannya; intinya ada penilaian
  mata manusia sebelum render final, bukan langsung ekspor hasil generate.

## Contoh penerapan [contoh buatan, bukan dari video]

- **Explainer data:** token palet 3 warna, satu font; aset kustom berupa
  diagram asli; kode menganimasikan batang grafik naik satu per satu
  mengikuti urutan narasi, angka akhir hold 1 detik. Yang bergerak hanya
  data yang sedang dibicarakan.
- **Judul bab berulang:** komponen judul yang sama dipakai 6 kali, hanya
  teks dan nomor bab berganti. Konsistensi komponen adalah identitasnya.
- **Launch produk:** UI asli sebagai aset, kode menggerakkan sorotan dari
  fitur ke fitur mengikuti beat naskah; polish menambahkan bunyi klik
  halus dan settle di layar hasil.

## QC anti-slop [opini editor]

1. **Freeze-frame test:** pause di tengah tiap scene; hierarki terbaca diam?
2. **Mute test:** urutan informasi terbaca tanpa narasi/musik?
3. **Small-screen test:** teks terkecil terbaca di lebar ponsel?
4. **Token audit:** palet/font/posisi elemen berulang sama di semua scene?
5. **Gerak audit:** daftar semua yang bergerak; tiap gerakan punya beat
   yang dilayani. Gerakan tanpa beat dihapus.
6. **Settle test:** tiap keadaan akhir sempat dibaca sebelum berubah.
7. **Aset audit:** tidak ada aset karangan generator untuk hal yang harus
   akurat (logo, wajah, data, teks penting); lisensi bersih.

## Anti-pattern

- Prompt sekali jadi lalu ekspor tanpa token, tanpa aset kustom, tanpa QC.
- Semua elemen bergerak bersamaan supaya terasa "hidup".
- Gaya visual berganti tiap scene mengikuti hasil generate terakhir.
- Teks penting digenerate sebagai gambar (salah eja, tidak bisa diedit,
  tidak terbaca) padahal bisa dirender sebagai teks asli.
- Mengutip angka hype judul sebagai bukti kualitas workflow.

## Yang wajib dicek live sebelum skill ini diperkuat

- Isi momen 5:16 dan urutan workflow yang benar-benar ditunjukkan.
- Bagaimana ia membagi kerja Claude/Remotion/After Effects dalam praktik,
  dan design fundamentals apa yang ia sebut secara eksplisit.
- Contoh hasil akhir yang ditampilkan, untuk menilai klaim judulnya.

Sampai cek itu dilakukan, skill ini adalah premis hati-hati plus prosedur
editor — bukan ringkasan tutorial dan bukan janji hasil.
