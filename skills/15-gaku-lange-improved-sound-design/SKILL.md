---
name: 15-gaku-lange-improved-sound-design
description: Workflow sound design Gaku Lange — radio edit audio-first, menyesuaikan stock SFX, mixer per track/keluarga, speed/pitch, panning, dan melindungi VO; prinsip hati-hati dari nama bab, isi bab belum terverifikasi.
---

# 15 — How I Improved My Sound Design (and you can too) — Gaku Lange

## Kartu skill

| | |
|---|---|
| Fungsi | Workflow dari urutan chapter: radio edit audio-first → olah stock SFX → mixer per keluarga → plugin → speed/pitch → panning → lindungi VO |
| Kapan pakai | Struktur bunyi berantakan; stock SFX dipakai mentah; level antar-track berebut dan VO kalah |
| Use case | Video VO panjang yang transisi dan SFX-nya selalu mengejar beat yang sudah lewat |
| Input | VO/dialog, musik, stok SFX, dan struktur cerita yang harus terdengar tanpa gambar |
| Output | Radio edit terkunci (cerita terdengar tanpa gambar) + SFX stok terolah + bus per keluarga bunyi + VO terlindungi |
| Skill terkait | 14 hierarki · 12 palet · 02 audio-first |
| Status sumber | Baris 15 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-10 radio cut; LF-11 audio bercerita; LF-17 spotting + uji tanpa musik; LF-04 urutan lapisan.
- **Workflow tambahan:** Radio edit diperkuat gerbang dengar-tanpa-layar dan spotting sheet; urutan kerja lapisan: score/tema → ambience/foley → kreatif. Uji tanpa musik sebelum mix final.
- **Angka uji [usulan uji]:** Radio cut lulus audio-only sebelum gambar dipoles; bus per keluarga bunyi; VO terlindungi di semua bab.
- **Anti-pattern tambahan:** Mix dimulai dari SFX kreatif; musik menambal radio cut yang belum utuh; level antar-bab tidak dicek utuh.
- **Contoh [ilustratif]:** Video VO panjang: radio cut terkunci, spotting per bab, satu bab uji tanpa musik, baru polish SFX.
- **Kaitan use case:** Case 03 explainer, 04 dokumenter, 05 map, 08 tutorial.

## Sumber dan batas klaim

- Sumber: https://www.youtube.com/watch?v=x7DITSVQChM&t=416s
- Momen yang ditunjuk link: **6:56**, yang jatuh di dalam bab **Audio Track
  Mixer** (mulai 6:02).
- Yang terverifikasi adalah **daftar chapter**-nya:

  | Chapter | Mulai |
  |---|---|
  | Radio Edit | 0:21 |
  | Adjusting Stock SFX | 3:38 |
  | Audio Track Mixer | 6:02 |
  | Plugin | 7:50 |
  | Speed/Pitch | 9:30 |
  | Panning | 12:39 |
  | Voiceover | 14:06 |

- **Isi tiap bab belum terverifikasi.** Contoh visual dan contoh audio video
  ini tidak diketahui dari jalur ekstraksi. Skill ini menurunkan workflow
  dari **nama dan urutan bab** ditambah praktik umum yang konsisten dengan
  nama itu — semuanya **[hati-hati]** dan **[sintesis]**, bukan kutipan isi
  tutorial dan bukan klaim "Gaku Lange mengajarkan X" untuk detail apa pun.
- Status sumber (satu-satunya sumber kebenaran): [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
- Plugin spesifik dan workflow Premiere dari video ini tidak diambil; yang
  diambil adalah urutan keputusan yang berlaku di software apa pun.
- Untuk menaikkan status, isi bab harus ditonton/ditranskrip langsung.

## Nilai yang bisa diambil dari struktur babnya

Urutan chapter itu sendiri adalah argumen workflow **[sintesis]**:

```text
Radio Edit → Adjusting Stock SFX → Audio Track Mixer → Plugin
           → Speed/Pitch → Panning → Voiceover
```

Baca sebagai urutan keputusan: **struktur bunyi dulu** (radio edit), lalu
**bahan bunyi diolah** (stock SFX), lalu **level dikelola per keluarga**
(mixer), baru **alat poles** (plugin), **karakter bunyi** (speed/pitch),
**ruang bunyi** (panning), dan **VO dilindungi** sebagai penutup. Plugin
berada di tengah-akhir, bukan di awal — alat mengikuti keputusan, bukan
sebaliknya.

## 1. Radio edit — struktur bunyi sebelum visual [hati-hati]

Bab pertama adalah Radio Edit. Prinsip yang konsisten dengan nama itu dan
dengan sumber terverifikasi lain di daftar ini (audio memimpin, skill 02/03
di referensi repo): **susun struktur bunyi seolah video ini hanya akan
didengar**, sebelum timing visual dikunci.

Praktik **[sintesis]**:

1. Letakkan VO/dialog utuh lebih dulu; potong jeda dan pengulangan sampai
   narasi mengalir sebagai radio.
2. Tandai beat bunyi: di mana musik masuk/berubah, di mana riser dibangun,
   di mana impact mendarat, di mana hening disengaja.
3. Kunci urutan emosi bunyi per bagian (mis. pad → riser → impact → hening)
   sebelum menggeser-geser klip gambar.
4. Baru sesudah struktur bunyi berdiri, timing visual disesuaikan mengejar
   beat bunyi — bukan sebaliknya.

Kegagalan yang dicegah: visual dikunci dulu, lalu transisi dan SFX terpaksa
mengejar beat yang sudah lewat, dan musik dipotong paksa agar pas.

Uji radio edit: putar timeline tanpa melihat gambar. Bila struktur cerita
dan emosinya sudah terdengar, radio edit bekerja. Bila hanya terdengar
rangkaian bunyi lepas, struktur belum ada — jangan lanjut ke polish.

## 2. Adjusting stock SFX — jangan pakai mentah [hati-hati]

Bab Adjusting Stock SFX menunjuk kebiasaan: bunyi stok **tidak dipakai apa
adanya**. Stock SFX mentah cenderung harsh, generik, dan dikenali penonton
sebagai "bunyi pack".

Penyesuaian dasar **[sintesis]**:

- **EQ** — potong highs yang menusuk (muffle transient, lihat skill 14),
  buang lows yang hanya mengotori, beri ruang untuk dialog di mids.
- **Level** — aksen duduk di bawah dialog/musik, bukan di atasnya.
- **Trim** — buang ekor/awal bunyi yang tidak melayani beat; bunyi yang
  terlalu panjang untuk momennya terasa tempelan.
- **Pitch/speed kecil** — ubah sedikit agar tidak identik dengan bunyi pack
  yang sama di video orang lain (pendalaman di bab Speed/Pitch).
- **Layer seperlunya** — gabungkan dengan bunyi lain hanya bila satu bunyi
  tidak cukup (aturan layering skill 14).

Uji: bila penonton bisa menebak "ini bunyi dari pack X", bunyi itu belum
cukup diolah — atau fungsinya memang tidak dibutuhkan.

## 3. Audio track mixer — bus per keluarga bunyi [hati-hati]

Momen link 6:56 berada di bab ini. Prinsip yang konsisten dengan namanya:
**level diatur per track/keluarga bunyi, bukan per klip**.

Keluarga (bus) yang disarankan **[sintesis]**, selaras palet skill 12:

```text
VO/dialog | Musik | Pad/ambience | Whoosh | Riser | Impact | Click/detail
```

Mengapa per keluarga:

1. **Konsistensi sepanjang video.** Semua whoosh duduk di level yang sama
   relatif terhadap VO; editor tidak mengatur ulang tiap klip dan tidak ada
   whoosh yang tiba-tiba berteriak di menit ke-8.
2. **Perubahan global sekali jalan.** "SFX terlalu ramai" diselesaikan
   dengan menurunkan bus aksen, bukan berburu 40 klip.
3. **Hierarki terlihat.** Urutan bus adalah hierarki skill 14 yang dibuat
   fisik: VO di atas, musik di tengah, aksen di bawah.
4. **QC lebih cepat.** Solo/mute per bus untuk SFX-only test (skill 12) dan
   audio-only test (skill 14) jadi satu klik.

Aturan pakai **[sintesis]**:

- Atur level relatif antar-bus lebih dulu di bagian paling ramai video;
  bagian sepi mengikuti, bukan sebaliknya.
- Efek yang sama untuk satu keluarga (EQ dasar, limiter pengaman) dipasang
  di bus, bukan disalin ke tiap klip.
- Pengecualian per klip boleh untuk momen istimewa, tapi dicatat sebagai
  pengecualian — bukan kebiasaan yang diam-diam menggantikan bus.

## 4. Plugin — alat sesudah keputusan [hati-hati]

Bab Plugin datang sesudah mixer. Pelajaran urutannya **[sintesis]**: plugin
adalah poles, bukan struktur. Video yang strukturnya belum berdiri tidak
diselamatkan plugin; video yang strukturnya berdiri sering hanya butuh
sedikit plugin.

- Tentukan dulu masalahnya (dialog kurang jelas? SFX menusuk? ruang terlalu
  kering?), baru pilih alatnya.
- Satu masalah, satu alat, dengarkan bedanya dengan bypass. Plugin yang
  bedanya tidak terdengar adalah plugin yang dihapus.
- Jangan menyalin rantai plugin orang lain mentah-mentah ke materi berbeda;
  yang ditiru adalah urutan keputusannya.

Detail plugin video ini tidak terverifikasi dan tidak diklaim di sini.

## 5. Speed/pitch — karakter bunyi sebagai keputusan [hati-hati]

Bab Speed/Pitch menunjuk dua tuas yang mengubah identitas bunyi stok:

- **Pitch turun** → bunyi lebih besar, lebih berat, lebih lambat terasa.
  Whoosh kecil menjadi whoosh bermassa; click menjadi ketukan mekanis.
- **Pitch naik** → bunyi lebih kecil, lebih ringan, lebih cepat terasa —
  dan lebih mudah membaca komedi (peringatan whoosh skill 12).
- **Speed** mengubah durasi dan energi: bunyi yang dipercepat terasa
  mendesak; diperlambat terasa megah atau mengancam.

Praktik **[sintesis]**:

1. Variasikan pitch bunyi berulang dalam rentang kecil (±1 semitone, selaras
   skill 14) agar pengulangan tidak mekanis.
2. Samakan massa bunyi dengan massa visual lewat pitch sebelum mengganti
   bunyi — sering bunyi yang sama, digeser pitch-nya, adalah bunyi yang
   benar.
3. Bila bunyi tonal digeser pitch, periksa lagi key-nya terhadap musik
   (skill 13 **[hati-hati]**): pitch-shift mengubah nada, dan nada yang
   bergeser bisa menjadi fals.
4. Shift besar mengubah karakter sampai bunyi terasa artifisial; pada titik
   itu ganti bahan bunyinya.

## 6. Panning — ruang bunyi mengikuti layar [hati-hati]

Bab Panning menunjuk keputusan penempatan bunyi di ruang stereo:

- **Posisi bunyi mengikuti posisi sumbernya di layar.** Peristiwa di kiri
  frame berbunyi dari kiri; gerak menyeberang frame adalah bunyi yang
  menyeberang. Mata dan telinga sepakat soal geografi.
- **Dialog/VO tetap di tengah.** Suara manusia yang berpindah-pindah
  mengganggu pemahaman dan terasa seperti kesalahan.
- **Musik dan pad lebar, aksen terarah.** Fondasi mengisi ruang; whoosh,
  click, dan detail menunjuk tempat.
- **Jangan pan ekstrem untuk bunyi penting.** Penonton dengan satu speaker
  atau earbud sebelah tidak boleh kehilangan informasi; panning adalah
  penegas arah, bukan satu-satunya pembawa makna. **[sintesis]**

Uji: dengarkan dengan mata tertutup. Arah peristiwa utama harus bisa
ditebak dari bunyi; dialog harus tetap stabil di tengah.

## 7. Voiceover — dilindungi sampai akhir [hati-hati]

Bab terakhir adalah Voiceover. Dalam urutan workflow ini, VO bukan bahan
yang ditambal terakhir; ia **dilindungi** oleh semua keputusan sebelumnya:
radio edit dibangun di atasnya, bus mixer menaruhnya di puncak hierarki,
EQ SFX memberi ruang di mids untuknya.

Praktik **[sintesis]**:

1. Kejelasan kata adalah kriteria lolos/gagal pertama setiap campuran.
   Musik/SFX yang membuat satu kata harus ditebak adalah campuran yang
   gagal, sekeren apa pun bunyinya.
2. Turunkan musik/pad di bawah VO (ducking manual atau otomatis) mengikuti
   kalimat, bukan rata sepanjang video: musik naik lagi di jeda antar-
   kalimat adalah beat emosi.
3. Dengarkan VO di speaker kecil/ponsel sebagai QC terakhir — di sanalah
   kebanyakan penonton mendengar, dan di sanalah bass SFX hilang tapi kata
   harus tetap utuh.

## Workflow — ringkas [hati-hati]

1. **Radio edit** — struktur VO/musik/beat bunyi dikunci tanpa gambar.
2. **Olah stock SFX** — EQ, level, trim, pitch kecil; tidak ada bunyi mentah.
3. **Bus per keluarga** — level relatif diatur sekali, konsisten sepanjang
   video.
4. **Plugin seperlunya** — satu masalah, satu alat, uji bypass.
5. **Speed/pitch** — massa dan variasi bunyi disesuaikan dengan visual;
   periksa key sesudah shift tonal.
6. **Panning** — arah bunyi mengikuti layar, VO tetap tengah.
7. **VO QC** — kata jelas di headphone dan speaker ponsel.

## QC wajib

1. **Radio test** — audio-only: struktur cerita/emosi terdengar tanpa
   gambar.
2. **Bus consistency test** — lompat ke awal, tengah, akhir video: level
   relatif VO/musik/aksen sama; tidak ada keluarga bunyi yang tiba-tiba
   mendominasi.
3. **Stock recognition test** — tidak ada bunyi yang terdengar mentah dari
   pack.
4. **Pan test** — arah peristiwa terbaca dengan mata tertutup; VO stabil di
   tengah; tidak ada informasi penting yang hilang di satu speaker.
5. **VO clarity test** — setiap kata jelas tanpa menebak, termasuk di
   speaker ponsel.
6. **Status test** — jangan mengutip detail skill ini sebagai isi tutorial
   Gaku Lange; statusnya metadata chapter.

## Anti-pattern

- Mengunci visual dulu lalu memaksa bunyi mengejar beat yang sudah lewat.
- Stock SFX dipakai mentah, harsh, dan dikenali sebagai bunyi pack.
- Mengatur level per klip sampai konsistensi antar-bagian hilang.
- Membeli/menumpuk plugin sebelum struktur bunyi berdiri.
- Pitch-shift besar sampai bunyi artifisial, atau shift tonal tanpa cek key.
- Semua bunyi di tengah datar, atau panning ekstrem sampai informasi hilang
  di satu speaker.
- VO tenggelam di bawah musik/SFX demi bunyi yang "keren".

## Hubungan dengan skill sound lain

- Skill **12 (Tim Runia)** memberi palet fungsi yang menjadi keluarga bus di
  skill ini.
- Skill **14 (Skymography)** memberi hierarki dan kontras spektrum yang
  dijaga oleh bus mixer dan radio edit.
- Skill **13 (Balladarez)** **[hati-hati]** menambah cek key sesudah
  pitch-shift bunyi tonal.
- Skill **16 (Sauvage)** sama-sama belum terverifikasi dari videonya; dua
  sumber lemah tidak saling menguatkan menjadi aturan kuat.

## Pendalaman operasional [hati-hati] [sintesis]

Pengembangan operasional dari **nama dan urutan chapter** di atas ditambah
praktik umum — **isi bab tetap belum terverifikasi** dan tidak ada detail
di bawah ini yang boleh dikutip sebagai isi tutorial Gaku Lange. Angka
adalah titik awal uji kami, bukan angka dari video.

### Langkah kerja mengikuti urutan chapter

1. **Radio Edit (0:21).** Susun VO/dialog utuh, potong jeda dan
   pengulangan sampai narasi mengalir didengar saja. Tandai beat bunyi
   (musik masuk/berubah, riser, impact, hening) dan kunci urutan emosi
   per bagian. Putar tanpa gambar: struktur terdengar? Bila belum, jangan
   lanjut.
2. **Adjusting Stock SFX (3:38).** Untuk tiap bunyi stok: EQ (potong highs
   menusuk, buang lows kotor, beri ruang mids dialog), level aksen di
   bawah dialog/musik, trim ekor/awal yang tidak melayani beat, pitch
   kecil agar tidak identik pack. Tidak ada bunyi mentah yang lolos.
3. **Audio Track Mixer (6:02).** Buat bus per keluarga (VO, musik,
   pad/ambience, whoosh, riser, impact, click/detail). Atur level relatif
   antar-bus di bagian paling ramai lebih dulu; pasang EQ dasar/limiter
   pengaman di bus, bukan disalin per klip. Pengecualian per klip dicatat.
4. **Plugin (7:50).** Tulis masalahnya dulu (dialog kurang jelas? SFX
   menusuk? ruang kering?), pilih satu alat, dengarkan bedanya dengan
   bypass. Bedanya tidak terdengar = plugin dihapus.
5. **Speed/Pitch (9:30).** Samakan massa bunyi dengan massa visual lewat
   pitch sebelum mengganti bunyi; variasikan pengulangan kecil; sesudah
   shift bunyi tonal, cek key terhadap musik (skill 13 [hati-hati]).
6. **Panning (12:39).** Posisi bunyi mengikuti posisi sumber di layar;
   gerak menyeberang = bunyi menyeberang; VO tetap tengah; musik/pad
   lebar, aksen terarah; jangan pan ekstrem untuk bunyi penting.
7. **Voiceover (14:06).** QC terakhir: tiap kata jelas tanpa menebak, di
   headphone **dan** speaker ponsel. Musik/pad ducking mengikuti kalimat,
   naik lagi di jeda antar-kalimat.

### Angka uji (titik awal [sintesis], relatif terhadap puncak VO)

| Bus / parameter | Titik awal uji | Catatan |
|---|---|---|
| VO/dialog | Referensi 0 | Puncak hierarki; semua bus lain relatif ke sini |
| Musik di bawah VO | −12 s.d. −18 dB | Naik di jeda antar-kalimat adalah beat emosi |
| Pad/ambience | −18 s.d. −24 dB | Fondasi terasa, tidak berebut kata |
| Whoosh | −14 s.d. −20 dB | Massa mengikuti visual (skill 12) |
| Riser | −14 s.d. −20 dB, naik menuju pelepasan | Di bawah kalimat penting: tunggu kalimat selesai |
| Impact | Puncak boleh mendekati VO sesaat | Hanya momen peringkat atas; sesudahnya beri ruang |
| Click/detail | −20 s.d. −28 dB | Terdaftar, tidak menuntut; cek headphone |
| Pan aksen terarah | ±15–35% dari tengah | Titik awal; 100% hanya bila informasi tidak hilang di satu speaker |
| Variasi pitch pengulangan | ±1 semitone (selaras skill 14) | Shift karakter 2–4 semitone = uji dengar; lebih besar ganti bahan |

Angka ini titik mulai mixing, bukan target meter. Kriteria lolos tetap:
kata jelas, hierarki konsisten awal–tengah–akhir, tidak ada keluarga
bunyi yang tiba-tiba mendominasi.

### Contoh sebelum–sesudah

Contoh 1 — urutan kerja. Sebelum: visual dikunci dulu, musik dipotong
paksa agar drop-nya pas, SFX mengejar beat yang sudah lewat, transisi
terasa telat. Sesudah: radio edit mengunci VO+beat bunyi, timing visual
disesuaikan mengejar beat; drop musik duduk di reveal karena memang di
sana beat-nya dirancang.

Contoh 2 — level per klip vs bus. Sebelum: 40 klip whoosh diatur satu-satu,
whoosh menit ke-8 berteriak, "SFX terlalu ramai" berarti berburu klip.
Sesudah: semua whoosh di satu bus −16 dB relatif VO; menurunkan aksen
cukup satu fader; solo/mute bus membuat SFX-only test (skill 12) dan
audio-only test (skill 14) satu klik.

Contoh 3 — stock mentah vs diolah. Sebelum: whoosh pack mentah, highs
menusuk, dikenali penonton sebagai bunyi pack yang sama di video lain.
Sesudah: highs dilembutkan, trim ekor, pitch −2 semitone menyamakan massa
dengan objek besar di layar, pan mengikuti arah gerak kiri→kanan. Bunyi
yang sama, kini milik scene ini.

### Decision tree masalah campuran

```text
Masalahnya di mana?
├─ Struktur/beat tidak terdengar tanpa gambar
│   └─► Kembali ke radio edit; plugin tidak menyelamatkan struktur
├─ Satu keluarga bunyi terlalu keras/pelan di mana-mana
│   └─► Atur bus keluarga itu, bukan klip satu-satu
├─ Satu klip saja yang salah
│   └─► Pengecualian per klip; catat sebagai pengecualian
├─ Bunyi terasa mentah/dikenali sebagai pack
│   └─► EQ + trim + pitch kecil; masih dikenali? ganti bahan/fungsi
├─ Massa bunyi tidak cocok visual
│   └─► Pitch turun (lebih besar) / naik (lebih kecil, hati-hati komedi)
│       └─► Bunyi tonal? ──► cek key sesudah shift (skill 13)
├─ Arah peristiwa tidak terbaca
│   └─► Pan aksen mengikuti layar; VO tetap tengah; uji mata tertutup
└─ Kata harus ditebak
    └─► Turunkan musik/pad/SFX di bawah VO; ini gagal lolos pertama
```

### Checklist pra-render [hati-hati]

- [ ] Radio test lolos: struktur cerita/emosi terdengar tanpa gambar.
- [ ] Tidak ada stock SFX mentah; semua ter-EQ/trim/level/pitch seperlunya.
- [ ] Level diatur per bus; konsisten di awal, tengah, akhir video.
- [ ] Tiap plugin punya masalah tertulis dan lolos uji bypass.
- [ ] Pitch/speed menyamakan massa bunyi-visual; shift tonal dicek key-nya.
- [ ] Pan mengikuti layar, VO tengah, informasi penting aman di satu speaker.
- [ ] VO jelas di headphone dan speaker ponsel, tanpa kata yang ditebak.
- [ ] Tidak ada detail skill ini dikutip sebagai isi tutorial Gaku Lange.

### Anti-pattern tambahan (gejala → sebab → perbaikan)

| Gejala | Sebab | Perbaikan |
|---|---|---|
| Musik terpotong paksa, SFX telat | Visual dikunci sebelum struktur bunyi | Radio edit dulu; visual mengejar beat bunyi |
| Level tidak konsisten antar-bagian | Mengatur per klip, bukan per bus | Bus per keluarga; atur di bagian paling ramai dulu |
| Plugin bertumpuk, bunyi sama saja | Alat sebelum keputusan | Satu masalah, satu alat, uji bypass; hapus yang tak terdengar bedanya |
| Bunyi artifisial/fals sesudah shift | Pitch-shift terlalu besar / tonal tanpa cek key | Shift kecil; cek key; lebih besar ganti bahan |
| Peristiwa kiri berbunyi kanan/tengah datar | Panning tidak mengikuti layar | Pan aksen terarah; uji mata tertutup |
| Informasi hilang di earbud sebelah | Pan ekstrem bunyi penting | Pan moderat; makna tidak boleh hanya dibawa posisi stereo |
| VO tenggelam demi bunyi keren | Hierarki terbalik | VO referensi 0; turunkan bus lain sampai kata jelas |

### Latihan [hati-hati]

1. **Radio edit 60 detik.** Ambil VO mentah satu bagian. Potong jeda/
   pengulangan, tandai beat bunyi, kunci urutan emosi — tanpa menyentuh
   gambar. Putar untuk pendengar yang belum tahu isinya; lolos bila ia
   bisa menceritakan ulang struktur emosinya.
2. **Rebuild bus.** Ambil timeline jadi yang levelnya per klip. Pindahkan
   ke bus per keluarga dengan angka titik awal di atas, tanpa mengubah
   pilihan bunyi. Bandingkan konsistensi awal–tengah–akhir sebelum/sesudah.
3. **Peta pan.** Satu scene dengan tiga peristiwa di posisi layar berbeda.
   Atur pan aksennya, dengarkan mata tertutup dan dengan satu earbud.
   Lolos bila arah terbaca dan tidak ada informasi yang hilang.
