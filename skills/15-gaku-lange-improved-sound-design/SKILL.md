---
name: 15-gaku-lange-improved-sound-design
description: Workflow sound design Gaku Lange menurut metadata chapter — radio edit audio-first, menyesuaikan stock SFX, mixer per track/keluarga, speed/pitch, panning, dan melindungi VO; prinsip hati-hati dari nama bab, isi bab belum terverifikasi.
---

# 15 — How I Improved My Sound Design (and you can too) — Gaku Lange [hati-hati]

## Sumber dan status jujur — baca dulu

- Sumber: https://www.youtube.com/watch?v=x7DITSVQChM&t=416s
- Momen yang ditunjuk link: **6:56**, yang jatuh di dalam bab **Audio Track
  Mixer** (mulai 6:02).
- Status verifikasi: **`metadata_chapter`**.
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
- Daftar sumber repo: [`../beegnyc-editing-taste/references/22-tutorial.md`](../beegnyc-editing-taste/references/22-tutorial.md)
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

## Workflow ringkas [hati-hati]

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
