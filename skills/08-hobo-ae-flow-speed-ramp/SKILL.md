---
name: 08-hobo-ae-flow-speed-ramp
description: Flow editing After Effects dari HOBO Ae — speed ramp dengan curve Time Remap agar gerakan menyambung antar-shot tanpa patah. Pakai saat dua shot harus terasa satu gerakan, atau satu aksi butuh aksen kecepatan di titik kontak.
---

# 08 — HOBO Ae: Flow Speed Ramp, Curve Time Remap

## Kartu skill

| | |
|---|---|
| Fungsi | Speed ramp dengan curve Time Remap agar kecepatan, arah, dan akselerasi gerakan menyambung melewati cut |
| Kapan pakai | Dua shot satu aksi terasa patah energinya; satu aksi butuh aksen kecepatan di titik kontak |
| Use case | Ayunan palu melambat sesaat sebelum paku masuk, lalu shot berikut melanjutkan energi benturannya |
| Input | Dua shot satu aksi atau satu aksi beraksen, frame kontak, beat tujuan |
| Output | Curve ramp di kedua sisi cut (ease-in keluar, ease-out masuk, atau lembah di kontak) tanpa rasa rem mendadak |
| Skill terkait | 02 beat accent · 06 transisi |
| Status sumber | Baris 08 di [`../beegnyc-editing-taste/references/status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md) — satu-satunya sumber kebenaran status; skill ini tidak menyatakan status sendiri |

## Pengayaan lintas use case [sintesis; status sumber di registry LF]

Sumber pengayaan di bawah hanya dirujuk kodenya; tingkat dan izin
pakainya ada di registry
[`status-sumber.md`](../beegnyc-editing-taste/references/status-sumber.md)
baris LF. Angka di bagian ini [usulan uji], bukan gerbang.

- **Sumber baru relevan:** LF-02 deviasi ASL sengaja; LF-13 variasi pace beralasan; LF-01 hold sesudah kontak.
- **Workflow tambahan:** Speed ramp dibaca sebagai deviasi pace lokal: baseline kecepatan shot ditetapkan dulu, ramp hanya di titik kontak/aksen. Sesudah kontak, beri hold mikro agar benturan mendarat sebelum energi lanjut.
- **Angka uji [usulan uji]:** Ramp keluar-masuk simetris kurvanya; perlambatan ekstrem hanya ±0,3–0,5 dtk di sekitar kontak.
- **Anti-pattern tambahan:** Ramp di tiap cut sampai tidak ada baseline; slow-motion panjang tanpa perubahan di frame.
- **Contoh [ilustratif]:** Ayunan palu: baseline normal, melambat sesaat sebelum paku masuk, hold mikro, lalu shot berikut melanjutkan energi.
- **Kaitan use case:** Case 02 iklan, 06 montage, 09 musik, 11 short.

## Sumber dan batas klaim

- https://www.youtube.com/watch?v=rLU8DswsFwc&t=172s · momen 2:52
- Seluruh langkah, angka,
  contoh, dan latihan di bawah adalah **[sintesis]** cara menerapkan teknik
  tersebut — bukan kutipan, bukan langkah persis, dan bukan angka curve
  dari tutorial HOBO Ae. Jangan mengutip angka di skill ini sebagai
  "aturan HOBO Ae".
- Nama tool di bawah (After Effects, Time Remap, graph editor) mengikuti
  konteks sumber; padanannya di NLE lain (speed ramping / retiming dengan
  curve) sah dipakai. Yang dipegang adalah pengendalian kecepatannya,
  bukan merek software-nya.

## Prinsip [sintesis]

Flow bukan transisi efek. Flow adalah kecepatan gerakan yang tidak putus:
shot keluar melambat/mempercepat, shot masuk melanjutkan arah dan energi
yang sama, sehingga cut terasa satu gerakan. Speed ramp adalah alatnya,
curve Time Remap adalah cara mengendalikan ramp itu presisi per frame.

Tiga hal yang harus nyambung melewati cut, urut dari yang paling sering
dilupakan:

1. **Kecepatan** — bukan hanya posisi subjek. Dua shot bisa bertumpuk
   posisinya persis, tetapi bila shot keluar bergerak cepat dan shot masuk
   mulai pelan, mata membaca rem mendadak. Sebaliknya posisi agak bergeser
   masih termaafkan bila kecepatan dan arahnya berlanjut.
2. **Arah** — vektor gerak subjek dan/atau kamera. Arah berbalik tanpa
   alasan cerita terbaca sebagai tabrakan, dan ramp tidak bisa menutupinya.
3. **Akselerasi** — apakah gerakan sedang makin cepat atau makin lambat di
   titik cut. Curve menentukan ini; ramp linear membuat akselerasi nol lalu
   meloncat, dan itulah rasa "mekanis"-nya.

What-breaks: samakan posisi dan arah, lalu buat kecepatan kedua sisi cut
beda jauh (mis. keluar 300%, masuk 60%). Flow langsung patah walau tidak
ada efek yang salah. Uji ini membuktikan yang disambung ramp adalah
kecepatan, bukan gambarnya.

## Kapan pakai, kapan jangan [sintesis]

Pakai bila:

- dua shot adalah satu aksi/energi yang sama (ayunan → benturan, dorong →
  pintu terbuka, putaran kamera → putaran berikutnya);
- satu aksi punya titik kontak yang layak jadi aksen (mendarat, memukul,
  menangkap, produk berhenti menghadap kamera);
- cut bersih terasa patah karena energi geraknya beda, bukan karena
  informasinya beda.

Jangan pakai (atau perbaiki dulu hal lain) bila:

- arah gerak dua shot bertabrakan dan tidak ada alasan cerita — ganti
  pasangan shot/titik cut dulu; ramp di atas tabrakan hanya memperlambat
  tabrakannya;
- shot sumber frame rate-nya pas-pasan dan ramp menuntut slow motion
  dalam — hasilnya frame berulang/optical flow berartefak, bukan flow;
- beat-nya memang harus berhenti (reveal yang ditahan, jeda napas,
  punchline). Flow yang memaksa semua terus bergerak menghapus aksen diam;
- masalahnya informasi: penonton belum paham tempat/waktu berubah.
  Kecepatan tidak menjelaskan apa pun.

## Bentuk curve dan rasanya [sintesis]

Baca curve sebagai grafik kecepatan terhadap waktu. Empat bentuk dasar;
satu ramp cukup satu bentuk utama.

| Bentuk | Kecepatan | Rasa | Cocok untuk |
|---|---|---|---|
| Curam → landai (ease-out) | cepat lalu mendarat pelan | tiba, menetap | shot masuk sesudah cut; produk/subjek berhenti di posisi baca |
| Landai → curam (ease-in) | pelan lalu menghentak | ancang-ancang, lepas | shot keluar menuju kontak; lemparan, lompatan, whip |
| Lembah (turun → naik) | melambat di tengah, cepat lagi | waktu menahan napas di kontak | slow-mo sesaat di titik kontak lalu aksi lanjut |
| Puncak (naik → turun) | mempercepat melewati cut lalu normal | terseret melewati sambungan | whip/pan menyambung dua shot; cut disembunyikan di kecepatan tertinggi |

Aturan bacanya: titik kontak adalah titik curve paling ekstrem (paling
lambat pada lembah, paling cepat pada puncak/hentakan), bukan titik tengah
ramp secara membabi buta. Bila aksen bunyi dan titik ekstrem curve tidak
bertemu di frame yang sama, salah satunya yang digeser — biasanya curve.

## Workflow — langkah kerja [sintesis]

### 1. Tandai beat dan frame kontak sebelum menyentuh curve

- Tulis satu kalimat: gerakan apa yang menyambung, dan di frame mana
  kontak/aksennya. Tidak bisa ditulis = belum ada yang perlu di-ramp.
- Tandai frame kontak di kedua shot (marker), plus arah gerak subjek dan
  kamera (panah kecil di catatan: kiri/kanan/naik/turun/maju).
- Cek handle: tiap sisi butuh sisa footage sebelum/sesudah titik cut
  untuk ruang ramp. Ramp yang kehabisan handle memaksa curve terpotong.

### 2. Samakan dulu tanpa ramp

- Potong bersih di frame kontak, putar. Catat apa yang patah: posisi,
  arah, atau kecepatan. Ramp hanya memperbaiki kecepatan/akselerasi;
  posisi dan arah diperbaiki dengan pilihan shot, geser/scale, atau flip
  yang tidak merusak teks/kontinuitas.
- Bila cut bersih sudah mengalir, berhenti. Ramp tambahan hanya menambah
  risiko mabuk.

### 3. Pasang Time Remap dan keyframe seminimal mungkin

- Aktifkan Time Remap pada klip keluar dan klip masuk (atau retiming
  setara di NLE lain). Keyframe awal: awal ramp, titik kontak, akhir
  ramp — tiga titik. Tambah keyframe hanya bila bentuk curve tidak
  tercapai dengan handle bezier tiga titik itu.
- Di graph editor, kerjakan **speed graph** (kecepatan) untuk rasa dan
  cek **value graph** (posisi waktu sumber) untuk memastikan tidak ada
  segmen datar yang tidak disengaja — segmen datar di value graph berarti
  frame beku.
- Jangan menggeser keyframe kontak dari marker beat. Yang dibentuk adalah
  curve menuju dan dari titik itu.

### 4. Bentuk curve, lalu samakan kecepatan di sambungan

- Pilih bentuk dari tabel di atas, bentuk handle-nya: landai jauh dari
  kontak, curam mendekati kontak untuk hentakan; kebalikannya untuk
  mendarat lembut.
- Baca angka kecepatan di frame terakhir shot keluar dan frame pertama
  shot masuk. Samakan keduanya lebih dulu, baru poles rasa curve-nya.
  Urutan ini penting: curve indah dengan kecepatan sambungan beda tetap
  patah.
- Cek akselerasi juga: kedua sisi sama-sama sedang mempercepat atau
  sama-sama melambat, kecuali perubahan itu memang beat-nya (mis. hentakan
  berhenti total di kontak).

### 5. Atur durasi dan kedalaman ramp dari beat, bukan selera

- Ramp kecil untuk menyambung, ramp besar hanya untuk beat terbesar.
  Bila semua cut di-ramp sama besar, tidak ada yang jadi aksen.
- Kedalaman slow-mo dibatasi footage: memperlambat di bawah frame rate
  sumber berarti mengarang frame (frame blending/optical flow). Uji
  artefaknya di tepi subjek dan latar berdetail; bila bergetar, naikkan
  lantai kecepatannya atau syuting ulang lebih cepat — jangan ditutup blur.
- Motion blur mengikuti kecepatan: ramp cepat tanpa blur terasa
  stroboskopik, blur berlebihan di slow-mo terasa lumpur. Sesuaikan
  shutter/blur sintetis sesudah curve final, bukan sebelumnya.

### 6. Audio sesudah gambar lulus bisu

- Putar bisu dulu. Flow yang hanya bekerja karena whoosh berarti
  kecepatannya belum nyambung.
- Whoosh/riser hanya untuk ramp aksen, dan puncaknya jatuh di frame
  kontak. Ramp penyambung kecil cukup bunyi gerakan aslinya; whoosh di
  semua ramp membuat video terdengar seperti trailer terus-menerus.

### 7. Kunci dan catat

- Catat per ramp: shot, bentuk curve, durasi, kecepatan di sambungan,
  lantai/puncak kecepatan. Catatan ini yang membuat ramp berikutnya
  konsisten dan revisi tidak mulai dari nol.
- Render/pratinjau pada kecepatan penuh; curve yang dinilai dari scrubbing
  pelan selalu terlihat lebih halus daripada hasil sebenarnya.

## Angka uji [sintesis — titik mulai, bukan aturan sumber]

Angka berikut titik mulai untuk diuji di footage sendiri, bukan gerbang
lulus dan bukan dari tutorial. Catat angka yang bekerja di proyekmu;
angka itu yang jadi standar proyek, bukan tabel ini.

| Yang diukur | Titik mulai uji | Tanda bahaya |
|---|---|---|
| Rasio kecepatan sisi cut (masuk ÷ keluar) | 0,8–1,25 | di luar 0,6–1,6 hampir selalu terasa patah |
| Durasi ramp penyambung | 6–18 frame (±0,25–0,75 dtk @24–30 fps) | >1 dtk untuk sambungan biasa terasa mabuk |
| Durasi ramp aksen besar | ±0,75–1,25 dtk, hanya di beat terbesar | aksen besar di banyak cut = tidak ada aksen |
| Keyframe per ramp | 3, maksimal 5 | >5 biasanya kecepatan bergetar |
| Lantai slow-mo tanpa frame karangan | kecepatan ≥ fps timeline ÷ fps sumber (mis. sumber 60 → timeline 30: lantai 50%) | di bawah lantai: wajib uji artefak optical flow |
| Puncak whip/akselerasi | 200–400% sesaat di titik cut | puncak lama di kecepatan tinggi mengaburkan informasi |
| Frame beku tak disengaja di ±5 frame sekitar cut | 0 | 1 frame beku saja terbaca sebagai hentakan salah |
| Selisih frame aksen bunyi vs titik ekstrem curve | 0 frame | ≥2 frame terasa bunyi mendahului/terlambat |

Cara mengukur rasio kecepatan: baca persen kecepatan di graph editor pada
frame terakhir keluar dan frame pertama masuk, bagi keduanya. Cara
mengukur tanpa angka software: langkah frame-by-frame, ukur perpindahan
subjek (piksel atau persen lebar frame) per frame di kedua sisi cut;
perpindahan per frame adalah kecepatan yang dilihat mata.

## Contoh sebelum–sesudah [contoh buatan, bukan dari video]

### Contoh 1 — Lompatan menyambung dua tempat

- **Sebelum:** shot A atlet melompat, dipotong saat di udara dengan
  kecepatan normal; shot B atlet lain mendarat mulai dari kecepatan
  normal juga, tetapi arah lompatnya berlawanan dan posisi tubuhnya lebih
  rendah. Hasil: mata membaca dua lompatan terpisah, cut terasa kasar.
- **Sesudah:** pasangan shot diganti yang arahnya sama; ramp landai→curam
  di akhir A (100% → 180% menuju puncak lompatan), cut di titik tertinggi,
  ramp curam→landai di awal B (180% → 100% saat mendarat). Kecepatan
  sambungan sama (180% = 180%, rasio 1,0), akselerasi berlanjut.
  Hasil: satu lengkungan lompatan, tempatnya saja yang berubah.
- Yang diperbaiki ramp: kecepatan/akselerasi. Yang diperbaiki pilihan
  shot: arah. Keduanya tidak bisa saling menggantikan.

### Contoh 2 — Produk berputar, berhenti untuk dibaca

- **Sebelum:** produk berputar kecepatan tetap 100%, lalu cut ke shot
  diam label produk. Putaran berhenti mendadak; label terasa ditempel.
- **Sesudah:** satu shot, curve lembah: 100% → melambat ke 35% tepat saat
  label menghadap kamera (ditahan ±0,6 dtk, bukan berhenti total) → naik
  lagi ke 100%. Sumber disyuting 120 fps untuk timeline 30 fps (lantai 25%) sehingga
  35% masih di atas lantai tanpa frame karangan yang berat; artefak dicek
  di tepi label. Hasil: mata diberi waktu membaca tanpa gerakan mati.
- Catatan uji: bila label tetap tidak sempat dibaca, perpanjang tahan di
  lembah, bukan memperdalam slow-mo-nya.

### Contoh 3 — Dorong pintu, kamera ikut masuk

- **Sebelum:** tangan mendorong pintu (shot A), cut ke ruangan (shot B)
  yang kameranya diam. Energi dorongan hilang di cut.
- **Sesudah:** akhir A dipercepat 100% → 250% mengikuti ayunan pintu,
  cut saat pintu memenuhi frame dan bergerak tercepat, awal B mulai 250%
  lalu melandai ke 100% dalam ±12 frame saat kamera menetap di ruangan.
  Whoosh kecil puncaknya di frame pintu memenuhi frame. Hasil: penonton
  merasa ikut terdorong masuk.
- Yang disembunyikan kecepatan: pergantian ruangan. Yang tidak boleh
  disembunyikan: arah — kamera B harus bergerak searah ayunan pintu.

## Decision tree [sintesis]

```text
Cut terasa patah?
├─ Informasi tempat/waktu belum jelas → perbaiki shot/urutan, bukan ramp.
├─ Arah gerak bertabrakan → ganti pasangan/titik cut/flip aman. Ramp TIDAK.
├─ Posisi subjek melompat → geser/scale/overlay dulu (lihat skill 07).
└─ Posisi & arah oke, energi beda → ini wilayah ramp.
   ├─ Beat harus berhenti/ditahan → jangan ramp; hold adalah aksennya.
   ├─ Satu aksi, ada titik kontak → bentuk lembah/puncak di kontak.
   ├─ Dua shot satu energi → samakan kecepatan sambungan dulu,
   │  lalu bentuk curve kedua sisi sebagai satu lengkungan.
   └─ Slow-mo yang dibutuhkan di bawah lantai fps sumber?
      ├─ Artefak lulus uji tepi subjek → boleh, catat angkanya.
      └─ Artefak gagal → naikkan lantai / syuting lebih cepat / ganti beat.
```

## Diagnosis kegagalan [sintesis]

| Gejala | Penyebab lazim | Perbaikan |
|---|---|---|
| Patah walau arah sama | Kecepatan sambungan beda jauh | Samakan persen kecepatan kedua sisi cut |
| Terasa mekanis/robotik | Curve linear, akselerasi meloncat | Bentuk handle bezier; landai–curam sesuai rasa |
| Kecepatan bergetar/berdenyut | Keyframe terlalu banyak/berdekatan | Hapus sampai 3–5; bentuk ulang dari tiga titik |
| Frame beku sesaat | Segmen datar di value graph Time Remap | Cek value graph di ±5 frame sekitar cut |
| Subjek bertepi ganda/bergetar | Optical flow di bawah lantai fps, latar berdetail | Naikkan lantai kecepatan; uji tepi subjek |
| Mabuk, semua terasa melayang | Ramp panjang/besar di semua cut | Kecilkan ramp penyambung; sisakan satu aksen besar |
| Aksen terasa di tempat salah | Titik ekstrem curve ≠ frame kontak | Geser curve ke marker kontak, bukan sebaliknya |
| Bunyi mendahului gambar | Puncak whoosh sebelum frame kontak | Sejajarkan puncak bunyi ke frame kontak (0 frame) |
| Bagus saat scrubbing, kasar saat diputar | Dinilai pelan; blur tidak mengikuti kecepatan | Nilai kecepatan penuh; sesuaikan motion blur terakhir |

## Checklist [sintesis]

Sebelum ramp:

- [ ] Beat dan frame kontak tertulis satu kalimat, marker terpasang.
- [ ] Arah gerak subjek/kamera kedua shot sama atau berlawanan disengaja.
- [ ] Cut bersih sudah dicoba; yang patah memang kecepatan, bukan
      posisi/arah/informasi.
- [ ] Handle footage cukup untuk durasi ramp di kedua sisi.
- [ ] Lantai slow-mo dihitung dari fps sumber vs timeline.

Saat membentuk curve:

- [ ] Keyframe 3 titik (awal–kontak–akhir), tambahan hanya bila perlu.
- [ ] Bentuk curve dipilih dari rasa yang dituju (tabel bentuk).
- [ ] Kecepatan frame terakhir keluar = frame pertama masuk (rasio
      0,8–1,25 titik mulai).
- [ ] Akselerasi kedua sisi searah, kecuali beat memang berhenti.
- [ ] Value graph tidak punya segmen datar tak disengaja.

Sesudah ramp:

- [ ] Putar bisu kecepatan penuh: satu gerakan terasa?
- [ ] Frame-by-frame ±5 frame sekitar cut: 0 frame beku, 0 lompat posisi.
- [ ] Aksen bunyi (bila ada) puncaknya di frame kontak.
- [ ] Layar kecil: arah dan aksen tetap terbaca?
- [ ] Angka ramp tercatat (bentuk, durasi, kecepatan sambungan, lantai/
      puncak) untuk konsistensi ramp berikutnya.

## Anti-pattern [sintesis]

- Speed ramp di setiap cut tanpa beat.
- Curve linear atau keyframe terlalu banyak sampai kecepatan bergetar.
- Ramp menutupi shot yang arah geraknya bertabrakan.
- Slow motion panjang tanpa informasi baru.
- Mengutip angka curve tertentu sebagai aturan tutorial ini.
- Menilai ramp dari scrubbing pelan, bukan putaran kecepatan penuh.
- Whoosh di semua ramp; bunyi menggantikan sambungan kecepatan yang
  belum beres.
- Slow-mo di bawah lantai fps sumber tanpa uji artefak, lalu artefaknya
  ditutup blur.
- Ramp besar yang sama di semua cut sehingga beat terbesar tidak punya
  aksen tersisa.
- Menggeser frame kontak mengikuti curve yang sudah terlanjur dibuat —
  beat yang memimpin, curve yang mengikuti.

## Latihan [sintesis]

1. **Satu aksi, tiga curve.** Ambil satu klip aksi dengan titik kontak
   jelas (tangkap bola, letakkan gelas, tutup laptop). Buat tiga versi:
   linear, lembah di kontak, puncak di kontak. Putar bisu kecepatan penuh
   bergantian. Lulus bila kamu bisa menyebutkan rasa tiap versi dalam satu
   kata dan versi linear terasa paling mekanis — bila tidak, titik
   kontakmu yang salah tandai.
2. **Sambungan dua shot.** Dua shot arah gerak sama. Versi A cut bersih,
   versi B ramp dengan kecepatan sambungan disamakan, versi C ramp sama
   tetapi kecepatan masuk sengaja dibuat setengah kecepatan keluar.
   Tonton tanpa tahu urutannya (atau minta orang lain mengacak). Lulus
   bila B terasa paling menyambung dan C terasa patah — itu bukti
   kecepatan, bukan efek, yang bekerja.
3. **Anggaran aksen.** Montage 30–60 detik, minimal 8 cut. Hanya satu
   ramp aksen besar; sisanya ramp penyambung kecil atau cut bersih.
   Catat angka tiap ramp. Lulus bila penonton bisa menunjuk momen
   "puncaknya" tanpa diberi tahu, dan tidak ada cut yang terasa mabuk.

## QC [sintesis]

Putar bisu: gerakan terasa menyambung? Putar normal: aksen bunyi jatuh di
titik kontak, bukan sebelum/sesudahnya? Tonton di layar kecil: arah gerak
tetap terbaca? Tambahan angka: rasio kecepatan sambungan dalam titik
mulai 0,8–1,25, 0 frame beku di ±5 frame sekitar cut, dan ramp terbesar
hanya di beat terbesar.

## Yang wajib dicek live sebelum skill ini diperkuat

- Isi momen 2:52 secara rinci: shot apa yang di-ramp, bentuk curve yang
  benar-benar ditunjukkan, dan apakah ada angka/aturan yang ia sebut.
- Apakah flow menurutnya terutama soal kecepatan sambungan, titik kontak,
  atau hal lain (mis. arah kamera) — sesuaikan bobot prinsip di atas
  dengan buktinya.

Sampai cek itu dilakukan, skill ini adalah teknik terverifikasi di level
"speed ramp dibentuk curve Time Remap" plus sintesis operasional berlabel
— bukan ringkasan langkah tutorialnya.


Catatan istilah: Time Remap adalah istilah After Effects; padanan di software lain adalah speed ramp/velocity. Skill ini tidak terikat software.
