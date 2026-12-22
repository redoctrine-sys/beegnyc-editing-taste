---
name: 10-creative-mind-motion-graphics-claude
description: Motion graphics hibrida AI/kode — fondasi desain dan aset kustom dulu, AI/kode menggerakkan, polish terakhir.
---

# 10 — Motion Graphics dengan AI/Kode (Creative Mind)

## Kartu skill

| | |
|---|---|
| Fungsi | Workflow hibrida: fondasi desain dan aset kustom dulu, AI/kode menggerakkan, polish manusia terakhir |
| Kapan pakai | Explainer grafis/data yang butuh animasi konsisten banyak scene; hasil generate terasa slop generik |
| Use case | Animasi peta dan angka untuk video sejarah: token palet/tipografi/grid dikunci, kode menggerakkan panah dan label |
| Input | Brief satu scene, token desain, aset kustom, hierarki informasi yang harus terbaca |
| Output | Token desain tertulis + aset kustom + scene motion yang hierarkinya tetap terbaca saat frame dibekukan |
| Skill terkait | 11 warna · 05 beat |
| Status sumber | Baris 10 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-19 satu peta satu pertanyaan/label=diucapkan (hipotesis); LF-05 satu kalimat satu gerakan; LF-24 toggle darat; LF-18 humanize lines.
- **Workflow tambahan:** Scene motion dirancang per pertanyaan: satu scene menjawab satu pertanyaan, label tampil hanya yang diucapkan, gerakan kamera mengikuti kalimat. Scene grafik diselingi manusia/darat sebelum terasa datar.
- **Angka uji [usulan uji]:** Satu gerakan kamera per kalimat VO; label ditahan N kata/3 + 1 dtk; uji batas 60–90 dtk grafik terus-menerus sebelum toggle.
- **Anti-pattern tambahan:** Semua label tampil sekaligus; animasi berjalan saat penonton harus membaca; grafik 10 menit tanpa manusia.
- **Contoh [ilustratif]:** Animasi rute: kalimat 'armada berangkat dari pelabuhan A' = satu gerakan kamera mengikuti rute, label A terpin, label lain belum tampil.
- **Kaitan use case:** Case 05 map, 16 motion/data, 03 explainer, 04 dokumenter.

## Sumber dan batas klaim

- Tutorial: *Create Insane Motion Graphics With Claude Better Than 89% Of
  The Editors* — Creative Mind
- URL: https://www.youtube.com/watch?v=tsGB-DIwZbo&t=316s
- Momen yang ditunjuk link: 5:16 — **isi momen tidak terbaca**.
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

## Workflow — prosedur [opini editor]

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

## Operasional: brief, token, dan angka uji [opini editor]

Semua angka dan templat di bagian ini **[opini editor]** untuk
mengoperasikan premis hibrida di atas — bukan prompt, kode, atau
pengaturan dari video Creative Mind (status sumber di atas tidak berubah),
dan bukan janji hasil. Angka adalah titik mulai uji yang dicatat dan
dikalibrasi per proyek.

### Templat brief satu scene (diberikan ke AI/kode atau ke diri sendiri)

```text
Scene: [nama/nomor]
Beat satu kalimat: penonton melihat [X] dulu, lalu [Y] berubah,
  keadaan akhir yang harus sempat dibaca: [Z].
Jangkar tetap: [elemen yang tidak berpindah posisi antar-scene].
Token: palet [latar/teks/aksen], font [nama, ukuran judul/isi/label],
  margin [%], posisi elemen berulang [judul/label/logo di mana].
Aset kustom wajib akurat: [logo/data/diagram — sumbernya apa].
Yang bergerak: [daftar; tiap gerakan melayani beat apa].
Yang TIDAK bergerak: [daftar — sama pentingnya].
Durasi scene & settle akhir: [detik; hold akhir berapa lama].
Kriteria lulus: freeze-frame terbaca, teks terkecil terbaca di ponsel,
  tidak ada aset karangan untuk hal akurat.
```

Brief tanpa baris "yang tidak bergerak" hampir selalu menghasilkan slop:
generator mengisi kekosongan instruksi dengan gerakan. Batasan adalah
bagian dari desain, bukan kekurangan brief.

### Langkah kerja terukur

1. **Freeze dulu, gerak kemudian.** Buat keadaan akhir tiap scene sebagai
   frame diam yang lulus hierarki (satu elemen terpenting, urutan baca
   jelas). Animasi adalah perjalanan menuju frame yang sudah benar itu.
2. **Token sheet satu halaman** sebelum scene pertama: palet, tipografi,
   margin, posisi elemen berulang, durasi/easing baku komponen. Semua
   scene dan semua prompt mengacu ke sheet yang sama; perubahan token
   mengubah sheet-nya dulu, bukan scene satu-satu.
3. **Komponen, bukan generate ulang.** Pola masuk teks, sorot angka, pindah
   scene yang lulus dijadikan komponen berparameter (teks/angka berganti,
   geraknya sama). Generate ulang pola yang sama menghasilkan variasi acak
   yang terbaca sebagai banyak tangan.
4. **Iterasi satu variabel.** Tiap revisi mengubah timing ATAU easing ATAU
   posisi, lalu dibandingkan berdampingan dengan versi lulus sebelumnya.
   Mengubah tiga hal sekaligus membuat perbaikan tidak bisa diatribusikan.
5. **Catat versi lulus** per komponen (nama + parameter). "Yang kemarin
   bagus" tanpa catatan akan digenerate ulang dengan hasil berbeda.

### Angka uji [opini editor — titik mulai]

| Yang diukur | Titik mulai | Tanda bahaya |
|---|---|---|
| Elemen paling penting per frame | tepat 1 | 2+ berebut = hierarki belum diputuskan |
| Warna palet aktif | 3–5 (latar, teks, aksen, +maks 2 pendukung) | aksen dipakai di mana-mana = tidak ada aksen |
| Margin aman tepi frame | 5–8% lebar/tinggi frame | teks menempel tepi, terpotong di layar lain |
| Teks terkecil @1080p | ±28–32 px titik mulai, diuji di lebar ponsel ±360 px | harus zoom untuk membaca = gagal small-screen |
| Kontras teks vs latar | ≥4,5:1 (standar keterbacaan umum, bukan dari sumber) | teks di atas gambar ramai tanpa alas/peneduh |
| Durasi gerak masuk elemen | 0,3–0,6 dtk | >1 dtk untuk label sederhana terasa lamban |
| Stagger antar-elemen sekelompok | 0,05–0,12 dtk | semua masuk bersamaan = tidak ada urutan baca |
| Settle/hold keadaan akhir | label 1 kata ±0,6–1 dtk; kalimat/diagram ±1,5–2,5 dtk | penonton harus menonton ulang untuk membaca |
| Gerakan besar bersamaan | 1 | 2+ gerakan besar = mata tidak tahu mendarat di mana |
| Scene yang memakai komponen baku | mayoritas; pola berulang tidak digenerate ulang | tiap scene gaya geraknya beda sendiri |

Angka baca di atas sengaja longgar: yang diuji adalah *sempat dibaca
penonton pertama kali pada kecepatan normal*, bukan kecepatan membaca
editor yang sudah hafal isinya. Uji dengan orang yang belum pernah melihat
scene-nya bila memungkinkan; editor adalah penguji baca terburuk untuk
karyanya sendiri.

### Contoh sebelum–sesudah [contoh buatan, bukan dari video]

**Contoh 1 — Explainer data, grafik batang.**

- *Sebelum:* prompt "buat animasi grafik keren" menghasilkan 6 batang naik
  bersamaan dengan warna berbeda-beda, angka berputar, judul meluncur dari
  kiri, latar partikel bergerak. Freeze-frame di tengah: tidak jelas
  batang mana yang penting, angka belum bisa dibaca, palet 9 warna.
- *Sesudah:* token palet 3 warna (latar, teks, aksen hanya untuk batang
  yang sedang dibicarakan); batang naik satu per satu mengikuti urutan
  narasi (stagger 0,08 dtk, masuk 0,4 dtk); angka akhir muncul lalu hold
  1,2 dtk; judul diam di posisi jangkar yang sama dengan scene lain.
  Freeze-frame kapan pun terbaca: yang beraksen adalah yang dibicarakan.
- Yang diperbaiki bukan jumlah gerakan (sebelumnya lebih banyak), melainkan
  hierarki dan urutan.

**Contoh 2 — Judul bab berulang 6×.**

- *Sebelum:* tiap judul bab digenerate terpisah; posisi bergeser 20–60 px
  antar-bab, easing beda-beda, satu bab font-nya mirip tapi bukan yang
  sama. Penonton merasakan "kok beda" tanpa tahu sebabnya.
- *Sesudah:* satu komponen judul berparameter (nomor + teks bab), posisi
  dan easing terkunci di token sheet, dipakai 6×. Konsistensi komponen
  menjadi identitas; satu-satunya yang berubah adalah isinya.
- Pelajaran: pengulangan persis adalah fitur, bukan kemalasan — sama
  seperti grammar transisi di skill 09.

### Decision tree [opini editor]

```text
Elemen ini perlu bergerak?
├─ Informasinya tidak berubah dan emosinya tidak berubah
│  → diam. Gerakan dekorasi dihapus atau dijadikan jangkar tetap.
├─ Berubah → perubahan itu beat scene ini?
│  ├─ Bukan beat utama → gerak kecil pendukung atau diam;
│  │  jangan rebut hierarki dari gerakan utama.
│  └─ Beat utama → satu gerakan besar, settle cukup untuk dibaca.
└─ Asetnya harus akurat (logo/wajah/data/teks penting)?
   ├─ Ya → aset kustom manusia, teks dirender sebagai teks asli.
   │  Generator tidak mengarangnya.
   └─ Tidak → boleh kode/library, asal mengikuti token sheet.
Pola ini akan berulang?
├─ Ya → jadikan komponen berparameter sebelum scene kedua dibuat.
└─ Tidak → kerjakan sekali, catat parameternya tetap.
```

### Checklist [opini editor]

- [ ] Brief per scene tertulis, termasuk "yang tidak bergerak".
- [ ] Token sheet satu halaman ada dan dirujuk semua scene/prompt.
- [ ] Keadaan akhir tiap scene lulus freeze-frame sebelum dianimasikan.
- [ ] Tepat 1 elemen terpenting per frame; aksen hanya untuk itu.
- [ ] Teks terkecil terbaca di lebar ponsel; kontras ≥4,5:1 titik mulai.
- [ ] Settle akhir cukup: label ±0,6–1 dtk, kalimat/diagram ±1,5–2,5 dtk.
- [ ] Pola berulang jadi komponen, bukan generate ulang.
- [ ] Iterasi satu variabel, dibandingkan dengan versi lulus sebelumnya.
- [ ] Aset akurat bukan karangan generator; lisensi font/aset bersih.
- [ ] Polish mata manusia sebelum render final; bunyi mengikuti massa/
      kecepatan elemen, bukan di semua gerakan.

### Anti-pattern operasional tambahan [opini editor]

- Brief "buat yang keren/insane" tanpa beat, token, dan batasan — meniru
  hype judul sumber sebagai metode kerja.
- Menilai animasi dari scrubbing atau GIF berulang; yang dinilai penonton
  adalah putaran pertama kecepatan normal.
- Mengganti token di tengah proyek scene demi scene sampai tidak ada dua
  scene yang sama gayanya.
- Settle dikorbankan demi durasi total, lalu penonton disalahkan karena
  "tidak memperhatikan".
- Mengarang data/logo/teks penting dengan generator karena lebih cepat
  daripada menyiapkan aset aslinya.

### Latihan [opini editor]

1. **Freeze-frame audit.** Ambil motion graphics apa pun (termasuk hasil
   generate sendiri), pause di 3 titik acak. Tulis elemen terpenting dan
   urutan baca tiap frame dalam 5 detik. Lulus bila ketiganya bisa
   ditulis tanpa ragu; gagal di satu frame berarti hierarki scene itu
   yang diperbaiki, bukan gerakannya ditambah.
2. **Satu komponen, tiga isi.** Buat komponen judul/label satu kali, pakai
   untuk tiga isi berbeda hanya dengan mengganti parameter. Lulus bila
   ketiganya terasa satu sistem dan tidak ada posisi/easing yang bergeser.
3. **Kurangi separuh.** Ambil scene hasil generate yang ramai, hapus
   separuh gerakannya (yang tidak melayani beat), bandingkan berdampingan
   bisu. Lulus bila versi ramping sama jelas atau lebih jelas — bukti
   gerakan yang dihapus memang dekorasi.

## Yang wajib dicek live sebelum skill ini diperkuat

- Isi momen 5:16 dan urutan workflow yang benar-benar ditunjukkan.
- Bagaimana ia membagi kerja Claude/Remotion/After Effects dalam praktik,
  dan design fundamentals apa yang ia sebut secara eksplisit.
- Contoh hasil akhir yang ditampilkan, untuk menilai klaim judulnya.

Sampai cek itu dilakukan, skill ini adalah premis hati-hati plus prosedur
editor — bukan ringkasan tutorial dan bukan janji hasil.
